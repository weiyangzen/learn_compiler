# Research: sources/linux/drivers/platform/x86/amd/pmf/cnqf.c

## Purpose
`cnqf.c` implements PMF CnQF dynamic slider behavior. It transitions among quiet, balance, performance, and turbo modes using AC/DC firmware policy tables and measured socket power, while exposing a sysfs switch to enable or disable the feature.

## Important APIs/Data Structures
The main state is static `struct cnqf_config config_store`. Key APIs are `amd_pmf_init_cnqf()`, `amd_pmf_deinit_cnqf()`, `amd_pmf_trans_cnqf()`, and the `cnqf_enable` device attribute. It consumes `struct apmf_dyn_slider_output` from ACPI.

## Control Flow
Initialization loads AC and/or DC defaults, maps firmware power sets into local mode settings, sets transition time constants and thresholds, starts the metrics table loop, marks CnQF supported, and applies the balanced-mode default when enabled. Each metrics tick selects the active power source, refuses to override non-balanced platform profiles, accumulates power samples per transition window, marks transition priorities when average power crosses thresholds, and applies the highest-priority mode by sending SMU power/STT commands and optional fan index updates.

## Dependencies
The file depends on APMF dynamic slider functions, platform-profile helpers such as `is_pprof_balanced()`, PMF SMU command transport, power-source detection, sysfs attributes, and workqueue cancellation.

## Integration Points
`core.c` initializes CnQF when dynamic slider functions are present and Smart PC/Auto Mode are not active. The driver's attribute group exposes `cnqf_enable` only when `dev->cnqf_supported` is true.

## Risks
The static config assumes one PMF instance. CnQF deliberately yields to user-selected non-balanced platform profiles, which can look like inactivity. Firmware-provided flags decide default enablement. AC/DC support may be asymmetric, so source selection must match advertised functions.

## Test/Build Signals
Runtime validation should check AC and DC default loading, `cnqf_enable` visibility and toggling, balanced-profile enforcement, transition timing and priority ordering, SMU command sequences for all modes, and work cancellation on deinit.
