# Research: sources/llvm-project/libcxx/include/__filesystem/operations.h

## Purpose
This header declares the filesystem operation ABI and defines public inline wrappers for standard filesystem free functions.

## Important APIs/Data Structures
It declares exported implementation functions such as `__absolute`, `__canonical`, `__copy`, `__copy_file`, creation/link operations, `__status`, `__file_size`, `__last_write_time`, `__weakly_canonical`, removal/rename/resize, permissions, and space queries. Public wrappers provide throwing and `error_code` overloads, plus status predicates.

## Control Flow
Public functions mostly forward to exported `__*` functions, passing `nullptr` for throwing overloads and `&error_code` for non-throwing overloads. Predicate helpers derive results from `file_status`. `relative` and `proximate` first compute weakly canonical paths and then call lexical path functions.

## Dependencies
It depends on chrono time points, copy options, status/time/type/path/permission/space headers, system error codes, and fixed-width integer types.

## Integration Points
This is the main inline facade used by `directory_entry`, user `<filesystem>` calls, and iterator internals.

## Risks
Forwarding must preserve noexcept expectations for `error_code` overloads. `exists(path,error_code&)` intentionally clears the error when a known status is returned. Relative/proximate combine OS and lexical operations and can return empty paths on errors.

## Test/Build Signals
Runtime tests should cover each throwing and non-throwing overload, status predicate semantics, symlink handling, copy options, permissions options, relative/proximate error paths, and ABI linkage to exported implementations.
