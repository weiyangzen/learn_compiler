# Research: sources/llvm-project/libcxx/src/experimental/include/tzdb/tzdb_list_private.h

## Purpose
Defines the private storage and synchronization for `std::chrono::tzdb_list`.

## Important APIs/Data Structures
`tzdb_list::__impl` owns forward_lists of `tzdb` objects and rule databases, a mutex when threads are enabled, and methods `__load`, `__front`, `__erase_after`, and iterators.

## Control Flow
`__load` takes the lock, loads the database on first use or refresh, and returns the front database; erase/iterator helpers expose list operations to public wrappers.

## Dependencies
Depends on mutex/unique_lock when threads are enabled, forward_list, and private tzdb type headers. Direct includes observed in the file include `__mutex/unique_lock.h`, `forward_list`, `mutex`, `types_private.h`, `tzdb_private.h`. Notable gates/macros include `_LIBCPP_BEGIN_NAMESPACE_STD`, `_LIBCPP_END_NAMESPACE_STD`, `_LIBCPP_HAS_THREADS`, `_LIBCPP_SRC_INCLUDE_TZDB_TZDB_LIST_PRIVATE_H`.

## Integration Points
Used by public `get_tzdb_list`, `reload_tzdb`, and `remote_version` machinery implemented in `tzdb.cpp` and `tzdb_list.cpp`.

## Risks
The parallel lists of databases and rule storage must stay aligned; lock coverage protects lazy loading; rule storage lifetime must outlive zones referencing it.

## Test/Build Signals
TZDB reload/list tests and thread-enabled builds validate this path.
