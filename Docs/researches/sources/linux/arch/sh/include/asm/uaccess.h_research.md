# Research: sources/linux/arch/sh/include/asm/uaccess.h

## Purpose
Acts as the top-level user-access header and selects the SH32 implementation.

## Important APIs/Data Structures
- Primary callable routines include `set_exception_table_vec`, `set_exception_table_evt`, `handle_unaligned_access`.
- Key data structures or typed layouts include `struct __large_struct`, `struct mem_access`.
- Important macros and constants include `__ASM_SH_UACCESS_H`, `put_user(x,ptr)`, `get_user(x,ptr)`, `__put_user(x,ptr)`, `__get_user(x,ptr)`, `__m(x)`, `__get_user_nocheck(x,ptr,size)`, `__get_user_check(x,ptr,size)`, ....
- Direct include dependencies visible in the file are `<asm/extable.h>`, `<asm-generic/access_ok.h>`.

## Control Flow
- The file's executable flow is concentrated in `set_exception_table_vec`, `set_exception_table_evt`, `handle_unaligned_access`, which are the main entry points other SH code reaches.

## Dependencies
- Direct include dependencies are `<asm/extable.h>`, `<asm-generic/access_ok.h>`.
- Cross-file linkage is visible through extern declarations like `set_exception_table_vec`.

## Integration Points
- This header is part of the public SH architecture include surface that generic kernel subsystems reach once the SH port is enabled.

## Risks
- User access helpers sit on a security boundary; bad fault fixup or size handling can leak kernel data or crash on bad user pointers.

## Test/Build Signals
- Build validation includes successful compilation and linkage of entry points such as `set_exception_table_vec`, `set_exception_table_evt`, `handle_unaligned_access`.
- Fault-injection around bad user pointers and successful syscall/usercopy exercise are the most relevant functional signals.
- File shape signal: this header is 133 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
