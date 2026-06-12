# Research: sources/linux/arch/openrisc/include/asm/uaccess.h

## Purpose
Implements OpenRISC user-memory access primitives, including inline `get_user`/`put_user` sequences and the raw copy/clear helpers used by generic kernel code.

## Important APIs/Data Structures
- functions: `raw_copy_from_user`, `raw_copy_to_user`, `clear_user`
- declarations: `__put_user_bad`, `__get_user_bad`, `__copy_tofrom_user`, `__clear_user`, `strncpy_from_user`, `strnlen_user`
- data structures/types: `struct __large_struct`
- macros/constants: `__ASM_OPENRISC_UACCESS_H`, `get_user`, `put_user`, `__get_user`, `__put_user`, `__put_user_nocheck`, `__put_user_check`, `__put_user_size`, `__m`, `__put_user_asm`

## Control Flow
The header mostly establishes compile-time contracts first, then exposes inline helpers and declarations such as raw_copy_from_user, raw_copy_to_user, clear_user for later C or assembly users.

## Dependencies
- Direct includes: `linux/prefetch.h`, `linux/string.h`, `asm/page.h`, `asm/extable.h`, `asm-generic/access_ok.h`

## Integration Points
- Consumed by neighboring architecture code through entry points such as `raw_copy_from_user`, `raw_copy_to_user`, `clear_user`.
- Included from OpenRISC C or assembly sources that need exact constants, layouts, or helper signatures.

## Risks
User access helpers sit on the kernel/userspace boundary. Bad constraints or missing fault handling can turn expected `-EFAULT` paths into kernel crashes or data leaks.

## Test/Build Signals
Build confidence mostly comes from inclusion by the architecture sources that consume these declarations and from successful compilation of those users.
