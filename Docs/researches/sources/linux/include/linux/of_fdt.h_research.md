# Research: sources/linux/include/linux/of_fdt.h

## Purpose
Declares flattened Device Tree scanning, early boot unflattening, reservation, chosen-node parsing, and FDT validation helpers.

## Important APIs/data structures
Important APIs include `of_scan_flat_dt`, `of_scan_flat_dt_subnodes`, `of_get_flat_dt_subnode_by_name`, `of_get_flat_dt_prop`, `of_flat_dt_is_compatible`, `of_flat_dt_match`, `early_init_dt_scan*`, `unflatten_device_tree`, `unflatten_and_copy_device_tree`, and reserve-map helpers.

## Control flow
Early boot code validates the FDT blob, scans nodes/properties before full allocation is available, reserves memory, parses `/chosen`, root, memory, and initrd data, then unflattens the tree into `device_node` objects for normal OF APIs.

## Dependencies
Depends on libfdt-style flattened tree layout, init memory, `of.h`, memblock/boot memory conventions, and architecture-supplied early hooks.

## Integration points
Integrates bootloader-provided DT blobs with the runtime OF object model and early memory/resource setup.

## Risks
Early parsing runs before normal allocators and drivers, so bad property lengths, malformed FDTs, or wrong reservation handling can corrupt boot-time memory setup.

## Test/build signals
Build signals are architecture boot code compiling with OF. Runtime signals include valid FDT magic checks, discovered memory nodes, reserved regions, initrd parsing, and successful unflattened `/proc/device-tree` contents.
