# Research: sources/linux/arch/loongarch/include/asm/linkage.h

## Purpose
Defines the LoongArch-side contract for assembly symbol/linkage macros. The file comment highlights this is for the signal handler trampoline, which is used as the return address of the signal handlers in userspace instead of called normally. the long standing libgcc bug https://gcc.gnu.org/pr124050 requires a nop between .cfi_startproc and the actual address of the trampoline, so.

## Important APIs/Data Structures
- macros/constants: __ALIGN, __ALIGN_STR, SYM_FUNC_START, SYM_FUNC_START_NOALIGN, SYM_FUNC_START_LOCAL, SYM_FUNC_START_LOCAL_NOALIGN, SYM_FUNC_START_WEAK, SYM_FUNC_START_WEAK_NOALIGN, SYM_FUNC_END, SYM_CODE_START
- inline ISA operations: return, DWARF

## Control Flow
Inline helpers issue LoongArch instructions directly (return, DWARF), so call flow stays short: the caller passes register or memory operands, the helper emits one or more ISA operations, and the result is returned immediately.

## Dependencies
- Dependencies are mostly implicit kernel compile-time context: LoongArch types, core mm/irq helpers, and the consumers that include this header.

## Integration Points
Integrated wherever generic kernel code needs a LoongArch-specific specialization. In practice these headers are consumed by architecture startup, scheduler, MM, tracing, driver, and low-level runtime code.

## Risks
This header is reused widely enough that a local-looking change can ripple into many call sites. The main risk is ABI drift between the declared contract here and the architecture code that implements it.

## Test/Build Signals
The baseline signal is successful inclusion in LoongArch kernel builds. Runtime confidence comes from the subsystems that include this header exercising the declared helpers or constants without compile-time mismatches.
