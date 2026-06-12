# Research: sources/llvm-project/libcxx/src/experimental/tzdb_list.cpp

## Purpose
Defines out-of-line `tzdb_list` wrapper operations that delegate to the private implementation object.

## Important APIs/Data Structures
Destructor, `__front`, `__erase_after`, `__begin`, `__end`, `__cbegin`, and `__cend`.

## Control Flow
Each public wrapper method forwards to `tzdb_list::__impl`; the destructor deletes the heap-allocated implementation.

## Dependencies
Depends on chrono and `tzdb_list_private.h`. Direct includes observed in the file include `chrono`, `include/tzdb/tzdb_list_private.h`. Notable gates/macros include `_LIBCPP_BEGIN_EXPLICIT_ABI_ANNOTATIONS`, `_LIBCPP_BEGIN_NAMESPACE_STD`, `_LIBCPP_END_EXPLICIT_ABI_ANNOTATIONS`, `_LIBCPP_END_NAMESPACE_STD`, `_LIBCPP_EXPORTED_FROM_ABI`.

## Integration Points
Connects public chrono TZDB list ABI to the private lazy-loading list implementation.

## Risks
Iterator forwarding must preserve list semantics; ownership is raw-pointer based and depends on constructor/destructor symmetry in headers.

## Test/Build Signals
TZDB list iteration/reload tests and ABI symbol checks validate it.
