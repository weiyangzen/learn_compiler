# Research: sources/linux/drivers/edac/pnd2_edac.h

## Purpose
- Encodes the Pondicherry2 controller's register layouts as C bitfield structs plus port/offset/opcode constants.
- Acts as the hardware schema consumed by `pnd2_edac.c` during topology discovery and address decode.

## Important APIs/Data Structures
- Top-of-memory and MCHBAR descriptors: `b_cr_touud_lo_pci`, `b_cr_touud_hi_pci`, `b_cr_tolud_pci`, `b_cr_mchbar_lo_pci`, and `b_cr_mchbar_hi_pci`.
- Interleave and region descriptors: `b_cr_slice_channel_hash`, `b_cr_mot_out_base_mchbar`, `b_cr_mot_out_mask_mchbar`, `b_cr_asym_mem_region0_mchbar`, `b_cr_asym_mem_region1_mchbar`, `b_cr_asym_mem_region_denverton`, and `b_cr_asym_2way_mem_region_mchbar`.
- Apollo Lake D-unit descriptor: `d_cr_drp0`.
- Denverton D-unit descriptors: `d_cr_dsch`, `d_cr_ecc_ctrl`, `d_cr_drp`, `d_cr_dmap`, `d_cr_dmap1` through `d_cr_dmap5`.
- For each struct, companion `*_port`, `*_offset`, and `*_r_opcode` constants define how the register is accessed.

## Control Flow
- The header has no runtime flow of its own; it supplies the typed layouts that the C driver fills from raw sideband/MMIO reads.
- The combination of bitfield structs and access constants allows generic helper macros in `pnd2_edac.c` to read a register and interpret its fields without hand-coded masks everywhere.

## Dependencies
- Assumes Linux integer types are available to the including source.
- Coupled tightly to Pondicherry2 hardware revisions for Apollo Lake and Denverton.

## Integration Points
- `pnd2_edac.c` uses these structs as destination buffers for register reads and then consumes their fields in region generation, ECC enablement checks, DIMM sizing, and address translation.
- The offset/opcode constants are part of the driver’s register-access abstraction through `RD_REG` and platform-specific `rd_reg` callbacks.

## Risks
- C bitfield layout must match the compiler and platform expectations used by the driver; portability outside the kernel's usual assumptions would be risky.
- Incorrect field ordering or stale offsets would corrupt the driver's entire address-decode pipeline because this header defines the base topology inputs.
- The header documents multiple platform variants in one namespace, so callers must choose the correct struct for each CPU family.

## Test/Build Signals
- Primary validation is indirect: if `pnd2_edac.c` successfully reads registers, builds regions, and decodes MCE addresses correctly, these definitions are likely aligned.
- There are no standalone tests or helper functions in the header itself.
