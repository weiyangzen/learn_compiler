# Research: sources/linux/arch/sh/include/asm/uaccess_32.h

## Purpose
Implements SH32 get_user/put_user, copy, and fault-fixup machinery around inline assembly and exception-table entries.

## Important APIs/Data Structures
- Primary callable routines include `__get_user_unknown`, `__put_user_unknown`.
- Important macros and constants include `__ASM_SH_UACCESS_32_H`, `__get_user_size(x,ptr,size,retval)`, `__get_user_asm(x, addr, err, insn)`, `__get_user_u64(x, addr, err)`, `__put_user_size(x,ptr,size,retval)`, `__put_user_asm(x, addr, err, insn)`, `__put_user_u64(val,addr,retval)`.

## Control Flow
- The file's executable flow is concentrated in `__get_user_unknown`, `__put_user_unknown`, which are the main entry points other SH code reaches.
- Switch-based dispatch is present, so behavior changes by operand size, opcode, or configuration-selected operation type.
- Inline or out-of-line assembly sequences are part of the control path, so register conventions and exception-table annotations matter as much as C structure.

## Dependencies
- The file has no direct `#include` lines, so its dependencies are mostly implicit through assembler context, surrounding architecture headers, or external declarations.
- Compile-time behavior is gated by configuration symbols such as `CONFIG_CPU_LITTLE_ENDIAN`, `CONFIG_MMU`.
- Cross-file linkage is visible through extern declarations like `__get_user_unknown`, `__put_user_unknown`.

## Integration Points
- Every `get_user`, `put_user`, and user-copy path on 32-bit SH depends on the fault-fixup sequences encoded here.
- The exception-table annotations must stay synchronized with SH fault handling so bad user pointers resume at the correct fixup site.

## Risks
- User access helpers sit on a security boundary; bad fault fixup or size handling can leak kernel data or crash on bad user pointers.

## Test/Build Signals
- Build validation includes successful compilation and linkage of entry points such as `__get_user_unknown`, `__put_user_unknown`.
- Fault-injection around bad user pointers and successful syscall/usercopy exercise are the most relevant functional signals.
- File shape signal: this header is 227 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
