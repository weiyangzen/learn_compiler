# Research: sources/linux/tools/objtool/include/objtool/objtool.h

## Purpose
Declares objtool's top-level file state, shared entry points, weak symbol marker, and paravirt tracking state.

## Important APIs/Data Structures
- `__weak` marks optional feature implementations.
- `struct pv_state` tracks paravirt target lists and cleanliness.
- `struct objtool_file` aggregates the open ELF, instruction hash table, call/static-call/mcount/endbr lists, mode flags, jump-label sizing, and paravirt operations.
- Entry points include `top_level_dir()`, `init_signal_handler()`, `objtool_open_read()`, `objtool_pv_add()`, `check()`, `orc_dump()`, and `orc_create()`.

## Control Flow
The main program initializes process handling, opens one object into an `objtool_file`, initializes lists/hash tables, then dispatches to check/ORC/KLP operations depending on command-line mode.

## Dependencies
Depends on Linux list/hashtable helpers and `objtool/elf.h`.

## Integration Points
Implemented by `objtool.c`, with optional weak fallbacks in `weak.c`. Architecture and checker code mutate the lists and flags stored in `struct objtool_file`.

## Risks
`objtool_open_read()` is designed for a single static `objtool_file`; concurrent or multi-file handling would require structural changes. Shared flags such as `klp`, `rodata`, and `hints` affect multiple validation passes.

## Test/Build Signals
Successful objtool command execution, ORC creation, and weak fallback behavior all validate this contract. Single-file misuse reports `won't handle more than one file at a time`.
