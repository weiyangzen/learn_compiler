# Research: sources/linux/arch/arm64/include/asm/arm_dsu_pmu.h

## Purpose
This header defines low-level arm64 helpers for the ARM DynamIQ Shared Unit PMU. It names the implementation-specific system registers and provides inline read/write/select operations for cluster-level counters and events.

## Important APIs/Data Structures
- Register definitions cover `CLUSTERPMCR_EL1`, counter enable/clear registers, overflow registers, counter selectors, event selectors, and capability ID registers.
- Inline helpers include `__dsu_pmu_read_pmcr`, `__dsu_pmu_write_pmcr`, `__dsu_pmu_get_reset_overflow`, `__dsu_pmu_select_counter`, `__dsu_pmu_read_counter`, `__dsu_pmu_write_counter`, `__dsu_pmu_set_event`, `__dsu_pmu_enable_counter`, and `__dsu_pmu_counter_interrupt_enable`.

## Control Flow
- Most helpers are one or two register accesses plus an `isb` to guarantee ordering.
- Counter reads and writes first program `CLUSTERPMSELR_EL1` via `__dsu_pmu_select_counter`.
- `__dsu_pmu_read_pmceid` switches on capability register index and uses `BUILD_BUG()` for unsupported values.

## Dependencies
- Includes bitops, build-bug helpers, compiler/types support, barriers, and `asm/sysreg.h`.
- Intended for DSU PMU driver code elsewhere in the arm64 performance-monitoring subsystem.

## Integration Points
- Serves as the architecture-specific register-access layer beneath higher-level DSU PMU drivers and perf events integration.
- Encapsulates the ordering rules required after selecting counters or clearing status.

## Risks
- Selecting a counter through a shared selector register means callers must serialize accesses correctly at a higher level.
- Implementation-defined PMU programming is hardware-specific; misuse on non-DSU systems would be invalid.
- The `BUILD_BUG()` default path in `__dsu_pmu_read_pmceid` assumes compile-time-known indices in proper callers.

## Test/Build Signals
- Build success depends on consumers including the right sysreg definitions and types.
- Runtime validation requires DSU PMU driver tests or perf event reads on hardware that implements these registers.
