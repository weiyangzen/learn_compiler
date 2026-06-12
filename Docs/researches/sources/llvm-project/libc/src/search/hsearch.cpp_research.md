# Research: sources/llvm-project/libc/src/search/hsearch.cpp

## Purpose
This source implements `hsearch` for POSIX search utilities, covering hash tables, tree search, linear search, or intrusive queues depending on the file.

## Important APIs/Data Structures
- Primary symbols: `hsearch`.
- Key data structures include `ENTRY`, `hsearch_data`, intrusive queue links, caller arrays, and `__llvm_libc_tnode`/`WeakAVLNode` for tree APIs.
- Direct includes: `src/search/hsearch.h`, `src/__support/HashTable/randomness.h`, `src/__support/HashTable/table.h`, `src/__support/libc_errno.h`, `src/__support/macros/config.h`, `src/search/hsearch/global.h`.

## Control Flow
- Control flow follows the POSIX data structure: hash APIs allocate/find/insert/destroy table entries, tree APIs delegate to weak AVL helpers, linear APIs scan caller arrays, and queue APIs relink intrusive nodes.

## Dependencies
- Search files depend on POSIX `<search.h>` data shapes, LLVM libc hash-table or weak-AVL helpers, caller callbacks, and memory/errno support.
- Direct include surface: `src/search/hsearch.h`, `src/__support/HashTable/randomness.h`, `src/__support/HashTable/table.h`, `src/__support/libc_errno.h`, `src/__support/macros/config.h`, `src/search/hsearch/global.h`.

## Integration Points
- Integrated as part of the LLVM libc search subsystem; public callers reach `hsearch` through libc ABI headers while this source connects to internal support code.

## Risks
- The APIs operate on caller-owned storage and callbacks; invalid comparators, incorrect element sizes, allocation failure, and global-state reuse are key hazards.

## Test/Build Signals
- Build should compile and link the matching LLVM libc entrypoint/header target for hsearch.
- Tests should cover found/not-found, insert/delete/destroy/traversal, null inputs, allocation failure, callback ordering, and global versus reentrant hash-table state.
