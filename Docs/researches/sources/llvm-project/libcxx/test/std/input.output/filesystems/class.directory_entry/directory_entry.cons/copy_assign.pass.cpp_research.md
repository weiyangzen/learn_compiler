# Research: sources/llvm-project/libcxx/test/std/input.output/filesystems/class.directory_entry/directory_entry.cons/copy_assign.pass.cpp

## Purpose
This libc++ filesystem test validates copy assignment of `std::filesystem::directory_entry`. It is scoped to `std::filesystem::directory_entry` conformance.

## Important APIs/data structures
Important APIs include `std::filesystem::directory_entry`, `std::filesystem::path`, `std::error_code`, `file_status` queries such as `exists`/`is_symlink`, and libc++ filesystem test fixtures. `<filesystem>` `class directory_entry` `directory_entry& operator=(directory_entry const&) = default;` `directory_entry& operator=(directory_entry&&) noexcept = default;` `void assign(path const&);` `void replace_filename(path const&);`

## Control flow
The test constructs entries, assigns one to another, and validates path and cached status behavior after assignment.

## Dependencies
The test depends on `<filesystem>`, `<type_traits>`, `<cassert>`, `"test_macros.h"`, `"filesystem_test_helper.h"`. Lit/build annotations are `REQUIRES: can-create-symlinks`; `UNSUPPORTED: c++03, c++11, c++14`.

## Integration points
It integrates with libc++ filesystem conformance tests, using `static_test_env` or `scoped_test_env` fixtures, platform feature gates for symlinks/permissions, and exception/error-code validation helpers.

## Risks
Filesystem tests are sensitive to platform permissions, symlink behavior, stale cached status, path formatting differences, and differences between throwing and error-code overload contracts.

## Test/build signals
Signals include lit feature selection, successful compilation outside unsupported C++ modes, runtime assertions over fixture state, and representative checks such as `std::is_copy_assignable<directory_entry>::value`; `!std::is_nothrow_copy_assignable<directory_entry>::value`; `e.path() == p && e2.path() == path()`; `e.path() == p && e2.path() == p`; `e2.path() == p2 && e3.path() == p2`; `ent_cp.path() == sym`.
