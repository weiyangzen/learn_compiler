# Research: sources/llvm-project/libc/src/search/CMakeLists.txt

## Purpose
This CMake file defines build targets and dependency edges for the search subset so LLVM libc can compile the listed entrypoints and helper libraries in the right platform configuration.

## Important APIs/Data Structures
- Primary symbols: `hcreate`, `hcreate_r`, `hdestroy`, `hdestroy_r`, `hsearch`, `hsearch_r`, `insque`, `lfind`, `lsearch`, `remque`, `tdelete`, `tdestroy`, `tfind`, `tsearch`, `twalk`, `twalk_r`.
- Key data structures include `ENTRY`, `hsearch_data`, intrusive queue links, caller arrays, and `__llvm_libc_tnode`/`WeakAVLNode` for tree APIs.

## Control Flow
- CMake reads the target declarations, associates sources and headers with entrypoint/helper libraries, and exposes dependencies to parent libc build files.

## Dependencies
- Search files depend on POSIX `<search.h>` data shapes, LLVM libc hash-table or weak-AVL helpers, caller callbacks, and memory/errno support.

## Integration Points
- Integrated by parent LLVM libc CMake files, which consume these targets when assembling libc entrypoint object libraries and platform-specific builds.

## Risks
- The APIs operate on caller-owned storage and callbacks; invalid comparators, incorrect element sizes, allocation failure, and global-state reuse are key hazards.
- Manual allocation or mapping requires precise cleanup on every success and failure path.

## Test/Build Signals
- Build should compile the CMake targets declared here and resolve all listed dependencies.
- Tests should cover found/not-found, insert/delete/destroy/traversal, null inputs, allocation failure, callback ordering, and global versus reentrant hash-table state.
