# Research: sources/linux/include/linux/coreboot.h

## Purpose
Defines Linux-side structures for selected coreboot table entries, especially CBMEM references and framebuffer descriptions.

## Important APIs/Data Structures
`cb_u64` is a 4-byte-aligned 64-bit table field type. `struct coreboot_table_entry` is the generic tag/size header. `struct lb_cbmem_ref` and `struct lb_cbmem_entry` describe CBMEM references and entries. `struct lb_framebuffer` describes a linear framebuffer, color masks, and optional orientation. Tag constants include `CB_TAG_FRAMEBUFFER` and `LB_TAG_CBMEM_ENTRY`. Orientation constants and `LB_FRAMEBUFFER_HAS_LFB()` / `LB_FRAMEBUFFER_HAS_ORIENTATION()` test whether a table entry is large enough for newer fields.

## Control Flow
Firmware table parsers inspect tag and size, cast entries to the matching structure, then use size helper macros before reading optional framebuffer fields.

## Dependencies
The header depends on compiler alignment attributes, `offsetofend()`, and fixed-width kernel types.

## Integration Points
Coreboot platform drivers and framebuffer setup code use these definitions to interpret firmware-provided memory tables and display configuration.

## Risks
Firmware table formats are ABI contracts. Reading fields without checking `size` can overrun older entries. Alignment of `cb_u64` matters because coreboot tables may not use native C struct alignment for 64-bit values.

## Test/Build Signals
Build coreboot table consumers and boot on systems or fixtures with framebuffer and CBMEM entries. Tests should cover older framebuffer entries without orientation fields and newer entries with full linear-framebuffer metadata.
