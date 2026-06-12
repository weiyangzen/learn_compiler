# Research: sources/linux/arch/arm64/include/asm/arm_pmuv3.h

## Purpose
This header provides inline accessors for the architectural PMUv3 registers on arm64. It wraps event counter selection, reads and writes, capability probing, and version-based feature checks.

## Important APIs/Data Structures
- Per-counter accessors are generated through `read_pmevcntrn`, `write_pmevcntrn`, `write_pmevtypern`, and `read_pmevtypern`.
- Core register helpers include `read_pmmir`, `read_pmuver`, `write_pmcr`, `read_pmcr`, `write_pmccntr`, `read_pmccntr`, `write_pmcntenset`, `write_pmintenset`, and `read_pmceid0/1`.
- Capability predicates include `pmuv3_has_icntr`, `pmuv3_implemented`, `is_pmuv3p4`, `is_pmuv3p5`, and `is_pmuv3p9`.

## Control Flow
- The per-counter helpers use the `PMEVN_SWITCH` macro to emit the correct system-register access sequence for a chosen counter number.
- Version helpers read ID registers and compare extracted fields against architectural constants.
- There is no complex control flow beyond those switch-style macro expansions and version predicates.

## Dependencies
- Includes `asm/kvm_host.h`, `asm/cpufeature.h`, and `asm/sysreg.h`.
- Uses system-register field definitions from the arm64 cpufeature/sysreg infrastructure.

## Integration Points
- Forms the low-level arm64 PMU access layer used by perf, PMU drivers, and possibly KVM code.
- The inclusion of `asm/kvm_host.h` highlights that these helpers are also relevant to virtualization support.

## Risks
- The `PMEVN_SWITCH` macro must cover the hardware-supported counter range correctly; misuse with invalid indices typically yields inert fallback returns.
- Feature predicates depend on architectural version constants staying current with the ARM architecture spec.
- PMU access ordering and privilege expectations are handled by callers, not by these raw accessors.

## Test/Build Signals
- Build validation comes from widespread inclusion by PMU-related code.
- Runtime validation includes reading counters, programming events, and checking version-specific behavior on PMUv3 hardware.
