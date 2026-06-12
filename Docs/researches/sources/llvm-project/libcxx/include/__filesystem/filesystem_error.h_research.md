# Research: sources/llvm-project/libcxx/include/__filesystem/filesystem_error.h

## Purpose
This header defines `std::filesystem::filesystem_error`, the exception type for filesystem failures, plus libc++'s internal throw helper.

## Important APIs/Data Structures
`filesystem_error` derives from `system_error`, stores a shared `_Storage` containing two paths and a formatted `what()` string, and exposes `path1()`, `path2()`, copy construction, destructor key function, and `what()`. `__throw_filesystem_error` either throws or aborts in no-exceptions mode.

## Control Flow
Constructors initialize `system_error`, allocate shared storage for paths, and call `__create_what` with the number of path arguments. `what()` returns the cached string. The throw helper forwards arguments to the constructor when exceptions are enabled.

## Dependencies
It depends on config, path, `shared_ptr`, `error_code`, `system_error`, forwarding, verbose abort, and `string`.

## Integration Points
`directory_entry` and out-of-line filesystem operations use this for throwing overloads while `error_code` overloads avoid exceptions.

## Risks
Formatted `what()` lifetime depends on shared storage. No-exceptions mode must not try to throw. Path formatting must stay consistent with standard expectations.

## Test/Build Signals
Tests should cover one-path and two-path constructors, copy stability, `what()` content lifetime, path accessors, and no-exceptions abort helper behavior.
