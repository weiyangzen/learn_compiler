# Research: sources/llvm-project/libcxx/src/filesystem/directory_iterator.cpp

## Purpose
Implements non-recursive and recursive filesystem directory iteration on POSIX and Windows.

## Important APIs/Data Structures
Private `__dir_stream`, `directory_iterator` constructor/increment/dereference, recursive iterator shared state, `__pop`, `__advance`, and `__try_recursion`.

## Control Flow
Opening a directory creates a stream, iteration skips dot entries and materializes `directory_entry` objects, recursive iteration maintains a stack of streams and conditionally descends into directories.

## Dependencies
Depends on filesystem, shared_ptr, stack, platform APIs (`FindFirstFileW`/`FindNextFileW` or `opendir`/`readdir`), `error.h`, and `file_descriptor.h`. Direct includes observed in the file include `__assert`, `__config`, `__memory/shared_ptr.h`, `errno.h`, `filesystem`, `stack`, `utility`, `error.h`, `file_descriptor.h`, `windows.h`. Notable gates/macros include `_LIBCPP_ASSERT_NON_NULL`, `_LIBCPP_BEGIN_EXPLICIT_ABI_ANNOTATIONS`, `_LIBCPP_BEGIN_NAMESPACE_FILESYSTEM`, `_LIBCPP_END_EXPLICIT_ABI_ANNOTATIONS`, `_LIBCPP_END_NAMESPACE_FILESYSTEM`, `_LIBCPP_WIN32API`.

## Integration Points
Backs public `directory_iterator` and `recursive_directory_iterator` behavior.

## Risks
Permission-denied options, symlink recursion, stream closure errors, iterator end-state, and path encoding differ by platform.

## Test/Build Signals
Filesystem iterator conformance tests and Windows/POSIX build bots validate it.
