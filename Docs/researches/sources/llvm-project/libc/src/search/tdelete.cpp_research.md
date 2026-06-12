# Research: sources/llvm-project/libc/src/search/tdelete.cpp

## Purpose
This source implements `tdelete` for POSIX search utilities, covering hash tables, tree search, linear search, or intrusive queues depending on the file.

## Important APIs/Data Structures
- Primary symbols: `tdelete`.
- Key data structures include `ENTRY`, `hsearch_data`, intrusive queue links, caller arrays, and `__llvm_libc_tnode`/`WeakAVLNode` for tree APIs.
- Direct includes: `src/search/tdelete.h`, `hdr/types/posix_tnode.h`, `src/__support/common.h`, `src/__support/macros/config.h`, `src/__support/weak_avl.h`.

## Control Flow
- Control flow follows the POSIX data structure: hash APIs allocate/find/insert/destroy table entries, tree APIs delegate to weak AVL helpers, linear APIs scan caller arrays, and queue APIs relink intrusive nodes.

## Dependencies
- Search files depend on POSIX `<search.h>` data shapes, LLVM libc hash-table or weak-AVL helpers, caller callbacks, and memory/errno support.
- Direct include surface: `src/search/tdelete.h`, `hdr/types/posix_tnode.h`, `src/__support/common.h`, `src/__support/macros/config.h`, `src/__support/weak_avl.h`.

## Integration Points
- Integrated as part of the LLVM libc search subsystem; public callers reach `tdelete` through libc ABI headers while this source connects to internal support code.

## Risks
- The APIs operate on caller-owned storage and callbacks; invalid comparators, incorrect element sizes, allocation failure, and global-state reuse are key hazards.
- Manual allocation or mapping requires precise cleanup on every success and failure path.

## Test/Build Signals
- Build should compile and link the matching LLVM libc entrypoint/header target for tdelete.
- Tests should cover found/not-found, insert/delete/destroy/traversal, null inputs, allocation failure, callback ordering, and global versus reentrant hash-table state.
