# Research: sources/llvm-project/libcxx/include/__filesystem/directory_iterator.h

## Purpose
This header declares `std::filesystem::directory_iterator`, the input iterator over one directory level.

## Important APIs/Data Structures
The iterator value type is `directory_entry`. It stores `shared_ptr<__dir_stream> __imp_` as shared iteration state. Public APIs include constructors with `path`, `directory_options`, and optional `error_code`; dereference, increment, post-increment proxy, `increment(error_code&)`, equality, and range `begin`/`end`.

## Control Flow
Inline constructors delegate to an exported constructor that opens the directory stream. Increment and dereference delegate to exported `__increment` and `__dereference`. End iterators are represented by null `__imp_`; equality compares shared state pointers.

## Dependencies
It depends on assertions, directory entries/options, path, iterator traits, `shared_ptr`, ranges customization variables, error codes, and move utilities.

## Integration Points
It integrates with range-for through free `begin`/`end`, and in C++20 is marked as both a borrowed range and a view.

## Risks
Input-iterator shared state means copies compare equal and advance together. Dereferencing end must be diagnosed by assertions. Self-move assignment is handled explicitly.

## Test/Build Signals
Tests should cover construction success/failure with error codes, iteration order assumptions, end dereference assertions, post-increment proxy lifetime, self-move assignment, range-for, and C++20 ranges traits.
