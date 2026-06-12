# Research: sources/linux/arch/x86/include/asm/kvm-x86-pmu-ops.h

## Purpose
Enumerates the x86 KVM PMU backend operation slots through macros, using the same single-source-list pattern as the main KVM x86 ops header.

## Important APIs/Data Structures
- The header is primarily a forwarding or symbol-declaration surface with no substantial local API beyond inclusion itself.

## Control Flow
The file expands into declarations or update calls depending on the macros defined by the includer; optional hooks are explicitly marked so backends may omit them.

## Dependencies
- No direct includes; consumers depend on the includer to supply surrounding type context where needed.
- Build signal from the file itself: approximately 33 lines of declarations/macros, which indicates this header is mostly declarative.

## Integration Points
Used by KVM PMU core and backend-specific code to generate static-call plumbing for PMU emulation callbacks.

## Risks
As with the main ops list, the risk is list drift: if the PMU core and backends do not agree on this inventory, PMU emulation breaks in configuration-dependent ways.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.
