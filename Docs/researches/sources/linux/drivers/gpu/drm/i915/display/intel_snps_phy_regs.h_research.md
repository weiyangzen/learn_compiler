# Research: sources/linux/drivers/gpu/drm/i915/display/intel_snps_phy_regs.h

## Purpose

`intel_snps_phy_regs.h` defines MMIO address helpers and bitfield masks for Synopsys PHY MPLLB, reference-control, PSR power-state, and TX equalization registers. It is the register contract used by SNPS PHY programming and HDMI PLL state packing.

## Important APIs/data structures

- Base/address helpers include `_SNPS_PHY_A_BASE`, `_SNPS_PHY_B_BASE`, `_SNPS_PHY(phy)`, `_SNPS2(phy, reg)`, `_MMIO_SNPS(phy, reg)`, and `_MMIO_SNPS_LN(ln, phy, reg)`.
- MPLLB registers include `SNPS_PHY_MPLLB_CP`, `SNPS_PHY_MPLLB_DIV`, `SNPS_PHY_MPLLB_FRACN1`, `SNPS_PHY_MPLLB_FRACN2`, `SNPS_PHY_MPLLB_SSCEN`, `SNPS_PHY_MPLLB_SSCSTEP`, and `SNPS_PHY_MPLLB_DIV2`.
- Important fields include charge-pump fields, force enable, dividers, V2I, VCO frequency, PMIX, DP2 mode, word divider, TX clock divider, fractional-N quotient/remainder/denominator, SSC enable/peak/step, HDMI divider, ref-clock divider, and multiplier.
- Non-PLL registers include `SNPS_PHY_REF_CONTROL`, `SNPS_PHY_TX_REQ`, and per-lane `SNPS_PHY_TX_EQ`.

## Control flow

This header has no runtime control flow. Its macros are expanded by register programming code to compute MMIO addresses and pack or extract fields with `REG_FIELD_PREP()` and `REG_FIELD_GET()`.

## Dependencies

The header depends on `intel_display_reg_defs.h` for `_MMIO`, `_PHY`, `REG_BIT`, and `REG_GENMASK` definitions.

## Integration points

- `intel_snps_phy.c` writes and reads these registers during MPLLB enable/disable/readout/verification and signal-level programming.
- `intel_snps_hdmi_pll.c` uses the field masks to pack computed HDMI PLL state into `struct intel_mpllb_state`.
- Firmware-owned `SNPS_PHY_REF_CONTROL_REF_RANGE` is read back for sanity checks in MPLLB verification.
- PSR updates write `SNPS_PHY_TX_REQ_LN_DIS_PWR_STATE_PSR`.

## Risks

- Address helper correctness is critical because lane and PHY offsets are derived arithmetically from base addresses.
- Field masks must match hardware documentation exactly; off-by-one bit ranges can corrupt adjacent PLL fields.
- Some fields are written in staged sequences, especially `SNPS_PHY_MPLLB_FORCE_EN`; register definitions make no sequencing guarantees by themselves.
- PHY range assumptions currently define A/B bases and derive other PHY offsets through `_PHY()`, so future PHY layouts may require new base handling.

## Test/build signals

Compile-time signals are successful use of macros in `REG_FIELD_PREP()`/`REG_FIELD_GET()` contexts and MMIO register wrappers. Runtime signals include PLL lock success, matching MPLLB readback, correct PSR power-state updates, and expected per-lane TX EQ values during link training.
