# Research: sources/linux/drivers/accel/habanalabs/common/security.h

## Purpose
This header defines the shared data model and public entry points for HabanaLabs security and special-block iteration code.

## Important APIs and Data Structures
- Macros:
  - `HL_GLBL_ERR_ADDRESS_MASK`
  - `HL_GLBL_ERR_ADDR_OFFSET`
  - `HL_GLBL_ERR_CAUSE_OFFSET`
- `struct hl_special_block_info`: describes an addressable family of "special" hardware blocks using major/minor/sub-minor dimensions and offsets.
- `struct hl_automated_pb_cfg`: describes automated protection-bit programming for one block family, mixing all-protected/all-unprotected masks with optional explicit data arrays.
- `struct hl_special_blocks_cfg`: top-level bundle of privileged/secured protection configuration tables and skip rules.
- `struct hl_skip_blocks_cfg`: exclusion rules for block types, block ranges, and a dynamic `skip_block_hook`.
- `struct iterate_special_ctx`: callback context for walking special block instances.
- Public functions:
  - `hl_iterate_special_blocks`
  - `hl_check_for_glbl_errors`

## Control Flow
- As a header, it has no executable control flow. Its main behavioral contract is the callback signature in `iterate_special_ctx`: callers provide a function that receives block id, major, minor, sub-minor, and private data for every selected special-block instance.
- The comments also encode the data interpretation rules: how major/minor/sub-minor indexing expands into concrete block addresses, and how `prot_map`/`data_map` determine automated protection-register programming.

## Dependencies
- Includes `<linux/io-64-nonatomic-lo-hi.h>` for kernel bit/range utilities used by the macros and types.
- Forward-declares `struct hl_device` to avoid including the full device definition.
- Assumes Linux `struct range`, `size_t`, and `bool` are visible through broader include context when consumed.

## Integration Points
- Consumed directly by `security.c` and by ASIC-specific code that populates `asic_prop.special_blocks`, automated PB configs, and skip rules.
- `hl_special_block_info` is explicitly described as matching SOL-generated protection-bit headers, so this header is the bridge between generated ASIC metadata and generic security logic.
- `iterate_special_ctx` is the generic traversal ABI used by callers beyond just global-error scanning.

## Risks
- The structures are flexible but loosely constrained; mismatched array lengths (`data_size`, `block_types_len`, `block_ranges_len`) are validated only by calling code.
- The comments describe a contract between generated metadata and runtime code. If generated headers drift from these semantics, failures surface at runtime rather than compile time.
- The callback-based traversal API puts responsibility for side effects and error handling on the caller-supplied function.

## Test/Build Signals
- The main build signal is type compatibility across the security subsystem and generated ASIC metadata.
- There are no tests in the header, but its dense comments act as the specification for verifying that `security.c` and ASIC-specific security tables interpret the structures correctly.
