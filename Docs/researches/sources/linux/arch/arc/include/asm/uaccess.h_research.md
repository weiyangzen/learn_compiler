# Research: sources/linux/arch/arc/include/asm/uaccess.h

## Purpose
Implements ARC user-memory access primitives, including scalar `get/put_user`, bulk copy helpers, and `__clear_user`.

## Important APIs/Data Structures
- The file is mostly build or ABI metadata rather than a function-heavy implementation unit.

## Control Flow
The file mixes inline C with fault-tolerant assembly blocks and exception-table entries. It chooses aligned fast paths where possible and falls back to byte-wise copies when unaligned hardware access is unavailable.

## Dependencies
- Includes: <linux/string.h>	/* for generic string functions */, <asm-generic/uaccess.h>

## Integration Points
This is the core contract between ARC kernel code and user memory. It is used by syscalls, ELF loading, signal handling, ptrace, and generic `uaccess` wrappers.

## Risks
The exception-table fixups are correctness-critical. Mis-sized loads, alignment bugs, or stale assumptions about hardware unaligned support can corrupt user copies or fault recovery.

## Test/Build Signals
Exercised constantly by syscall traffic and explicitly by ELF loading, signal save/restore, and any build that toggles `CONFIG_ARC_USE_UNALIGNED_MEM_ACCESS`.
