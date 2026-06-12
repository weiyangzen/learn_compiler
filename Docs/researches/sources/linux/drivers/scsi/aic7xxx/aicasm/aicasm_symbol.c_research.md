# Research: sources/linux/drivers/scsi/aic7xxx/aicasm/aicasm_symbol.c

## Purpose
This file implements the aicasm symbol table and the code-generation dump path for symbols discovered while parsing sequencer register and firmware sources. It owns symbol allocation, lookup, deletion, sorted symbol-list helpers, generated register dump declarations, and emitted `#define` output for registers, masks, constants, downloaded constants, aliases, and exported labels.

## Important APIs/data structures
The central object is a process-local Berkeley DB hash table `symtable` storing `symbol_t *` values under symbol-name keys. Public APIs include `symtable_open()`, `symtable_get()`, `symtable_close()`, `symbol_delete()`, `symlist_search()`, `symlist_add()`, `symlist_free()`, `symlist_merge()`, and `symtable_dump()`. The implementation works with `symlist_t` singly linked lists of `symbol_node_t`, sorted either by register address or field/mask value depending on symbol type.

## Control flow
`symtable_open()` creates an in-memory DB hash. `symtable_get()` returns an existing symbol and increments its reference count, or creates and inserts a new `UNINITIALIZED` symbol. `symbol_delete()` removes the symbol from the DB if open and frees the union payload appropriate to the symbol type. `symtable_close()` iterates the DB from `R_FIRST`, deletes each stored symbol, and then closes the DB. `symtable_dump()` walks the DB into category lists, emits optional register diagnostic parse tables first, folds masks/fields and aliases next to their parent register entries, then writes generated `#define` blocks for registers, constants, downloaded constants, and exported labels.

## Dependencies
The implementation depends on `aicdb.h` and `dbopen()`/`DBT` cursor semantics, `aicasm_symbol.h` type definitions, `aicasm.h` globals such as `versions`, `prefix`, `stock_include_file`, `appname`, and `stop()`, and `../queue.h` list macros through the header. It also uses libc allocation/string APIs, `ctype.h` for generated lowercase function names, `sysexits.h`, and stdio output streams.

## Integration points
The lexer interns identifiers through `symtable_get()`, and the parser fills `symbol_t` union payloads for registers, fields, macros, labels, constants, and aliases. Code-generation callers invoke `symtable_dump()` with an output header stream and optional debug dump stream; the generated functions rely on an external `<prefix>print_register()` helper and the selected stock include file. Reference counting in `symbol_t.count` is used to decide whether a register definition is actually referenced enough to get diagnostic code.

## Risks
The DB stores raw pointers, so symbol lifetime is manual and process-local; using a deleted symbol pointer after `symbol_delete()` or `symtable_close()` would be unsafe. `symtable_get()` updates the DB entry on every reference solely to refresh the copied pointer and count, so DB failure handling is fatal. Sorted insertion assumes valid `rinfo` or `finfo` payloads for sortable types; malformed parser state can crash. `symlist_merge()` transfers list heads without duplicating nodes, so callers must not use source lists after merge except as reinitialized empty lists. Generated output uses fixed formatting and assumes symbols have valid parent/reference links.

## Test/build signals
Build signals include successful host build of aicasm against the selected DB compatibility layer and clean generated headers from real aic7xxx/aic79xx register inputs. Targeted tests should verify lookup creates one symbol per name, counts increase on repeated lookup, delete removes DB entries and frees type payloads, sorted lists order registers by address and fields by type/value, and `symtable_dump()` emits constants, aliases, exported labels, and register debug tables in valid C syntax.
