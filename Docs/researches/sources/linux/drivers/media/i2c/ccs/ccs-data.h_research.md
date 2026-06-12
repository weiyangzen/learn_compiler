# Research: sources/linux/drivers/media/i2c/ccs/ccs-data.h

## Purpose

`ccs-data.h` declares the in-memory representation of parsed CCS static data and the parser entry point. It separates the binary firmware format from driver consumers by exposing native C structures for register values, conditional rules, frame format descriptions, PDAF metadata, license data, and version metadata.

## Important APIs/Data Structures

- `struct ccs_data_block_version` stores major/minor static-data version and date.
- `struct ccs_reg` stores a register address, byte length, and pointer to copied register value bytes.
- `struct ccs_if_rule` stores a masked register-value condition.
- `struct ccs_frame_format_desc` and `struct ccs_frame_format_descs` describe column and row frame-format components.
- `struct ccs_pdaf_readout` links PDAF readout ordering with an FFD description.
- `struct ccs_rule` groups IF rules with read-only registers, manufacturer-specific registers, frame format data, and PDAF readout data.
- `struct ccs_pdaf_pix_loc` and nested block/pixel descriptor structs describe PDAF pixel placement.
- `struct ccs_data_container` is the root parsed output, including sensor/module register arrays, rules, PDAF blocks, license data, end marker, and a single `backing` allocation.
- `ccs_data_parse()` is the sole parser API.

## Control Flow

This header has no executable flow. It defines the target object graph that `ccs-data.c` populates and that `ccs-core.c` and `ccs-reg-access.c` later read.

## Dependencies

- Includes Linux integer types and forward-declares `struct device`.
- The parser implementation depends on this header through `ccs-data-defs.h`.
- `ccs.h` embeds two `struct ccs_data_container` instances in `struct ccs_sensor`: one for sensor static data and one for module static data.

## Integration Points

- `ccs_probe()` calls `ccs_data_parse()` for optional firmware files and later frees `sdata.backing` and `mdata.backing`.
- `ccs-reg-access.c` reads `sensor_read_only_regs` and `module_read_only_regs` from these containers to override hardware reads with static data.
- `ccs-core.c` writes `sensor_manufacturer_regs` and `module_manufacturer_regs` through `ccs_write_data_regs()`.
- Any future PDAF or rule consumer should use these structures rather than the packed binary structs.

## Risks

- Most nested pointers point into one `backing` allocation; consumers must not free nested arrays independently.
- Lifetime is owned by the containing `ccs_sensor`; use after `kvfree(container.backing)` would invalidate all nested pointers.
- Register values are byte arrays with explicit lengths, so consumers must respect length and endianness instead of casting blindly.
- Several field names contain typos such as `num_pixel_desc_grups` and comments with spelling errors; renaming would be source-breaking.

## Test/Build Signals

- Build signal is that all CCS files agree on these struct definitions and `ccs_data_parse()` signature.
- Runtime signal is that parsed firmware data can be used for static read-only register lookups and manufacturer register writes without pointer lifetime or length errors.
