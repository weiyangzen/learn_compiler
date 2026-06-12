# Research: sources/linux/arch/x86/include/asm/fpu.h

## Purpose
Tiny umbrella header that exposes the x86 kernel FPU API and declares that kernel FPU support is available on this architecture.

## Important APIs/Data Structures
- Important macros/constants: `_ASM_X86_FPU_H`, `kernel_fpu_available`

## Control Flow
No control flow beyond macro expansion; callers include this header and compile against the underlying API in `asm/fpu/api.h`.

## Dependencies
- Direct includes: `<asm/fpu/api.h>`.
- Build signal from the file itself: approximately 13 lines of declarations/macros, which indicates this header is mostly declarative.

## Integration Points
Acts as the public include point for x86 code that wants `kernel_fpu_begin/end()` style helpers without including the deeper FPU implementation headers directly.

## Risks
Minimal by itself, but the `kernel_fpu_available()` contract is intentionally unconditional, so any future architecture split would need changes here and in callers.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.
