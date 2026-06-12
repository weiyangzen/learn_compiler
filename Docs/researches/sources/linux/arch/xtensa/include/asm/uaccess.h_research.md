# Research: sources/linux/arch/xtensa/include/asm/uaccess.h

## Purpose
- Implements Xtensa's user-memory access primitives, including inline `get_user`/`put_user`, access checks, and exception-table-backed fault recovery.

## Important APIs/Data Structures
- `put_user`, `get_user`, `__put_user`, `__get_user`, `__get_user_size`, `__put_user_asm`, and `__get_user_asm`.
- Architecture-specific fault helpers `__put_user_bad()` and `__get_user_bad()` plus dependence on `access_ok()`.

## Control Flow
- Checked accessors validate the user pointer range first; unchecked variants trust the caller and go straight into inline assembly or 64-bit fallback copies.
- Alignment-check macros inject branchy guard code before the load or store sequence, and fixup sections plus `__ex_table` entries redirect faults into `-EFAULT` returns instead of kernel crashes.

## Dependencies
- Depends on `linux/prefetch.h`, `asm/extable.h`, `asm-generic/access_ok.h`, and Xtensa user-copy helpers such as `__copy_from_user()`.

## Integration Points
- Used throughout syscall, signal, ptrace, and file-system code for user-buffer access on Xtensa.

## Risks
- The inline assembly, alignment labels, and exception-table entries must stay in lockstep; editing one without the others can produce silent wrong-data returns or unrecoverable traps.
- The special-case 8-byte path mixes generic copy helpers with typed casting, so ABI-width assumptions matter.

## Test/Build Signals
- Build signal is successful assembly of the fixup sections and no missing extable symbols.
- Runtime signals are correct `-EFAULT` behavior on bad pointers and no kernel crashes on misaligned or faulting user accesses.
