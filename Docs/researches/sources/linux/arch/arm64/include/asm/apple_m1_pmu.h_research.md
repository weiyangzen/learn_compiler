# Research: sources/linux/arch/arm64/include/asm/apple_m1_pmu.h

## Purpose
This header describes Apple M1 implementation-defined PMU registers and bitfields. It gives low-level drivers symbolic access to the core performance-monitoring counters and control/status registers on that microarchitecture family.

## Important APIs/Data Structures
- Defines system-register encodings for counters `SYS_IMP_APL_PMC0_EL1` through `SYS_IMP_APL_PMC9_EL1`.
- Defines control registers `SYS_IMP_APL_PMCR0_EL1` through `SYS_IMP_APL_PMCR4_EL1`, event select registers `SYS_IMP_APL_PMESR0_EL1`/`PMESR1_EL1`, and status register `SYS_IMP_APL_PMSR_EL1`.
- Bitfield macros cover enable bits, interrupt modes, overflow masks, and EL0/EL1 counting policy.

## Control Flow
- No executable logic; the file is purely a register map and bitfield description.

## Dependencies
- Includes `linux/bits.h` and `asm/sysreg.h`.
- Intended for use by Apple PMU driver code elsewhere in the arm64 tree.

## Integration Points
- Serves as the architecture-specific hardware contract for any driver configuring or reading Apple M1 PMU state.
- Complements the generic PMU infrastructure by naming registers that do not exist in the architectural PMUv3 set.

## Risks
- Implementation-defined register maps are fragile across SoC generations; using this header on incompatible Apple cores would be unsafe.
- The bitfield names imply semantic interpretation that must match actual hardware behavior documented outside the kernel source.

## Test/Build Signals
- Build validation is limited to successful inclusion by Apple PMU code.
- Runtime confidence requires hardware bring-up and PMU event/count verification on Apple M1-class systems.
