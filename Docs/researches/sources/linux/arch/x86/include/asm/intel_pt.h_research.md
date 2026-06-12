# Research: sources/linux/arch/x86/include/asm/intel_pt.h

## Purpose
Defines Intel Processor Trace capability indices and the small validation/emergency-stop API used by perf on Intel CPUs.

## Important APIs/Data Structures
- Exported or inline routines: `cpu_emergency_stop_pt`, `intel_pt_validate_hw_cap`, `intel_pt_validate_cap`, `is_intel_pt_event`
- Key data structures: enums `pt_capabilities`.
- Important macros/constants: `_ASM_X86_INTEL_PT_H`, `PT_CPUID_LEAVES`, `PT_CPUID_REGS_NUM`

## Control Flow
Perf code reads the capability arrays and passes individual enum selectors to the validation helpers; on unsupported builds the header compiles to inert stubs.

## Dependencies
- No direct includes; consumers depend on the includer to supply surrounding type context where needed.
- Build signal from the file itself: approximately 41 lines of declarations/macros, which indicates this header is mostly declarative.

## Integration Points
Used by the Intel PT perf backend to validate CPUID-advertised capabilities and to stop PT quickly in emergency conditions.

## Risks
Capability parsing is feature gating. Using the wrong index leads to misconfigured trace packets or unsupported mode enablement.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.
