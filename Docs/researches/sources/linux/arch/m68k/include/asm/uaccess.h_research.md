# Research: sources/linux/arch/m68k/include/asm/uaccess.h

## Purpose
Defines user-memory access primitives.

## Important APIs/Data Structures
- Call surface: `typeof`, `__chk_user_ptr`, `__put_user_asm`, `__put_user_asm8`, `BUILD_BUG`, `__get_user_asm`, `__get_user_asm8`, `__generic_copy_from_user`, `__generic_copy_to_user`, `__constant_copy_from_user_asm`
- Constants/macros: `__M68K_UACCESS_H`, `MOVES`, `__put_user_asm`, `__put_user_asm8`, `__put_user`, `put_user`, `__get_user_asm`, `__get_user_asm8`, `__get_user`, `get_user`

## Control Flow
The header first pulls in `linux/compiler.h`, `linux/types.h`, `asm/extable.h`, `asm-generic/access_ok.h`, `asm-generic/uaccess.h` to inherit base types/configuration gates. It then exposes compile-time constants and inline selection logic rather than runtime control flow. Any executable behavior is limited to small inline helpers such as `typeof`, `__chk_user_ptr`, `__put_user_asm`, `__put_user_asm8`, `BUILD_BUG`.

## Dependencies
- Direct includes: `linux/compiler.h`, `linux/types.h`, `asm/extable.h`, `asm-generic/access_ok.h`, `asm-generic/uaccess.h`
- External linkage points referenced or exported here include `strncpy_from_user`, `strnlen_user`.

## Integration Points
This header is consumed by arch/m68k C or assembly code and by generic kernel subsystems that need an m68k-specific specialization.

## Risks
The main risk is ABI or layout drift: callers assume these constants and types exactly match low-level CPU, assembly, or userspace expectations.

## Test/Build Signals
Build signals are downstream compile success for the configurations that include this header. Runtime confidence depends on the subsystem that consumes the exported constants or inline helpers.
