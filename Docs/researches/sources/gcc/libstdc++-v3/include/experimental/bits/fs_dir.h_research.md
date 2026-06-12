# Research: sources/gcc/libstdc++-v3/include/experimental/bits/fs_dir.h

## Purpose
This header declares the directory-oriented types for the experimental filesystem TS implementation in libstdc++. It defines lightweight status and entry objects plus the iterator types used to enumerate directories and recursive directory trees.

## Important APIs/Data Structures
Key types are `file_status`, `directory_entry`, `directory_iterator`, `recursive_directory_iterator`, and the internal `__directory_iterator_proxy`. `file_status` stores `file_type` and `perms`. `directory_entry` stores a `filesystem::path` and forwards `status()` and `symlink_status()` queries to filesystem operations. `directory_iterator` is an input iterator backed by `std::shared_ptr<_Dir> _M_dir`. `recursive_directory_iterator` is also an input iterator, backed by `std::shared_ptr<_Dir_stack> _M_dirs`, with `directory_options _M_options` and `bool _M_pending` to control recursion.

## Control Flow
`directory_entry` is mostly a value wrapper around a path with convenience observers and comparisons. The iterator constructors forward into private constructors that take `path`, `directory_options`, and optional `error_code*`, suggesting the actual OS-facing setup is implemented out of line. Prefix increment is declared but not defined here; postfix increment captures the current entry in `__directory_iterator_proxy`, advances the iterator, and returns the proxy. Equality for both iterator types compares shared-ownership identity via `owner_before`, making end iterators correspond to null shared state. Recursive iteration additionally exposes `disable_recursion_pending()` to suppress descent into the current entry.

## Dependencies
Direct includes are `<typeinfo>`, `<ext/concurrence.h>`, `<bits/unique_ptr.h>`, and `<bits/shared_ptr.h>`, plus surrounding filesystem declarations from earlier headers. The file depends on `path`, `file_type`, `perms`, `directory_options`, and `error_code` being declared beforehand.

## Integration Points
This header is part of `std::experimental::filesystem::v1` and complements `fs_fwd.h` and `fs_ops.h`. `directory_entry` forwards metadata queries to the free functions declared in the filesystem operations headers. The iterators are also designed to integrate with range-for through free `begin` and `end` overloads.

## Risks
These iterators are input iterators with shared internal state, so copies alias traversal position rather than duplicating it cheaply. Recursive iteration adds more state and therefore more room for subtle bugs around pending recursion and error handling. Because the implementation is out of line, declaration/definition drift is a maintenance risk.

## Test/Build Signals
The file sits behind the filesystem TS and C++11 guards and uses shared-pointer-based opaque implementation types, implying separate compiled support elsewhere. Tests should cover end-iterator equality, postfix increment proxy behavior, `disable_recursion_pending`, error-code overloads, and comparison forwarding on `directory_entry`. For this TS implementation, callers also need the documented `-lstdc++fs` link support from the companion forward header.
