# Research: sources/linux/arch/x86/events/zhaoxin/core.c

## Purpose
This file implements the Zhaoxin x86 PMU backend, modeling the vendor PMU as an Intel Architectural PerfMon v2-like device and wiring it into the shared x86 perf framework.

## Important APIs/Data Structures
- Static event maps such as `zx_pmon_event_map[]`, `zxd_hw_cache_event_ids`, and `zxe_hw_cache_event_ids` translate generic perf event IDs into Zhaoxin encodings.
- Constraint tables `zxc_event_constraints` and `zxd_event_constraints` describe which events must use fixed counters.
- `zhaoxin_pmu_handle_irq()` is the PMI handler.
- `zhaoxin_pmu` is the backend `struct x86_pmu` instance registered into the global `x86_pmu`.

## Control Flow
- `zhaoxin_pmu_init()` reads CPUID leaf 0xA, validates version 2 architectural PMU support, installs the `zhaoxin_pmu` vtable, and configures masks and widths.
- It then selects family/model-specific event tables and constraints for ZXC, ZXD, or ZXE variants and augments fixed-counter constraints with programmable-counter masks.
- Event enable/disable routes either through fixed-counter control MSRs or the generic `__x86_pmu_enable_event()` helper.
- On PMI, the handler switches the APIC LVTPC back to NMI, disables all counters, acknowledges overflow status, updates matching perf events, reloads periods, emits overflows, and reenables counting.

## Dependencies
- Builds on the shared x86 perf interfaces from `../perf_event.h`.
- Uses APIC and MSR accessors and x86 CPUID leaf 0xA architectural PMU semantics.

## Integration Points
- Supplies a vendor backend that plugs directly into the generic x86 perf scheduler and event core through `x86_pmu`.
- Exposes format attributes and event sysfs rendering via `x86_event_sysfs_show()`.

## Risks
- Family/model dispatch is narrow and intentionally rejects non-matching CPUs; any new Zhaoxin model requires explicit mapping updates.
- Incorrect cache-event tables or fixed-counter constraints would manifest as wrong event programming or unschedulable groups.
- The PMI path assumes overflow bits and acknowledgment behavior differ between subfamilies (`enabled_ack`), so the status-clear logic is hardware-sensitive.

## Test/Build Signals
- Runtime init prints identifying messages and returns `-ENODEV` on unsupported hardware.
- Useful test signals are successful perf event creation for generic cycles/instructions/cache events, fixed-counter behavior, and PMI-based overflow accounting on Zhaoxin hardware.
