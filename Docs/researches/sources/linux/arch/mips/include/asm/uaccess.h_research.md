# Research: sources/linux/arch/mips/include/asm/uaccess.h

## Purpose
Implements the core MIPS user-memory access contract: `get_user`, `put_user`, raw copy helpers, and fault-tolerant inline assembly sequences. It encodes both the address-limit rules and the exception-table based recovery pattern for user accesses.

## Important APIs/Data Structures
Callable surface: `__raw_copy_from_user`, `__raw_copy_to_user`, `__bzero`, `__strncpy_from_user_asm`, `__strnlen_user_asm`. Key structs: `struct __large_struct`. Prominent macros/constants: `__UA_LIMIT`, `TASK_SIZE_MAX`, `__UA_ADDR`, `__UA_LA`, `__UA_ADDU`, `__UA_t0`, `__UA_t1`, `put_user`, `get_user`, `__put_user`, `__get_user`, `__m`.

## Control Flow
Runtime control is split between high-level pointer validation (`access_ok`, `might_fault`) and inline-assembly fault fixup tables. Helpers branch on data width, 32-vs-64-bit ABI, and whether doubleword accesses need paired 32-bit sequences. Faulting instructions redirect through `__ex_table` fixups to return `-EFAULT` and zero outputs where required.

## Dependencies
Direct dependencies: `linux/kernel.h`, `linux/string.h`, `asm/asm-eva.h`, `asm/extable.h`, `asm-generic/access_ok.h`. These includes show whether the header is binding to generic kernel helpers, other MIPS arch contracts, or exported uapi definitions.

## Integration Points
Used by syscall handling, ptrace, copy_to/from_user paths, string helpers, and any arch code touching user pointers. Depends on exception tables, EVA access mnemonics, and generic access_ok infrastructure.

## Risks
Extremely high. This code sits on the privilege boundary. Pointer-limit mistakes become security bugs, and fixup-table mistakes become crashes or data leakage.

## Test/Build Signals
Build behavior depends on `CONFIG_32BIT`, `CONFIG_64BIT`, `CONFIG_CPU_DADDI_WORKAROUNDS`, `CONFIG_EVA`, `CONFIG_CPU_HAS_PREFETCH`, `CONFIG_CPU_MICROMIPS`. The header is comparatively large at about 564 lines, which usually means broad config and ABI coverage rather than a single narrow helper. Extern or inline entry points exposed here include `__raw_copy_from_user`, `__raw_copy_to_user`, `__bzero`, `__strncpy_from_user_asm`, `__strnlen_user_asm`.
