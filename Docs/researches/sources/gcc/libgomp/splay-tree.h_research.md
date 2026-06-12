# Research: sources/gcc/libgomp/splay-tree.h

## Purpose
This header is the configuration and declaration layer for libgomp's reusable splay-tree template. It lets different subsystems instantiate the same tree algorithm with custom key/node types and optional symbol prefixing.

## Important APIs/Data Structures
- Macro renaming layer activated by `splay_tree_prefix`, which rewrites all public type and function names to a prefixed form such as `prio_*` or `simple_alloc_*`.
- Required caller-provided types:
  - `splay_tree_node`
  - `splay_tree`
  - `splay_tree_key`
  - `struct splay_tree_key_s`
  - `splay_compare`
- Declared generic structures:
  - `struct splay_tree_node_s` containing embedded key data plus left/right child links
  - `struct splay_tree_s` containing `root`
- Callback types:
  - `splay_tree_callback`
  - `splay_tree_callback_stop`
- Operation prototypes for lookup, insert, remove, and traversal.

## Control Flow
- When `splay_tree_prefix` is defined, the header first remaps every public identifier through token-pasting macros.
- In normal header mode (`!splay_tree_c`), it declares node/tree structures, callback types, and non-static prototypes unless `splay_tree_static` is set.
- In implementation mode (`splay_tree_c`), and only when a prefix is present, it includes `splay-tree.c` to emit the actual implementation with the remapped names.
- At the end it aggressively undefines all helper macros so repeated instantiations with different prefixes do not collide.

## Dependencies
- Depends on includers to define the opaque pointer typedefs, the key structure, and the comparator before inclusion.
- Includes `splay-tree.c` in implementation mode, so the `.c` file and this header form one templating unit rather than independent modules.

## Integration Points
- Used by `priority_queue.[hc]` to build a priority-bucket tree and by `simple-allocator.c` to build allocation/free-space trees.
- Supports both single-translation-unit static embedding and shared prefixed implementations, which makes it broadly usable across libgomp and plugin code.
- The macro cleanup at the end is essential for files that instantiate multiple variants in the same build.

## Risks
- The include protocol is strict; missing typedefs, comparator definitions, or prefix setup will produce confusing compile errors.
- Because it includes a `.c` file in implementation mode, build systems and readers must understand that code generation is header-driven.
- The key structure must be layout-compatible with caller expectations, since many users cast between their own structures and the generated key type.

## Test/Build Signals
- Build success is the main signal: incorrect template setup tends to fail immediately.
- Repeated include/instantiate patterns are implicitly tested whenever multiple prefixed variants compile in the same build.
- There are no runtime checks in the header itself; correctness is inherited from `splay-tree.c` and the callers' comparator/key contracts.
