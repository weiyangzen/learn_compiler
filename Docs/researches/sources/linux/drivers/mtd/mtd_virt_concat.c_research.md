# Research: sources/linux/drivers/mtd/mtd_virt_concat.c

## Purpose
This file implements device-tree-driven virtual concatenation of MTD partitions. It reads `part-concat-next` phandles, collects partition MTDs as they are created, builds a virtual concat MTD when all members are available, and tears it down when a member is removed.

## Important APIs/Data Structures
`struct mtd_virt_concat_node` stores the phandle list, expected member count, and an allocated `struct mtd_concat` container. `concat_node_list` tracks all planned concatenations. `CONCAT_PROP` is the DT property name, and generated concat names append `concat`. Core entry points are `mtd_virt_concat_node_create()`, `mtd_virt_concat_add()`, `mtd_virt_concat_create_join()`, `mtd_virt_concat_destroy()`, `mtd_virt_concat_destroy_joins()`, and `mtd_virt_concat_destroy_items()`.

## Control Flow
`mtd_virt_concat_node_create()` scans device tree nodes with `part-concat-next`, skips disabled or already-included nodes, counts phandles, and creates list items. During partition creation, `mtd_virt_concat_add()` captures matching child MTDs into the concat container and prevents immediate normal registration. After partition parsing, `mtd_virt_concat_create_join()` checks for complete member sets, builds a name from subdevice names, calls `mtd_concat_create()`, copies the returned MTD into the stored container, and registers it with `add_mtd_device()`. Destroy paths unregister concat devices, restore non-removed children where needed, put MTD references, drop OF node references, and free list items.

## Dependencies
The file depends on OF phandle APIs, MTD partition internals from `mtdcore.h`, and the generic concat implementation in `mtdconcat.c`. It is reachable only when `CONFIG_MTD_VIRT_CONCAT` is enabled or available.

## Integration Points
`mtdcore.c` calls node creation and join creation during `mtd_device_parse_register()`, and calls destroy helpers during unregister and module cleanup. `mtdpart.c` calls `mtd_virt_concat_add()` while adding partitions so member partitions are consumed by the virtual concat flow.

## Risks
The code copies `*mtd` returned by `mtd_concat_create()` into preallocated storage, then later calls `mtd_concat_destroy()` on the copied address in some paths; ownership is subtle and easy to break. Some error paths manipulate partition lists and free names directly. Duplicate concat detection relies on device-node pointer identity and phandle reference management.

## Test/Build Signals
The file is selected by `CONFIG_MTD_VIRT_CONCAT`, which depends on partitioned masters. Tests should use a DT with chained `part-concat-next` partitions, verify that member partitions are withheld and a concat MTD appears, then remove one member and confirm restoration/cleanup behavior.
