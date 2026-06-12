# Research: sources/linux/include/linux/ceph/string_table.h

## Purpose
Declares a refcounted intern table for Ceph strings, allowing repeated strings such as pool namespaces to be shared and compared efficiently.

## Important APIs/Data Structures
- `struct ceph_string` stores an rbtree node, RCU head, kref, length, and flexible string bytes.
- `ceph_find_or_create_string()` interns or allocates a string.
- `ceph_get_string()`, `ceph_put_string()`, and `ceph_try_get_string()` manage references.
- `ceph_compare_string()` compares an interned string with raw bytes.
- `ceph_strings_empty()` reports whether the table has entries.

## Control Flow
Callers look up or create an interned string, hold a kref while storing it in objects such as locators/layouts, and release it through `ceph_put_string()`. RCU release supports safe table removal.

## Dependencies
Includes kernel types, kref, rbtree, and RCU headers.

## Integration Points
`ceph_file_layout` and `ceph_object_locator` use `struct ceph_string *pool_ns` for pool namespaces. OSD map/object locator code copies and destroys these references.

## Risks
Reference leaks keep interned strings permanently resident. Comparing raw bytes requires the correct length; NUL termination is not sufficient for arbitrary namespace data. RCU and kref ordering must protect concurrent lookups.

## Test/Build Signals
Build signals include missing kref/rbtree/RCU types. Runtime tests should cover duplicate interning, refcount put/free, try-get on dying entries, empty-table reporting, and comparison of strings with embedded NULs if supported by callers.
