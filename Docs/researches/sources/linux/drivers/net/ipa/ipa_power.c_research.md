# Research: sources/linux/drivers/net/ipa/ipa_power.c

## Purpose
`ipa_power.c` implements IPA runtime and system power management. It owns the IPA core clock, interconnect bandwidth voting, optional AOSS/QMP register-retention control, and PM callbacks that coordinate GSI and endpoint suspend/resume.

## Important APIs/Data Structures
`struct ipa_power` contains the device, core clock, optional QMP handle, interconnect count, and flexible array of `icc_bulk_data`. Public APIs are `ipa_power_init()`, `ipa_power_exit()`, `ipa_core_clock_rate()`, `ipa_power_retention()`, and exported `ipa_pm_ops`.

## Control Flow
Initialization gets the `"core"` clock, sets its fixed rate from platform data, allocates the power object, initializes interconnect paths and bandwidths, initializes optional QMP retention, then enables runtime PM with autosuspend. Runtime resume enables interconnects then the core clock; if setup completed, it resumes GSI and endpoints. Runtime suspend suspends endpoints, suspends GSI, then disables clock and interconnects.

System suspend disables the IPA Linux IRQ before forcing runtime suspend, preventing IRQ handlers from running while runtime PM is disabled. System resume force-resumes runtime PM and re-enables the IRQ afterward. Retention requests send an AOSS QMP message only when a QMP handle exists.

## Dependencies
Dependencies include Linux clock, interconnect, runtime PM, system PM, Qualcomm AOSS QMP, GSI suspend/resume, endpoint suspend/resume, interrupt IRQ control, modem endpoint handling through endpoint code, and platform power data.

## Integration Points
`ipa_main.c` initializes/exits power early and installs `ipa_pm_ops` in the platform driver. `ipa_endpoint.c` uses `ipa_core_clock_rate()` to encode old HOLB timers. `ipa_uc` or other code may call retention control through this API.

## Risks
Clock/interconnect enable ordering matters for register and channel access. Runtime PM callbacks are conditional on `ipa->setup_complete`, so early probe config can use runtime PM without endpoint/GSI resume paths. IRQ disable depth during system suspend must match resume. QMP retention errors are logged but not fatal.

## Test/Build Signals
Runtime logs show clock rate set failures, interconnect failures, and QMP send errors. Successful autosuspend/resume without endpoint traffic loss is the main functional signal. Build linkage covers PM ops, interconnect bulk APIs, clocks, and QMP.
