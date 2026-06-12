# Research: sources/gcc/libstdc++-v3/src/filesystem/dir.cc

## Purpose
This file implements experimental/filesystem directory iteration, including `directory_iterator` and `recursive_directory_iterator`, on top of the shared `_Dir_base` helpers.

## Important APIs/Data Structures
- Internal `fs::_Dir` extending `std::filesystem::_Dir_base`
- `directory_iterator` constructor, `operator*`, `operator++`, `increment(error_code&)`
- `recursive_directory_iterator` constructor, destructor, `depth`, `operator*`, `operator++`, `increment(error_code&)`, `pop`
- `_Dir_stack` wrapping `std::stack<_Dir>`
- Helper `is_set(Bitmask, Bitmask)`

## Control Flow
Main runtime flow:
1. `_Dir` opens a directory and stores the base path on success.
2. `_Dir::advance()` reads the next directory entry, builds a `directory_entry` from `path / d_name`, caches `file_type`, and resets state at end-of-directory.
3. `directory_iterator` opens one `_Dir`, advances once to land on the first real entry, and throws or reports errors depending on whether an `error_code*` was provided.
4. `recursive_directory_iterator::increment()` decides whether to recurse into the current entry based on `directory_options`, opens a subdirectory when needed, then advances the top stack entry until a next entry is found or the stack empties.
5. `pop()` unwinds one directory level and advances the new top directory to the next entry.
6. `should_recurse()` uses cached `file_type` when possible, otherwise falls back to `symlink_status`/`status`.

## Dependencies
- `<experimental/filesystem>`
- `<utility>`, `<stack>`, `<string.h>`, `<errno.h>`
- `dir-common.h`
- Host directory APIs through `_Dir_base`

## Integration Points
- Provides the implementation behind filesystem directory traversal in the experimental/filesystem library.
- Depends on `dir-common.h` for platform abstraction and low-level directory opening/reading semantics.
- Recompiled through `cow-dir.cc` for the legacy ABI.

## Risks
- Iterator validity and end-state transitions depend on careful shared_ptr/stack state management.
- Error-handling semantics vary between throwing and `error_code` overload styles.
- Recursive traversal must handle symlinks and permission-denied suppression correctly to avoid loops or surprising termination.

## Test/Build Signals
- Key tests: empty directories, permission-denied directories, symlink recursion with and without `follow_directory_symlink`, `pop()` behavior, depth tracking, and parity between throwing and `error_code` APIs.
