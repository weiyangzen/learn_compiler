# Research: sources/linux/drivers/perf/apple_m1_cpu_pmu.c

## Purpose
This file implements the CPU PMU backend for Apple M1/M2-class cores. It adapts Apple implementation-defined PMU system registers to the generic ARM PMU framework, including event mapping, counter allocation constraints, counter access, interrupt handling, privilege filtering, and device tree based CPU-type registration.

## Important APIs/Data Structures
- `M1_PMU_NR_COUNTERS` defines ten hardware counters.
- `enum m1_pmu_events` lists known Apple event IDs plus internal filter bits stored in `config_base`.
- `m1_pmu_event_affinity[]` restricts events to counters that can count them.
- `m1_pmu_perf_map[]` maps generic perf hardware events to Apple events.
- `m1_pmu_pmceid_map[]` advertises selected PMUv3-compatible common events.
- ARM PMU callbacks are installed by `m1_pmu_init()`.

## Control Flow
Device probe delegates to `arm_pmu_device_probe()` with compatible-specific init functions. Initialization names the PMU for Icestorm, Firestorm, Avalanche, or Blizzard cores, selects 47-bit or 63-bit counter behavior, installs callbacks, initializes PMCEID bits, and exposes events/format sysfs groups. Event mapping converts generic perf events to Apple IDs and records counter width flags. Counter allocation walks the event affinity mask and reserves the first compatible free counter. Enabling an event programs privilege filters, event select registers for counters 2-9, enables the counter and interrupt, and uses ISB barriers. The IRQ handler reads overflow status, stops the PMU, updates and reloads overflowing events, reports perf overflows, and restarts the PMU.

## Dependencies
The driver depends on ARM PMU framework APIs, Apple PMU sysreg definitions from `asm/apple_m1_pmu.h`, ARM perf event helpers, device tree compatible matching, and ARM virtualization mode helpers for host/guest filtering.

## Integration Points
Compatible strings include `apple,icestorm-pmu`, `apple,firestorm-pmu`, `apple,avalanche-pmu`, and `apple,blizzard-pmu`. The driver plugs into generic ARM PMU event scheduling rather than registering a raw standalone PMU.

## Risks
The event list and affinity table are partly experimental, so unsupported or incorrectly constrained events can miscount. Counters 0 and 1 have fixed semantics, while other counters use PMESR programming, making allocation correctness important. Guest filtering is only supported when kernel/hyp mode permits the relevant register path. Overflow width is represented as 47 or 63 bits even though hardware counters are wider by one interrupt bit.

## Test/Build Signals
Build coverage requires `CONFIG_APPLE_M1_CPU_PMU` with ARM PMU and `ARCH_APPLE`. Runtime signals include PMU registration per CPU type, working `cycles` and `instructions` event aliases, overflow interrupts, correct behavior for exclude_user/kernel/host/guest filters, and no allocation failures for valid counter affinity combinations.
