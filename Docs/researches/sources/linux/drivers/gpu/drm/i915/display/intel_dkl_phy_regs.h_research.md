# Research: sources/linux/drivers/gpu/drm/i915/display/intel_dkl_phy_regs.h

## Purpose
This header defines Dekel PHY register addressing helpers and bit fields for the i915 display driver. It does not implement runtime logic; it supplies typed register descriptors, port-to-base calculations, lane-relative register constructors, and masks used by PHY/Type-C display code to program PLL, clock, TX, DP mode, and HIP index registers.

## Important APIs/Data Structures
- `struct intel_dkl_phy_reg` stores a 24-bit MMIO register offset plus a 4-bit bank index. Callers use this compound form because the Dekel PHY address space is larger than the 4KB aperture directly exposed through MMIO.
- `DKL_REG_TC_PORT()`, `DKL_REG_MMIO()`, `_DKL_REG()`, and `_DKL_REG_LN()` are the core construction helpers. They derive the TC port, convert the internal descriptor to `_MMIO()`, and compute lane-specific offsets from lane 0/lane 1 register spacing.
- Register families include `DKL_PLL_DIV0/1`, `DKL_PLL_SSC`, `DKL_PLL_BIAS`, `DKL_PLL_TDC_COLDST_BIAS`, `DKL_REFCLKIN_CTL`, `DKL_CLKTOP2_*`, `DKL_TX_DPCNTL*`, `DKL_TX_FW_CALIB`, `DKL_TX_PMD_LANE_SUS`, `DKL_DP_MODE`, and `DKL_CMN_UC_DW_27`.
- Field helpers use `REG_BIT`, `REG_GENMASK`, and `REG_FIELD_PREP` for PLL coefficients, feedback dividers, spread-spectrum controls, TX voltage/preshoot/de-emphasis, DP 2.0 bit mode, load-generator selection, and microcontroller health.
- `HIP_INDEX_REG()`, `HIP_INDEX_VAL()`, and `_HIP_INDEX_SHIFT()` describe how the upper bank bits are programmed into HIP index registers for groups of TC ports.

## Control Flow
There is no direct control flow in this header. The effective flow imposed on users is: construct an `intel_dkl_phy_reg` with `_DKL_REG()` or a public `DKL_*()` macro, program the correct HIP index using `bank_idx`, then access the lower MMIO aperture via `DKL_REG_MMIO()`. Lane helpers compute the correct internal address before bank/index splitting.

## Dependencies
- Includes `<linux/types.h>` for fixed-width integer types.
- Includes `intel_display_reg_defs.h` for `_MMIO`, `_PORT`, `TC_PORT_1`, and register bitfield helpers.
- Depends on display enum values and MMIO abstractions supplied by the wider i915 display register infrastructure.

## Integration Points
- Integrated by Dekel/MG/Type-C PHY programming code that needs to configure clocks, PLLs, lane TX parameters, DP mode, and PHY firmware status.
- The HIP index definitions are coupled to code that sequences bank switching before register access; an incorrect bank index can make a valid-looking `_MMIO()` offset point at the wrong PHY page.
- Several comments state that bit definitions match MG PHY registers, linking this header to shared display PHY programming knowledge without importing those symbols directly.

## Risks
- Addressing risk is high because the register descriptor splits internal PHY offsets into an aperture address and bank index. Any error in base, bank shift, or lane offset silently targets the wrong hardware register.
- `DKL_CLKTOP2_HSCLKCTL(rc_port)` names its parameter `rc_port` but expands with `tc_port`; this is a macro typo risk if compiled in paths that use it.
- Bitfield macros mix older shift/mask style with `REG_FIELD_PREP`; callers must apply matching masks when updating fields to avoid preserving stale PLL/TX state.
- Port calculations assume adjacent 0x1000 PHY base spacing and the known TC port numbering scheme.

## Test/Build Signals
- Build coverage comes from C files that include this header and expand the macros for supported platforms.
- Runtime signals are display link bring-up, PLL lock, Type-C/DP training success, and PHY health checks using `DKL_CMN_UC_DW27_UC_HEALTH`.
- Register programming mistakes usually surface as display output failures, link-training failures, or low-level i915 warnings rather than unit-test failures.
