# Research: sources/linux/arch/x86/include/asm/fpu/types.h

## Purpose
Defines the core x86 FPU/xstate data structures and feature masks, covering legacy x87 layouts, FXSAVE state, software emulation state, XSAVE feature numbering, and concrete component payload types for AVX, MPX, CET, PKRU, AMX, and related extensions.

## Important APIs/Data Structures
- Key data structures: structs `fregs_state`, `fxregs_state`, `<anonymous>`, `swregs_state`, `math_emu_info`, `reg_128_bit`, `reg_256_bit`, `reg_512_bit`, `reg_1024_byte`, `ymmh_struct`, `mpx_bndreg`, `mpx_bndreg_state` (plus 22 more in the file); enums `xfeature`.
- Important macros/constants: `_ASM_X86_FPU_TYPES_H`, `MXCSR_DEFAULT`, `MXCSR_AND_FLAGS_SIZE`, `XFEATURE_MASK_FP`, `XFEATURE_MASK_SSE`, `XFEATURE_MASK_YMM`, `XFEATURE_MASK_BNDREGS`, `XFEATURE_MASK_BNDCSR`, `XFEATURE_MASK_OPMASK`, `XFEATURE_MASK_ZMM_Hi256`, `XFEATURE_MASK_Hi16_ZMM`, `XFEATURE_MASK_PT` (plus 13 more in the file)

## Control Flow
No executable control flow, but the declared enums and masks drive later logic: code classifies features as legacy versus extended, user versus supervisor, dynamic versus eagerly restored, and then sizes or traverses state buffers accordingly.

## Dependencies
- Direct includes: `<asm/page_types.h>`.
- Build signal from the file itself: approximately 647 lines of declarations/macros, which indicates this header is a non-trivial architecture contract.

## Integration Points
Everything in the x86 FPU stack depends on this header: scheduler save/restore, signal ABI, ptrace regsets, KVM guest-state handling, xstate sizing, and CPU feature negotiation.

## Risks
This is a structural ABI nexus. Layout or mask mistakes can corrupt XSAVE images, ptrace/coredump data, signal frames, or guest/user feature ownership. Because many structures are hardware-defined, changes are tightly constrained.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.
