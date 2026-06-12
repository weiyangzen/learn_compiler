# Research: sources/linux/drivers/of/fdt_address.c

## Purpose
`fdt_address.c` translates addresses from the flattened Device Tree representation into CPU physical addresses during early boot, before the live OF address translation layer is available.

## Important APIs/Data Structures
- `struct of_bus` defines bus callbacks for cell counting, child-to-parent range mapping, and address translation.
- `of_busses[]` currently contains the generic/default bus translator.
- `fdt_translate_address()` performs the upward walk and range translation.
- `of_flat_dt_translate_address()` is the exported early-init wrapper using `initial_boot_params`.

## Control Flow
Translation starts from a flat-tree node offset and reads that node's first `reg` address. It gets the parent offset, reads the parent's `#address-cells` and `#size-cells`, copies the child address into a local be32 buffer, and then walks toward the root. For each level it reads the grandparent's cell counts and applies `fdt_translate_one()` with the current node's `ranges` property. Missing `ranges` or a nonmatching range stops translation with `OF_BAD_ADDR`; an empty `ranges` property means 1:1 translation. At the root, the translated be32 address cells are converted to a `u64`.

## Dependencies
This file depends on libfdt for flat-tree navigation and property lookup, common OF numeric helpers such as `of_read_number()`, address constants and debug helper declarations from `of_private.h`, and `initial_boot_params` from `fdt.c`.

## Integration Points
Reserved-memory, early platform setup, and other flat-tree-only boot code can use `of_flat_dt_translate_address()` before `struct device_node` objects exist. The logic mirrors the unflattened OF address translator but is intentionally reduced to the default bus case in this file.

## Risks
Only default bus translation is implemented, so special bus encodings must be handled elsewhere or wait for live-tree translation. Any level with invalid `#address-cells` or `#size-cells` aborts translation. Missing `ranges` is treated as no translation path rather than identity mapping; only a present zero-length `ranges` property is identity. The local address buffer is limited by `OF_MAX_ADDR_CELLS`, so malformed cell counts are rejected.

## Test/Build Signals
This file is build- and boot-covered when early flat-tree address translation is needed. Debug output is gated by local `DEBUG` and `of_dump_addr()`. Failures are visible as `OF_BAD_ADDR` returns or boot warnings about missing addresses and bad cell counts.
