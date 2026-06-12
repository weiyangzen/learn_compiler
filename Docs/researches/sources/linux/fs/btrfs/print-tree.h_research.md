# Research: sources/linux/fs/btrfs/print-tree.h

## Purpose
This header exposes the Btrfs tree-printing diagnostics implemented by `print-tree.c`. It is a small public interface for dumping leaves, dumping trees, and formatting root names.

## Important APIs/Data Structures
- `BTRFS_ROOT_NAME_BUF_LEN` defines the caller-provided buffer size needed by `btrfs_root_name()`, including room for relocation-root offset text.
- `btrfs_print_leaf(const struct extent_buffer *l)` prints a decoded leaf.
- `btrfs_print_tree(const struct extent_buffer *c, bool follow)` prints a leaf or node and can recursively follow child pointers.
- `btrfs_root_name(const struct btrfs_key *key, char *buf)` returns either a static root name or the supplied buffer after formatting a dynamic/numeric name.
- The header forward-declares `struct extent_buffer` and `struct btrfs_key` so users do not need full ctree definitions just to see the prototypes.

## Control Flow
Callers include this header, then pass an extent buffer to `btrfs_print_leaf()` for one leaf or to `btrfs_print_tree()` for node-aware output. For root-name formatting, callers allocate a buffer of `BTRFS_ROOT_NAME_BUF_LEN`, pass it with a key, and use the returned string pointer.

## Dependencies
The header only includes Linux type definitions and compiler-visible forward declarations. The concrete implementation depends on Btrfs tree structures, but this header deliberately keeps the exposed dependency surface narrow.

## Integration Points
- Diagnostic call sites use the prototypes to emit tree content into the kernel log.
- Root-name formatting can be shared by other Btrfs code that wants readable root identifiers without duplicating the root objectid table.
- The `bool follow` parameter makes `btrfs_print_tree()` useful both for shallow node dumps and full recursive dumps.

## Risks
- Callers must provide a buffer at least `BTRFS_ROOT_NAME_BUF_LEN` bytes long to `btrfs_root_name()`.
- `btrfs_print_tree(..., true)` can trigger recursive block reads and much larger output than a simple leaf or node dump.
- The header gives no ownership hint for the returned string from `btrfs_root_name()`; callers must treat it as borrowed, either static storage or their own buffer.

## Test/Build Signals
- Compile-time success confirms the declarations match `print-tree.c`.
- Include hygiene is validated when translation units can include this header with only forward-declared `extent_buffer` and `btrfs_key`.
- Runtime validation comes from callers producing readable leaf/tree/root-name output without needing additional declarations.
