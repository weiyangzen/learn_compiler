# Research: sources/linux/include/linux/mtd/onfi.h

## Purpose
Defines ONFI NAND version/feature/timing constants and packed parameter-page structures used during NAND identification.

## Important APIs/data structures
`struct nand_onfi_params` maps the standard ONFI parameter page, including signature, revision/features, manufacturer/model, JEDEC ID, geometry, timing, ECC, endurance, vendor data, and CRC. `struct onfi_ext_ecc_info`, `struct onfi_ext_section`, and `struct onfi_ext_param_page` describe extended parameter sections. `struct onfi_params` stores decoded version, timing mode, and optional extended page pointer. Constants cover ONFI versions, bus/features, timing modes, feature addresses, optional commands, CRC base, and section types.

Local declaration scan: 37 macros, 6 struct declarations, 0 enum declarations. Notable declarations include structs `nand_onfi_params`, `onfi_ext_ecc_info`, `onfi_ext_section`, `onfi_ext_param_page`, `onfi_ext_section`, `onfi_params`.

## Control flow
Raw NAND detection reads one or more ONFI parameter pages, validates signature/CRC externally, decodes geometry/timing/ECC fields, optionally reads extended sections, and stores decoded data in `struct onfi_params`.

## Dependencies
Includes `linux/bitfield.h` and relies on fixed-width and little-endian types plus `__packed` supplied in kernel context. Direct include scan: `<linux/types.h>`, `<linux/bitfield.h>`.

## Integration points
Used by raw NAND core to discover standards-compliant chips and populate generic NAND memory organization and ECC requirements.

## Risks
Packed wire-format layout must remain exact. Callers must handle multiple ONFI versions and feature absence. Timing-mode helpers extract only low bits and must be combined with interface-type knowledge.

## Test/build signals
Compile signal is raw NAND ONFI support. Runtime signals include valid ONFI signature/CRC, decoded page/OOB/block counts matching datasheets, feature get/set success, and timing negotiation.
