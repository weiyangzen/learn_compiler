# Research: sources/linux/arch/arm/boot/compressed/atags_to_fdt.c

## Purpose
This file converts legacy ARM ATAG boot parameters into updates on a supplied flattened device tree during early decompressor boot. It preserves command line, memory banks, initrd location, and serial number information when boot firmware still passes ATAGs instead of a complete DTB.

## Important APIs/data structures
- Helper functions `node_offset()`, `setprop()`, `setprop_string()`, `setprop_cell()`, and `getprop()` abstract minimal libfdt mutation.
- `get_cell_size()` handles 32-bit versus 64-bit `#size-cells` DT layouts.
- `merge_fdt_bootargs()` optionally appends ATAG command line text onto existing DT bootargs.
- `atags_to_fdt()` is the main API and walks `struct tag` entries from ARM setup headers.
- `mem_reg_property[2 * 2 * NR_BANKS]` is the temporary buffer for `/memory/reg` reconstruction.

## Control flow
- `atags_to_fdt()` first validates alignment and checks whether the supplied pointer is already an FDT.
- It validates the ATAG stream by requiring an `ATAG_CORE` header, then expands the DT in place with `fdt_open_into()`.
- It iterates over tags and translates command line, memory banks, initrd bounds, and serial number into DT properties.
- If memory tags were seen, it rewrites `/memory/reg` and finally repacks the DT with `fdt_pack()`.

## Dependencies
- Uses ARM boot tag definitions from `<asm/setup.h>` and libfdt mutation helpers.
- Compile-time behavior depends on `CONFIG_ARM_ATAG_DTB_COMPAT_CMDLINE_EXTEND`.

## Integration points
- This is part of the decompressor's boot-compatibility layer and is used when kernels need to tolerate ATAG-only bootloaders while still booting a DT-based kernel.
- Works with the embedded libfdt subset built in this directory.

## Risks
- Buffer sizing is deliberately capped with `NR_BANKS`; excess memory banks are silently ignored.
- The function mutates the supplied FDT in place and depends on sufficient `total_space`.
- ATAG validation is intentionally lenient enough to support fallback probing, so callers need to interpret return value `1` as "bad ATAG but not fatal."

## Test/build signals
- Successful conversion is indicated by a packed DT with updated `/chosen`, `/memory`, or root serial-number properties.
- Errors are returned as libfdt negative codes or `1` for invalid tag streams that callers may retry around.
