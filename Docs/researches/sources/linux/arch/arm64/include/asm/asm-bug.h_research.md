# Research: sources/linux/arch/arm64/include/asm/asm-bug.h

## Purpose
This header defines the arm64 assembly-side bug and warning annotation machinery. It lets assembly code emit `brk` instructions plus optional bug-table metadata and verbose source-location strings for later diagnostics.

## Important APIs/Data Structures
- Main macros are `ASM_BUG_FLAGS`, `ASM_BUG`, `ARCH_WARN_ASM`, and `ARCH_WARN_REACHABLE`.
- Internal helpers `__BUG_ENTRY_START`, `__BUG_ENTRY_END`, `_BUGVERBOSE_LOCATION`, and `__BUG_ENTRY_STRING` control whether bug metadata and strings are emitted.
- `BUG_BRK_IMM` from `asm/brk-imm.h` supplies the breakpoint immediate value.

## Control Flow
- There is no runtime logic in C terms; the macros expand into section entries and `brk` instructions inside assembly sources.
- When `CONFIG_GENERIC_BUG` is enabled, bug-table entries are emitted into `__bug_table`.
- When `CONFIG_DEBUG_BUGVERBOSE` is enabled, source file and line strings are also emitted into `.rodata.str`.

## Dependencies
- Depends on `asm/brk-imm.h` and Kconfig options controlling bug-table and verbose output support.

## Integration Points
- Included by `asm/assembler.h` so low-level arm64 assembly code can mark unrecoverable conditions consistently.
- Used by alternative or low-level exception paths that need warning/bug records from assembly-only code.

## Risks
- Because these macros are used in very low-level code, misuse can turn recoverable situations into hard breakpoints.
- Metadata layout must remain compatible with generic bug-table consumers.

## Test/Build Signals
- Build-time validation is mostly successful macro expansion in assembly files.
- Runtime validation appears when bug or warning paths are actually hit and the kernel can attribute them correctly.
