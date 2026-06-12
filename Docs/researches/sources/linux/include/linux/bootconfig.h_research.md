# Research: sources/linux/include/linux/bootconfig.h

## Purpose
This header defines the in-kernel Extra Boot Config (XBC) parser interface and shared constants for embedded or initrd-appended boot configuration data. It also supports the `tools/bootconfig` parser sanity tests while warning that this is not a general userspace UAPI header.

## Important APIs and Data Structures
- Bootconfig container constants include `BOOTCONFIG_MAGIC`, magic length, alignment shift, alignment, and mask.
- `xbc_calc_checksum()` computes the additive checksum used with size and magic when bootconfig is embedded in an initrd image.
- `struct xbc_node` is a packed tree node with `next`, `child`, `parent`, and `data` indices.
- Node flags and limits include `XBC_VALUE`, `XBC_DATA_MAX`, `XBC_NODE_MAX`, `XBC_KEYLEN_MAX`, and `XBC_DEPTH_MAX`.
- Raw node APIs expose root lookup, index conversion, parent/child/next traversal, and node data access.
- Inline classifiers identify value nodes, key nodes, array values, and leaf keys.
- Tree lookup APIs include `xbc_node_find_subkey()`, `xbc_node_find_value()`, `xbc_find_value()`, `xbc_find_node()`, `xbc_node_find_next_leaf()`, and `xbc_node_find_next_key_value()`.
- Iteration macros cover array values, child nodes, subkeys, key-value pairs under a node, and key-value pairs across the whole tree.
- Lifecycle and metadata APIs include `xbc_init()`, `xbc_get_info()`, `_xbc_exit()`, `xbc_exit()`, `xbc_node_compose_key_after()`, and `xbc_node_compose_key()`.
- `xbc_get_embedded_bootconfig()` is available only with `CONFIG_BOOT_CONFIG_EMBED`, otherwise it returns `NULL`.

## Control Flow
Boot code or bootconfig tooling initializes the XBC tree from a buffer with `xbc_init()`, then queries nodes by key or traverses the tree with raw accessors and iteration macros. Values can be scalar or array-like chains through child links. Consumers compose full keys from nodes when needed, inspect parser size information with `xbc_get_info()`, and release parser state via `xbc_exit()`.

## Dependencies
When built in the kernel, it includes `linux/kernel.h` and `linux/types.h` and declares `cmdline_has_extra_options()`. Many APIs are annotated `__init`, tying usage to initialization-time code. The embedded bootconfig hook is gated by `CONFIG_BOOT_CONFIG_EMBED`.

## Integration Points
This header integrates early boot command-line handling, initrd bootconfig embedding, kernel boot configuration consumers, and `tools/bootconfig` sanity tests. The checksum and magic constants are shared contract pieces for locating and validating bootconfig payloads.

## Risks
The tree representation is compact and index-based, so parser users must respect node/data/depth/key length limits. Iteration macros assume stable initialized XBC state and can silently skip key-only nodes in array-value iteration. The header contains a duplicated comment terminator before `xbc_for_each_key_value()`, so formatting-sensitive tooling may flag it even though the compiler may accept it depending on surrounding preprocessing. Because many functions are `__init`, retaining pointers or calling APIs after init teardown would be unsafe.

## Test/Build Signals
Signals include successful kernel builds with and without `CONFIG_BOOT_CONFIG_EMBED`, `tools/bootconfig` build and parser sanity tests, boot tests with initrd-appended bootconfig, checksum validation, and consumers correctly reading scalar, array, leaf, and nested key-value data.
