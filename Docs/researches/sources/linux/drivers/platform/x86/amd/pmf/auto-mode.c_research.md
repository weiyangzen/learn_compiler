# Research: sources/linux/drivers/platform/x86/amd/pmf/auto-mode.c

## Purpose
`auto-mode.c` implements PMF Auto Mode, a firmware-configured dynamic thermal/power policy that transitions among quiet, balanced, performance, and on-lap performance modes based on socket power and CQL events.

## Important APIs/Data Structures
The file uses a static `struct auto_mode_mode_config config_store`. Important functions are `amd_pmf_init_auto_mode()`, `amd_pmf_deinit_auto_mode()`, `amd_pmf_trans_automode()`, `amd_pmf_update_2_cql()`, `amd_pmf_handle_amt()`, and `amd_pmf_reset_amt()`. It consumes `struct apmf_auto_mode` defaults from ACPI.

## Control Flow
Initialization loads Auto Mode defaults via `apmf_get_auto_mode_def()`, computes power thresholds from firmware floors and deltas, sets fan manual/auto flags, initializes current mode to balanced, then starts the metrics work loop. On each metrics sample, `amd_pmf_trans_automode()` updates a moving average, advances transition timers when thresholds are crossed, applies the highest-priority active transition, and sends SMU power/STT commands plus optional fan index updates. CQL updates switch the performance target between normal and on-lap settings.

## Dependencies
The file depends on PMF SMU command transport, ACPI APMF defaults, fan-index ACPI updates, delayed metrics work from `core.c`, and optional `CONFIG_AMD_PMF_DEBUG` logging.

## Integration Points
`core.c` initializes Auto Mode when APMF advertises `APMF_FUNC_AUTO_MODE`. `acpi.c` toggles AMT and CQL notifications, and the metrics loop calls the transition function.

## Risks
The policy state is a file-static singleton, so it assumes one PMF device. Threshold arithmetic uses firmware-provided values without much validation. Transition priority determines which mode wins when multiple timers are active.

## Test/Build Signals
Runtime tests should validate default loading, initial balanced mode, moving-average behavior, transitions up/down at threshold/time constants, SMU command sequences for each mode, CQL target switching, and cancellation of metrics work on deinit.
