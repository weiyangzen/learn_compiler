# Research: sources/linux/drivers/of/pdt.c

## Purpose
`pdt.c` builds the kernel's expanded devicetree from PROM/PDT callbacks on platforms that discover OF nodes through firmware handles rather than an initial flattened devicetree blob.

## Important APIs/data structures
The exported entry point is `of_pdt_build_devicetree(phandle root_node, struct of_pdt_ops *ops)`. The file stores the callback table in `of_pdt_prom_ops`, whose methods provide property iteration, property lengths and values, child/sibling traversal, and path conversion.

Key helpers include `of_pdt_build_one_prop()`, `of_pdt_build_prop_list()`, `of_pdt_get_one_property()`, `of_pdt_create_node()`, `of_pdt_build_tree()`, and `kernel_tree_alloc()`. On SPARC, `of_pdt_unique_id`, `of_pdt_incr_unique_id()`, and SPARC-specific `of_pdt_build_full_name()`/`irq_trans_init()` behavior are used.

## Control flow
`of_pdt_build_devicetree()` validates the operations pointer, creates the root node with `of_pdt_create_node()`, forces its `full_name` to `/`, recursively builds children with `of_pdt_build_tree()`, and then calls `of_alias_scan()`.

`of_pdt_create_node()` allocates a `struct device_node`, initializes it, assigns parent, name, phandle, properties, full name, and interrupt translation setup. Property construction begins with a synthetic `.node` property and then repeatedly calls the PROM `nextprop()` callback to build the linked property list.

`of_pdt_build_tree()` walks siblings in a loop, creates each node, links sibling pointers, recursively attaches children via the PROM `getchild()` callback, and advances with `getsibling()`.

## Dependencies
The file depends on `<linux/of_pdt.h>`, OF core node/property structures, early allocation through `prom_early_alloc()`, and `of_alias_scan()`. Non-SPARC path construction uses `pkg2path()` when available and falls back to the `name` property plus a generated failsafe suffix.

## Integration points
The result is the global `of_root` tree consumed by the rest of the OF subsystem. `of_alias_scan()` initializes `/chosen` and `/aliases` pointers used by common OF lookup and alias APIs. Interrupt translation setup is architecture-sensitive through `irq_trans_init()`.

## Risks
This code runs during early initialization and uses permanent early allocations rather than normal freeable memory. Malformed firmware data can produce zero-length properties, missing paths, or generated fallback names. The non-SPARC fallback allocates based on the `name` property length and assumes firmware callbacks are coherent. Recursive tree construction relies on firmware child/sibling traversal terminating correctly.

## Test/build signals
There is no local test harness in this file. Runtime signals are early boot OF tree availability, correct `/chosen` and `/aliases` discovery, and absence of path fallback errors. Build coverage depends on architectures/configurations that use `CONFIG_OF` with PROM/PDT support, with SPARC taking a distinct code path.
