# Research: sources/linux/drivers/media/i2c/ccs/ccs-data.c

## Purpose

`ccs-data.c` parses CCS static-data firmware blobs into the in-memory `struct ccs_data_container` model. The parsed data provides read-only register values, manufacturer-specific register writes, conditional rules, frame format descriptors, PDAF descriptions, license data, and version metadata used by the CCS sensor driver.

## Important APIs/Data Structures

- Public API: `ccs_data_parse(struct ccs_data_container *ccsdata, const void *data, size_t len, struct device *dev, bool verbose)`.
- `struct bin_container` tracks a two-pass, single-backing allocation: first pass reserves aligned sizes, second pass allocates and fills objects.
- Bounds macros `is_contained`, `has_headroom`, and `is_contained_with_headroom` guard accesses to untrusted firmware data.
- Parser helpers include `ccs_data_parse_regs()`, `ccs_data_parse_rules()`, `ccs_data_parse_ffd()`, `ccs_data_parse_pdaf_readout()`, `ccs_data_parse_pdaf()`, `ccs_data_parse_license()`, and `ccs_data_parse_end()`.
- Output structures come from `ccs-data.h`: `ccs_reg`, `ccs_rule`, `ccs_frame_format_descs`, `ccs_pdaf_readout`, `ccs_pdaf_pix_loc`, and `ccs_data_container`.

## Control Flow

- `ccs_data_parse()` runs `__ccs_data_parse()` once with no backing allocation to validate and compute the total aligned backing size.
- It then allocates `bin.base` with `kvzalloc()` and runs `__ccs_data_parse()` again to populate all in-memory structures inside the backing.
- The main parser validates the static-data format version from the first block, loops through blocks until the input end, decodes each block header, and dispatches by block ID.
- Register parsing supports compact delta encodings and absolute-address encodings, counts entries on pass one, then copies register values on pass two.
- Rule parsing requires IF rules to start a rule group and then attaches read-only registers, frame format descriptors, manufacturer registers, or PDAF readout data to the current rule.
- PDAF parsing converts nested block descriptor groups and pixel descriptor groups into pointer-rich in-memory arrays.
- On any error, the temporary backing is freed, the output container is cleared, and a warning is logged.

## Dependencies

- Includes Linux device, errno, limits, memory allocation, slab, and string APIs.
- Depends on packed firmware definitions in `ccs-data-defs.h` and public output definitions in `ccs-data.h`.
- Called from `ccs-core.c` after firmware files are loaded with `request_firmware()`.
- Parsed register arrays are later consumed by `ccs-reg-access.c` for read-only static-data reads and by `ccs-core.c` for manufacturer-specific writes.

## Integration Points

- `sensor->sdata` and `sensor->mdata` receive parsed sensor and module firmware data in `ccs_probe()`.
- `ccs_static_data_read_ro_reg()` in `ccs-reg-access.c` searches parsed `sensor_read_only_regs` and `module_read_only_regs` before hardware reads.
- `ccs_write_msr_regs()` in `ccs-core.c` writes parsed manufacturer register arrays during power-on and late probe setup.
- Rule and PDAF structures are parsed and retained for consumers that need conditional static-data behavior or phase-detect metadata.

## Risks

- The parser handles untrusted binary firmware and relies on pointer-difference checks; any missed bounds check can become an out-of-bounds read.
- The two-pass allocator must reserve exactly the same sizes it later allocates; `bin.now != bin.end` catches mismatches but only after parsing.
- Some integer products for allocation sizes depend on firmware-provided counts; the code uses limited field widths but still needs attention when extending formats.
- In PDAF parsing, `block_type_id` is checked against `num_block_descs` in the current group, while allocation for pixel descriptor groups is based on global max block type ID; changes to the format should revisit this validation.
- Unknown top-level blocks are ignored with debug logging, but unknown rule types are fatal; compatibility behavior differs by nesting level.

## Test/Build Signals

- Build signal is successful compilation of the standalone parser library with `ccs-data-defs.h`.
- Good runtime signals are successful parsing of real sensor/module firmware in probe, populated `backing`, optional version debug output, and no `parsing mismatch` warning.
- Negative tests should include truncated headers, invalid length specifiers, invalid first-block version, malformed register payloads, rule blocks without IF rules, malformed FFD/PDAF payloads, and invalid end-block length.
