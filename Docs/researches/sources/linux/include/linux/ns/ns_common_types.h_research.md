# Research: sources/linux/include/linux/ns/ns_common_types.h

## Purpose
`ns_common_types.h` defines the shared header embedded in all namespace objects and documents the namespace lifetime model. It centralizes the mapping from concrete namespace structs to clone flags, init namespaces, inode numbers, namespace IDs, and proc namespace operations.

## Important APIs/Data Structures
- `struct ns_common` carries `ns_type`, `stashed` dentry, proc `ops`, namespace inode number, primary reference count, and namespace tree storage.
- The embedded `struct ns_tree` stores namespace ID, active references, unified/per-type/owner tree nodes, and owned namespace root.
- `_Generic` helpers include `to_ns_common()`, `ns_init_inum()`, `ns_init_ns()`, `ns_init_id()`, `to_ns_operations()`, and `ns_common_type()`.
- `FOR_EACH_NS_TYPE()` is the canonical namespace type list, and `CLONE_NS_ALL` folds all supported `CLONE_NEW*` flags.

## Control Flow
This header itself defines type mappings, not runtime logic. Consumers pass concrete namespace pointers to `_Generic` macros, which select the correct embedded `ns_common`, init object, clone flag, or operations table at compile time. The documented lifetime state machine distinguishes active, inactive, and destroyed namespaces through separate active and memory reference counts.

## Dependencies
The header depends on atomic, refcount, rb-tree, namespace-tree, and UAPI scheduling definitions. It forward-declares all namespace types and exports init namespace and `proc_ns_operations` symbols.

## Integration Points
`ns_common.h`, `nsfs.h`, and `nstree.h` build lifecycle, file-handle, and tree operations on this common type. Concrete namespace implementations embed `struct ns_common ns` and gain uniform procfs, nsfs, listns, and reference-count behavior.

## Risks
The `_Generic` mappings must be updated whenever a namespace type is added; otherwise compile-time dispatch will fail or omit the type from `CLONE_NS_ALL`. Active-reference resurrection is explicitly allowed, so callers must not equate inactive with destroyed. Initial namespaces have special permanent reference semantics.

## Test/Build Signals
Build signals include successful compilation of every namespace type through the `_Generic` macros. Runtime signals include stable init namespace IDs/inodes, correct listns visibility as active references drop to zero, and no reference-count underflow warnings during namespace teardown or resurrection.
