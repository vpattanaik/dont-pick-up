# Don't Pick Up

A browser-based behavioral research instrument for studying decision-making and motor interference during distracted two-wheeler riding. Players control a two-wheeler through Indian traffic while phone calls arrive at increasing frequency. Each call offers a small time bonus but disables one steering direction for eight seconds. The game captures the decision to answer, the motor consequences of answering, and the adaptive strategies players develop. It produces behavioral data at a resolution and scale that neither crash databases, surveys, nor physical simulators can match.

**Play the game:** [`https://vpattanaik.github.io/dont-pick-up/`](https://vpattanaik.github.io/dont-pick-up/)

## What this instrument measures

Existing data on phone-distracted riding falls into two categories: crash reports that record outcomes after the fact, and surveys that record self-reported prevalence. Neither captures the behavioral mechanism: the real-time decision to pick up a ringing phone, the steering degradation that follows, or how riders compensate for lost control. Field experiments cannot ethically induce distraction on live roads. Physical motorcycle simulators require specialized hardware and do not scale to population-level deployment.

The theoretical basis for why phone use is structurally dangerous on a motorcycle, not merely distracting, comes from Wickens' Multiple Resource Theory (MRT). MRT predicts that two tasks sharing the same manual/motor resource channel will interfere with each other ([Wickens, 2008, *Human Factors*](https://interruptions.net/literature/Wickens-HF08.pdf)). On a motorcycle, the right hand controls both throttle and front brake; the left hand operates the clutch. Releasing either hand to hold a phone removes a primary control input and degrades the rider's ability to execute coordinated steering maneuvers. Countersteering, the primary mechanism for initiating turns and emergency swerves, depends on steering torque applied through the handlebars as the primary control input ([Iatrakis, 2024, MSc Thesis](https://repository.uwtsd.ac.uk/id/eprint/3324/1/Ilias_Iatrakis_MSc_Thesis.pdf)). This is not graded interference that riders can compensate for; it is a structural loss of control authority.

This game operationalizes that conflict as a configurable experimental platform. When the player answers a call, one steering direction is disabled for the call's duration. The game does not simulate realistic riding. It creates a controlled environment where each play session produces measurable behavioral data: call accept/reject decisions, crash rates during one-handed control compared to two-handed baselines, time spent on calls versus time lost to penalties, and the aggregate pattern of risk-taking across a session. The raw outputs (survival time, calls answered, calls missed, crashes while on a call, total phone time, time gained, time lost) support derived measures such as risk-compensation ratios and learning curves across repeated sessions. The player experiences the MRT prediction as degraded vehicle control, not as an abstract statistic. The instrument delivers these measurements through a URL that runs on any smartphone browser.

The claim that a non-realistic game can produce valid behavioral data rests on established precedent. The Moral Machine experiment collected over 40 million moral decisions from 233 countries and territories through a simple trolley-problem game ([Awad et al., 2018, *Nature*](https://doi.org/10.1038/s41586-018-0637-6)). Sea Hero Quest, a mobile navigation game played by over 4 million people, generated spatial-cognition benchmarks from which researchers distinguished individuals at genetic risk for Alzheimer's disease. The game-based measure achieved an AUC of 0.714, outperforming the best available clinical memory test (AUC 0.541) in a study of UK players ([Coughlan et al., 2019, *PNAS*](https://doi.org/10.1073/pnas.1901600116)). Wu et al. used a collective foraging task in Minecraft to study how people combine individual and social learning, logging visual field data at 20 Hz, a temporal resolution no laboratory task could match ([Wu et al., 2025, *Nature Communications*](https://doi.org/10.1038/s41467-025-58365-6)). No game-based instrument currently exists for driving-related decision behavior. A JHU/Bloomberg evidence synthesis on distracted driving interventions identifies zero two-wheeler-specific tools ([JHU/BIGRS Evidence Synthesis, 2024](https://publichealth.jhu.edu/sites/default/files/2024-03/bigrsrapid-responseevidence-synthesis-impact-of-distracted-driving_0.pdf)), and a systematic review of motorcycle simulators catalogs 13 platforms worldwide, all focused on human factors research, display and safety concepts rather than phone distraction or behavioral measurement ([Wildner et al., 2023, preprint, Orvium](https://dapp.orvium.io/deposits/663dcf0465e90c80e41b78a9/view)).

## Context

India recorded 81,780 two-wheeler fatalities in 2024, or 46.2% of all 177,175 road deaths, up from 44.8% the previous year and rising steadily over the past decade ([MoRTH 2024, Table 4.4](https://morth.gov.in/backend/documents/uploaded/Road%20Accidents%20in%20India%20-%202024.pdf)). Ages 18 to 45 account for 66.1% of road deaths and 85.8% of victims are male ([MoRTH 2024, Tables 4.2 and 4.3](https://morth.gov.in/backend/documents/uploaded/Road%20Accidents%20in%20India%20-%202024.pdf)). This is the same demographic that dominates smartphone ownership and two-wheeler ridership.

Survey data shows that phone use while riding is widespread. The SaveLIFE Foundation's eight-city survey of 1,749 drivers (2017) found that 22% of two-wheeler riders reported a crash or near-miss while using a phone, 47% of all drivers admitted to receiving calls while driving, and 96% of two-wheeler riders acknowledged the behavior as dangerous ([SaveLIFE Foundation, 2017](https://savelifefoundation.org/wp-content/uploads/2017/04/Distracted-Driving-in-India_A-Study-on-Mobile-Phone-Usage-Pattern-and-Behaviour.pdf)). Samsung's Safe India survey found that 60% of two-wheeler riders admit to answering their phones while riding ([IBTimes India, 2017](https://www.ibtimes.co.in/shocking-60-indian-two-wheeler-users-answer-phones-while-riding-736355)). A direct observation study of 11,787 two-wheeler riders in Hyderabad found a phone use prevalence of 16.49%, with calling more common than screen operation ([Sandya et al., 2021, *Clinical Epidemiology and Global Health*](https://doi.org/10.1016/j.cegh.2021.100791)). A study of 300 young motorcyclists in Manipal using the Motorcycle Rider Behaviour Questionnaire found that 25.3% reported talking and 34.8% reported texting on their phones while riding ([Sumit et al., 2021, *BMC Public Health*](https://doi.org/10.1186/s12889-021-11899-y)).

Official crash data attributes a much smaller share to phone use. MoRTH's 2024 report records 2,002 deaths from mobile phone use across all roads, which is 1.13% of total fatalities ([MoRTH 2024, Table 3.1](https://morth.gov.in/backend/documents/uploaded/Road%20Accidents%20in%20India%20-%202024.pdf)). Whether this gap between self-reported behavior and crash attribution reflects the limits of crash-scene reporting, differences between crash risk and self-reported behavior, or some combination remains an open question. What is clear is that neither crash data nor prevalence surveys capture the behavioral dimension of phone-distracted riding. That is the dimension this instrument is designed to measure.

## Technical design

The game runs entirely in the browser. It requires no backend server, no installation, and no bundled media assets. The only external dependency is Three.js, loaded from a CDN at runtime.

| Component | Implementation |
|---|---|
| 3D rendering | Three.js (WebGL), loaded from CDN |
| Audio | Web Audio API, procedural synthesis (no audio files) |
| Road generation | Chunk-based infinite scroll with mesh recycling |
| Collision detection | Continuous x-position overlap with per-vehicle hitbox widths |
| Traffic vehicles | Five types: autos (auto-rickshaws), cars, buses, trucks, LCVs (light commercial vehicles). Each type has distinct geometry, hitbox dimensions, and color palette. |
| Traffic AI | Vehicles hold uniform speed, change to adjacent lanes, avoid potholes, and lock lane position near the player. |
| Difficulty scaling | Vehicle density increases over time (floor at 0.30 of base interval). Pothole density stays constant. Call frequency increases over time (floor at 0.6 of base interval at 200 seconds elapsed). |
| Phone hand | Determined by which steering key or button the player releases before answering. If both keys are held, the hand is assigned at random. |
| Balance mechanic | Two hands on handlebar: stable. One hand on handlebar during a call: steering restriction but no fall. One hand without a call: fall after 3.75 seconds. No hands: fall after 1.5 seconds. |
| Ambient audio | Procedural horn sounds when traffic vehicles are near the player. Engine hum pitch scales with speed. |
| End screen | Newspaper-style "Traffic Times" headline summarizes the ride with text that varies based on crashes, calls answered, and phone time. |
| Caller names | Neutral names (Mom, Dad, Boss, Bank) to avoid brand associations that could bias the answer decision. |

The entire game is a single HTML file (`index.html`). Host it on any static file server.

## Game parameters

All parameters are in the `C` configuration object at the top of the script. This object defines the instrument's independent variable space: researchers can manipulate call frequency, reward magnitude, penalty structure, difficulty scaling, and traffic density to create different experimental conditions. The table below lists the configurable parameters.

| Parameter | Value | Description |
|---|---|---|
| `startTime` | 300 | Starting time in seconds (5 minutes) |
| `crashPen` | 20 | Time deducted per vehicle crash (seconds) |
| `potPen` | 8 | Time deducted per pothole hit (seconds) |
| `missPen` | 5 | Time deducted for a missed or incomplete call (seconds) |
| `rewMin` / `rewMax` | 3 / 8 | Time reward range for a completed call (seconds) |
| `callDur` | 8 | Duration the player must hold the phone to complete a call (seconds) |
| `callMin` / `callMax` | 15 / 28 | Base interval range between phone calls (seconds). The interval scales down over time: `interval × max(0.6, 1 − elapsed × 0.002)`. |
| `ringTO` | 8 | Seconds the phone rings before the call counts as missed |
| `obsSI` | 2.5 | Base vehicle spawn interval (seconds). The interval scales with a difficulty factor: `max(0.30, 1 − elapsed × 0.003)`. |
| `potSI` | 3.5 | Pothole spawn interval (seconds). Constant throughout the game. |
| `lcWin` | 0.4 | Lane-change window (seconds). Time after releasing a steering key during which re-pressing triggers a lane shift. |
| `invT` | 1.5 | Invincibility time after a crash (seconds) |
| `fallTime` | 1.5 | Time with no hands before the rider falls (seconds). One-hand-without-call threshold is `fallTime × 2.5`. |
| `share` | true / false | Show or hide the social sharing button on the results screen |

Monte Carlo simulations (3,000 runs per condition) indicate that answering calls produces a net-negative effect on survival time under the default configuration, with an effect size of Cohen's d = 1.01 for average players (random lane-change timing) and d = 0.68 for optimal players (best-case obstacle avoidance). This net-negative payoff is a deliberate experimental control: it ensures that players who answer calls perform worse, so the instrument captures whether and how quickly players discover the optimal strategy, and what individual differences predict the decision to answer despite the cost.

## Experiment design

The game supports within-subjects or between-subjects designs. Because all experimental parameters are exposed through the `C` object, researchers can hold difficulty constant (by fixing the scaling floors) for cleaner decision-pattern measurement, vary call frequency to study pressure thresholds, or manipulate reward magnitude to examine risk-reward sensitivity. The recommended protocol uses two 5-minute sessions with counterbalanced order (AB/BA between subjects).

**Session A (Baseline):** The player drives without phone calls. To run a baseline session, set `callMin` and `callMax` to values larger than `startTime` (e.g., 9999). No calls will appear.

**Session B (Distracted):** The player drives with phone calls enabled at default intervals.

The results screen captures: survival time, total incidents (crashes plus pothole hits), calls answered, calls missed, time gained from calls, time lost to penalties, total phone time, and crashes while on a call. These data points support paired comparisons between conditions.

A call interrupted by a crash counts as "answered" (the player did pick up) and also appears in "crashes on phone." To compute completed calls, subtract crashes-on-phone from calls-answered.

Set `share: false` for experiment sessions. Set `share: true` for the public version. Researchers should obtain IRB or ethics committee approval before collecting human subjects data.

## Controls

### Desktop

| Input | Action |
|---|---|
| Hold A + D | Ride straight (balanced) |
| Release A, re-press | Shift left |
| Release D, re-press | Shift right |
| Hold P | Answer phone call. The phone hand is determined by which steering key is released before pressing P. |
| Release P | Hang up. Costs 5 seconds if the call is incomplete. |
| M | Toggle sound |

### Mobile

| Input | Action |
|---|---|
| Hold both arrow buttons | Ride straight |
| Lift and re-tap left arrow | Shift left |
| Lift and re-tap right arrow | Shift right |
| Hold incoming call notification | Answer phone call. The hand that left the handlebar holds the phone. |

Release both buttons and the rider falls after 1.5 seconds. Hold only one button without an active call and the rider falls after 3.75 seconds.

## Citation

If you use this instrument in published work, please cite it:

```bibtex
@software{pattanaik2026dontpickup,
  title  = {Don't Pick Up: A Browser-Based Game for Studying Distracted Two-Wheeler Riding},
  author = {Vishwajeet Pattanaik},
  year   = {2026},
  url    = {https://github.com/vpattanaik/dont-pick-up}
}
```

## License

[MIT License](LICENSE)

Inspired by [Bhaiya, Bandra Chaloge?](https://bhaiyabandrachaloge.wtf/) by Anjali Singh.
