# Research: sources/linux/arch/x86/include/asm/genapic.h

## Purpose
Thin forwarding header that aliases x86 generic APIC consumers onto the real APIC declarations in `asm/apic.h`.

## Important APIs/Data Structures
- The header is primarily a forwarding or symbol-declaration surface with no substantial local API beyond inclusion itself.

## Control Flow
No runtime control flow. Inclusion simply re-exports the APIC interface.

## Dependencies
- Direct includes: `<asm/apic.h>`.
- Build signal from the file itself: approximately 1 lines of declarations/macros, which indicates this header is mostly declarative.

## Integration Points
Exists for include compatibility with code that historically expected `genapic.h` but now consumes the consolidated APIC interface.

## Risks
Minimal locally; the risk is mostly include-tree churn if callers assume more than this forwarding contract.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.
