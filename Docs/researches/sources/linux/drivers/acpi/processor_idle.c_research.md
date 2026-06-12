# Research: sources/linux/drivers/acpi/processor_idle.c

## Purpose
This file is the ACPI cpuidle implementation for processors. It discovers classic ACPI C-states and hierarchical LPI states, verifies firmware constraints, translates them into cpuidle driver/device state, and manages runtime reconfiguration on hotplug or ACPI notifications.

## Important APIs/Data Structures
- Global cpuidle driver state is held in `acpi_idle_driver` and per-CPU device pointers in `acpi_cpuidle_device`.
- For classic C-states, `struct acpi_processor_cx` arrays are cached per CPU in `acpi_cstate`.
- For LPI support, `struct acpi_lpi_states_array` and `struct acpi_lpi_state` flatten hierarchical `_LPI` descriptions into `pr->power.lpi_states`.
- Discovery helpers include `acpi_processor_get_power_info_cst()`, `acpi_processor_get_power_info_fadt()`, `acpi_processor_get_lpi_info()`, and `acpi_processor_get_power_info()`.
- Runtime entry paths are `acpi_idle_enter()`, `acpi_idle_enter_bm()`, `acpi_idle_enter_s2idle()`, and `acpi_idle_lpi_enter()`.
- Driver lifecycle is handled by `acpi_processor_register_idle_driver()`, `acpi_processor_power_init()`, `acpi_processor_hotplug()`, and `acpi_processor_power_state_has_changed()`.

## Control Flow
- Driver registration scans possible CPUs until one exposes usable ACPI idle data, then builds global cpuidle states and registers the `acpi_idle` driver.
- Per-CPU power init reparses power data, allocates a cpuidle device, binds per-CPU state pointers, and registers the device.
- Discovery prefers `_LPI`; if that fails, it falls back to `_CST` and finally FADT `pblk`/latency information, always ensuring a default C1 state exists.
- C-state verification checks latency ordering, C3 bus-mastering rules, LAPIC timer-broadcast constraints, and TSC stability before marking states valid.
- Idle entry dispatches by entry method: FFH, halt, or system I/O. C3 paths optionally disable bus mastering arbitration across all online CPUs.
- On ACPI power notifications, CPU0 tears down all cpuidle devices, unregisters the ACPI idle driver, rebuilds it, and reinitializes all processor power state.

## Dependencies
- Depends on ACPI processor power-evaluation helpers, cpuidle core, CPU hotplug synchronization, DMI quirks, perf low-power callbacks, and architecture hooks like `acpi_processor_ffh_cstate_enter()`.
- x86-specific logic handles LAPIC timer broadcast, ARAT/TSC behavior, and historical chipset workarounds.

## Integration Points
- The main processor driver calls this file for driver-wide registration and per-CPU power init/exit.
- RISC-V and other architectures can override FFH LPI probing/entry through the weak `acpi_processor_ffh_lpi_probe()` and `acpi_processor_ffh_lpi_enter()` hooks.
- Thermal and processor-notify paths depend on `acpi_processor_hotplug()` and `acpi_processor_power_state_has_changed()` to refresh cpuidle state safely.

## Risks
- Firmware quirks are pervasive: wrong latencies, bogus `_CST/_LPI` packages, or incorrect bus-master semantics can produce unstable idle transitions.
- Global driver state is derived from one representative CPU, so heterogeneous firmware descriptions would be awkward.
- Notification-driven rebuild unregisters and reallocates every cpuidle device; ordering with hotplug and concurrent power events must remain exact.

## Test/Build Signals
- `CONFIG_ACPI_PROCESSOR_CSTATE` controls classic C-state support; architectures without it retain only the stubs and LPI plumbing.
- Boot parameters `max_cstate`, `nocst`, and `bm_check_disable` are explicit runtime knobs for compatibility testing.
- `MODULE_IMPORT_NS("ACPI_PROCESSOR_IDLE")` signals this file exports a namespace intended for architecture-specific idle helpers.
