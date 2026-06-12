# Research: sources/linux/arch/powerpc/include/asm/asm-compat.h

## Purpose
Provides assembly/C string compatibility macros that abstract the differences between 32-bit and 64-bit PowerPC ABIs. It lets shared inline asm and assembly sources refer to pointer-sized instructions and ABI constants symbolically.

## Important APIs/Data Structures
Important macros include `PPC_LL`, `PPC_STL`, `PPC_STLU`, `PPC_LCMPI`, `PPC_LCMPLI`, `PPC_LCMP`, `PPC_LONG`, `PPC_LONG_ALIGN`, `PPC_TLNEI`, `PPC_LLARX`, `PPC_STLCX`, `PPC_CNTLZL`, `PPC_SRL`, `PPC_LR_STKOFF`, `PPC_MIN_STKFRM`, and `DS_FORM_CONSTRAINT`.

## Control Flow
Compile-time `CONFIG_PPC64` selection chooses the 64-bit or 32-bit instruction spellings and ABI constants. A smaller `CONFIG_CC_IS_CLANG` branch adjusts DS-form constraints to keep inline asm accepted by different compilers.

## Dependencies
Depends on `asm-const.h`, type definitions, opcode helpers, and architecture config symbols. Many other headers with inline asm depend on these macros to stay dual-mode.

## Integration Points
This header is plumbing for `atomic.h`, `bitops.h`, `bug.h`, assembly sources, and other low-level headers that must compile for both PPC32 and PPC64 without duplicating instruction strings.

## Risks
A wrong abstraction here propagates widely into inline asm breakage or subtle ABI miscompiles. Compiler-constraint branches are especially sensitive because failures may appear only with one toolchain or one word size.

## Test/Build Signals
Strong build signals come from compiling low-level PowerPC asm-heavy code under both 32-bit and 64-bit configs and with GCC/Clang. Runtime issues usually surface as broken atomic/exception paths rather than localized failures.
