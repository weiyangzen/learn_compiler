# Research: sources/linux/drivers/scsi/mvsas/mv_94xx.h

## Purpose
Defines 88SE94xx-family register layout, revision IDs, 6 Gbps PHY configuration fields, PRD layout, SGPIO registers, SPI registers, and helper macros used by the 94xx implementation.

## Important APIs/Data Structures
Defines `MAX_LINK_RATE` as 6.0 Gbps, `enum VANIR_REVISION_ID`, hardware and host register offsets, PCI interrupt causes, `union reg_phy_cfg`, `struct mvs_prd_imt`, packed `struct mvs_prd`, SGPIO register/LED enums, PHY tuning register offsets, SPI registers, `mv_ffc64`, and `r_reg_set_enable`/`w_reg_set_enable`. It declares `extern const struct mvs_dispatch mvs_94xx_dispatch`.

## Control Flow
The only executable helper is `mv_ffc64`, which returns the first clear bit in a 64-bit value or `-1`. Register-set macros choose STP register-set bank 0 or 1 based on the index.

## Dependencies
Includes `linux/types.h` and expects SAS link-rate constants, MMIO helper macros, and `struct mvs_dispatch` from the including context. It is intended to be compiled in a source that also includes `mv_chips.h`.

## Integration Points
Included by `mv_94xx.c` to specialize shared chip helpers for this family. SGPIO definitions are used by the libsas GPIO write path, PRD fields shape command DMA descriptors, and revision IDs drive PHY tuning/workaround decisions.

## Risks
Bitfield layout in `struct mvs_prd_imt` is endian-dependent and must match hardware descriptor format. Register offsets overlap conceptually with 64xx names but have different values, so family headers must stay isolated. SGPIO bit packing is tightly coupled to LED behavior expected by enclosure/backplane hardware.

## Test/Build Signals
Build should verify the packed PRD and endian bitfield definitions compile on supported architectures. Hardware validation should confirm 6 Gbps link negotiation, STP register-set bank selection above index 31, SGPIO LED state writes, and SPI register access.
