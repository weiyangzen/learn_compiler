# Research: sources/linux/arch/x86/include/asm/intel-family.h

## Purpose
Enumerates Intel CPU family/model identifiers and classification enums used throughout x86 code to apply feature workarounds or platform-specific behavior by exact CPU model.

## Important APIs/Data Structures
- Key data structures: enums `intel_cpu_type`, `intel_native_id`.
- Important macros/constants: `_ASM_X86_INTEL_FAMILY_H`, `IFM`, `INTEL_ANY`, `INTEL_FAM5_START`, `INTEL_PENTIUM_75`, `INTEL_PENTIUM_MMX`, `INTEL_QUARK_X1000`, `INTEL_PENTIUM_PRO`, `INTEL_PENTIUM_II_KLAMATH`, `INTEL_PENTIUM_III_DESCHUTES`, `INTEL_PENTIUM_III_TUALATIN`, `INTEL_PENTIUM_M_DOTHAN` (plus 90 more in the file)

## Control Flow
No runtime code here; other subsystems compare discovered family/model values against these symbols.

## Dependencies
- No direct includes; consumers depend on the includer to supply surrounding type context where needed.
- Build signal from the file itself: approximately 227 lines of declarations/macros, which indicates this header is a non-trivial architecture contract.

## Integration Points
Consumed by CPU matching, erratum handling, performance code, and platform drivers that need stable symbolic model IDs instead of raw family/model numbers.

## Risks
The risk is mostly staleness or mislabeling: wrong model constants cause quirks to apply to the wrong hardware or not apply at all.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.
