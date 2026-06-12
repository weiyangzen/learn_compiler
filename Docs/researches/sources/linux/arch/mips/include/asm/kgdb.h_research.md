# Research: sources/linux/arch/mips/include/asm/kgdb.h

## Purpose
This header defines MIPS architecture-specific constants, types, and low-level interfaces. It primarily provides compile-time definitions and declarations for other architecture code.

## Important APIs/Data Structures
Key structs include `struct pt_regs`. Exported entry points include `arch_kgdb_breakpoint()`, `handle_exception()`, `breakinst()`, `kgdb_ll_trap()`. The macro surface is anchored by `KGDB_GDB_REG_SIZE`, `GDB_SIZEOF_REG`, `BUFMAX`, `DBG_MAX_REG_NUM`, `NUMREGBYTES`, `NUMCRITREGBYTES`, `BREAK_INSTR_SIZE`, `CACHE_FLUSH_IS_SAFE`.

## Control Flow
The header itself does not own a full execution path; instead it declares entry points such as `arch_kgdb_breakpoint()`, `handle_exception()`, `breakinst()`, `kgdb_ll_trap()`, and surrounding architecture code supplies the sequencing.

## Dependencies
Direct dependencies are `asm/sgidefs.h`. Compile-time variation is controlled by `CONFIG_32BIT`.

## Integration Points
Any MIPS architecture code needing these constants, types, or declarations integrates through this header.

## Risks
Bitfield and address definitions are easy to misuse because most semantics are macro-encoded and not type-checked. Configuration-gated sections increase the chance that uncommon MIPS builds drift without regular compile coverage. Since implementations live elsewhere, declaration drift can cause subtle ABI or prototype mismatches.

## Test/Build Signals
The header is 45 lines long, which suggests how much low-level contract surface downstream builds need to parse. Compile failures in includers are the first signal for signature, type, or inline-logic regressions. Meaningful coverage requires the matching MIPS configuration options to be enabled, not just generic builds.
