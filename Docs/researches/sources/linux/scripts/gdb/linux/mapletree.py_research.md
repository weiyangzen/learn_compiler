# Research: sources/linux/scripts/gdb/linux/mapletree.py

## Purpose
`mapletree.py` provides GDB-side helpers for walking Linux maple trees, especially the index lookup path represented by `mtree_load(mt, index)`. It mirrors a subset of kernel maple-tree traversal logic so debugger scripts can retrieve entries from `struct maple_tree` without calling kernel code.

## Important APIs/Data Structures
The central helper is `Mas`, a Python model of maple allocation state with status values such as `ma_start`, `ma_active`, `ma_root`, and `ma_none`. The file caches GDB types for `struct maple_tree`, `struct maple_node`, and encoded node pointers. Public helper functions include `mte_safe_root`, `mte_node_type`, `mte_to_node`, `mte_dead_node`, `ma_pivots`, `ma_slots`, `mtree_lookup_walk`, and `mtree_load`.

## Control Flow
`mtree_load()` initializes a `Mas`, asks it to interpret the root, then either handles empty/single-entry roots or delegates to `mtree_lookup_walk()`. The walk decodes node type bits, scans pivots until the requested index fits, selects the matching slot, detects dead nodes, and stops at leaves. XArray zero entries are normalized to `None`.

## Dependencies
The module depends on GDB Python, `linux.utils` cached type helpers, `linux.constants` maple layout constants, and `linux.xarray` encoded-entry predicates. It assumes kernel debug info exposes maple-tree field names and constants.

## Integration Points
Other GDB helpers can import `mtree_load()` to resolve indexed maple-tree contents such as VMAs. It is loaded through `vmlinux-gdb.py` with the rest of the Linux GDB support package.

## Risks
The code is tightly coupled to encoded pointer tag bits and maple node layouts. Kernel layout changes, missing `LX_MAPLE_*` constants, or corrupted/dead nodes can make traversal return `None` or throw `GdbError`. `Mas.__init__()` dereferences pointer input but then assigns `self.tree = mt`, so callers must pass the expected value shape.

## Test/Build Signals
There are no unit tests in this file. Practical validation is interactive GDB testing against a kernel with complete debug info and known maple-tree contents, checking that `mtree_load()` agrees with kernel-side expectations for empty, root-entry, internal-node, and zero-entry cases.
