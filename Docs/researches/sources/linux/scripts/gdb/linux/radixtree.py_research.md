# Research: sources/linux/scripts/gdb/linux/radixtree.py

## Purpose
`radixtree.py` provides GDB helpers for XArray/radix-tree lookup and iteration. It supports both a callable function for individual indexes and a command for dumping all slots.

## Important APIs/Data Structures
Cached types are `struct xarray` and `struct xa_node`. Important helpers include `is_internal_node()`, `entry_to_node()`, `node_maxindex()`, `resolve_root()`, `lookup()`, `load_root()`, `next_chunk()`, `next_slot()`, and `for_each_slot()`. `RadixTreeIter` stores iteration state.

## Control Flow
`lookup()` resolves the root, handles empty and direct roots, checks max index, then descends by calculating slot offsets from shifts and masks. Iteration uses `next_chunk()` to find the next occupied chunk, skips empty slots, handles retry entries, and `next_slot()` walks within the chunk before restarting. `lx-radix-tree` prints each index and dereferenced slot.

## Dependencies
The file depends on `linux.utils` and `linux.constants` for type sizes and radix constants such as map size, shift, mask, and internal-node tag values.

## Integration Points
The registered `$lx_radix_tree_lookup()` and `lx-radix-tree` are general-purpose debugger utilities for kernel structures still represented as radix trees/XArrays.

## Risks
The code assumes current XArray internal pointer encoding. It returns slot addresses during iteration, so consumers must dereference carefully. Corruption, retry entries, or a changing tree during live debugging can produce incomplete output.

## Test/Build Signals
Validate against known radix/XArray users by checking direct-root, empty-root, sparse-index, and multi-level trees. The dump command should produce monotonically increasing indexes and match targeted `$lx_radix_tree_lookup()` calls.
