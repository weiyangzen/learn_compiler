# Research: sources/linux/drivers/devfreq/tegra30-devfreq.c

## Purpose
`tegra30-devfreq.c` is an NVIDIA Tegra memory-controller devfreq driver with a custom immutable governor backed by ACTMON hardware interrupts. It combines activity monitoring, watermark-based boost logic, optional CPU-frequency contribution, and OPP-based EMC clock scaling.

## Important APIs/data structures
- Hardware/config structures:
  - `struct tegra_devfreq_device_config`
  - `struct tegra_devfreq_device`
  - `struct tegra_devfreq_soc_data`
  - `struct tegra_devfreq`
- Two monitored ACTMON devices are modeled: `MCALL` and `MCCPU`.
- Key paths:
  - ACTMON setup/resume/pause helpers
  - ISR `actmon_thread_isr()`
  - governor callbacks `tegra_governor_get_target()` and `tegra_governor_event_handler()`
  - device callbacks `tegra_devfreq_target()` and `tegra_devfreq_get_dev_status()`
- Custom governor: `tegra_devfreq_governor` named `tegra_actmon`.

## Control flow
- Probe maps ACTMON registers, acquires reset and clocks, requests a threaded IRQ, configures OPP filtering based on Tegra speedo hardware, initializes the ACTMON block, registers the custom governor, and creates the devfreq device bound to that governor.
- The governor is immutable and IRQ-driven. On start it:
  - starts the core devfreq monitor
  - configures ACTMON global period
  - registers EMC clock and CPUFreq notifiers
  - programs per-device watermarks and enables interrupts
- Interrupt handling:
  - reads global ACTMON status
  - updates the affected device’s moving average and boost state
  - recalculates target frequency under `devfreq->lock`
- `tegra_governor_get_target()` updates per-device target frequencies from ACTMON averages and boost terms, optionally folding in a CPU-to-EMC floor if CPU memory demand is significant, then returns the highest target across monitored devices.
- `tegra_devfreq_target()` resolves the requested EMC OPP and applies it via `dev_pm_opp_set_opp()`.

## Dependencies
- Devfreq core, custom governor registration, PM OPP, clk/reset APIs, threaded IRQs, CPUFreq notifiers, OF match data, and Tegra fuse/speedo information.

## Integration points
- Integrates tightly with ACTMON hardware rather than the generic devfreq-event framework.
- Registers as a devfreq cooling device through the shared core profile flag.
- Different Tegra SoCs supply distinct ACTMON coefficients and count weights through OF match data.

## Risks
- This driver coordinates interrupt-driven hardware monitoring with delayed CPUFreq-triggered reevaluations; timing bugs can lead to stale or oscillatory EMC decisions.
- Units are mixed intentionally: internal governor math uses kHz while OPPs are in Hz. The file handles conversion explicitly, but mistakes here would be severe.
- The custom governor restarts ACTMON around interval changes and suspend/resume, so notifier/IRQ teardown order matters.

## Test/build signals
- Successful probe requires ACTMON resources, EMC clock, IRQ, and OPP table availability.
- Runtime signals include active ACTMON interrupts, visible immutable `tegra_actmon` governor binding, and dynamic EMC target changes correlated with memory activity and CPU load.
