# Research: sources/linux/arch/x86/include/asm/fpu/xstate.h

## Purpose
Defines x86 XSAVE-related sizing, feature masks, and helper declarations for managing user and supervisor xstate components, including dynamic feature handling and save/restore entry points.

## Important APIs/Data Structures
- Exported or inline routines: `xfeature_size`, `xsaves`, `xrstors`, `xfd_enable_feature`, `static_branch_unlikely`
- Important macros/constants: `__ASM_X86_XSAVE_H`, `XFEATURE_MASK_EXTEND`, `FXSAVE_SIZE`, `XSAVE_HDR_SIZE`, `XSAVE_HDR_OFFSET`, `XSAVE_YMM_SIZE`, `XSAVE_YMM_OFFSET`, `XSAVE_ALIGNMENT`, `XFEATURE_MASK_USER_SUPPORTED`, `XFEATURE_MASK_USER_RESTORE`, `XFEATURE_MASK_USER_DYNAMIC`, `XFEATURE_MASK_GUEST_SUPERVISOR` (plus 6 more in the file)

## Control Flow
Runtime users query component size, execute `xsaves()`/`xrstors()`, and check whether state size is static or behind the `__fpu_state_size_dynamic` static key; masks declared here decide which components participate.

## Dependencies
- Direct includes: `<linux/uaccess.h>`, `<linux/types.h>`, `<asm/processor.h>`, `<asm/fpu/api.h>`, `<asm/user.h>`.
- Build signal from the file itself: approximately 134 lines of declarations/macros, which indicates this header is a non-trivial architecture contract.

## Integration Points
Bridges FPU core code, user ABI handling, signal frames, and dynamic xfeature enablement with the raw XSAVE/XRSTOR instructions and the regset sizing logic.

## Risks
The split between user-restored, supervisor, guest-only, and dynamic features is subtle. Incorrect masks can restore the wrong features, omit mandatory state, or over-allocate expensive buffers.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.
