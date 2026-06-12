# Research: sources/linux/arch/x86/include/asm/fpu/xcr.h

## Purpose
Wraps the `xgetbv` and `xsetbv` instructions and names the architectural XCR indices used to read enabled xfeatures or the features currently marked in use by the CPU.

## Important APIs/Data Structures
- Exported or inline routines: `xgetbv`
- Important macros/constants: `_ASM_X86_FPU_XCR_H`, `XCR_XFEATURE_ENABLED_MASK`, `XCR_XFEATURE_IN_USE_MASK`

## Control Flow
Callers read or write a 64-bit XCR value via split `eax`/`edx` registers; `xfeatures_in_use()` is the specialized convenience path for XCR1/XINUSE.

## Dependencies
- No direct includes; consumers depend on the includer to supply surrounding type context where needed.
- Build signal from the file itself: approximately 35 lines of declarations/macros, which indicates this header is mostly declarative.

## Integration Points
Used by xstate setup, feature probing, and fault or lazy-allocation logic that needs direct access to XCR0/XINUSE state.

## Risks
These helpers talk straight to privileged CPU state. Calling them on unsupported hardware or with invalid values will fault; using the wrong XCR index or trusting `xfeatures_in_use()` without capability checks can mis-handle dynamic features.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.
