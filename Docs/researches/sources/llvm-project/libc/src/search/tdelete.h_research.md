# Research: sources/llvm-project/libc/src/search/tdelete.h

## Purpose
This header declares or supports `tdelete` inside LLVM libc, giving implementation files a private namespaced declaration that matches the public ABI contract.

## Important APIs/Data Structures
- Primary symbols: no exported function in this file; it provides helpers or build metadata.
- Key data structures include `ENTRY`, `hsearch_data`, intrusive queue links, caller arrays, and `__llvm_libc_tnode`/`WeakAVLNode` for tree APIs.
- Direct includes: `hdr/types/posix_tnode.h`, `src/__support/macros/config.h`.

## Control Flow
- This header has no runtime path; compile-time flow is include-guard entry, dependency inclusion, namespace entry, function declaration, and include-guard exit.

## Dependencies
- Search files depend on POSIX `<search.h>` data shapes, LLVM libc hash-table or weak-AVL helpers, caller callbacks, and memory/errno support.
- Direct include surface: `hdr/types/posix_tnode.h`, `src/__support/macros/config.h`.

## Integration Points
- Included by the corresponding source file and entrypoint declarations so `tdelete` remains aligned with LLVM libc namespace and public header wiring.

## Risks
- Prototype, include-guard, or namespace drift can break the link between public ABI declarations and private implementation files.
- The APIs operate on caller-owned storage and callbacks; invalid comparators, incorrect element sizes, allocation failure, and global-state reuse are key hazards.
- Manual allocation or mapping requires precise cleanup on every success and failure path.

## Test/Build Signals
- Build should compile and link the matching LLVM libc entrypoint/header target for tdelete.
- Tests should cover found/not-found, insert/delete/destroy/traversal, null inputs, allocation failure, callback ordering, and global versus reentrant hash-table state.
