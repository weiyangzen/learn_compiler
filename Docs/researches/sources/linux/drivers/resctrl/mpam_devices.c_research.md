# Research: sources/linux/drivers/resctrl/mpam_devices.c

## Purpose

This file implements ARM64 MPAM MSC discovery, hardware probing, feature aggregation, configuration programming, monitor reads, error interrupt handling, CPU hotplug integration, enable/disable sequencing, and the exported lower-level APIs used by MPAM resctrl integration.

## Important APIs/Data Structures

- Global state includes `mpam_all_msc`, `mpam_classes`, `mpam_srcu`, `mpam_partid_max`, `mpam_pmg_max`, `mpam_enable_work`, `mpam_broken_work`, and CPU hotplug state.
- The MSC/class/component/vMSC/RIS hierarchy is implemented with allocation, find, destroy, and RCU-safe list management helpers.
- `mpam_register_requestor()` publishes system-wide safe PARTID/PMG limits.
- `mpam_ris_create()` creates firmware-described RIS topology.
- `mpam_msmon_read()` and `mpam_msmon_reset_mbwu()` implement monitor reads and MBWU reset behavior.
- `mpam_apply_config()` updates a component's per-PARTID config and reprograms all backing RIS.
- `mpam_enable()` and `mpam_disable()` are workqueue callbacks for activation and emergency teardown.

## Control Flow

Initialization starts in `mpam_msc_driver_init()`, which checks architectural MPAM support, initializes SRCU, counts firmware-described MSC devices through ACPI, and registers the `mpam_msc` platform driver. Probe creates an `mpam_msc`, initializes locks and accessibility, maps MMIO, configures optional error IRQ metadata, adds it to the global list, and asks ACPI MPAM parsing to create RIS resources. When all firmware MSCs have probed, the driver registers discovery CPU hotplug callbacks.

During CPU online discovery, accessible unprobed MSCs are hardware-probed. `mpam_msc_hw_probe()` validates architecture ID, reads IDRs, enables quirks, discovers RIS count and PARTID/PMG limits, creates missing RIS entries, probes per-RIS control and monitor features, clears stale errors, and narrows system-wide limits. When all MSCs are probed, `mpam_enable_work` runs.

`mpam_enable_once()` publishes fixed PARTID limits, merges per-RIS features upward into vMSC and class capabilities, registers error IRQs, allocates per-component config arrays and MBWU state, initializes resctrl, enables the static key, and swaps CPU hotplug callbacks to runtime online/offline handlers.

Runtime CPU online reprograms accessible MSCs and onlines resctrl domains. Runtime CPU offline saves MBWU monitor state, resets RIS state, disables PPIs where needed, and offlines resctrl domains. Error IRQs log the hardware error, disable the MSC ECR, and schedule `mpam_disable()`, which disables MPAM, unregisters callbacks/IRQs, exits resctrl, resets classes, destroys MSC topology, and frees deferred garbage after SRCU synchronization.

## Dependencies

The implementation depends on ACPI MPAM discovery, ARM64 MPAM static key and task/CPU register helpers, cacheinfo/PPTT topology helpers, platform devices, MMIO accessors, CPU hotplug, SRCU/RCU lists, workqueues, IRQ APIs, IDA allocation, and the MPAM register definitions and structs in `mpam_internal.h`.

## Integration Points

- Exports `mpam_register_requestor()` for requestor-side PARTID/PMG registration.
- Provides `mpam_apply_config()`, monitor APIs, class reset, and cache-ID CPU mask helpers to `mpam_resctrl.c`.
- Calls `mpam_resctrl_setup()`, `mpam_resctrl_exit()`, and CPU online/offline hooks when resctrl integration is built.
- Uses `acpi_mpam_count_msc()` and `acpi_mpam_parse_resources()` to bind firmware tables to runtime hierarchy.
- Includes `test_mpam_devices.c` when `CONFIG_MPAM_KUNIT_TEST` is enabled.

## Risks

- MMIO accesses must run on CPUs in each MSC accessibility mask; many paths rely on `smp_call_on_cpu()` and CPU hotplug locking to maintain this.
- PARTID/PMG limits become fixed once enabled; late requestors with smaller limits are rejected.
- Feature merging deliberately drops or narrows features when multiple RIS/components differ; incorrect topology can silently reduce resctrl capability.
- Hardware error interrupts are treated as software bugs and disable the whole MPAM driver.
- There are vendor errata paths for NVIDIA T241 and ARM CMN-650; incorrect quirk matching or mapping can affect bandwidth configuration and counters.
- `mpam_reprogram_ris_partid()` appears to reset MBW_PBM when a new config has the feature and write `cfg->mbw_pbm` when it does not, which is a high-risk area to verify against intended semantics.

## Test/Build Signals

Build requires ARM64 MPAM, ACPI MPAM, platform driver, CPU hotplug, IRQ, and resctrl symbols depending on configuration. Runtime success is signaled by `MPAM enabled with ... PARTIDs and ... PMGs`, successful `mpam_msc` probes, no error IRQ teardown, and resctrl setup success when enabled. KUnit coverage from `test_mpam_devices.c` exercises feature merging, property sanitization, and bitmap reset behavior.
