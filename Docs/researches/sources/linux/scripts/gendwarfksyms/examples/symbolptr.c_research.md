# Research: sources/linux/scripts/gendwarfksyms/examples/symbolptr.c

## Purpose
`examples/symbolptr.c` demonstrates the symbol-pointer fallback used when exported symbols may be missing from DWARF but a typed pointer can preserve their signature information.

## Important APIs/Data Structures
The file defines local `__used` and `__section` attribute macros, a `__GENDWARFKSYMS_EXPORT(sym)` macro that creates a `__gendwarfksyms_ptr_<sym>` pointer in a discard section, function `g(int *arg)`, forward-declared `struct s`, and example pointer variables.

## Control Flow
There is no meaningful runtime flow. The key compile-time behavior is creating a pointer symbol whose name starts with `__gendwarfksyms_ptr_`, which `symbols.c` and `dwarf.c` recognize as type information for the real exported symbol.

## Dependencies
It depends on compiler section and used attributes and on the name prefix defined in `gendwarfksyms.h`.

## Integration Points
`symbols.c:is_symbol_ptr()` strips the prefix during symbol matching, while `dwarf.c:save_symbol_ptr()` stores the pointer or subroutine type for later processing if the real symbol DIE is unavailable.

## Risks
The pointer must have the exact intended type. A mismatch would cause `gendwarfksyms` to calculate a version for the wrong ABI. Section garbage collection or missing debug info can defeat the demonstration.

## Test/Build Signals
Compile with debug info and run `gendwarfksyms` with an exported-symbol list that includes the real symbol. Expected behavior is that the pointer DIE supplies type information when the direct symbol DIE is absent.
