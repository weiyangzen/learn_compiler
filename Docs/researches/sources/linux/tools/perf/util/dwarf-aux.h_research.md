# Research: sources/linux/tools/perf/util/dwarf-aux.h

## Purpose

`dwarf-aux.h` declares perf's libdw auxiliary interface. It is the public contract for DWARF compile-unit lookup, DIE traversal, source-line walking, type/member discovery, variable-location lookup, scope enumeration, optimization detection, prologue skipping, and CFA extraction.

## Important APIs and Data Structures

- CU APIs expose file and line discovery: `cu_find_realpath()`, `cu_get_comp_dir()`, `cu_find_lineinfo()`, and `cu_walk_functions_at()`.
- DIE APIs expose names, function identity, entry PCs, call/declaration files, types, members, and child traversal.
- Callback protocol constants `DIE_FIND_CB_END`, `DIE_FIND_CB_CHILD`, `DIE_FIND_CB_SIBLING`, and `DIE_FIND_CB_CONTINUE` define how `die_find_child()` walks DIE trees.
- `line_walk_callback_t` defines source-line walker callbacks.
- `struct die_var_type` stores collected variable type/location metadata: linked-list pointer, type DIE offset, address range, register, offset, indirect-register flag, and range-valid flag.

## Control Flow

Callers start with a CU or scope DIE and compose helpers according to the lookup target. Address-based queries find containing real or inline functions, then inspect lines or variables. Type queries follow `DW_AT_type` chains and can dereference pointer/member offsets. Collection APIs fill caller-owned linked lists or arrays while search APIs return caller-provided `Dwarf_Die` storage.

## Dependencies

The header includes DWARF constants and elfutils `Dwarf`, `Dwarf_Die`, `Dwarf_Addr`, and related types. It forward-declares `struct strbuf` and otherwise keeps implementation details in `dwarf-aux.c`.

## Integration Points

This header is included by perf probe and annotation code that needs debuginfo semantics without using raw libdw everywhere. It also integrates with register decoding through CFA and variable-by-register APIs, and with user-visible formatting through `strbuf` type/name functions.

## Risks

The API returns borrowed libdw strings and writes into caller-provided DIE buffers, so lifetime and storage ownership must be respected. `struct die_var_type` lists are heap allocated by implementation helpers and must be freed by callers. Error codes are conventional negative errno values in some APIs but `NULL`/boolean in others, so callers must check the right failure mode.

## Test and Build Signals

Compilation with elfutils headers is the primary build signal. Runtime validation should cover source-line walking, inline function traversal, type/member lookup, variable collection, and CFA lookup on binaries with complete, partial, and absent debuginfo.
