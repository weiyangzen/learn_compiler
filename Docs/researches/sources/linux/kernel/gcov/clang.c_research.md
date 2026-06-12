# Research: sources/linux/kernel/gcov/clang.c

## Purpose
Implements the Clang/LLVM gcov backend for the kernel coverage filesystem. LLVM exposes coverage through runtime callbacks rather than GCC's static `gcov_info` layout, so this file captures callback-emitted file/function/counter metadata into kernel-owned lists and presents the generic `gcov.h` interface.

## Important APIs/data structures
The local `struct gcov_info` stores a list node, filename, version, checksum, and per-function list. `struct gcov_fn_info` stores function identity, checksums, counter count, and counter pointer. Exported LLVM callback entry points include `llvm_gcov_init()`, `llvm_gcda_start_file()`, `llvm_gcda_emit_function()`, `llvm_gcda_emit_arcs()`, and no-op summary/end hooks. Generic backend APIs include `gcov_info_next()`, `gcov_info_reset()`, `gcov_info_dup()`, `gcov_info_add()`, `gcov_info_free()`, and `convert_to_gcda()`.

## Control flow
`llvm_gcov_init()` allocates a `gcov_info`, links it into `clang_gcov_list`, assigns `current_info`, invokes LLVM's writeout callback, then emits a `GCOV_ADD` event if the debugfs frontend is active. The subsequent LLVM callbacks populate the current file and append function entries. Reads later call `convert_to_gcda()`, which serializes a gcda header, function records, and counter records into the supplied buffer.

## Dependencies
Depends on list management, `gcov_lock`, `gcov_events_enabled`, `gcov_event()`, slab/vmalloc allocation helpers, `within_module()`, and the format constants/helpers from `gcov.h`.

## Integration points
Used by compiler-rt generated profiling calls and by `kernel/gcov/fs.c` through the opaque `gcov_info` interface. `gcov_link` tells the fs layer to expose matching `.gcno` object-tree symlinks.

## Risks
`current_info` is global state protected by `gcov_lock`; callback nesting or unexpected callback order would corrupt association. `llvm_gcda_emit_arcs()` assumes a function was just emitted. Compatibility checks compare checksums but rely on matching list lengths and metadata.

## Test/build signals
Built only for Clang gcov support. Functional signals are successful `/sys/kernel/debug/gcov` file creation, valid gcda output, counter reset behavior, module unload persistence, and compatibility with LLVM gcov tooling.
