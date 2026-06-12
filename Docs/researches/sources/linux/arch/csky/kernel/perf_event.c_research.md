# Research: sources/linux/arch/csky/kernel/perf_event.c

## Purpose
This implementation file provides the perf_event.c architecture-specific runtime logic for sources/linux/arch/csky/kernel. The visible entry points center on `uint64_t`, `void`, `csky_pmu_read_cc`, `csky_pmu_write_cc`, and `csky_pmu_read_ic` and the file uses local macros such as `CSKY_PMU_MAX_EVENTS`, `DEFAULT_COUNT_WIDTH`, `HPCR`, and `HPSPR` to translate Linux core hooks into target-specific behavior.

## Important APIs/Data Structures
Primary callable surface: `uint64_t`, `void`, `csky_pmu_read_cc`, `csky_pmu_write_cc`, `csky_pmu_read_ic`, `csky_pmu_write_ic`, `csky_pmu_read_icac`, `csky_pmu_write_icac`, `csky_pmu_read_icmc`, and `csky_pmu_write_icmc`. Important types or declarations: `struct pmu_hw_events`, `struct perf_event`, `struct csky_pmu_t`, `struct pmu`, `struct platform_device`, `struct csky_pmu`, `struct hw_perf_event`, and `struct perf_sample_data`. Important constants/macros: `CSKY_PMU_MAX_EVENTS`, `DEFAULT_COUNT_WIDTH`, `HPCR`, `HPSPR`, `HPEPR`, `HPSIR`, `HPCNTENR`, `HPINTENR`, `HPOFSR`, and `to_csky_pmu`. Direct dependencies exposed in the file include `linux/errno.h`, `linux/interrupt.h`, `linux/module.h`, `linux/of.h`, `linux/perf_event.h`, and `linux/platform_device.h`.

## Control Flow
Control flow is organized around helper-to-entry-point progression: file-local logic prepares architecture state, then externally reachable routines such as `uint64_t`, `void`, `csky_pmu_read_cc`, `csky_pmu_write_cc`, and `csky_pmu_read_ic` validate inputs, invoke lower-level kernel primitives, and finish by updating CPU, tracing, or MM-visible state.

## Dependencies
Header-level dependencies: `linux/errno.h`, `linux/interrupt.h`, `linux/module.h`, `linux/of.h`, `linux/perf_event.h`, and `linux/platform_device.h`. Conditional behavior is gated by `CONFIG_CPU_CK810`.

## Integration Points
`sources/linux/arch/csky/kernel/perf_event.c` integrates upward with generic kernel subsystems through exported routines such as `uint64_t`, `void`, `csky_pmu_read_cc`, `csky_pmu_write_cc`, `csky_pmu_read_ic`, and `csky_pmu_write_ic` and downward with architecture support from `linux/errno.h`, `linux/interrupt.h`, `linux/module.h`, `linux/of.h`, `linux/perf_event.h`, and `linux/platform_device.h`. It is typically selected when the `sources/linux/arch/csky/kernel` subtree is enabled.

## Risks
Architecture code is sensitive to ABI, register, cache, and memory-ordering assumptions; small logic changes can fail only on real hardware or SMP paths. Conditional compilation via `CONFIG_CPU_CK810` can hide build or runtime regressions in less common configurations.

## Test/Build Signals
Build health is signaled first by successful architecture compilation with the relevant config options enabled. Runtime confidence comes from subsystem-specific kernel selftests, boot smoke tests, and architecture exercisers for the touched area. Important coverage should include configurations gated by `CONFIG_CPU_CK810`.
