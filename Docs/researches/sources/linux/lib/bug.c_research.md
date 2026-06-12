# Research: sources/linux/lib/bug.c

## Purpose
`bug.c` provides generic support for decoding BUG and WARN trap table entries, reporting warnings/bugs, tracking module BUG tables, and resetting one-shot warning state.

## Important APIs and Data Structures
- Public APIs: `find_bug()`, `bug_get_file_line()`, `report_bug_entry()`, `report_bug()`, and `generic_bug_clear_once()`.
- Module hooks under `CONFIG_MODULES`: `module_bug_finalize()` and `module_bug_cleanup()`.
- Linker-provided table bounds: `__start___bug_table` and `__stop___bug_table`.
- Main structure: `struct bug_entry` with architecture/config-dependent address, file, line, format, and flag fields.

## Control Flow
Trap handlers call `report_bug()` with a fault address. The code validates the address, searches the built-in table, then module tables, decodes file/line/format data, handles one-shot WARN flags, optionally prints a cut-here line and custom format, and returns whether the trap was not a BUG, a WARN, or a BUG. Module finalization discovers a module's `__bug_table` section and adds it to an RCU-protected list.

## Dependencies
The file depends on module lists, RCU list traversal, ftrace warning controls, context tracking for warning RCU state, architecture `is_valid_bugaddr()`, and BUG table layout configuration.

## Integration Points
Architecture exception handlers integrate by calling `report_bug()` after validating kernel-mode trap context. Module loading/unloading integrates through module BUG table registration. Warning infrastructure consumes the returned `enum bug_trap_type`.

## Risks
- Relative-pointer configurations require correct relocation math for addresses, file strings, and optional format strings.
- Module BUG list traversal intentionally avoids a spinlock during BUG reporting, relying on RCU and module lifecycle assumptions.
- One-shot warning flag updates are intentionally racy but acceptable because the only store sets DONE.
- Format-argument decoding is architecture-specific and must match trap register state.

## Test/Build Signals
- Build across `CONFIG_GENERIC_BUG_RELATIVE_POINTERS`, `CONFIG_DEBUG_BUGVERBOSE`, `HAVE_ARCH_BUG_FORMAT`, and module configurations.
- Runtime tests should exercise WARN, WARN_ONCE reset via `generic_bug_clear_once()`, BUG table lookup, module load/unload tables, and invalid trap addresses.
