# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_031d4f7924bc_0001: lines 1-2384
- chunk_02fc18f89dbb_0002: lines 2385-4768
- chunk_004d902b107b_0003: lines 4769-7228
- chunk_c8775bba1f5d_0004: lines 7229-9587
- chunk_55a2b738611d_0005: lines 9588-11946
- chunk_0ef4159e183a_0006: lines 11947-14324
- chunk_7e71aa8bacad_0007: lines 14325-16701
- chunk_0f2d18a98f8c_0008: lines 16702-19128
- chunk_539149cf3370_0009: lines 19129-21546
- chunk_720852db91f3_0010: lines 21547-23904
- chunk_9ce6a1e83c68_0011: lines 23905-26293
- chunk_e4aded4fc1ff_0012: lines 26294-28651
- chunk_2b8601319a20_0013: lines 28652-31014
- chunk_b5cc6dc6db01_0014: lines 31015-33380
- chunk_357c098c24e2_0015: lines 33381-35769
- chunk_7c3d01443b36_0016: lines 35770-38172
- chunk_ea2fee33f021_0017: lines 38173-40609
- chunk_4fce1d924c7b_0018: lines 40610-42973
- chunk_c60667c58d72_0019: lines 42974-45356
- chunk_7c7996061392_0020: lines 45357-47704
- chunk_e05024ec3189_0021: lines 47705-50067
- chunk_5c5696d48a25_0022: lines 50068-52443
- chunk_848bf1bef4a3_0023: lines 52444-54821
- chunk_d3d28846797b_0024: lines 54822-57219
- chunk_e6de598d59fa_0025: lines 57220-59668
- chunk_785ff5e2833c_0026: lines 59669-62029
- chunk_0ba5ea0ae9c7_0027: lines 62030-64418
- chunk_9cf1d7571b2c_0028: lines 64419-66777
- chunk_8f29a01cf59d_0029: lines 66778-69134
- chunk_cdc40d783a06_0030: lines 69135-71503
- chunk_3b6abaf2644d_0031: lines 71504-73890
- chunk_abac4199e946_0032: lines 73891-76274
- chunk_5a28e04c8005_0033: lines 76275-78716
- chunk_d55177dfe7a0_0034: lines 78717-81093
- chunk_9690004a93ec_0035: lines 81094-83476
- chunk_160c2984f738_0036: lines 83477-85850
- chunk_d8d154dd7f30_0037: lines 85851-88207
- chunk_e7194c780276_0038: lines 88208-90565
- chunk_7ab16420e2ba_0039: lines 90566-92943
- chunk_b8231a9cf451_0040: lines 92944-95326
- chunk_46782b2534f7_0041: lines 95327-97759
- chunk_500be90d4e96_0042: lines 97760-100166
- chunk_587f33075392_0043: lines 100167-102525
- chunk_13a11c1bf455_0044: lines 102526-103385

## Synthesized Findings

### chunk_031d4f7924bc_0001 lines 1-2384

# Chunk Research: chunk_031d4f7924bc_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`  
Line range: 1-2384

## Scope and Role

This chunk is the opening slice of a generated AMDGPU DPCS 4.2.0 register shift/mask header. It contains no executable C logic; its public API is a large set of preprocessor constants that describe bit positions and masks for hardware registers. The file-level purpose is to pair with the corresponding offset header so display code can address a register and then isolate or compose individual fields.

The visible range includes the license, include guard `_dpcs_4_2_0_SH_MASK_HEADER`, CR proxy register fields for `DPCSSYS_CR0` through `DPCSSYS_CR4`, two power-sequencer blocks `PWRSEQ0` and `PWRSEQ1`, complete `RDPCSTX0`, `RDPCSTX1`, and `RDPCSTX2` transmitter mask families, and the first part of `RDPCSTX3` through `RDPCSTX3_RDPCSTX_SPARE`. The range ends before `RDPCSTX3_RDPCSTX_CNTL2`, which begins at line 2385.

## Visible APIs

- Lines 21-22 define the include guard used to prevent duplicate macro definitions when the header is included by ASIC resource code.
- Lines 25-67 define `DPCSSYS_CR{0..4}_DPCSSYS_CR_ADDR` and `DPCSSYS_CR{0..4}_DPCSSYS_CR_DATA` field macros. Each CR address/data register exposes a 16-bit field at shift `0x0` with mask `0x0000FFFFL`.
- Lines 70-235 define `PWRSEQ0_*` macros for GPIO power-sequence enable/control/mask/readback, panel power-sequence control/state/delays/reference dividers, backlight PWM control/period/update-lock fields, and a full-width spare register.
- Lines 240-405 repeat the same power-sequencer API shape for `PWRSEQ1_*`.
- Lines 410-1020 define a complete `RDPCSTX0_*` transmitter block. Field groups cover transmitter reset/FIFO/lane controls, clock gating/status, interrupt status/clear/mask bits, PLL update data and override registers, CR address/data access, SRAM power control, scratch/spare fields, CR conversion FIFO status, DMCU DP-alt blocking, PHY control registers `PHY_CNTL0` through `PHY_CNTL17`, PHY fuse fields, PHY RX load values, lane byte-order control, and PLL update address/data override masks.
- Lines 1023-1633 repeat the complete transmitter mask family for `RDPCSTX1_*`.
- Lines 1636-2246 repeat the complete transmitter mask family for `RDPCSTX2_*`.
- Lines 2249-2384 start `RDPCSTX3_*` and include `RDPCSTX_CNTL`, `RDPCSTX_CLOCK_CNTL`, `RDPCSTX_INTERRUPT_CONTROL`, `RDPCS_TX_PLL_UPDATE_DATA`, `RDPCS_TX_CR_ADDR`, `RDPCS_TX_CR_DATA`, `RDPCS_TX_SRAM_CNTL`, `RDPCSTX_SCRATCH`, and `RDPCSTX_SPARE`.

## Register Field Structure

The API pattern is consistently `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`. Consumers are expected to combine these constants with register-read/write helper macros to extract and insert hardware bitfields. Several groups have intentional repetitive lane packing:

- Power-sequencer GPIO fields are arranged in byte-like clusters for `VARY_BL`, `DIGON`, and `BLON`.
- Panel sequencing exposes enable, target state, sync, digital-on, backlight-on, polarity, override, state, done, delay, and reference-divider fields.
- Backlight PWM exposes active count, fractional enable, enable, frame-start update recognition, post-frame-start delay, group register lock/update-pending/readback, and override fields.
- Transmitter control fields cover soft resets, FIFO enable/start, per-lane FIFO enables, lane bit/byte ordering, CR register block enable, non-DP-alt block enable, DP-alt status, and PHY encoding selection.
- PHY fields are per-lane where applicable: TX reset/disable/clock-ready/data-enable/request/ack, termination, invert, equalization bypass, high-protection enable, low-power detect, rate, width, detect-receiver request/result, P-state, MPLL enable, generic input/output buses, and equalization fuse values.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time control flow is the include guard:

1. If `_dpcs_4_2_0_SH_MASK_HEADER` is not already defined, the macro body is made visible.
2. Including translation units can then use the global macro constants directly.
3. Register access control flow lives in consumer code, typically by pairing `reg...` address macros from `dpcs_4_2_0_offset.h` with these `*_SHIFT` and `*_MASK` definitions through AMD display register helper macros.

Because this is generated hardware description data, ordering mostly follows the hardware address-block/register order and the offset header. The repeated `RDPCSTX{0,1,2}` blocks are structurally parallel, which lets consumer code or generated tables map instances by prefix.

## State and Invariants

- The header encodes hardware register layout, not software-owned state. The constants become part of the compile-time ABI between AMD display code and the DPCS register map for this ASIC generation.
- Most visible masks are 32-bit register masks with an `L` suffix. Full-register scratch/spare and PLL update data override fields use `0xFFFFFFFFL`; high-bit fields such as enable/reset/status bits use masks like `0x80000000L`.
- CR address/data fields are fixed 16-bit proxy fields across CR0-CR4.
- `PWRSEQ0` and `PWRSEQ1` have matching field layouts but different register instances.
- `RDPCSTX0`, `RDPCSTX1`, and `RDPCSTX2` have matching field layouts in this chunk. `RDPCSTX3` is only partially visible, so its full-layout equivalence must be confirmed from the next chunk.
- Some names intentionally contain doubled suffix words, such as `..._MASK_MASK`, because the hardware field itself is named `*_MASK` and the generated macro adds the `_MASK` suffix.

## Dependencies

- This header is included by `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c`, alongside `dpcs_4_2_0_offset.h`. The offset header supplies register addresses and base indices; this header supplies field shifts and masks.
- The constants are intended for AMD display register helper infrastructure, visible near the include site via `reg_helper.h`, and for DCN 3.1 resource configuration code.
- The same directory contains related DPCS versions such as `dpcs_4_2_2_sh_mask.h` and `dpcs_4_2_3_sh_mask.h`; many field layouts are closely related but should not be assumed identical without checking the ASIC-specific header.
- There are no local function, type, struct, enum, or inline dependencies inside this chunk. Dependencies are macro-name contracts with downstream C code and generated offset headers.

## Risks and Invariants to Preserve

- Any shift or mask change can cause register writes to affect the wrong hardware bits. This is especially risky for reset, clock, power, PLL, interrupt-clear, and DP-alt access-control fields.
- Instance prefixes matter. Accidentally using `RDPCSTX0_*` masks with a different transmitter's address macros may compile but can make code harder to audit and may hide generation mismatches.
- The repeated transmitter blocks make copy/paste or generation drift hard to spot manually. Cross-version comparisons show that older DPCS headers can place semantically similar fields at different bit positions, so code must include the correct ASIC version.
- Full-width `0xFFFFFFFFL` and high-bit `0x80000000L` masks should be handled through unsigned/register helper paths. Ad hoc signed arithmetic around these macros could create portability or warning issues.
- Do not normalize away doubled generated names such as `RDPCS_REG_FIFO_ERROR_MASK_MASK`; those are part of the field API consumed by generated or table-driven code.
- The chunk boundary occurs inside the `RDPCSTX3` address block. Treating this report as a complete `RDPCSTX3` summary would omit later control and PHY macros.

## Unresolved Cross-Chunk References

- Line 2385 starts `RDPCSTX3_RDPCSTX_CNTL2`, followed by DMCU DP-alt, PHY control, fuse, RX load, byte-order, and PLL override fields that mirror earlier transmitter instances. Those fields are outside this chunk.
- Later chunks likely continue additional `RDPCSTX` instances and other DPCS address blocks. Full-file conclusions require merging all chunk reports for the 103385-line header.
- This chunk does not show the matching register addresses for these fields; those are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h`.
- This chunk does not show the register helper macros or call sites that decide read/modify/write sequencing, locking, polling, or interrupt handling semantics. Those must be resolved from AMD display resource and register access code.


### chunk_02fc18f89dbb_0002 lines 2385-4768

# Chunk Research: chunk_02fc18f89dbb_0002

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`, lines 2385-4768.

## Scope

This chunk is a generated-style register bitfield mask header fragment for AMD DPCS/DCIO display hardware. It begins in the `RDPCSTX3` transmit block at `RDPCSTX3_RDPCSTX_CNTL2`, covers the remainder of the `RDPCSTX3` block, all of the structurally parallel `RDPCSTX4` block, then enters DCIO display decode, chip-level GPIO/DDC/HPD/AUX pad control, and the start of DCIO UNIPHY reserved macro-control blocks. The range ends inside the `DCIO_UNIPHY2` reserved register sequence.

## APIs and Entry Points

This chunk exposes no C functions, structs, or runtime entry points. Its public surface is preprocessor register metadata:

- `*_SHIFT` macros provide the bit offset for each hardware register field.
- `*_MASK` macros provide the pre-shifted bit mask for each hardware register field.
- Register groups are identified by comments such as `//RDPCSTX4_RDPCSTX_PHY_CNTL3` and address-block comments such as `// addressBlock: dpcssys_dcio_dcio_dispdec`.

Consumers are expected to include this header with the companion address header and use these macros through AMDGPU/DC register helpers that compose, mask, and shift fields for MMIO access. The declarations are intentionally data-only and do not enforce read/write direction, reset values, or sequencing.

## Control Flow

There is no executable control flow in this range. The only ordering is the hardware register layout order:

- Lines 2385-2856 finish the `dpcssys_dpcs0_rdpcstx3_dispdec`-style `RDPCSTX3` block. The visible fields cover control/status, DPALT/DMCU access gating, PHY reset/power/loopback/lane controls, MPLLB PLL programming, PHY fuse/equalization values, DPALT reserved mirrors, byte order control, and PLL update override registers.
- Lines 2859-3670 define `dpcssys_dpcs0_rdpcstx4_dispdec`. `RDPCSTX4` repeats the same control, clock, interrupt, CR address/data, SRAM, scratch/spare, PHY control, fuse, DPALT, byte-order, and PLL-update override fields seen for `RDPCSTX3`, with the macro prefix changed to `RDPCSTX4`.
- Lines 3673-3806 define `dpcssys_dcio_dcio_dispdec` generic DCIO and UNIPHY routing fields: generic clock selectors, DCIO clock gates, reference-clock output selection, UNIPHY A-E channel inversion and xbar source selectors, write-command delay, pinstrap fields, intercept state, backlight frame-start selection, GSL/genlock/swaplock pad controls, and DCIO soft reset.
- Lines 3809-4742 define `dpcssys_dcio_dcio_chip_dispdec` chip-level GPIO and pad controls: generic GPIO A/EN/Y/MASK registers, DDC1-DDC5 and DDCVGA GPIO/AUX pad mode controls, GENLK and HPD GPIO controls, power-sequence GPIO controls, pad strength controls, AUX/I2C electrical tuning controls, RX enable and pull-up enable fields, and `AUXI2C_PAD_ALL_PWR_OK` status bits.
- Lines 4745-4768 start UNIPHY macro reserved register definitions. `DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED0` through `RESERVED57` are fully visible, and `DCIO_UNIPHY2_UNIPHY_MACRO_CNTL_RESERVED0` through the shift macro for `RESERVED6` are visible before the chunk ends.

## State

The state represented here is hardware register state, not software-owned variables:

- `RDPCSTX3` and `RDPCSTX4` state covers transmitter reset, FIFO enable/start, lane packing/bit ordering, clock gates, interrupt status/clear/masks, CR bus data/address windows, SRAM power state, PHY power-good/status bits, per-lane DP TX reset/disable/data/REQ/ACK state, lane polarity/termination/rate/width/detect-RX settings, PLL/MPLLB fractional-N and spread-spectrum programming, fuse/equalization fields, and DPALT access/blocking state.
- DCIO state covers generic clock muxing, reference clock output muxing, UNIPHY channel inversion and xbar routing, pinstrap-derived feature/status bits, intercept state for power sequencers and RDPCS TX display controllers, GSL/genlock/swaplock pad muxing, and soft reset bits for UNIPHY/DSYNC/PWRSEQ units.
- Chip GPIO state covers generic GPIO, DDC, VGA DDC, GENLK, SWAPLOCK, HPD, PWRSEQ, AUX, and I2C pad ownership/output/enable/input/mask/pull/power/electrical tuning bits.
- UNIPHY macro-control reserved registers are represented as full 32-bit fields. Their semantic state is intentionally opaque in this header.

## Dependencies

This header fragment depends on conventions established elsewhere in the AMDGPU register stack:

- Companion register-address headers provide the actual MMIO register offsets for names such as `RDPCSTX4_RDPCSTX_PHY_CNTL3`; this file only provides field masks and shifts.
- AMDGPU/DC register access helpers are expected to combine `*_MASK` and `*_SHIFT` values when reading or writing fields. This file does not define helper macros such as field set/get operations.
- The macro names depend on generated ASIC register naming conventions: `<register>__<field>__SHIFT` and `<register>__<field>_MASK`.
- Hardware programming sequences for DPCS, DPALT, PHY, DCIO, UNIPHY, DDC/AUX, HPD, and power sequencing are outside this chunk. This chunk only names the bit positions those sequences manipulate.
- The chunk is contiguous with earlier and later parts of the same oversized header. Earlier lines define previous RDPCSTX blocks and likely shared patterns; later lines continue UNIPHY2 and subsequent address blocks.

## Risks and Edge Cases

- The chunk begins mid-register-block at `RDPCSTX3_RDPCSTX_CNTL2`; the earlier `RDPCSTX3` control, clock, interrupt, CR, SRAM, scratch, and spare definitions are outside the range. Consumers need the whole header for a complete `RDPCSTX3` view.
- The chunk ends mid-register definition sequence after `DCIO_UNIPHY2_UNIPHY_MACRO_CNTL_RESERVED6__...__SHIFT`; the matching mask and later UNIPHY2 reserved registers are in the next chunk. A per-file report must not treat the UNIPHY2 block as complete from this slice alone.
- Multiple field names include `MASK_MASK` because the hardware field itself is named `..._MASK` and the generated suffix also appends `_MASK`. This is expected but can confuse scripts that assume only one `MASK` suffix.
- Many hardware fields imply side effects if written in the wrong order, especially reset, power, PLL, FIFO, interrupt clear, DPALT access-block, DDC/AUX pad mode, and HPD controls. The header does not encode sequencing, volatility, read-only status, write-one-to-clear behavior, or reserved-bit preservation requirements.
- Full-width reserved fields such as `DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED*__UNIPHY_MACRO_CNTL_RESERVED_MASK 0xFFFFFFFFL` expose all bits as a named field, but the safe programming policy for those registers is not visible here.
- RDPCSTX3 and RDPCSTX4 are near-identical. Manual edits or generated drift between the two blocks would be easy to miss; consumers should avoid hand-maintaining duplicated constants.
- Several fields have sparse/nonuniform bit placement, for example HPD A/Y bits and generic GPIO D-G bits. Code that assumes dense channel numbering from register names alone could use the wrong shift.

## Unresolved Cross-Chunk References

- The start of the `RDPCSTX3` block is in the previous chunk, including the address-block comment and earlier control/clock/interrupt/SRAM macros.
- The continuation of `DCIO_UNIPHY2_UNIPHY_MACRO_CNTL_RESERVED6` and the rest of the UNIPHY2 block are in the next chunk.
- Any companion address definitions for these field macros are outside this file fragment, likely in the corresponding `dpcs_4_2_0_offset.h` or similar generated ASIC register headers.
- The driver code that uses these masks for DPCS/DPALT/PHY/DCIO/GPIO programming is outside this chunk, so read/write direction, reset defaults, and required ordering remain unresolved.
- Other RDPCSTX instances outside this line range are needed to confirm whether the RDPCSTX3/RDPCSTX4 repetition is fully consistent across all transmitters.


### chunk_004d902b107b_0003 lines 4769-7228

# Chunk Research: chunk_004d902b107b_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`
Line range: 4769-7228

## Scope

This chunk is part of a generated AMD DPCS 4.2.0 register shift/mask header. It contains preprocessor constants only: no C functions, structs, enums, storage definitions, or runtime branches. The visible API surface is a large set of `#define` names that encode bit positions (`__SHIFT`) and bit masks (`_MASK`) for DPCS/DCIO register fields.

Within this slice there are 2090 visible `#define` entries across 362 visible register-name groups. The line range begins mid-register at `DCIO_UNIPHY2_UNIPHY_MACRO_CNTL_RESERVED6` and ends mid-register at `DPCSSYS_CR0_LANE0_DIG_RX_STAT_STAT_CTL2`.

## API Surface

The exported API is macro-only. Consumers are expected to combine these macros with matching register address macros from offset headers, especially `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h`, which defines names such as `regDCIO_UNIPHY3_UNIPHY_MACRO_CNTL_RESERVED0`, `ixDPCSSYS_CR0_SUP_DIG_REFCLK_OVRD_IN`, and `ixDPCSSYS_CR0_LANE0_DIG_RX_STAT_STAT_CTL2`.

Visible macro families:

- `DCIO_UNIPHY2_UNIPHY_MACRO_CNTL_RESERVED*`, `DCIO_UNIPHY3_UNIPHY_MACRO_CNTL_RESERVED*`, and `DCIO_UNIPHY4_UNIPHY_MACRO_CNTL_RESERVED*`: full-width `UNIPHY_MACRO_CNTL_RESERVED` fields for display decoder UNIPHY macro-control reserved registers. These are exposed as one `__SHIFT` and one `_MASK` per reserved register, with masks generally `0xFFFFFFFFL`.
- `DPCSSYS_CR0_SUP_DIG_*`: CR0 supervisor digital register fields for ID code, reference clock override, MPLLA/MPLLB divider and HDMI clocks, PLL overrides, spread-spectrum clocking, charge pump settings, ASIC input views, level/bandgap controls, MPLL power-control status, clock/reset timing, RTUNE configuration/status, and analog override/status outputs.
- `DPCSSYS_CR0_SUP_ANA_*`: CR0 supervisor analog register fields for prescaler, RTUNE, bandgap, MPLLA/MPLLB miscellaneous controls, overrides, ATB measurement selection, PLL control tuning, and reserved analog fields.
- `DPCSSYS_CR0_LANE0_DIG_*`: lane 0 digital register fields for ASIC lane/TX/RX overrides, TX power states/timing, DCC DAC access, TX clock alignment, LBERT test control, and RX statistic match/counter controls.

The naming convention is stable in this chunk:

- `REGISTER__FIELD__SHIFT` gives the low-bit position for `FIELD`.
- `REGISTER__FIELD_MASK` gives the already-shifted mask for `FIELD`.
- Most visible CR0 lane/supervisor registers are 16-bit field maps using masks inside `0x0000FFFFL`; the UNIPHY reserved masks are 32-bit.

## Register Groups And State

Lines 4769-4923 finish the `dpcssys_dcio_dcio_uniphy2_dispdec` reserved UNIPHY macro-control region that began before this chunk. The slice contains the mask for reserved register 6 and complete entries for reserved registers 7-57.

Lines 4925-5100 define `dpcssys_dcio_dcio_uniphy3_dispdec` reserved UNIPHY macro-control entries 0-57. Each entry exposes a full 32-bit reserved field, suggesting this chunk is preserving hardware/register layout rather than modeling named functional behavior.

Lines 5102-5277 define the parallel `dpcssys_dcio_dcio_uniphy4_dispdec` reserved UNIPHY macro-control entries 0-57 with the same single full-width reserved field shape.

Lines 5279-6626 define `dpcssys_cr0_rdpcstxcrind` supervisor fields. This is the densest section in the chunk and tracks the CR0 DPCS transmitter control/status state:

- Reference-clock and PLL override inputs: `REFCLK_OVRD_IN`, `MPLLA_*_OVRD_IN`, `MPLLB_*_OVRD_IN`, charge pump overrides, fractional-N values, HDMI/divider clock controls, and spread-spectrum peak/step fields.
- Digital supervisor override/ASIC views: `SUP_OVRD_IN`, `PRESCALER_OVRD_IN`, `SUP_OVRD_OUT`, `LVL_OVRD_IN`, `*_ASIC_IN`, `DIV_CLK_ASIC_IN`, `HDMI_CLK_ASIC_IN`, `BANDGAP_ASIC_IN`, charge pump ASIC inputs, and level ASIC inputs.
- Analog supervisor controls: `PRESCALER_CTRL`, `RTUNE_CTRL`, `BG1/BG2/BG3`, `SWITCH_PWR_MEAS`, MPLLA/MPLLB `MISC`, `OVRD`, `ATB`, `CTR`, and reserved fields.
- MPLL power-control state: duplicated MPLLA/MPLLB `MPLL_PWR_CTL_*` definitions expose override bits, FSM state, lane enables, PCLK/output/fbclk enables, calibration/reset/analog-enable/lock status, DAC range/output, lock/stable/power timing, and calibration override bits.
- RTUNE and clock/reset state: `CLK_RST_BG_PWRUP_TIME_*`, `CLK_RST_REF_PWRUP_TIME_0`, `CLK_RST_REF_VPHUD`, `RTUNE_CONFIG`, `RTUNE_STAT`, RX/TX set values, RX/TX status, RTUNE counters, and TX calibration code.
- Analog override outputs: `ANA_MPLLA_OVRD_OUT_*`, `ANA_MPLLB_OVRD_OUT_*`, `ANA_RTUNE_OVRD_OUT`, `ANA_STAT`, `ANA_BG_OVRD_OUT`, and PMIX override outputs.

Lines 6627-7228 move into CR0 lane 0 digital state:

- `ASIC_LANE_OVRD_IN`, `ASIC_TX_OVRD_IN_*`, `ASIC_TX_OVRD_OUT`, `ASIC_RX_OVRD_OUT_0`, `ASIC_LANE_ASIC_IN`, `ASIC_TX_ASIC_IN_*`, `ASIC_TX_ASIC_OUT`, and `ASIC_RX_ASIC_OUT_0` expose lane/TX/RX override and observed ASIC state fields.
- `TX_PWRCTL_TX_PSTATE_P0`, `P0S`, `P1`, and `P2` define per-power-state transmitter settings such as equalization/pre-emphasis-related fields, enable bits, and reserved high bits.
- `TX_PWRCTL_TX_PWRUP_TIME_*` define timing fields for TX power-up, stable, and related sequencing.
- `TX_PWRCTL_DCC_*` provides CR-bank and DAC access fields, including DAC control, range, selection, acknowledgement, and address.
- `TX_CLK_ALIGN_TX_CTL_0` and `TX_LBERT_CTL` expose TX alignment and LBERT test controls.
- `RX_STAT_*` fields expose RX statistic load value, data mask, match controls for CR1A/CR1B patterns, statistic control, sample count, counters 0-6, calibration compare clock control, and the start of `STAT_CTL2`.

## Control Flow

There is no executable control flow in this chunk. The only ordering is declaration order:

1. Complete or continue register groups under an address block comment.
2. Emit all `__SHIFT` macros for a register.
3. Emit all corresponding `_MASK` macros for the same register.
4. Move to the next register comment or address block comment.

Runtime read/modify/write behavior is external to this header. Callers must use the masks and shifts with register access helpers elsewhere in the AMD DRM driver.

## Dependencies

Direct dependencies visible from this chunk are naming and register-layout dependencies rather than include dependencies:

- Address definitions are external. This chunk provides field metadata but not register offsets; matching `dpcs_4_2_0_offset.h` entries are required to address registers.
- Field semantics depend on AMD DPCS hardware definitions. Many names encode hardware state directly (`MPLL_LOCK`, `FSM_STATE`, `RTUNE_DONE`, `TX_CAL_CODE`, `STAT_CNT_*`) but this header does not define valid values, units, timing scales, or side effects.
- The header likely depends on the enclosing include guard and generator conventions outside this chunk. Neither the file prologue nor epilogue is visible here.
- Similar macro names appear in other ASIC version headers such as `dpcs_3_1_4_sh_mask.h`, `dpcs_4_2_2_sh_mask.h`, and `dpcs_4_2_3_sh_mask.h`. Cross-version consumers must include the ASIC-matched header because bit positions can differ; for example this chunk's `DPCSSYS_CR0_SUP_DIG_REFCLK_OVRD_IN` uses a wider `REF_CLK_RANGE` placement than older visible matches in `dpcs_3_1_4_sh_mask.h`.

## Risks

- Boundary risk: line 4769 is only the `_MASK` half of `DCIO_UNIPHY2_UNIPHY_MACRO_CNTL_RESERVED6`; its `__SHIFT` half is on line 4768 outside this chunk. Any chunk-only parser that expects paired shift/mask definitions will see an incomplete first register group.
- Boundary risk: line 7228 stops before `DPCSSYS_CR0_LANE0_DIG_RX_STAT_STAT_CTL2__RESERVED_15_3_MASK` on line 7229. The final visible register group is incomplete in this chunk.
- Generated-header drift risk: these macros must remain synchronized with the paired offset header and hardware register spec. A typo in a mask or shift compiles cleanly but can corrupt hardware programming at runtime.
- Reserved-bit risk: many macros expose `RESERVED_*` masks. Callers should avoid setting reserved bits unless the hardware programming sequence explicitly requires preserving or writing them.
- Width risk: most CR0 masks are written as `0x0000....L`, while UNIPHY reserved masks are `0xFFFFFFFFL`. Consumers that assume 16-bit fields throughout this area can mishandle the UNIPHY reserved registers.
- Variant risk: repeated MPLLA/MPLLB and PSTATE register patterns invite copy/paste mistakes in downstream code. The names are similar but not interchangeable.
- Semantic risk: this chunk provides bit positions but not value enumerations. Fields such as `FSM_STATE`, `TX_DATA_RATE`, `RTUNE_*`, `DTB_SEL`, and power/timer counters need external documentation or driver context for valid values.

## Unresolved Cross-Chunk References

- Previous chunk: the `dpcssys_dcio_dcio_uniphy2_dispdec` address block starts before line 4769, and this chunk begins with the mask for `DCIO_UNIPHY2_UNIPHY_MACRO_CNTL_RESERVED6` whose shift macro is outside this range.
- Next chunk: `DPCSSYS_CR0_LANE0_DIG_RX_STAT_STAT_CTL2` continues after line 7228 with its reserved-field mask, followed by additional lane 0 digital/analog register fields.
- Whole-file context: the include guard, generation metadata, and any file-level comments are outside this slice.
- Integration context: register access call sites are outside this header. This chunk alone cannot show which fields are read-only status, write-only override, self-clearing, or timing-sensitive.


### chunk_c8775bba1f5d_0004 lines 7229-9587

# Chunk Research: chunk_c8775bba1f5d_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`
Line range: 7229-9587

## Scope

This chunk is a slice of the generated AMD DPCS 4.2.0 shift/mask header. It contains only preprocessor constants for hardware register bitfields: every visible field is exposed as a `*_SHIFT` macro and a matching `*_MASK` macro. There are no functions, types, variables, conditionals, loops, inline helpers, or direct MMIO accesses in this range.

The slice contains 2,140 `#define` lines. It starts mid-register with the final mask for `DPCSSYS_CR0_LANE0_DIG_RX_STAT_STAT_CTL2`, continues through the end of lane0 TX analog field definitions, covers a large lane1 digital/analog register-field sequence, and ends mid-register at the shift definitions for `DPCSSYS_CR0_LANE1_ANA_RX_CLK_2`.

## API Surface

The API exposed by this chunk is the macro namespace used by AMDGPU display/link code and generated register access helpers to construct and decode 16-bit DPCS register values. The main convention is:

- `DPCSSYS_CR0_LANE*_...__FIELD__SHIFT` gives the field's bit offset.
- `DPCSSYS_CR0_LANE*_...__FIELD_MASK` gives the pre-shifted bit mask.
- Register blocks are identified by generated `//DPCSSYS_...` comments immediately before their fields.
- Most masks fit in `0x0000FFFFL`, showing these DPCS register fields are modeled as 16-bit register lanes inside wider C constants.

Visible macro families include:

- Tail of lane0 RX statistics: `DPCSSYS_CR0_LANE0_DIG_RX_STAT_STAT_CTL2` and `STAT_STOP` expose sample-count disable, delay-selection, and stop-control bits.
- Lane0 digital analog TX override/status fields: `DIG_ANA_TX_OVRD_OUT`, TX term-code override, term-code clock override, six TX equalization override registers, analog status, DCC DAC override registers, and `DIG_ANA_TX_OVRD_OUT_2`.
- Lane0 raw analog TX fields: `ANA_TX_OVRD_MEAS`, `ANA_TX_PWR_OVRD`, `ANA_TX_ALT_BUS`, `ANA_TX_ATB1`, `ANA_TX_ATB2`, `ANA_TX_DCC_DAC`, `ANA_TX_DCC_CTRL1`, `ANA_TX_TERM_CODE`, `ANA_TX_TERM_CODE_CTRL`, `ANA_TX_OVRD_CLK`, `ANA_TX_MISC1`, `ANA_TX_MISC2`, `ANA_TX_MISC3`, and reserved analog TX registers 2-4.
- Lane1 digital ASIC override/input/output fields: lane loopback/AC-JTAG control, TX override inputs 0-5, TX override outputs 0-1, RX override inputs 0-6, RX equalization override inputs, lane ASIC inputs, TX/RX ASIC inputs and outputs, RX CDR/VCO ASIC inputs, and OCLA clock/data enables.
- Lane1 digital TX power-control fields: TX P-states `P0`, `P0S`, `P1`, `P2`, TX power-up timing registers 0-5, DCC bank address/data, DCC DAC control/range/select/ack/address, TX clock alignment, and TX LBERT control.
- Lane1 digital RX power/calibration fields: RX P-states `P0`, `P0S`, `P1`, `P2`, RX power-up timing registers, VCO calibration controls/timers/status, XAUI common mask, RX LBERT control/error, CDR controls/status, and DPLL frequency/bounds.
- Lane1 digital RX adaptation/statistics fields: adaptation configuration 0-9, adaptation reset, ATT/VGA/CTLE/DFE status, DFE data/error DAC offsets, slicer controls, DAC control selectors, adaptation CR bank address/data, RX statistic load/match/control/count registers, and statistic stop.
- Lane1 MPHY RX fields: PWM polarity, low-speed termination control, and analog PWM clock stable count.
- Lane1 digital analog TX/RX override fields: analog TX override/term/equalization fields, RX control/power/VCO/calibration/DAC/AFE/scope/slicer/IQ/signal-change fields, analog status 0-1, RX term-code override, MPHY override, signal detect override, TX DCC DAC override, and TX override 2.
- Lane1 raw analog TX and start of RX fields: analog TX measurement/power/ATB/DCC/term/misc/reserved registers and the beginning of `ANA_RX_CLK_1` and `ANA_RX_CLK_2`.

## Control Flow

There is no runtime control flow. The only ordering is generated declaration order, which mirrors the hardware register layout and lane organization.

The logical progression is:

1. Finish lane0 RX statistic fields from the previous chunk.
2. Define lane0 digital analog TX control/status and raw analog TX fields.
3. Switch to lane1, beginning with digital ASIC lane/TX/RX override and actual input/output state fields.
4. Define lane1 TX and RX power-management, calibration, CDR, DPLL, adaptation, statistic, MPHY, and analog override field macros.
5. Enter lane1 raw analog TX fields and stop in the first lane1 raw analog RX clock register group.

Consumers decide all runtime behavior by combining these constants with register reads, writes, and read-modify-write helpers elsewhere. This chunk does not encode whether a field is read-only, write-only, sticky, self-clearing, or sequencing-sensitive beyond names such as `ACK`, `STATUS`, `SELF_CLEAR_DISABLE`, `OVRD_EN`, and `*_CLK`.

## State Model

This header models hardware state as compile-time constants, not as software storage.

Lane0 state visible here is concentrated around TX analog control:

- TX enable/reset/clock/data/refgen/serial state is represented by fields such as `TX_ANA_DATA_EN`, `TX_ANA_REFGEN_EN`, `TX_ANA_CLK_EN`, `TX_ANA_WORD_CLK_EN`, `TX_ANA_RESET`, `TX_ANA_SERIAL_EN`, `TX_DIV4_EN`, `TX_RXDET_EN`, and `TX_OVRD_EN`.
- TX electrical tuning is represented through term-code, driver-source, equalization pull-enable/pull-direction, pre/post cursor, EQ mux selection, DCC calibration range/control/select/clock-comparator fields, and vreg/peaking/slew/misc analog TX fields.
- TX observation and measurement use analog status, ATB selection, calibration mux/comp, VCM hold, pull-up/down, and reserved/NC fields.

Lane1 state is much broader:

- Digital ASIC override state includes request/ack handshakes, power states, rate/width, data enable, PLL selection, reset, disable, beacon, inversion, loopback, lane-master/repeater state, and cross-lane clock/shift acknowledgements.
- TX state includes P-state definitions for analog refgen, VCM hold, clocks, reset, serial enable, digital clock, data enable, RX detect permission, VBOOST allowance, and DCC calibration enable. Timing fields encode power-up delays and skip/fast controls.
- RX state includes P-state power controls, AFE/DFE/deserializer/CDR controls, RX rate/width, adaptation enables, termination, VCO calibration load values, VCO status, CDR status, DPLL frequency, and DPLL bounds.
- RX adaptation state includes configuration fields for VGA/CTLE/DFE loops, lock/hold/reset controls, DAC selector mappings, slicer levels, tap statuses, offset DACs, and error levels.
- RX statistic state includes sample-count control, pattern/mask split fields for CR1A/CR1B, statistic counter enables/count values, pause/clock/valid controls, load/start/stop controls, and calibration-comparator clock controls.
- Analog RX/TX state includes power, VCO tuning, calibration, AFE attenuation/VGA/CTLE, scope data, slicer controls, IQ phase/sense, signal change enables, term-code overrides, MPHY override, and signal detect threshold/filter/enable controls.

Several fields span multiple registers by name and must be assembled with care. Examples include lane1 `RX_REF_LD_VAL_5_0` plus `RX_REF_LD_VAL_6`, `TX_VCM_HOLD_TIME_14_0` plus `TX_VCM_HOLD_TIME_17_15`, `TX_VBOOST_DIS_TIME_12_0` plus `TX_VBOOST_DIS_TIME_13`, split CR1A/CR1B pattern and mask fields, TX equalization leg pull enable/direction fields split across `_0`-`_5`, and analog TX term code split across `term_code_reg_70` and `term_code_reg_98`.

## Dependencies

This chunk depends on the generated AMD register-header ecosystem:

- Offset/address macros for the same DPCS 4.2.0 registers must exist in companion offset headers. These shift/mask constants are useful only when paired with the correct register offsets.
- Driver code normally uses AMD register helpers/macros to apply `SHIFT` and `MASK` constants during read-modify-write operations. The constants here do not enforce mask application by themselves.
- Field names are part of the source contract for generated register tables and hand-written display PHY programming code. Renaming a macro breaks consumers even when the numeric value is unchanged.
- The lane suffix is semantically important. Lane1 macros are not interchangeable with lane0 macros unless calling code explicitly parameterizes the lane/register instance.
- The digital override fields depend on hardware handshake semantics outside this header: `REQ`, `ACK`, `VALID`, `*_OVRD_EN`, `*_SELF_CLEAR_DISABLE`, `*_START`, `*_DONE`, and clock strobe fields likely require ordered register programming by the consumer.
- Raw analog fields and digital analog override fields appear to describe related hardware signals from different control paths. For example, digital TX override fields map to analog TX clock/data/refgen/reset/serial/DCC controls also visible in raw analog TX registers.

## Risks

- The requested line range starts in the middle of `DPCSSYS_CR0_LANE0_DIG_RX_STAT_STAT_CTL2`. Only `RESERVED_15_3_MASK` is present in this chunk; the matching comment and non-reserved shift/mask definitions are in the previous chunk.
- The requested line range ends in the middle of `DPCSSYS_CR0_LANE1_ANA_RX_CLK_2`. The mask definitions for `iq_phase_adjust_reg`, `ovrd_iq_phase_adjust`, `rx_loopback_clk_reg`, `ovrd_rx_loopback_clk`, and `RESERVED_15_8` are outside this chunk.
- The generated names include reserved and `NC*` fields. These should not be treated as stable functional fields unless the hardware specification or existing driver code explicitly uses them.
- Many field groups are mechanically repeated across lanes and P-states. A lane suffix, P-state suffix, or split-field suffix error can compile cleanly while programming the wrong hardware bits.
- Some macros expose low-level PHY controls such as resets, PLL/clock enables, CDR/VCO tuning, DCC calibration, termination, signal-detect thresholds, and equalization. Incorrect sequencing or stale masks in consumers can cause link bring-up failures or unstable training without any compile-time signal.
- Handshake-like fields such as DCC DAC `REQ`/`ACK`, statistic `START`/`STOP`/`DONE`, VCO calibration enables/status, and self-clearing clock strobes require behavior from adjacent driver code. This chunk cannot prove polling, delays, or clear/write-one semantics.
- Split fields are easy to misuse because each piece has an independent mask and shift. Consumers must reconstruct the full logical value with the correct bit order and width.
- Mask constants use `L` suffixes and 16-bit-looking values. If consumers assume 32-bit field width or combine masks without narrowing to the actual register access width, reserved high bits could be mishandled elsewhere.

## Unresolved Cross-Chunk References

- Previous chunk: full definition of `DPCSSYS_CR0_LANE0_DIG_RX_STAT_STAT_CTL2`, including its comment and fields before `RESERVED_15_3_MASK`.
- Previous chunks: earlier lane0 digital ASIC, TX/RX power-control, RX calibration, RX adaptation, RX statistic, MPHY, and analog RX definitions needed to compare lane0 with the lane1 sequence in this chunk.
- Next chunk: completion of `DPCSSYS_CR0_LANE1_ANA_RX_CLK_2` masks and continuation into later lane1 analog RX registers.
- Other generated headers: companion DPCS 4.2.0 register offset headers that bind these field macros to actual register addresses.
- Driver users: source files that program DPCS lanes must be checked to resolve actual read/write direction, polling requirements, reset timing, and whether reserved/NC fields are intentionally preserved.


### chunk_55a2b738611d_0005 lines 9588-11946

# Chunk Research: chunk_55a2b738611d_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`
Line range: 9588-11946

## Scope

This chunk is a generated-style slice of the AMD DPCS 4.2.0 register shift/mask header. It contains only preprocessor constants for register bitfield shifts and masks; there are no functions, structs, enums, executable statements, storage objects, or preprocessor conditionals in the requested range.

The range contains 2,141 `#define` lines grouped by 218 `//DPCSSYS...` register comments. The visible definitions mostly cover DPCSSYS CR0 lane 2, with a small boundary tail from lane 1 at the start and the first lane 3 register at the end.

## APIs And Data Defined

The exported API is the macro naming convention:

- `DPCSSYS_CR0_<REGISTER>__<FIELD>__SHIFT`: bit position for a register field.
- `DPCSSYS_CR0_<REGISTER>__<FIELD>_MASK`: mask for the same register field.

Major visible register families:

- Lane 1 analog RX tail: the chunk begins with masks for `DPCSSYS_CR0_LANE1_ANA_RX_CLK_2`, then defines lane 1 RX CDR/deserializer, slicer control, RX power controls, signal-quality controls, calibration muxes, ATB/regref measurement fields, ATB force fields, and a reserved RX register.
- Lane 2 digital ASIC override and observation fields: `LANE_OVRD_IN`, TX/RX override inputs and outputs, TX/RX ASIC input/output mirrors, EQ override inputs, CDR/VCO ASIC inputs, lane-master/shift/repeater control, OCLA, and related handshake/status fields.
- Lane 2 TX digital power and training support: TX P-state programming for P0/P0S/P1/P2, TX power-up timing fields, TX DCC CR bank access, DAC controls/range/select/ack/address, TX clock alignment, and TX LBERT controls.
- Lane 2 RX digital power, calibration, and clock-data recovery: RX P-state fields for P0/P0S/P1/P2, RX power-up timing, VCO calibration controls/timing/status, XAUI comma mask, RX LBERT status, CDR controls, DPLL frequency and bounds.
- Lane 2 RX adaptation and statistics: ADPT configuration registers 0-9, adaptation reset masks, ATT/VGA/CTLE/DFE tap status masks, DFE data/error VDAC offsets, slicer controls, DAC control selects, CR bank access, stat pattern matching, sample/stat counters 0-6, calibration compare clock control, and statistic stop control.
- Lane 2 MPHY and digital-to-analog override outputs: MPHY RX PWM/termination/stable-count controls; digital ANA TX/RX override outputs for TX clocks, termination, equalization, RX control/power/VCO/calibration, AFE, scope, slicer, IQ phase, DAC update, status, RX termination, MPHY, signal detect, TX DCC DAC, and TX fast-start/loopback/ACJTAG.
- Lane 2 analog TX/RX controls: analog TX override measurement, power override, alternate bus, ATB measurements, DCC DAC controls, termination code/control, clock overrides, TX misc/reserved fields, RX clocks, CDR/deserializer, slicer, RX power, signal-quality, calibration, ATB/regref measurement, ATB force, and a reserved RX register.
- Lane 3 boundary start: the last visible group defines `DPCSSYS_CR0_LANE3_DIG_ASIC_LANE_OVRD_IN` shifts and masks only.

The values are literal bit positions and masks, commonly 16-bit-wide register masks with reserved high bits represented explicitly as `RESERVED_*` or `NC*` fields.

## Control Flow

There is no runtime control flow. The only ordering is the generated register-map order:

1. Finish the lane 1 analog RX register block already opened before this chunk.
2. Define the main lane 2 digital ASIC, TX power, RX power, VCO, CDR, adaptation, statistics, MPHY, and digital-to-analog bridge field metadata.
3. Define the lane 2 analog TX and RX field metadata.
4. Start the lane 3 digital ASIC block.

Any real sequencing, polling, delay, or lock ordering is in consumer driver code. This header only supplies constants used by register helper macros and MMIO/indirect-register accessors.

## State And Data Effects

This chunk has no direct side effects. It does not read or write hardware, allocate memory, mutate driver state, or perform synchronization.

The constants indirectly affect hardware programming when included by AMDGPU display code. If a consumer uses a `_SHIFT`/`_MASK` pair from this chunk with the corresponding DPCS offset macro, it can encode or decode fields controlling lane 2 link bring-up, TX/RX power state, analog enable/reset state, CDR and DPLL behavior, VCO calibration, signal detect thresholds, equalization/adaptation coefficients, test/error counters, and analog test-bus measurement routing.

The visible fields include both control fields and status fields. Examples include enable/override/reset fields such as `*_OVRD_EN`, `*_RESET`, `*_CLK_EN`, `*_DATA_EN`, `*_PSTATE`, and `*_RATE`, plus status/readback fields such as `*_ACK`, `*_VALID`, `*_CAL_DONE`, `*_FSM_STATE`, `*_ADPT_CODE`, and statistic counters.

## Dependencies

Visible and inferred dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h` provides matching `ixDPCSSYS...` register-address macros. This chunk supplies only bit layouts, not register offsets.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c` includes both `dpcs_4_2_0_offset.h` and this `dpcs_4_2_0_sh_mask.h`, making DCN 3.1 resource/register table code a direct in-tree consumer.
- AMD display register helper infrastructure depends on the generated `_SHIFT` and `_MASK` naming convention to compose fields safely through macros such as set/get field helpers.
- Hardware register database generation is an external dependency. The file structure and repeated lane patterns indicate generated metadata; local code alone does not prove each field value matches silicon documentation.
- These field macros are meaningful only with the DPCS 4.2.0 register map and compatible ASIC/IP versions. Neighboring files such as `dpcs_4_2_2_sh_mask.h`, `dpcs_4_2_3_sh_mask.h`, and older DPCS headers expose similar names for other hardware revisions.

## Risks And Invariants

- Boundary risk: line 9588 starts inside `DPCSSYS_CR0_LANE1_ANA_RX_CLK_2`. The corresponding `_SHIFT` definitions and comment start before this chunk, so this range is not self-contained for that register.
- Boundary risk: line 11946 ends after `DPCSSYS_CR0_LANE3_DIG_ASIC_LANE_OVRD_IN`. The following lane 3 TX override block starts at line 11947, so the lane 3 section is only a one-register prefix in this chunk.
- Each logical field normally has a `_SHIFT` macro paired with a `_MASK` macro. Consumers assume the pair describes the same bit range. Any mismatch can corrupt neighboring fields during read-modify-write operations.
- Reserved and `NC` fields are explicitly masked. Consumer code should not treat those fields as programmable behavior unless hardware documentation says otherwise.
- The chunk is heavily repetitive across lane families. Generation or copy/paste errors are hard to spot because lane 1, lane 2, and lane 3 blocks differ mainly by lane number while many field names and masks repeat.
- Lane 2 controls are hardware-critical. Incorrect masks can affect link training, CDR lock, VCO calibration, TX/RX power sequencing, DFE/CTLE adaptation, signal detect, loopback, test-bus selection, and analog calibration.
- Some masks span non-byte-aligned or split logical fields, such as values split across multiple registers or low/high bit groups. Consumers must combine only fields documented to be combined.
- Macro names live in the global preprocessor namespace after inclusion. Including incompatible DPCS revision headers in the same translation unit could cause duplicate definitions or silently select the wrong layout.

## Unresolved Cross-Chunk References

- The file header, include guard, address-block comments, and earlier CR0/CR1/lane 0/lane 1 register groups are before this chunk.
- The `DPCSSYS_CR0_LANE1_ANA_RX_CLK_2` `_SHIFT` definitions immediately precede line 9588, while its `_MASK` definitions begin this chunk.
- Full lane 1 context for the analog RX tail, including corresponding TX and earlier RX fields, is outside this chunk.
- The lane 3 digital ASIC block continues after this chunk with `DPCSSYS_CR0_LANE3_DIG_ASIC_TX_OVRD_IN_0` and later lane 3 digital/analog definitions.
- The final `#endif` and any later file-level structure are outside the requested range.
- Semantics for legal field values, reset defaults, write-one-to-clear behavior, timing constraints, and required hardware programming sequences are not encoded in this header slice and must be resolved from consumer code or hardware documentation.


### chunk_0ef4159e183a_0006 lines 11947-14324

# Chunk Research: chunk_0ef4159e183a_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`
Line range: 11947-14324

## Scope

This chunk is a generated AMD DPCS 4.2.0 shift/mask header slice. It contains preprocessor constants for hardware register bit fields, not executable C. The visible API is a sequence of `#define` macros whose names encode the DPCS block, register, field name, and whether the value is a `__SHIFT` or `_MASK` constant.

The range starts cleanly at the `DPCSSYS_CR0_LANE3_DIG_ASIC_TX_OVRD_IN_0` register block. It ends inside `DPCSSYS_CR0_RAWLANE0_DIG_PCS_XF_ATE_TX_OVRD_IN_1`: the shift macros and the first six masks for that register are visible, but the remaining masks continue after line 14324.

## APIs And Data Defined

- Defines 2,123 macros in this range: 1,065 `__SHIFT` macros and 1,058 `_MASK` macros. The shift/mask count differs because the chunk ends before all masks for `DPCSSYS_CR0_RAWLANE0_DIG_PCS_XF_ATE_TX_OVRD_IN_1` are included.
- Covers 255 visible register comment sections: 84 `DPCSSYS_CR0_LANE3` sections, 52 `DPCSSYS_CR0_RAWCMN` sections, and 119 `DPCSSYS_CR0_RAWLANE0` sections.
- Defines lane 3 ASIC digital interface fields for TX override inputs, TX override outputs, RX override outputs, lane loopback inputs, TX ASIC inputs/outputs, and RX ASIC outputs. Fields include request, power state, rate, width, MPLL selection, data enable, reset, clock-ready, detect-RX request, invert, low-power detect, HDMI/MPHY mode, TX cursor values, async controls, VREG bypass, ACK/status, and serial/parallel loopback controls.
- Defines lane 3 TX power-control and calibration support fields. These include `TX_PSTATE_P0`, `P0S`, `P1`, and `P2` controls, TX power-up timing registers, DCC CR bank address/data, DCC DAC control/range/selection/ack/address, TX clock-alignment control, and LBERT enable/mode fields.
- Defines lane 3 RX statistic and matcher fields. These include data masks, match controls, statistic controls, sample/count registers, calibration-comparator clock control, additional match/stat controls, and statistic stop control.
- Defines lane 3 digital-to-analog and analog TX fields. These cover digital analog TX override outputs, TX termination-code overrides, EQ override outputs, analog status, DCC DAC override outputs, measurement overrides, TX power overrides, alternate bus/ATB controls, DCC DAC/control registers, termination-code controls, override clock controls, and TX miscellaneous/reserved fields.
- Defines RAW common (`RAWCMN`) fields for common digital control, MPLLA/MPLLB override inputs, bandwidth and spread-spectrum override controls, lane FSM extended operation, common control 1, MPLL state control, TX calibration code, SRAM init done, OCLA, supervisor analog override, PCS/FW ID codes, AON common RX/TXDN/TXUP RTUNE values for indexes 0-7, SRAM bitline config, power-gate/supervisor/resource overrides, VREF stats, reference-range override, and miscellaneous configuration.
- Defines RAW lane 0 PCS transfer fields for TX/RX override inputs, PCS inputs/outputs, RX adaptation acknowledgements and figure-of-merit, directed TX pre/main/post cursor values, lane number, ATE override inputs, RX EQ delta/IQ overrides, TX/RX termination controls, RX phase-2 calibration, and ATE RX/TX override controls.
- Defines RAW lane 0 FSM fields for override control, memory/status monitors, fast-path RX startup/adaptation/AFE/DFE/bypass/reference/IQ calibration timing, fast supervisor and TX common-mode/RXDET timing, RX power-up/VCO wait/VCO calibration, common-calibration MPLL status, continuous calibration/adaptation timing, aggregate fast flags, CR lock, TX DCC flags/status, OCLA, TX EQ update flags, RCAL status, and RX IQ phase offset.
- Defines RAW lane 0 interrupt-control fields for RX reset/request/rate/pstate/adaptation IRQs, corresponding clear registers, IRQ mask registers, lane transceiver mode IRQs, RX phase-2 calibration IRQs, lane loopback IRQs, DCC on-demand IRQ, and TX reset/request IRQs plus clears.
- Defines RAW lane 0 PMA transfer fields for lane override in/out, supervisor override/PMA inputs, TX/RX PMA override and PMA input fields, lane RTUNE control, MPHY override in/out, and RX adaptation override output.
- Defines RAW lane 0 TX/RX control fields for TX FSM control, TX clock control, TX DCC continuous status, TX/RX OCLA, RX FSM control, RX loss-of-signal mask control, RX data-enable override control, off-cancel/adapt continuous status, and UPCS OCLA controls.

## Control Flow

There is no runtime control flow in this chunk. The header contributes compile-time constants that are consumed by AMDGPU display/DPCS register access code.

The implicit runtime flow is external:

1. Driver code selects the DPCS 4.2.0 register table for an ASIC/display PHY instance.
2. Companion address macros identify a target MMIO register.
3. Register helper macros use these `__SHIFT` and `_MASK` values to pack field values into writes or extract fields from reads.
4. Hardware responds by changing lane TX/RX state, common PLL state, analog/PMA tuning, calibration state, interrupt state, or diagnostic/status outputs.

Because this file only contains constants, the ordering of the blocks here is organizational rather than an executable sequence.

## State And Data Effects

- This chunk declares no storage, functions, structs, or enums, and it mutates no C state directly.
- The constants indirectly affect MMIO state when included by driver code. Incorrect masks or shifts would route field values into wrong hardware bits while still compiling normally.
- Many fields are override/value pairs, usually following the pattern `<FIELD>` plus `<FIELD>_OVRD_EN` or `<FIELD>_OVRD_VAL` plus `<FIELD>_OVRD_EN`. Runtime callers must set the enable bit consistently with the intended override value.
- Several blocks expose status/ack/clear semantics by name, including TX/RX ACK, detect-RX result, RX adaptation status, DCC DAC ACK, IRQ clear bits, calibration status, and continuous calibration/adaptation status. Consumers must preserve hardware-specific read/clear/write-one semantics defined outside this header.
- Repeated timing/count fields are width-sensitive. Examples include power-up timing, RX statistic counters, fast FSM timing controls, IRQ masks, LOS mask counts, and data-enable override counters.
- Lane-instance naming is significant. `LANE3` fields are for lane 3, while `RAWLANE0` fields target raw lane 0 and are not interchangeable even when field layouts look similar.

## Dependencies

- Depends on companion DPCS 4.2.0 register address headers that provide offsets for the register names shown in the comments.
- Depends on AMDGPU/DC register access helpers that combine offsets, masks, and shifts, such as generated `REG_SET`, `REG_UPDATE`, `REG_GET`, or equivalent call-site macros.
- Depends on the generated AMD hardware register database. This file does not encode legal enum values, reset values, access permissions, or side effects.
- Depends on the naming convention `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`; consumers rely on those generated names matching address/register lists and field programming tables.
- Cross-file users must understand the DPCS domains represented here: ASIC lane interfaces, TX power/calibration, RX statistic capture, analog TX controls, common MPLL/AON controls, PCS/PMA transfer interfaces, FSM timing/status, and lane interrupt controls.

## Risks And Invariants

- Manual edits are high risk. These macros are hardware ABI data, and most mistakes compile cleanly while causing silent MMIO misprogramming.
- Each complete field should have a matching `__SHIFT` and `_MASK`. The visible range intentionally violates this only at the chunk boundary for the partially included `DPCSSYS_CR0_RAWLANE0_DIG_PCS_XF_ATE_TX_OVRD_IN_1` block.
- Reserved masks must remain reserved. Using `RESERVED_*` fields in normal programming can set undocumented hardware bits.
- Override enable bits must not be confused with override values. A value mask without its corresponding enable may have no effect; an enable bit with a stale value may force unintended PHY behavior.
- Analog, PMA, MPLL, DCC, RTUNE, VBOOST, IBOOST, termination, and EQ fields are electrically sensitive. Bad values can destabilize link bring-up, calibration, or signal integrity.
- IRQ clear and mask fields are behaviorally sensitive. Writing the wrong clear/mask bit can drop lane events or leave interrupt sources asserted.
- Counter/timing fields use fixed masks that imply limited bit widths. Callers must clamp or validate values before packing them into these fields.
- Repetition across lane/common/raw-lane blocks should stay generator-synchronized unless the hardware database intentionally diverges layouts.

## Unresolved Cross-Chunk References

- Lines before 11947 contain the preceding `DPCSSYS_CR0_LANE3_DIG_ASIC_LANE_OVRD_IN` block; this chunk starts after that block's masks and does not describe its shift fields.
- Lines after 14324 contain the remaining masks for `DPCSSYS_CR0_RAWLANE0_DIG_PCS_XF_ATE_TX_OVRD_IN_1`, including `TX_BEACON_EN_OVR_VAL`, `TX_BEACON_EN_OVR_EN`, lane TX-to-RX serial loopback override fields, TX async data override fields, and the reserved bit mask. The next block, `DPCSSYS_CR0_RAWLANE0_DIG_PCS_XF_MASTER_MPLL_LOOP`, also starts after this range.
- Companion register offset definitions are outside this chunk, so this report cannot map these field names to concrete MMIO addresses.
- Driver call sites are outside this chunk, so exact programming sequences for lane power states, PLL selection, DCC calibration, AON tuning, PCS/PMA override handshakes, FSM timing, and IRQ handling remain cross-file references.
- Legal enumerations and reset/default values for fields such as `PSTATE`, `RATE`, `WIDTH`, MPLL selection, EQ/cursor settings, RTUNE values, VBOOST/IBOOST levels, IRQ modes, and calibration modes are not defined here and must be resolved from hardware documentation or higher-level driver tables.


### chunk_7e71aa8bacad_0007 lines 14325-16701

# Chunk Research: chunk_7e71aa8bacad_0007

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`
Line range: 14325-16701

## Scope

This chunk is a generated DPCS 4.2.0 register shift/mask header slice for `DPCSSYS_CR0_RAWLANE*` blocks. It contains 2,114 `#define` constants: 1,059 `_SHIFT` constants and 1,055 `_MASK` constants across 264 visible register-name prefixes.

There are no callable C functions, structs, or runtime branches in this range. The practical API is the macro namespace used by AMD display register helpers to bind hardware register fields into mask/shift tables. Register offsets are not defined here; these macros must be paired with DPCS offset headers and the generated register-access layer.

The line range starts in the middle of `DPCSSYS_CR0_RAWLANE0_DIG_PCS_XF_ATE_TX_OVRD_IN_1` mask definitions and ends in the middle of `DPCSSYS_CR0_RAWLANE3_DIG_PCS_XF_RX_OVRD_IN_1` shift definitions. Complete per-register analysis for those two boundary registers requires adjacent chunks.

## APIs and Macro Families

### PCS XF lane control and status

The first and last portions of the chunk cover `DIG_PCS_XF` fields for raw lanes:

- Lane 0 tail macros define remaining ATE TX override input bits for beacon enable, lane TX-to-RX serial loopback, async TX data override, then complete `MASTER_MPLL_LOOP`, `ATE_RX_OVRD_IN_1`, `ATE_RX_OVRD_IN_2`, `ATE_RX_OVRD_IN_3`, `RX_OVRD_OUT_2`, and `TX_OVRD_IN_2`.
- Lane 1 and lane 2 each have a full repeated PCS block: TX override input, TX PCS input/output, RX override input, RX PCS input, RX override/status output, RX adapt acknowledgement/FOM, TX pre/main/post direction fields, lane number, reserved fields, ATE overrides, RX EQ overrides, TX/RX termination controls, and RX phase-2 calibration fields.
- Lane 3 starts the same repeated PCS block from `TX_OVRD_IN` through `RX_OVRD_IN_1`, but the chunk stops before that register's masks and before the rest of lane 3.

Important field groups include `PSTATE`, `LPD`, `WIDTH`, `RATE`, `MPLL_EN`, `MPLLB_SEL`, master MPLL state/override bits, reset/request handshakes, DETRX request/result, TX/RX data enable overrides, serial and parallel loopback override bits, adaptation request/continuous controls, CDR load override fields, LOS threshold override fields, TX beacon and async data controls, `RX_VALID`, and RX equalization controls.

### PCS ATE and override plumbing

`DIG_PCS_XF_ATE_*` registers expose production/test override inputs for PCS and PMA-facing signals. These include RX/TX override value and enable pairs, AFE/DFE adaptation enables, RX/TX data enables, loopback enables, VCO/reference load overrides, low-frequency VCO overrides, electrical-idle and async controls, MPLL controls, and termination override support.

The repeated pattern is mostly value/enable pairs, for example `*_OVRD_VAL` plus `*_OVRD_EN`. Consumers must treat these as hardware override switches rather than ordinary status fields: setting an enable bit can force the corresponding lane signal away from normal firmware or link-training control.

### DIG FSM monitor and fast-state registers

For lane 1 and lane 2, the chunk defines `DIG_FSM_*` monitor and fast-control fields:

- `FSM_OVRD_CTL` selects override enable/mode and override state bits.
- `MEM_ADDR_MON` and `STATUS_MON` expose monitor address/status fields.
- `FAST_RX_*` registers cover startup calibration, RX adapt, AFE/DFE/bypass/reference-level/IQ calibration, AFE/DFE adaptation, supervisor, TX common mode, TX RX detect, RX power-up, VCO wait/calibration, common calibration MPLL status, and continuous calibration/adaptation/data/phase/AFE steps.
- `FAST_FLAGS`, `CR_LOCK`, `TX_DCC_FLAGS`, `TX_DCC_STATUS`, `TX_EQ_UPDATE_FLAG`, `CMNCAL_RCAL_STATUS`, and `RX_IQ_PHASE_OFFSET` expose FSM flags, clock-recovery lock, TX duty-cycle correction, TX equalization update, RC calibration, and RX IQ phase status.

These macros describe the state machine's control/status bit geometry only. They do not encode state enum names, legal transition order, or timing requirements.

### DIG IRQ control

Lane 1 and lane 2 each include a repeated `DIG_IRQ_CTL_*` block:

- Sticky/status style registers for reset-return request, RX reset/request/rate/P-state/adapt-request/adapt-disable, lane transceiver mode, RX phase-2 calibration request/disable, lane RX-to-TX serial loopback, DCC on-demand, TX reset, and TX request.
- Matching clear registers for most events, using `_IRQ_CLR` names.
- `IRQ_MASK` and `IRQ_MASK_2` fields for interrupt masking.

The header does not say whether clear bits are write-one-to-clear, self-clearing, or level-sensitive. That behavior must be taken from hardware documentation or existing DPCS IRQ handling code.

### PMA XF and lane analog interface

Lane 1 and lane 2 include `DIG_PMA_XF_*` macros for PCS-to-PMA interface state:

- Lane/supervisor override input and output registers.
- TX and RX PMA input/output fields, including power state, reset, width/rate, request/ack, data enable, common-mode, TX DCC, and RX adaptation-related outputs.
- MPHY override input/output and lane RTUNE control fields.
- Supervisor PMA input fields and RX adapt override output fields.

These fields bridge digital PCS control to PMA analog/PHY behavior. Misprogramming override enables or reset/request fields can affect link bring-up, calibration, and power sequencing.

### TX_CTL and RX_CTL helper blocks

Lane 1 and lane 2 contain smaller TX/RX control blocks:

- `DIG_TX_CTL_TX_FSM_CTL`, `TX_CLK_CTL`, `TX_DCC_CONT_STATUS`, `OCLA`, and `UPCS_OCLA` provide TX FSM override/status, TX clock control, TX DCC continuous status, and observation/control logic analyzer fields.
- `DIG_RX_CTL_RX_FSM_CTL`, `RX_LOS_MASK_CTL`, `RX_DATA_EN_OVRD_CTL`, `OFFCAN_CONT_STATUS`, `ADAPT_CONT_STATUS`, and `UPCS_OCLA` provide RX FSM controls, loss-of-signal mask control, RX data-enable override, continuous offset-cancel/adaptation status, and observation fields.

These are lane-local control and debug surfaces. The bit definitions are uniform between lanes 1 and 2 in this chunk.

## Control Flow

There is no executable control flow. The compile-time flow is:

1. The preprocessor exposes `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` constants.
2. AMD display register macros such as `SF`/`LE_SF`-style helpers collect those constants into generated mask/shift structures.
3. Runtime code combines those masks/shifts with sibling offset definitions, then uses register access helpers to read, write, update, mask, or poll hardware fields.

The implicit hardware ordering in the chunk is lane-oriented. Lane 0 is a tail fragment, lanes 1 and 2 are complete repeated lane blocks, and lane 3 begins the next repeated block.

## State and Data Mutations

This header mutates no runtime state directly. It defines constants that allow other code to mutate or inspect DPCS hardware state.

Hardware state represented by these macros includes:

- PCS TX/RX lane request, reset, acknowledge, rate, width, P-state, low-power, data-enable, and valid-status state.
- MPLL selection, enable, master state override, and MPLL loopback controls.
- RX adaptation, AFE/DFE calibration, continuous adaptation, offset-cancel, loss-of-signal threshold, CDR VCO/reference load, and RX phase-2 calibration state.
- TX beacon, async data, DETRX request/result, TX common mode, TX DCC, and TX equalization update state.
- Serial and parallel loopback override controls.
- Lane-local FSM, IRQ, PMA interface, TX control, RX control, and debug/OCLA state.
- Reserved fields, which document occupied bit ranges but should not be programmed as functional fields.

## Dependencies

This chunk depends on the surrounding generated AMD register ecosystem:

- Sibling DPCS 4.2.0 offset headers define register addresses such as `ixDPCSSYS_CR0_RAWLANE*_...`; this file defines only bit geometry.
- AMD display register helper macros and generated mask/shift structures consume these names. Existing display code uses `LE_SF`/similar field helpers for DPCS raw-lane fields in link encoder code, illustrating the expected macro naming contract.
- Hardware semantics come from AMD's register database and programming guides, not from this header. Legal values for fields such as `PSTATE`, `WIDTH`, `RATE`, FSM state, IRQ masks, and calibration controls are not encoded here.
- Adjacent chunks provide missing boundary definitions for the lane 0 ATE TX override register before line 14325 and the rest of lane 3 after line 16701.
- Cross-generation DPCS headers reuse many of these names and layouts. Consumers may share code paths across DCN/DPCS generations, but this chunk only proves the DPCS 4.2.0 masks present in this file.

## Risks and Edge Cases

- The chunk starts and ends mid-register. A merger must avoid treating `DPCSSYS_CR0_RAWLANE0_DIG_PCS_XF_ATE_TX_OVRD_IN_1` or `DPCSSYS_CR0_RAWLANE3_DIG_PCS_XF_RX_OVRD_IN_1` as fully covered by this report alone.
- Repeated lane blocks are easy to mis-index. Lane 1 and lane 2 are complete in this range, while lane 0 and lane 3 are partial.
- Most registers are 16-bit-style masks stored as `L` long constants, commonly with reserved high-bit fields such as `0x00008000L` or `0x0000E000L`. Consumers should rely on existing unsigned register helpers and avoid signed narrowing assumptions.
- Override fields commonly come in value/enable pairs. Writing only the value bit without the enable bit, or enabling stale override values, can produce confusing hardware behavior.
- IRQ and clear registers expose status, mask, and clear fields but not their write semantics. Incorrect clear handling can drop or repeatedly retrigger lane events.
- FSM and calibration fields likely have sequencing and timing requirements. The masks do not protect code from forcing unsafe transitions.
- Reserved masks are present in many registers. Software should not repurpose or preserve reserved bits blindly unless the established register helper sequence does so intentionally.
- Manual edits to this generated header would be fragile because mask, shift, and offset headers must remain synchronized with the hardware register database.

## Unresolved Cross-Chunk References

- Lines before 14325 contain the shifts and early masks for `DPCSSYS_CR0_RAWLANE0_DIG_PCS_XF_ATE_TX_OVRD_IN_1`.
- Lines after 16701 contain the remaining shifts/masks for `DPCSSYS_CR0_RAWLANE3_DIG_PCS_XF_RX_OVRD_IN_1` and the rest of lane 3's repeated PCS/FSM/IRQ/PMA/control blocks.
- Register offset definitions are outside this chunk and may be in sibling `dpcs_4_2_0_offset.h`-style headers.
- Legal enum values, reset defaults, access permissions, volatile behavior, polling requirements, and write-one-to-clear behavior are not visible in this mask file.
- The relationship between these raw lanes and higher-level link encoder lane mapping, PHY routing, DP/HDMI mode selection, and firmware-managed training is implemented outside this header.
- Any generation-specific differences between DPCS 4.2.0 and nearby DPCS/DCN versions require comparison with other generated headers or driver register tables outside this chunk.


### chunk_0f2d18a98f8c_0008 lines 16702-19128

# Chunk Research: chunk_0f2d18a98f8c_0008

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`
Line range: 16702-19128

## Scope

This chunk is a generated AMD DPCS 4.2.0 register shift/mask header slice. It contains preprocessor constants only: 2,082 `#define` entries across 345 visible register comment blocks. The definitions are split between 1,036 `__SHIFT` constants and 1,046 `_MASK` constants, with no C functions, structs, enums, includes, conditionals, or executable statements in the requested range.

The chunk covers:

- The tail of `DPCSSYS_CR0_RAWLANE3_DIG_PCS_XF_RX_OVRD_IN_1`.
- RAWLANE3 PCS transfer, FSM, IRQ, PMA, TX control, RX control, and ATE-related register fields.
- Full RAWAONLANE0 and RAWAONLANE1 always-on lane field groups.
- The first part of RAWAONLANE2 always-on lane field groups, ending mid-register at `DPCSSYS_CR0_RAWAONLANE2_DIG_RX_DCC_CAL_IDF_CODE_0`.

## APIs

The API surface is the macro namespace exposed to AMD DRM code that includes this generated header. Each hardware bitfield is represented by a pair of constants:

- `DPCSSYS_CR0_<block>__<field>__SHIFT` gives the bit position.
- `DPCSSYS_CR0_<block>__<field>_MASK` gives the already-shifted bit mask, usually as a 16-bit `L` literal.

Visible register groups include:

- RAWLANE3 PCS transfer fields for RX override/input/output handshakes, RX PCS input/output status, adaptation acknowledgement/FOM, TX pre/main/post direction, lane number, reserved registers, ATE override controls, RX EQ override values, RX phase-2 calibration, master MPLL loop selection, and TX override values.
- RAWLANE3 FSM fields for override/jump control, memory address monitor, state monitor, fast calibration/adaptation flags, common calibration status, CR locks, TX DCC flags/status, OCLA controls, TX EQ update flag, and RX IQ phase offset.
- RAWLANE3 IRQ fields for RX reset/request/rate/pstate/adaptation, phase-2 calibration request/disable, lane transceiver mode, lane RX-to-TX serial loopback enable, DCC on-demand, TX reset/request, per-event clear bits, and IRQ mask registers.
- RAWLANE3 PMA transfer fields for lane MPLL enable override/input/output, supervisor PMA signals, TX and RX PMA override/input fields, lane retune control, MPHY override/status, and RX adaptation override output.
- RAWLANE3 TX/RX control fields for TX FSM/clock/DCC/OCLA, RX FSM/loss-of-signal masking, RX data enable override, off-cancel/adapt continuous status, and UPCS OCLA.
- RAWAONLANE0/1 and partial RAWAONLANE2 always-on lane fields for analog adaptation readings, DFE offsets/reference levels, phase adjustment, MPLL coarse tuning and disable, init power-up status, fast flags, common calibration status, TX/RX disable override, signal detect filtering/calibration, RX PMA overrides, calibration code readouts, DCC code banks, firmware config bits, lane transceiver mode, and RX signal detect/TX DCC config.

These macros are intended to be consumed by register access helpers elsewhere, typically by combining a field value with its `__SHIFT` and `_MASK` constants during read-modify-write or decode operations.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declarative:

1. A comment names a register block.
2. One or more `__SHIFT` macros define bit positions for that register's fields.
3. Matching `_MASK` macros define the bit masks for the same fields.
4. Reserved fields are explicitly represented where the hardware map allocates unused bits.

The order matters for human and generator readability, but the C preprocessor exposes all macros independently after inclusion.

## State

The state represented here is hardware state in the DPCS register file, not in-memory software state. The visible fields describe:

- Control and override state: resets, requests, data enable, termination controls, MPLL lane enable/disable, TX/RX disable, ATE override enables, MPHY overrides, and FSM override/jump controls.
- Handshake/status state: ACK bits, adaptation ACK/FOM, FSM command readiness and ALU/wait flags, calibration init/done flags, TX DCC status, init power-up done, common calibration done, signal detect outputs, and RX PMA status bits.
- Calibration/adaptation state: RX adaptation ATT/VGA/CTLE/DFE taps, DFE and slicer offsets, phase adjustment maps, fast-calibration flags, VREF/signature-detect calibration codes, RX DCC calibration ICM/IDF/QCM/QDF code fields, and TX DCC bank address/data/control fields.
- Interrupt state: raw IRQ bits, clear bits, and mask bits for RX/TX request/reset and lane-related events.

Most registers in this chunk are 16-bit layouts, as shown by masks such as `0x0000FFFFL`, `0x0000FF00L`, and `0x0000FFFEL`. Some fields span multiple bits, including 7-bit reference load values, 10-bit DCC calibration codes, 13-bit VCO load values, and multi-bit EQ/DFE/termination settings.

## Dependencies

This chunk has no local include dependencies and no direct dependency on C symbols. Its practical dependencies are external:

- Address/offset headers or register tables must provide the register addresses corresponding to these shift/mask names.
- Callers must know each field's hardware semantics, legal values, access type, and side effects; this header only gives bit positions and masks.
- The macros assume the broader generated namespace remains consistent across adjacent chunks, especially for repeated RAWAONLANE0/1/2 blocks and RAWLANE3 PCS/PMA/FSM/IRQ blocks.
- Reserved-bit macros imply callers should preserve or avoid modifying reserved bits during writes unless hardware documentation says otherwise.

## Risks

- The chunk starts and ends inside register definitions. A consumer reading only this chunk would miss the leading shift definitions for `DPCSSYS_CR0_RAWLANE3_DIG_PCS_XF_RX_OVRD_IN_1` and the trailing definitions for `DPCSSYS_CR0_RAWAONLANE2_DIG_RX_DCC_CAL_IDF_CODE_0`.
- Generated headers are sensitive to exact macro spelling. Visible names include hardware/generator spellings such as `RX_PMA_SQ_CTRL_TRESH` and `RX_SIGDEF_HF`; downstream code must use the emitted names exactly.
- Mask/shift mismatches would silently corrupt hardware register programming. This chunk provides no validation that each mask width matches its shift and intended field width.
- Many fields control resets, calibration, DCC, signal detect, PMA, or lane mode behavior. Incorrect writes could affect link training, display connectivity, power state transitions, interrupt handling, or test/ATE behavior.
- Reserved fields are explicitly named and masked. Accidentally writing full literal values instead of field-masked values could set reserved bits.
- Repeated lane blocks are structurally similar but lane-qualified. Copy/paste between RAWAONLANE0, RAWAONLANE1, and RAWAONLANE2 can easily target the wrong lane if the macro prefix is changed incorrectly.

## Unresolved Cross-Chunk References

- Lines 16690-16701, outside this chunk, contain the start of `DPCSSYS_CR0_RAWLANE3_DIG_PCS_XF_RX_OVRD_IN_1`, including shifts for reset, request, RX LOS threshold, adaptation, off-cancel, and continuous override fields. This chunk begins at the reserved shift and then lists the masks for the whole register.
- Lines 19129-19131, outside this chunk, complete `DPCSSYS_CR0_RAWAONLANE2_DIG_RX_DCC_CAL_IDF_CODE_0` with the reserved shift and both masks. This chunk includes only `RX_DCC_CAL_IDF_CODE__SHIFT`.
- RAWAONLANE2 is incomplete in this chunk compared with the full RAWAONLANE0 and RAWAONLANE1 blocks. Later chunks likely continue the RAWAONLANE2 DCC code, TX DCC, MPLL, signal-detect, firmware, lane mode, and config registers.
- Address definitions, access helpers, and any register programming sequences are not visible in this chunk, so side effects and legal programming order must be resolved from adjacent headers and driver code.


### chunk_539149cf3370_0009 lines 19129-21546

# Chunk Research: chunk_539149cf3370_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`
Line range: 19129-21546

## Scope

This chunk is a middle slice of the generated DPCS 4.2.0 shift/mask header used by AMDGPU display code. It contains C preprocessor `#define` constants for bitfield shifts and masks. There are no functions, structs, enums, includes, or executable statements in this requested range.

The range starts inside the `DPCSSYS_CR0_RAWAONLANE2_DIG_RX_DCC_CAL_IDF_CODE_0` field group, then finishes the visible lane 2 DCC/signal-detect/firmware configuration groups. It covers the full visible `RAWAONLANE3` mask set, the full visible generic `RAWAONLANEX` mask set, and then a large `SUPX` supervisor block covering reference clocks, MPLL A/B overrides and ASIC inputs, analog bandgap/prescaler/MPLL controls, MPLL power-control fields, clock/reset timing, RTUNE fields, and part of the digital-to-analog MPLLB override-output register. The range ends before all masks for `DPCSSYS_CR0_SUPX_DIG_ANA_MPLLB_OVRD_OUT_0` are visible.

## APIs And Data Defined

- The API surface is a set of compile-time constants named like `DPCSSYS_CR0_<BLOCK>__<FIELD>__SHIFT` and `DPCSSYS_CR0_<BLOCK>__<FIELD>_MASK`.
- The chunk contains 2,103 `#define` lines and 315 visible register-group comment markers.
- Shift constants encode field bit positions, commonly as small hex literals such as `0x0`, `0x8`, `0xa`, or `0xf`.
- Mask constants encode the field width and position inside mostly 16-bit hardware registers, usually with `L`-suffixed hex literals such as `0x000000FFL`, `0x000003FFL`, `0x0000FC00L`, or `0x00008000L`.
- Many groups define both useful fields and explicit `RESERVED_*` fields. Consumers should normally write only named non-reserved fields and preserve reserved bits through read/modify/write helpers.
- Lane 2 coverage is only the tail of the lane: RX DCC calibration code fields (`ICM`, `IDF`, `QCM`, `QDF`, channels 0/1), TX DCC bank address/data/control, MPLL bandgap state delay controls, signal-detect override/input fields, firmware MM/adaptation/calibration config, lane transceiver-mode override/input, RX signal-detect filter config, and TX DCC config.
- Lane 3 coverage includes analog and receive-adaptation masks: AFE/CTLE offsets, IQ/FOM, DFE reference and VDAC offset fields, phase adjust fields, coarse MPLLA/B tune, initial power-up status, RX adaptation status and DFE taps, fast calibration flags, common calibration status, TX/RX disable overrides, LOS and signal-detect controls, RX PMA overrides, RX sigdet calibration/code fields, VREF/calibration code fields, RX/TX DCC controls, firmware configuration, and lane mode controls.
- `RAWAONLANEX` repeats the lane-style API with a generic lane prefix. Its field layout mirrors the lane 3 family for code that can target an abstract lane register window instead of a numbered lane.
- `SUPX_DIG` coverage includes IDCODE, reference-clock override, MPLLA/MPLLB divider and HDMI clock override inputs, MPLLA/MPLLB override inputs, SSC peak/stepsize/frac-N fields, charge-pump override fields, supervisor/prescaler/level override fields, ASIC-input mirrors, bandgap input, MPLL charge-pump ASIC inputs, MPLL power-control override/status/timer/calibration/DAC fields, clock/reset power-up timing fields, RTUNE config/status/set/stat counters, and MPLLA/MPLLB analog override-output fields.
- `SUPX_ANA` coverage includes prescaler, RTUNE analog controls, bandgap controls, analog test bus selection, MPLLA/MPLLB misc/override/ATB/control/reserved fields, and mirrored MPLL A/B analog control families.

## Control Flow

There is no direct runtime control flow in this chunk. The constants are consumed by token-pasting register helpers and register tables in display driver code.

The typical consuming flow is:

1. A DPCS user includes `dpcs_4_2_0_offset.h` for indexed register addresses and this file for matching field shifts/masks.
2. Code builds register accessors from symbolic register names such as `DPCSSYS_CR0_SUPX_DIG_RTUNE_CONFIG` and field names such as `RX_CAL_EN`.
3. Helper macros combine a current register value with `*_MASK` and `*__SHIFT` to extract, insert, or update individual fields.
4. MMIO or indirect DPCS register helpers perform the actual read/write against hardware.

This chunk influences control flow only indirectly. If a mask or shift is wrong, later code can branch on incorrect status bits, wait on the wrong done/lock field, program the wrong override enable, or calibrate PLL/lane state with the wrong field value.

## State And Data Effects

- The chunk itself has no mutable C state and performs no reads or writes.
- Its constants describe mutable hardware state owned by the DPCS PHY/display subsystem.
- Lane-level fields affect RX adaptation, DFE calibration, DCC calibration, signal detection, lane power-up status, transceiver mode selection, TX/RX disable overrides, VREF generation, and firmware-controlled calibration/configuration.
- Supervisor-level fields affect reference-clock enable/range/source selection, bandgap and prescaler behavior, MPLLA/MPLLB divider and HDMI-clock controls, PLL enable/reset/calibration/standby/fractional-N/SSC settings, charge-pump tuning, RTUNE calibration timing/status/results, clock/reset power-up timing, and analog override outputs.
- `*_OVRD_*` fields are especially stateful: many groups pair an override value with an override enable bit, so setting only one side can leave the hardware using ASIC-driven state or force an unintended value.
- `*_STAT`, `*_DONE`, `*_LOCK`, `*_OUT`, and `*_ASIC_IN` fields are likely readback/status mirrors; writing through the wrong accessor or without preserving reserved bits risks corrupting adjacent control fields if the register is writable.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c` includes both `dpcs/dpcs_4_2_0_offset.h` and this `dpcs/dpcs_4_2_0_sh_mask.h` header.
- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h`; it supplies indexed register names such as `ixDPCSSYS_CR0_SUPX_DIG_RTUNE_CONFIG`, while this chunk supplies field-level masks and shifts.
- Register access depends on AMD display helper infrastructure included near the same consumer, notably `reg_helper.h` and the generated register macro patterns used throughout DCN resource and PHY/DPCS code.
- Nearby generated variants such as `dpcs_4_2_2_sh_mask.h`, `dpcs_4_2_3_sh_mask.h`, and `dpcs_3_1_4_sh_mask.h` expose similar fields for related ASIC revisions, but their mask widths and reserved-field coverage are not guaranteed to be interchangeable.
- The authoritative hardware semantics come from the ASIC register database or generator that produced this header; this file only exposes field names, shifts, and masks.

## Risks And Invariants

- The main invariant is exact generated-register-map fidelity. A single incorrect shift or mask can silently program the wrong bitfield in PHY or PLL hardware.
- This chunk begins in the middle of a field group. Lines 19129-19131 are the tail of `DPCSSYS_CR0_RAWAONLANE2_DIG_RX_DCC_CAL_IDF_CODE_0`; its group comment and first shift are in the previous chunk.
- This chunk ends in the middle of `DPCSSYS_CR0_SUPX_DIG_ANA_MPLLB_OVRD_OUT_0`. Masks for `MPLLB_RST`, `MPLLB_CAL`, `MPLLB_DIV5_CLK_EN`, `MPLLB_DIV10_CLK_EN`, `MPLLB_FBCLK_EN`, `MPLLB_GEARSHIFT_EN`, `MPLLB_STANDBY`, and `OVRD_SEL` continue after line 21546.
- Lane 3 and lane X blocks are highly repetitive. Copy/paste or generator drift can compile cleanly while mapping a numbered-lane field into the generic-lane namespace or vice versa.
- Many fields use low 16 bits with reserved upper regions. Consumers must preserve reserved bits unless the hardware programming guide says otherwise.
- Several fields are paired value/enable controls, for example signal-detect overrides, TX/RX disable overrides, PLL clock/reset/calibration overrides, and reference-clock overrides. Updating one without the other can leave no effect or force unintended hardware behavior.
- Status and control fields share naming families across MPLLA and MPLLB. A/B symmetry is intentional, but using an A mask with a B register, or the reverse, is a plausible token-paste error if register-list macros are edited manually.
- `RESERVED_*` macros are part of the generated surface. Deleting them may break consumers that use full-register field lists or generated validation, even if normal driver code does not intentionally set reserved bits.

## Unresolved Cross-Chunk References

- The beginning of the lane 2 field group visible at line 19129 is before this chunk.
- The remainder of `DPCSSYS_CR0_SUPX_DIG_ANA_MPLLB_OVRD_OUT_0` and later DPCS 4.2.0 masks are after line 21546.
- The matching register offsets and any base/indirect addressing rules are outside this chunk in `dpcs_4_2_0_offset.h` and the DPCS access helpers.
- The consuming code paths that decide when to program lane adaptation, DCC calibration, RTUNE, MPLL, bandgap, and clock/reset fields are outside this header.
- Hardware reset values, read/write permissions, side effects, and sequencing requirements are not present in this generated mask header.


### chunk_720852db91f3_0010 lines 21547-23904

# Chunk Research: chunk_720852db91f3_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`
Line range: 21547-23904

## Scope

This chunk is a middle slice of the generated DPCS 4.2.0 shift/mask header. It contains C preprocessor constants for bit positions and masks in DPCSSYS CR0 supervisor, lane, analog, raw memory, and raw lane registers.

The range is data-only. It contains no functions, structs, enums, runtime branches, or executable statements. It begins inside the `DPCSSYS_CR0_SUPX_DIG_ANA_MPLLB_OVRD_OUT_0` mask block and ends inside `DPCSSYS_CR0_RAWLANEX_DIG_PCS_XF_TX_PCS_OUT`, so both ends depend on neighboring chunks for complete register-block context.

## APIs And Data Defined

- The public surface is generated `#define` constants named `DPCSSYS_CR0_*__FIELD__SHIFT` and `DPCSSYS_CR0_*__FIELD_MASK`.
- The visible range contains 2,141 `#define` directives: 1,075 shift macros and 1,077 mask macros, with the mismatch caused by chunk boundaries. There are 217 visible register-comment markers and 422 macros for reserved or no-connect fields such as `RESERVED_*` and `NC*`.
- All visible field masks use 16-bit-style mask values such as `0x00000001L`, `0x000003FFL`, or `0x0000FFE0L`, matching the DPCS register-field width style in this generated header.
- The first visible lines are the upper mask half of `DPCSSYS_CR0_SUPX_DIG_ANA_MPLLB_OVRD_OUT_0`, including `MPLLB_RST`, `MPLLB_CAL`, divided clocks, feedback clock, gearshift, standby, and `OVRD_SEL`.
- The last visible line only defines `DPCSSYS_CR0_RAWLANEX_DIG_PCS_XF_TX_PCS_OUT__ACK__SHIFT`; the matching `ACK_MASK` and reserved-field macros are outside this chunk.

Major visible register families include:

- `DPCSSYS_CR0_SUPX_DIG_ANA_*`: MPLLB override outputs, RTUNE override, analog status, bandgap/reference regulator override, and MPLLA/MPLLB PMIX override fields.
- `DPCSSYS_CR0_LANEX_DIG_ASIC_*`: lane, TX, RX, equalizer, CDR/VCO, ASIC input/output, override input/output, loopback, reset, request/ack, pstate, rate, width, data enable, detector, polarity, MPHY, and OCLA fields.
- `DPCSSYS_CR0_LANEX_DIG_TX_PWRCTL_*`: TX P-state programming for P0/P0S/P1/P2, TX power-up timing, and DCC DAC bank/address/data/range/selection/ack controls.
- `DPCSSYS_CR0_LANEX_DIG_RX_PWRCTL_*`, `RX_VCOCAL_*`, `RX_CDR_*`, `RX_DPLL_*`, and `RX_ADPTCTL_*`: RX P-state programming, power-up timing, VCO calibration control/status, CDR control/status, DPLL frequency bounds, adaptation configuration, adaptation reset, ATT/VGA/CTLE/DFE status, DAC selector, and CR-bank access fields.
- `DPCSSYS_CR0_LANEX_DIG_RX_STAT_*`: receiver statistic/match controls, masks, sample/count registers, stop control, and calibration comparison clock control.
- `DPCSSYS_CR0_LANEX_DIG_MPHY_*`: MPHY RX PWM, low-speed termination, and analog PWM clock-stable count controls.
- `DPCSSYS_CR0_LANEX_DIG_ANA_*`: digital-facing analog TX/RX override and status fields for TX driver, termination, equalization, RX control/power/VCO/calibration/DAC/scope/slicer/IQ/sigdet/MPHY/DCC-DAC paths.
- `DPCSSYS_CR0_LANEX_ANA_TX_*` and `DPCSSYS_CR0_LANEX_ANA_RX_*`: lower-level analog TX/RX controls for measurement override, power override, alternate bus, ATB measurement, DCC DAC, termination code, override clock, miscellaneous TX fields, RX clocks, CDR/deserializer, slicer, power, squelch, calibration, ATB, forced ATB, and reserved registers.
- `DPCSSYS_CR0_RAWMEM_DIG_ROM_CMN0_B0_R0` and `DPCSSYS_CR0_RAWMEM_DIG_RAM_CMN0_B0_R0`: raw 16-bit `DATA` field masks for common ROM/RAM words.
- `DPCSSYS_CR0_RAWLANEX_DIG_PCS_XF_TX_*`: raw lane PCS TX override and PCS input/output fields for pstate, low-power detect, width, rate, MPLL selection/enable, master MPLL states, async enable override, reset/request/detect-RX request overrides, voltage/current boost, beacon enable, ACK, detector result, enable control, and DWORD clock sync override.

## Control Flow

There is no runtime control flow in this chunk. The macros are compile-time constants consumed by AMD display code and register helper macros.

The typical use pattern is:

1. A consumer includes `dpcs_4_2_0_offset.h` for register addresses and this file for field shifts/masks.
2. Register-table or helper macros paste a symbolic field name into `DPCSSYS_CR0_*__FIELD__SHIFT` and `DPCSSYS_CR0_*__FIELD_MASK`.
3. MMIO helpers use the mask and shift to extract, set, or update fields in the DPCS register selected by the matching offset macro.

This chunk influences runtime behavior indirectly. Wrong shift or mask constants can make otherwise correct read-modify-write code set the wrong bit, preserve the wrong field, or misread hardware status for PHY power, calibration, signal detection, CDR/VCO, adaptation, or raw PCS state.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe hardware state layout for DPCS CR0 supervisor and lane registers.
- Consumer writes may affect high-risk PHY state: MPLLA/MPLLB clocking and calibration, bandgap/reference behavior, TX/RX power states, TX cursor/equalization/termination, RX adaptation/DFE/CTLE/VGA/ATT controls, CDR/VCO calibration, signal detection, loopback, MPHY mode, and raw PCS override paths.
- Consumer reads may interpret status fields for analog comparison, clock detect, TX/RX ACK, RX calibration, CDR status, DPLL frequency, adaptation status, RX statistics, analog status, detector results, and raw PCS outputs.
- Many fields are paired value/override-enable controls, for example `*_OVRD_VAL` with `*_OVRD_EN`, or functional fields with `*_OVRD_EN`. Correct state changes require programming both the value and its enable bit according to hardware sequencing rules outside this header.

## Dependencies

- The direct in-tree include found for this specific header is `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c`, which includes it beside `dpcs/dpcs_4_2_0_offset.h`, `dcn/dcn_3_1_2_offset.h`, `dcn/dcn_3_1_2_sh_mask.h`, and `yellow_carp_offset.h`.
- The matching address dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h`; this chunk supplies bitfield layout but not register offsets such as `ixDPCSSYS_CR0_LANEX_DIG_RX_ADPTCTL_ADPT_CFG_0` or `ixDPCSSYS_CR0_RAWLANEX_DIG_PCS_XF_TX_OVRD_IN`.
- Register access depends on AMD display register helpers included after the generated headers in `dcn31_resource.c`, especially the token-pasting and read/write/update machinery from `reg_helper.h` and related DC resource code.
- Neighbor DPCS headers such as `dpcs_4_2_2_sh_mask.h`, `dpcs_4_2_3_sh_mask.h`, and older DPCS revisions define similar field names for related ASICs, but this file is the DPCS 4.2.0-specific contract used by the DCN 3.1 resource path.
- The authoritative generator or hardware register database is not present in this chunk, so field meanings beyond names, bit positions, masks, and reserved ranges must be validated externally.

## Risks And Invariants

- Exact numeric fidelity is the central invariant. A single wrong mask or shift can silently corrupt PHY register programming while still compiling.
- Field names are part of the API. Token-pasting consumers depend on exact register, field, `__SHIFT`, and `_MASK` spelling.
- Shift/mask pairs must stay aligned. A shift value that does not match the low bit of its mask will break generic field update/extract helpers.
- Reserved and `NC` fields are explicitly represented. Consumers and validators should not treat these as programmable feature bits without hardware documentation.
- The many override controls are hazardous if enabled without the corresponding value field or without the required hardware sequence. In this chunk, override-style macros dominate the SUPX, ASIC lane, DIG_ANA, analog, and RAWLANEX groups.
- Duplicate or repeated field shapes are expected across P-states, TX/RX paths, analog/digital mirrors, and raw/non-raw lane views. Mechanical deduplication or renaming would be unsafe.
- This requested range is not standalone. It starts mid-register and ends mid-register, so pair-count checks and register-block completeness checks must account for cross-chunk continuation.

## Unresolved Cross-Chunk References

- Lines before 21547 contain the `__SHIFT` macros and lower mask fields for `DPCSSYS_CR0_SUPX_DIG_ANA_MPLLB_OVRD_OUT_0`; this chunk only sees its upper masks.
- Lines after 23904 contain the remaining fields for `DPCSSYS_CR0_RAWLANEX_DIG_PCS_XF_TX_PCS_OUT`, including at least the matching mask for the visible `ACK__SHIFT`, and continue into the rest of the RAWLANEX RX/PCS register definitions.
- Full field-level validation requires matching each macro here against `dpcs_4_2_0_offset.h` register names and against the generated source database, neither of which is included in this chunk.
- Runtime semantics and sequencing for DPCS PHY programming are outside this header in DCN 3.1 resource/PHY/link code and in hardware documentation.
- The include guard, license header, and closing `#endif` are outside this range, so this slice cannot be compiled or audited as a complete header by itself.


### chunk_9ce6a1e83c68_0011 lines 23905-26293

# Chunk Research: chunk_9ce6a1e83c68_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`
Line range: 23905-26293

## Scope

This chunk is a generated-style AMD DPCS 4.2.0 register shift/mask header segment. It contains only C preprocessor constants: `#define` symbols for bit positions (`__SHIFT`) and bit masks (`_MASK`) grouped under `//DPCSSYS_...` register comments. It defines no functions, structs, enums, variables, includes, conditionals, or executable statements.

The requested range is 2,389 lines. It contains 2,124 `#define` lines and 263 comment lines, including 262 register-group comments and one address-block marker. The range starts in the tail of `DPCSSYS_CR0_RAWLANEX_DIG_PCS_XF_TX_PCS_OUT`, covers the remainder of the `CR0_RAWLANEX` PCS/FSM/IRQ/PMA/TX/RX/ATE field masks, crosses into `// addressBlock: dpcssys_cr1_rdpcstxcrind`, then covers a large `CR1_SUP` supervisor/MPLL/analog/rtune section and ends inside `DPCSSYS_CR1_LANE0_DIG_ASIC_TX_OVRD_IN_1`.

## APIs And Data Defined

The exported API is the macro namespace used by AMD display register helpers. Each register field normally appears as a pair:

- `DPCSSYS_...__FIELD__SHIFT`: least-significant bit index for the field.
- `DPCSSYS_...__FIELD_MASK`: bit mask for the field, usually a 16-bit `0x....L` literal.

These field macros are not register addresses. They are intended to be combined with matching indexed-register offset macros from `dpcs_4_2_0_offset.h`, such as `ixDPCSSYS_CR0_RAWLANEX_DIG_PCS_XF_RX_OVRD_IN`, `ixDPCSSYS_CR1_SUP_DIG_REFCLK_OVRD_IN`, and `ixDPCSSYS_CR1_LANE0_DIG_ASIC_TX_OVRD_IN_1`.

Major visible API groups:

- `CR0_RAWLANEX` PCS transfer fields: RX override inputs and PCS input mirrors, RX adaptation ACK/FOM, RX-to-TX pre/main/post direction fields, lane number, reserved registers, ATE override controls, RX EQ override controls, termination controls, phase-2 calibration, TX secondary override controls, and RX/TX valid/data/async override fields.
- `CR0_RAWLANEX` FSM/debug fields: FSM override control, memory address/status monitors, fast calibration/adaptation shortcut flags, common-calibration MPLL/RCAL status, fast flag aggregation, CR register/memory lock, TX DCC flags/status, OCLA/debug enables, TX EQ update flag, and RX IQ phase offset.
- `CR0_RAWLANEX` IRQ control fields: RX reset/request/rate/pstate/adapt status, matching clear bits, aggregate IRQ mask fields, lane transceiver-mode IRQ, phase-2 calibration IRQs, serial loopback IRQs, DCC on-demand IRQ, and TX reset/request IRQ status and clear bits.
- `CR0_RAWLANEX` PMA transfer fields: lane/supervisor override inputs and outputs, TX/RX PMA handshakes, RTUNE request/ack, MPHY PWM/data/clock/termination overrides, RX adapt override output, and PMA-side TX/RX request/reset/data-enable loopback controls.
- `CR0_RAWLANEX` TX/RX control fields: TX FSM and clock controls, TX DCC continuous status, TX/RX OCLA fields, RX FSM enable/rate-change behavior, LOS mask timing, RX data-enable override count, off-cancel/adapt continuous status, and UPCS OCLA data/clock enables.
- `CR1_SUP` digital supervisor and clock/MPLL fields: IDCODE low/high data, reference-clock override controls, MPLLA/MPLLB div/HDMI clock override controls, MPLLA/MPLLB override input registers, SSC peak/stepsize pieces, charge-pump controls, supervisor override input/output, prescaler and level overrides, ASIC input mirrors, div/HDMI clock ASIC inputs, bandgap inputs, and charge-pump ASIC inputs.
- `CR1_SUP` analog supervisor/MPLL fields: prescaler control, rtune analog control, bandgap controls, switch power measurement, MPLLA/MPLLB misc/override/ATB/control/reserved registers, including analog test, gearshift, calibration, reset, vreg, CP, divider, bypass, and reserved control fields.
- `CR1_SUP` MPLL power/rtune/analog-output fields: MPLLA/MPLLB power-control override/status/timer/calibration/DAC output, SSC spread type override, clock/reset power-up timers, RTUNE config/status/set/stat/counter fields, analog MPLLA/MPLLB override outputs, analog RTUNE override output, analog status, bandgap override output, and MPLLA/MPLLB PMIX override output.
- `CR1_LANE0` opening lane fields: lane override input and complete TX override input register 0. The chunk then starts TX override input register 1 through `TX_VREGDRV_BYP_OVRD__SHIFT` only.

## Control Flow

There is no executable control flow in this chunk. Runtime behavior is indirect and occurs in consumers that include this header with the matching offset header and AMD register-access helpers.

The practical flow encoded by the data is:

- A caller selects a register offset from `dpcs_4_2_0_offset.h`.
- The caller uses one or more `__SHIFT` and `_MASK` macros from this header to pack, clear, extract, poll, or compare a field.
- Register helper code performs the actual indexed register read, write, read/modify/write, polling loop, IRQ clear, or hardware sequencing.

The textual ordering is generated in hardware/register order. Within complete groups, shift definitions generally precede matching mask definitions. This ordering matters only for readability and preprocessing availability, not for runtime execution.

## State And Invariants

The macros are compile-time constants and store no software state. They describe hardware register state and control fields for DPCS CR0 raw-lane transfer logic and CR1 supervisor/lane logic.

Important state categories visible in the field names:

- PCS/PMA handshake state: `REQ`, `ACK`, `RESET`, `PSTATE`, `RATE`, `WIDTH`, `LPD`, `MPLLA/MPLLB` selection/state, data enable, async data, DETRX request/result, clock sync, RX valid, and loopback enables.
- Override state: many fields use value/enable pairs such as `*_OVRD_VAL` with `*_OVRD_EN`, or named control bits plus an override enable. The value bits are meaningful only according to the companion enable and the hardware block being overridden.
- RX calibration/adaptation state: VCO/ref load values, low-frequency VCO selection, AFE/DFE adaptation enables, continuous/off-cancel adaptation, EQ ATT/VGA/CTLE/DFE settings, RX adaptation ACK/FOM, phase-2 calibration request/ack, LOS thresholds, and RX IQ/phase adjustment.
- TX drive/link state: main/pre/post cursor direction or override fields, beacon/async/data enable, TX DCC flags/status, TX clock enable/selection, RX detect allowance by P-state, and secondary TX override fields for serial loopback and data/async data.
- IRQ state: individual status bits, clear bits, and masks are defined separately. Similar names have different hardware side effects depending on whether the register is status, clear, or mask.
- Supervisor/MPLL state: reference clock source/range, bandgap enable and fast-start controls, MPLLA/MPLLB enable/reset/calibration/standby/gearshift/divider/feedback clocks, SSC peak/stepsize, fractional/update controls, charge-pump settings, lock/status bits, power-up and stable timers, and analog DAC outputs.
- RTUNE and analog state: RTUNE request/ack/calibration controls, RX/TX set and status values, timing counters, analog comparator status, bandgap/reference-vreg controls, PMIX selection, analog test bus selection, voltage regulator, PLL bypass, divider, and reserved analog fields.

Visible invariants:

- Most registers are 16-bit CR-style fields, with reserved masks filling unused high bits.
- Shift and mask pairs must remain numerically consistent; common helpers depend on the shift being the low bit of the corresponding mask.
- The `CR1_SUP` MPLLA and MPLLB sections intentionally duplicate many field layouts with only the A/B prefix changed.
- `RESERVED_*`, `RESERVED`, and `NC*` fields are part of the generated layout and should be preserved by read/modify/write code rather than treated as feature bits.
- Exact spelling is part of the API. Field names include generated lowercase names such as `data` and analog names such as `pscaler_atb_select`; consumers must use the generated tokens as-is.

## Dependencies

Direct dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h` supplies the matching indexed register addresses. This chunk only supplies field layout.
- AMD display/DPCS register helper macros outside this file rely on the exact `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` naming convention for token concatenation and field operations.
- Hardware register specifications or the generated register database define reset values, valid encoded values, side effects, and timing requirements; those are not present in this header.

Adjacent/generated dependencies:

- Earlier lines define the beginning of `DPCSSYS_CR0_RAWLANEX_DIG_PCS_XF_TX_PCS_OUT` and preceding TX PCS/override groups.
- Later lines finish `DPCSSYS_CR1_LANE0_DIG_ASIC_TX_OVRD_IN_1` and continue through the remaining CR1 lane0/lane sections.
- Neighboring DPCS IP-version headers, such as `dpcs_4_2_2_sh_mask.h`, `dpcs_4_2_3_sh_mask.h`, and older `dpcs_3_1_4_sh_mask.h`, likely contain homologous generated fields useful for version comparison but are not direct dependencies.

## Risks

- Manual changes are high risk. A wrong mask or shift compiles cleanly but can program unrelated PHY, PLL, calibration, or interrupt bits.
- The chunk starts and ends mid-register. Local review cannot validate complete field coverage for `TX_PCS_OUT` at the start or `CR1_LANE0_DIG_ASIC_TX_OVRD_IN_1` at the end.
- Repeated A/B MPLL and override layouts are easy to mix up. Token prefixes such as `MPLLA`, `MPLLB`, `CR0_RAWLANEX`, `CR1_SUP`, and `CR1_LANE0` must remain exact.
- IRQ status, IRQ clear, and IRQ mask registers use similar field names but have different side effects in hardware; confusing them in users can drop events or leave interrupts asserted.
- Value/enable override pairs are common. Programming only the value or only the enable may be intentional, but accidental partial updates can leave hardware-generated signals active or force stale software values.
- Reserved fields are explicitly named and masked. Writing non-reset values into reserved ranges risks undocumented hardware behavior.
- Analog/MPLL/RTUNE fields directly affect clock generation, power sequencing, link bring-up, RX detection, signal integrity, and calibration. The header provides layout only, not safe programming recipes.
- Literal formatting should not be used as a semantic signal. Most masks use 16-bit `0x0000....L` formatting, but tooling should compare numeric values and macro names rather than spacing or literal width.

## Unresolved Cross-Chunk References

- `DPCSSYS_CR0_RAWLANEX_DIG_PCS_XF_TX_PCS_OUT` begins before line 23905. This chunk includes `RESERVED_15_1__SHIFT`, `ACK_MASK`, and `RESERVED_15_1_MASK`, but the register comment and `ACK__SHIFT` are outside the requested range.
- Preceding `CR0_RAWLANEX` TX PCS and TX override groups are outside this chunk, so the RX/PCS material here cannot by itself describe the full TX/RX transfer interface.
- `DPCSSYS_CR1_LANE0_DIG_ASIC_TX_OVRD_IN_1` continues after line 26293. This chunk includes shifts through `TX_VREGDRV_BYP_OVRD__SHIFT`; remaining shifts and all masks for this register are in the following chunk.
- The report cannot determine which fields are actively used by driver code, which are generated but unused, or which require special write ordering. That requires consumer-code analysis plus the matching offset header and hardware documentation.
- Reset values, valid enumerations for multi-bit fields, lock/poll timeouts, and side-effect rules are not encoded in this `sh_mask` chunk and must be resolved from adjacent documentation or runtime users.


### chunk_e4aded4fc1ff_0012 lines 26294-28651

# Chunk Research: chunk_e4aded4fc1ff_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`
Line range: 26294-28651

## Scope

This chunk is a middle slice of the generated DPCS 4.2.0 shift/mask header for AMDGPU DisplayPort/PHY control registers. It contains C preprocessor `#define` constants only: no functions, structs, enums, declarations, executable statements, include directives, or include-guard boundaries are visible in the requested range.

The range covers the tail of `DPCSSYS_CR1_LANE0_DIG_ASIC_TX_OVRD_IN_1`, the rest of many lane 0 TX/digital/analog register field definitions, and a large lane 1 section covering ASIC override, TX power control, RX power/calibration/CDR/adaptation/statistics, MPHY RX, and early analog TX definitions. The chunk starts inside a register definition and ends inside another register definition, so it is not a standalone syntactic or semantic unit of the generated header.

There are 2,138 visible `#define` lines and 220 register comment headers in this range. Each register field normally has paired `__SHIFT` and `_MASK` macros, but the boundary truncation means the first and last visible registers are incomplete within this chunk.

## APIs And Data Defined

The public API surface is the generated macro namespace:

- `DPCSSYS_CR1_LANE<lane>_<block>_<register>__<field>__SHIFT` gives the bit position of a hardware register field.
- `DPCSSYS_CR1_LANE<lane>_<block>_<register>__<field>_MASK` gives the field mask, almost always within a 16-bit register value such as `0x00008000L`.
- Reserved fields are also defined, for example `RESERVED_15_15`, `RESERVED_15_2`, or `RESERVED`, preserving complete bit coverage for generated register descriptions.

Major visible lane 0 macro families:

- ASIC TX override/input/output fields: `DIG_ASIC_TX_OVRD_IN_1` tail, `TX_OVRD_IN_2` through `TX_OVRD_IN_5`, `TX_OVRD_OUT`, `TX_OVRD_OUT_1`, `TX_ASIC_IN_0` through `TX_ASIC_IN_2`, and `TX_ASIC_OUT`. Fields cover TX cursor settings, pre/post cursor, HDMI mode, clock readiness, reset, RX detect request/result, polarity invert, low-power disable, MPHY mode, repeater/master-lane coordination, and acknowledgements.
- ASIC RX output and lane loopback fields: `DIG_ASIC_RX_OVRD_OUT_0`, `DIG_ASIC_RX_ASIC_OUT_0`, and `DIG_ASIC_LANE_ASIC_IN`.
- TX power control: `DIG_TX_PWRCTL_TX_PSTATE_P0`, `P0S`, `P1`, `P2`, `TX_PWRUP_TIME_0` through `TX_PWRUP_TIME_5`, and DCC DAC bank/control/address registers. These define per-state requests, waits, abort control, PLL/clock/serialization enables, data rate/width, power-up timing, and DCC DAC access fields.
- TX clock alignment and LBERT: `DIG_TX_CLK_ALIGN_TX_CTL_0` and `DIG_TX_LBERT_CTL`.
- RX statistics: `DIG_RX_STAT_LD_VAL_1`, `DATA_MSK`, `MATCH_CTL0` through `MATCH_CTL5`, `STAT_CTL0` through `STAT_CTL2`, `SMPL_CNT1`, `STAT_CNT_0` through `STAT_CNT_6`, `CAL_COMP_CLK_CTL`, and `STAT_STOP`.
- Digital-to-analog TX override/status: `DIG_ANA_TX_OVRD_OUT`, TX termination-code override/clock, EQ override registers `OUT_0` through `OUT_5`, `DIG_ANA_STATUS_0`, TX DCC DAC override registers, and `DIG_ANA_TX_OVRD_OUT_2`.
- Analog TX register fields: `ANA_TX_OVRD_MEAS`, `ANA_TX_PWR_OVRD`, `ANA_TX_ALT_BUS`, `ANA_TX_ATB1`, `ANA_TX_ATB2`, `ANA_TX_DCC_DAC`, `ANA_TX_DCC_CTRL1`, `ANA_TX_TERM_CODE`, `ANA_TX_TERM_CODE_CTRL`, `ANA_TX_OVRD_CLK`, `ANA_TX_MISC1`, `MISC2`, `MISC3`, and reserved registers.

Major visible lane 1 macro families:

- ASIC lane/TX override/input/output fields: `DIG_ASIC_LANE_OVRD_IN`, `TX_OVRD_IN_0` through `TX_OVRD_IN_5`, `TX_OVRD_OUT`, `TX_OVRD_OUT_1`, `LANE_ASIC_IN`, `TX_ASIC_IN_0` through `TX_ASIC_IN_2`, `TX_ASIC_OUT`, and `OCLA`.
- ASIC RX override/input/output fields: `RX_OVRD_IN_0` through `RX_OVRD_IN_6`, `RX_OVRD_EQ_IN_0` and `_1`, `RX_OVRD_OUT_0`, `RX_ASIC_IN_0` and `_1`, `RX_EQ_ASIC_IN_0` and `_1`, `RX_CDR_VCO_ASIC_IN_0` and `_1`, and `RX_ASIC_OUT_0`. These cover RX resets, request/ack handshakes, termination and squelch controls, detect thresholds, adaptation status/control, VCO/CDR control inputs, and EQ-related settings.
- TX power control mirrors the lane 0 `DIG_TX_PWRCTL_*` layout for lane 1.
- RX power control: `DIG_RX_PWRCTL_RX_PSTATE_P0`, `P0S`, `P1`, `P2`, and `RX_PWRUP_TIME_1` through `RX_PWRUP_TIME_3`.
- RX VCO calibration and CDR/DPLL: `DIG_RX_VCOCAL_RX_VCO_CAL_CTRL_0` through `_2`, `RX_VCO_CAL_TIME_0` and `_1`, `RX_VCO_STAT_0` through `_2`, `DIG_RX_CDR_CDR_CTL_0` through `_4`, `DIG_RX_CDR_STAT`, `DIG_RX_DPLL_FREQ`, and DPLL frequency bounds.
- RX adaptation control and status: `DIG_RX_ADPTCTL_ADPT_CFG_0` through `_9`, `RST_ADPT_CFG`, ATT/VGA/CTLE/DFE tap status, slicer and VDAC offset controls, adaptation reset, DAC control selectors, and CR bank address/data.
- RX statistics mirror the lane 0 statistics block, followed by MPHY RX PWM/termination/stable-count registers.
- Early lane 1 digital analog TX definitions: `DIG_ANA_TX_OVRD_OUT`, termination-code override/clock, and the beginning of `DIG_ANA_TX_EQ_OVRD_OUT_0`.

## Control Flow

This chunk has no runtime control flow. It participates in control flow only through compile-time constants consumed by driver code.

Typical consumption is:

1. A C source file includes the DPCS offset header plus this shift/mask header for ASIC version 4.2.0.
2. Register-access helper macros paste a symbolic register and field name into the generated `__SHIFT` and `_MASK` macro names.
3. Callers use those constants to compose read-modify-write values for MMIO registers, commonly by masking a current value, shifting a desired field value, and writing the updated register.
4. Hardware state machines then react to programmed fields such as override enables, pstate requests, resets, calibration starts, adaptation controls, or status counter enables.

The visible macros therefore influence control flow indirectly: wrong mask/shift constants can make callers set the wrong bit, fail to set an override-enable bit, misread a status bit, or poll a field that never changes.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants describe bit layouts for hardware state controlled elsewhere.

Hardware state represented by this chunk includes:

- Per-lane TX override state: enable/disable, reset, clock-ready override, data enable, RX detect request, low-power disable, HDMI/MPHY modes, polarity invert, main/pre/post cursor values, async drive settings, and VREG driver bypass.
- Per-lane handshake/status state: TX acknowledgement, detect-RX result, RX acknowledgement, valid/adaptation status, squelch/weakkeep output, OCLA fields, and LBERT error/status counters.
- Power state programming: TX and RX pstate control fields, wait/abort behavior, PMA and PLL enables, data rate/width, and pstate power-up timing.
- Calibration and analog state: DCC DAC addressing/data/control, VCO calibration control/status/timing, CDR and DPLL frequency tracking, analog TX override, termination code, EQ leg controls, TX measurement/power override, ATB routing, and reserved analog TX fields.
- RX adaptation and statistics state: adaptation configuration, DFE/CTLE/VGA/ATT status fields, slicer and VDAC offsets, pattern-match masks, sample counters, statistic counter enables, valid-loss clear/control, and statistic stop.

Most masks are 16-bit-wide register masks with `L` suffix literals. Some fields are multi-bit packed values, such as cursor levels, pstate/rate/width fields, VCO frequency tune, DCC DAC codes, statistic counts, and adaptation status/tap values. Single-bit fields often appear in value/override-enable pairs, so consumers usually need to program both the field and its corresponding `*_OVRD_EN` bit.

## Dependencies

- This header depends on consumers using the exact generated macro names. Token-pasting register helper macros in AMDGPU display/DPCS code are likely to reference field names rather than raw literals.
- The matching generated offset header for DPCS 4.2.0 is required to turn these field definitions into actual MMIO accesses. This chunk supplies bit positions and masks, not register addresses.
- The semantic meaning of fields depends on the DPCS/PHY hardware specification and the generator database for ASIC register maps. The comments and macro names expose intent, but not reset values, access type, timing constraints, or side effects.
- Lane 0 and lane 1 blocks are structurally related. Some lane 1 RX-specific blocks have no visible lane 0 counterpart in this chunk because earlier or later chunks contain different portions of the full header.
- Driver code that programs link training, PHY power state transitions, RX adaptation, CDR/VCO calibration, DCC DAC calibration, LBERT tests, and debug/statistics counters is outside this chunk.

## Risks And Invariants

- Generated-register fidelity is the primary invariant. Any changed numeric shift or mask can silently program the wrong hardware bits while still compiling cleanly.
- Field mask and shift pairs must remain synchronized. For example, a six-bit cursor mask must match its shift position, and a one-bit override-enable mask must match the adjacent enable field.
- Many controls are value/override-enable pairs. Updating only the value mask or only the override-enable mask can leave software writes ineffective or unexpectedly force hardware behavior.
- Reserved masks should not be treated as safe scratch fields. Their presence describes bit coverage, not supported software ownership.
- Lane prefixes are part of the hardware identity. Accidentally substituting a lane 0 macro for a lane 1 macro, or vice versa, can target an equivalent-looking field on the wrong physical lane.
- Repeated pstate, counter, pattern-match, and calibration register shapes are intentionally similar. Automated duplicate detection must account for lane/register repetition and should not assume repeated masks indicate copy/paste mistakes.
- This requested range starts after the initial shifts for `DPCSSYS_CR1_LANE0_DIG_ASIC_TX_OVRD_IN_1` and ends before the final mask for `DPCSSYS_CR1_LANE1_DIG_ANA_TX_EQ_OVRD_OUT_0`; chunk-local completeness checks must account for those boundary splits.
- Some names contain generated spelling quirks, such as `ORVD` in `SHIFT_MASTER_LANE_ORVD_EN`. Consumers may depend on the exact misspelled token, so cleanup renames would be source-incompatible.

## Unresolved Cross-Chunk References

- Lines 26284-26293 immediately before this chunk contain the comment header and initial `__SHIFT` macros for `DPCSSYS_CR1_LANE0_DIG_ASIC_TX_OVRD_IN_1`; this chunk only contains the last two shifts and all visible masks for that register.
- Line 28652 immediately after this chunk contains `DPCSSYS_CR1_LANE1_DIG_ANA_TX_EQ_OVRD_OUT_0__TX_EQ_OVRD_EN_MASK`, completing the register that begins at line 28646.
- Subsequent chunks contain the rest of lane 1 analog TX EQ override registers and any later lane/register groups, plus the eventual end of the generated header.
- Earlier chunks contain preceding lane 0 ASIC TX override definitions and likely the full context for lane 0 RX blocks not visible here.
- The offset header, base-address data, and MMIO helper code needed to map these masks/shifts to concrete register reads and writes are outside this chunk.
- Reset values, read/write permissions, self-clearing behavior, hardware sequencing requirements, and timing constraints are not visible in this generated mask header and must be recovered from hardware documentation or consuming driver code.


### chunk_2b8601319a20_0013 lines 28652-31014

# Chunk Research: chunk_2b8601319a20_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`
Line range: 28652-31014

## Scope

This chunk is a middle slice of the generated DPCS 4.2.0 shift/mask header used by AMD display code. It contains C preprocessor field definitions for DisplayPort/PHY CR1 lane registers, not executable implementation. The range starts at the final mask of `DPCSSYS_CR1_LANE1_DIG_ANA_TX_EQ_OVRD_OUT_0`, continues through the remaining lane 1 analog TX/RX status and override blocks, then covers the beginning and most of the lane 2 CR1 register-field map through the first three shift macros of `DPCSSYS_CR1_LANE2_DIG_ANA_RX_ANA_SIGNALS_CHANGES_ENABLE`.

The visible content is entirely `#define` constants grouped by `//<register>` comments. It contributes 2,138 macro definitions across 226 visible register blocks. Each block defines `__SHIFT` and `MASK` constants for one register's bitfields.

## APIs And Data Defined

- The public API surface is generated macro data named like `DPCSSYS_CR1_LANE<n>_<REGISTER>__<FIELD>__SHIFT` and `DPCSSYS_CR1_LANE<n>_<REGISTER>__<FIELD>_MASK`.
- The macros are meant to pair with indexed register offsets from `dpcs_4_2_0_offset.h`, for example `ixDPCSSYS_CR1_LANE1_DIG_ANA_RX_CAL`, `ixDPCSSYS_CR1_LANE2_DIG_TX_PWRCTL_TX_PSTATE_P0`, and `ixDPCSSYS_CR1_LANE2_DIG_RX_ADPTCTL_ADPT_CFG_0`.
- Lane 1 content in this slice covers analog TX equalization continuation, RX control/power/VCO/calibration/DAC/AFE/scope/slicer/IQ control, analog status, RX termination, MPHY and signal-detect overrides, TX DCC DAC overrides, TX measurement/power/ATB/misc/reserved registers, RX clock/CDR/slicer/power/squelch/calibration/ATB/reserved registers.
- Lane 2 content starts with ASIC override/input/output blocks, then includes TX and RX ASIC state fields, power-state definitions, DCC DAC controls, TX clock align and LBERT, RX power states and power-up timing, RX VCO calibration controls/status, RX alignment and LBERT, CDR/DPLL controls, adaptation controls/status, RX statistic/match/counter controls, MPHY low-speed PWM/termination timing, and analog TX/RX override/calibration blocks.
- Common field categories include enable bits, reset bits, data-rate fields, power-state fields (`P0`, `P0S`, `P1`, `P2`), override enable bits, calibration controls, self-clear disable bits, status/counter fields, reserved bit ranges, and readback/status fields.
- Masks use `L`-suffixed hexadecimal constants. Most registers in this chunk are 16-bit shaped, with masks such as `0x00008000L` or `0x0000FFFCL`; some related DPCS versions use shorter mask spelling, so local consumers should treat the exact spelling here as this ASIC header's generated contract.

## Control Flow

There is no runtime control flow in this chunk. Inclusion and use are compile-time only.

The typical consuming flow is:

1. A DCN/DPCS implementation includes `dpcs_4_2_0_offset.h` and this `dpcs_4_2_0_sh_mask.h` header.
2. Register helper macros paste a register token into offset, shift, and mask names.
3. Driver code reads or updates an indexed DPCS register with the `ixDPCSSYS_*` offset, then uses the `__SHIFT` and `_MASK` macros to extract or compose a field.
4. The resulting MMIO/register-index operation programs or observes lane PHY state.

This chunk therefore affects control flow indirectly. Incorrect shifts or masks can cause callers to write the wrong bitfields for link training, lane power sequencing, calibration, loopback/BERT, DPLL/CDR tuning, adaptation, or analog override programming.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe hardware state layout for CR1 lane 1 and lane 2 DPCS registers.
- State represented here includes TX equalization and termination, RX CDR/VCO and DAC calibration, analog front-end gain/CTLE/slicer controls, PHY power state controls, DCC DAC controls, MPHY low-speed controls, adaptation engine configuration/status, CDR/DPLL configuration, RX statistics/counters, LBERT error controls, and ASIC-side override signals.
- `RESERVED*` fields are explicitly present. They are still part of the ABI surface because generated field macros may be used by diagnostics or register dump tooling, but consumers should normally avoid writing non-default values into reserved ranges.
- Several controls expose one-shot or self-clearing behavior through fields ending in `SELF_CLEAR_DISABLE`, such as term-code clocks, DAC controls, VCO tune clocks, phase-adjust clocks, and AFE update signals. The macros only describe bits; the required timing/sequence is outside this chunk.
- Lane 1 and lane 2 register families repeat similar analog field layouts. The lane number is part of the macro name and prevents token-pasting consumers from accidentally reusing lane 1 masks for lane 2 offsets.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c` includes this header together with `dpcs/dpcs_4_2_0_offset.h`, making these masks part of the DCN 3.1 resource build for Yellow Carp-era display hardware.
- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h`; this chunk's register comments correspond to `ixDPCSSYS_CR1_*` indexed offsets there.
- Register access depends on AMD display register helper infrastructure such as `reg_helper.h` and the broader DC resource/link encoder/PHY programming code that token-pastes register and field names.
- Closely related generated headers exist for DPCS 3.1.4, 4.2.2, and 4.2.3. They show similar register families, but this file remains the DPCS 4.2.0 contract and should not be mechanically substituted without ASIC validation.

## Risks And Invariants

- The primary invariant is exact hardware bitfield fidelity. A one-bit shift or mask error can silently alter a different PHY field while still compiling.
- Token-pasting consumers require exact macro names, including lane number, register block, field name, and `__SHIFT`/`_MASK` suffix. Renaming for readability would be a source break.
- Start and end boundaries are incomplete: line 28652 completes a register block begun before this chunk, and line 31014 starts a register block whose masks continue after this chunk. Chunk-local validators must not treat these as malformed by themselves.
- Lane 1 and lane 2 blocks are highly repetitive. Copy/paste or generator drift can compile cleanly while mapping a field to the wrong lane or wrong power/adaptation sub-block.
- Reserved masks often cover most of the 16-bit register. Update helpers must preserve reserved bits unless hardware documentation explicitly says otherwise.
- Self-clearing and calibration fields carry sequencing risk. The mask header does not encode wait conditions, polling requirements, or ordering constraints needed by safe hardware programming.
- Status and counter fields, such as VCO calibration status, CDR status, adaptation status, statistic counters, and LBERT error fields, may be read-only in hardware even though the header does not express access permissions.

## Unresolved Cross-Chunk References

- The `DPCSSYS_CR1_LANE1_DIG_ANA_TX_EQ_OVRD_OUT_0` shift macros and earlier masks are in the preceding chunk; this chunk only contains its `TX_EQ_OVRD_EN_MASK`.
- The masks for `DPCSSYS_CR1_LANE2_DIG_ANA_RX_ANA_SIGNALS_CHANGES_ENABLE` and subsequent lane 2 analog status/termination blocks are in the following chunk.
- The file prologue, include guard, license, and earlier DPCS lane 0/lane 1 definitions are outside this range.
- The generated offset values, default reset values, and any access-type metadata are not present in this chunk and must be resolved from neighboring generated DPCS headers or hardware register database sources.
- The runtime functions that sequence DPCS PHY programming are outside this header; this chunk cannot confirm whether every visible field is actively used by the driver or only exposed for completeness/register dumps.


### chunk_b5cc6dc6db01_0014 lines 31015-33380

# Chunk Research: chunk_b5cc6dc6db01_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`
Line range: 31015-33380

## Scope

This chunk is a middle slice of the generated DPCS 4.2.0 shift/mask header for AMD display PHY/control registers. It is data-only C preprocessor content: no functions, structs, enums, or executable statements are defined here.

The requested range starts inside the mask half of `DPCSSYS_CR1_LANE2_DIG_ANA_RX_ANA_SIGNALS_CHANGES_ENABLE`, then covers the end of CR1 lane 2 digital/analog RX and TX field definitions, a large CR1 lane 3 register-field span, common raw PHY/MPLL fields, raw lane 0 PCS crossbar fields, and the beginning of raw lane 0 FSM fast-status fields. The range ends inside `DPCSSYS_CR1_RAWLANE0_DIG_FSM_FAST_RX_PWRUP`: the `RESERVED_15_1_MASK` macro for that register is on the next line outside this chunk.

## APIs And Data Defined

- The public surface is 2,138 `#define` macros that expose bit shifts and masks for DPCS indexed registers.
- Macro names follow the generated shape `DPCSSYS_CR1_<REGISTER>__<FIELD>__SHIFT` and `DPCSSYS_CR1_<REGISTER>__<FIELD>_MASK`.
- The chunk contains 1,068 visible `__SHIFT` macros and 1,070 visible `_MASK` macros. The extra visible masks come from chunk boundaries: line 31015 starts after the matching shifts for `DPCSSYS_CR1_LANE2_DIG_ANA_RX_ANA_SIGNALS_CHANGES_ENABLE`, and line 33380 ends before one mask for `DPCSSYS_CR1_RAWLANE0_DIG_FSM_FAST_RX_PWRUP`.
- Every value is a numeric preprocessor constant, commonly a low-bit shift such as `0x0`, `0x1`, or `0xf`, and a mask literal such as `0x00000001L`, `0x0000FFFEL`, or `0x00008000L`.
- The chunk describes field layout only. The matching register indexes live in `dpcs_4_2_0_offset.h`, for example `ixDPCSSYS_CR1_LANE3_DIG_ASIC_TX_OVRD_IN_0 0x1301` and `ixDPCSSYS_CR1_RAWLANE0_DIG_FSM_FAST_RX_PWRUP 0x302f`.

Major visible register families include:

- CR1 lane 2 digital/analog tail fields: RX analog phase-adjust clock, status, termination override, MPHY/PWM override, signal-detect thresholds/calibration, TX DCC DAC override, fast-start/loopback override, TX analog measurement/power/ATB/DCC/term/misc registers, and RX clock/CDR/SLC/power/signal-detect/calibration/ATB registers.
- CR1 lane 3 ASIC-facing fields: lane override, TX override inputs and outputs, RX override outputs, ASIC input/output mirrors, P-state/rate/width/MPLL/data-enable fields, and term/equalization fields.
- CR1 lane 3 TX power-control and calibration fields: P-state programming, power-up timing, DCC CR bank address/data, DCC DAC control/range/select/ack/address, clock alignment, and LBERT control.
- CR1 lane 3 RX statistic fields: load values, data masks, match controls, statistic controls, sample counts, statistic counters, calibration compensation clock control, and statistic stop control.
- CR1 lane 3 analog TX fields: TX override output, term-code override, EQ override banks, status, DCC DAC override, measurement, power override, ATB buses, term code/control, override clocks, and miscellaneous/reserved registers.
- CR1 raw common fields: common control, MPLLA/MPLLB override and SSC controls, lane FSM extension, MPLL state, TX calibration code, SRAM init done, OCLA, SUP analog override, PCS/FW IDs, AON RTUNE RX/TX values for 0-7, SRAM bitline config, power-gate override, supply override, VREF stats, resistor override, reference range, and misc config.
- CR1 raw lane 0 PCS/XF fields: TX/RX override inputs and outputs, TX/RX PCS input/output mirrors, adaptation ACK/FOM, directed TX pre/main/post cursor requests, lane number, reserved registers, ATE override, RX EQ and termination override fields, RX PH2 calibration, and TX/RX reset/request/data-enable controls.
- CR1 raw lane 0 FSM fields: manual FSM override control, memory address monitor, status monitor, and single-bit fast flags for RX startup/adapt/calibration/bypass/reference/IQ, supply, TX common mode, TX RX detect, and the visible part of RX power-up.

## Control Flow

There is no runtime control flow in this chunk. These macros are consumed by display driver code through token-pasting register helpers that combine a register name with its `__SHIFT` and `_MASK` field constants.

Typical consuming flow:

1. A DCN implementation includes `dpcs_4_2_0_offset.h` and `dpcs_4_2_0_sh_mask.h`.
2. Register-table macros record indexed-register offsets such as `ixDPCSSYS_CR1_*` and field descriptors built from `DPCSSYS_CR1_*__FIELD__SHIFT` plus `DPCSSYS_CR1_*__FIELD_MASK`.
3. Read/modify/write helpers use the shift and mask constants to clear, insert, extract, or test a field in a 16-bit-style hardware register value carried in a 32-bit C integer.
4. The resulting register access affects PHY lane setup, TX/RX power sequencing, PLL/common control, adaptation, equalization, calibration, test/ATE paths, and status polling.

Because this header is compile-time data, control-flow risk is indirect: an incorrect field constant can cause later code to write the wrong bit, miss a status bit, or preserve/overwrite reserved bits while the surrounding C control flow still appears correct.

## State And Data Effects

- The chunk itself has no mutable state and performs no IO.
- Its constants define how later MMIO/indirect-register access interprets DPCS register state.
- Consumer-visible state includes lane 2 and lane 3 analog TX/RX state, CR1 lane 3 link power and rate controls, signal detection, termination, TX equalization, DCC calibration, MPHY/PWM controls, raw common MPLLA/MPLLB and AON calibration state, raw lane 0 PCS TX/RX request/reset/data-enable paths, RX adaptation/equalization values, and raw lane 0 FSM status/fast flags.
- Reserved masks are part of the state contract. Even though fields named `RESERVED_*` are not normal software knobs, their masks document occupied bits and help preserve unknown hardware state during updates.
- Many override fields appear in value/enable pairs, such as `*_OVRD_VAL` plus `*_OVRD_EN`, or data fields plus `*_OVRD_EN`. Correct consumers must set both the desired value field and its enable bit when forcing hardware behavior.
- Some status-oriented fields are readback/monitor fields, for example RX/TX analog status, DCC DAC ACK, statistic counters, FSM state, and calibration result bits. Writing to these as if they were normal controls would be hardware-contract dependent and risky.

## Dependencies

- The matching offset/index header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h`; this chunk's field macros are meaningful only when paired with the matching `ixDPCSSYS_CR1_*` register constants.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c` directly includes both `dpcs/dpcs_4_2_0_offset.h` and `dpcs/dpcs_4_2_0_sh_mask.h` for the DCN 3.1 resource implementation.
- Field consumers use AMD display register helper patterns such as `LE_SF(...)`, `SRI_IX(...)`, and lower-level register update helpers from `reg_helper.h` and the DC link/resource code.
- Neighbor generated DPCS headers, including `dpcs_3_1_4_sh_mask.h`, `dpcs_4_2_2_sh_mask.h`, and `dpcs_4_2_3_sh_mask.h`, contain corresponding generated fields for related ASIC revisions. They are useful for comparison but are not interchangeable contracts.
- Hardware semantics ultimately depend on the DPCS register specification or generator database, which is not present in this chunk.

## Risks And Invariants

- Exact generated-register fidelity is the main invariant. A one-bit shift error or mask-width error can silently corrupt link training, PHY power sequencing, calibration, or status handling.
- Shift and mask pairs must remain aligned by register and field name. The header relies on token-pasting users finding the exact `__SHIFT` and `_MASK` spellings.
- The chunk is not syntactically or semantically standalone. It starts after shifts for `DPCSSYS_CR1_LANE2_DIG_ANA_RX_ANA_SIGNALS_CHANGES_ENABLE` and ends before the final mask for `DPCSSYS_CR1_RAWLANE0_DIG_FSM_FAST_RX_PWRUP`.
- Reserved fields must not be casually removed. They describe valid bit coverage and help avoid accidental reserved-bit writes when composing masks.
- Override value/enable pairs are easy to misuse: setting a value without the corresponding enable generally does not force hardware, while enabling an override with a stale value can force the wrong state.
- Register families are heavily repeated across lanes and ASIC revisions. Copying a lane 2 field into lane 3, CR0 into CR1, or raw lane 0 into another raw lane can compile if the name exists elsewhere but target the wrong hardware path.
- Some masks use full 32-bit-looking literals for 16-bit register layouts, while sibling ASIC headers sometimes use shorter literal formatting. Formatting differences should not be treated as semantic differences unless the numeric value changes.
- Generated ordering mirrors the register database and matching offset header. Reordering may not affect preprocessing directly, but it makes cross-file audits and generated diffs harder and can hide accidental insert/delete drift.

## Unresolved Cross-Chunk References

- Lines before 31015 contain the shifts and register comment for `DPCSSYS_CR1_LANE2_DIG_ANA_RX_ANA_SIGNALS_CHANGES_ENABLE`; this chunk only sees its three mask macros.
- Line 33381 contains `DPCSSYS_CR1_RAWLANE0_DIG_FSM_FAST_RX_PWRUP__RESERVED_15_1_MASK`, completing the register that begins at line 33377.
- The rest of raw lane 0 FSM status/fast/control fields continues after this range, including VCO wait/calibration, common-calibration status, continuous calibration/adaptation flags, lock/IRQ fields, and later raw lane blocks.
- The matching `ixDPCSSYS_CR1_*` register offsets are outside this file in `dpcs_4_2_0_offset.h`; absolute indexed-register addressing cannot be validated from this chunk alone.
- The C code that decides when to program these fields is outside the chunk, primarily in DCN resource/link encoder and register-helper users.
- The source generator or hardware register specification is outside the repository slice, so the reason for gaps, reserved regions, and field widths cannot be independently proven from this range alone.


### chunk_357c098c24e2_0015 lines 33381-35769

# Chunk Research: chunk_357c098c24e2_0015

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`  
Line range: 33381-35769

## Scope

This chunk is a generated-style AMD DPCS 4.2.0 register shift/mask header segment. It contains only C preprocessor `#define` constants for bit shifts and masks; it defines no functions, structs, enums, storage, or executable control flow.

The range starts mid-register with the final visible mask for `DPCSSYS_CR1_RAWLANE0_DIG_FSM_FAST_RX_PWRUP`, continues through many RAWLANE0, RAWLANE1, and RAWLANE2 register-field definitions, and ends mid-register at the first shift definition for `DPCSSYS_CR1_RAWLANE2_DIG_IRQ_CTL_LANE_XCVR_MODE_IRQ_CLR`.

Major visible areas:

- Tail of RAWLANE0 FSM fast-RX/common-calibration fields, followed by RAWLANE0 interrupt, PMA crossbar, TX/RX control, and PCS/ATE override fields.
- RAWLANE1 PCS transmit/receive interface fields, reserved registers, ATE and equalization/termination controls, RX phase-2 calibration, FSM status/fast-path flags, interrupt controls, PMA crossbar fields, TX/RX control, and PCS/ATE override fields.
- RAWLANE2 PCS transmit/receive interface fields, reserved registers, ATE and equalization/termination controls, RX phase-2 calibration, FSM status/fast-path flags, and the beginning of interrupt controls.

## APIs And Macro Surface

The public surface is macro-only. Each field is exposed through the generated naming convention:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Consumers combine these constants with matching register addresses from the DPCS 4.2.0 offset/address headers and with AMDGPU register helpers such as generated `REG_SET`, `REG_UPDATE`, `REG_GET`, or equivalent bitfield utilities elsewhere in the driver.

Visible macro families include:

- `DPCSSYS_CR1_RAWLANE[0-2]_DIG_PCS_XF_TX_*`: PCS transmit-side override/input/output surfaces, including TX request/reset, TX rate, P-state, width, power state, clock mode, `tx2rx` loopback, electrical-idle, TX DCC, TX de-emphasis/pre/post/main cursor coefficients, termination, VBOOST, idle detect, and related bypass/override enable bits.
- `DPCSSYS_CR1_RAWLANE[1-2]_DIG_PCS_XF_RX_*`: PCS receive-side override/input/output/status surfaces, including RX request/reset, rate, P-state, width, power state, termination, adaptation request/disable, calibration request/disable, equalization modes and overrides, signal detect, PLL lock, LOS, EQ/FOM status, and RX-to-TX coefficient direction fields.
- `DPCSSYS_CR1_RAWLANE[1-2]_DIG_PCS_XF_ATE_*`: ATE-oriented RX/TX override controls for BIST, data enables, scan controls, PRBS/test-bus selections, forced idle, clock enables, and test-mode plumbing.
- `DPCSSYS_CR1_RAWLANE[0-1]_DIG_PMA_XF_*`: PMA interface override/in/out fields for lane mode, supersets, TX/RX PMA controls, MPHY controls, retune control, RX adaptation override, TX/RX resets, rate/divider state, power and DCC state, EQ update, and adaptation status.
- `DPCSSYS_CR1_RAWLANE[0-1]_DIG_TX_CTL_*` and `DPCSSYS_CR1_RAWLANE[0-1]_DIG_RX_CTL_*`: local TX/RX FSM, clock, data-enable override, LOS mask, OCLA, and continuous calibration/adaptation status fields.
- `DPCSSYS_CR1_RAWLANE[0-2]_DIG_FSM_*`: finite-state-machine controls and monitors, including FSM override control, memory/status monitor fields, one-bit fast RX/TX calibration phase indicators, common calibration status, fast flag aggregation, CR register/memory locks, TX DCC flags/status, TX EQ update flag, RCAL status, and RX IQ phase offset.
- `DPCSSYS_CR1_RAWLANE[0-2]_DIG_IRQ_CTL_*`: per-lane IRQ status, clear, and mask fields for RX/TX reset/request, RX rate/P-state, RX adaptation request/disable, lane transceiver mode, RX phase-2 calibration request/disable, RX-to-TX serial loopback enable, and DCC on-demand events. RAWLANE2 IRQ definitions continue beyond this chunk.

## Control Flow

There is no runtime control flow in this chunk. The constants describe hardware bit positions and masks used by external code to implement control flow through MMIO operations.

The implied hardware programming flows are visible from the register groupings:

- PCS and PMA override registers let software force or mask lane-level TX/RX requests, resets, rates, widths, P-states, power states, loopback, electrical-idle, equalization, adaptation, and termination values before or during link bring-up.
- FSM registers expose lane state-machine override bits and status monitors. Consumers likely poll `*_STATUS_MON`, common-calibration `*_DONE`, DCC status, and fast flag bits while sequencing calibration and adaptation.
- IRQ registers separate event status, write/clear-style clear registers, and mask registers, implying consumers can enable a subset of lane events, observe status bits, and clear latched events after handling.
- TX/RX control blocks expose local FSM and clock controls plus OCLA enable points, suggesting debug/observability flows around lane state and continuous calibration/adaptation status.
- ATE and test override fields are intended for manufacturing, debug, or validation paths rather than ordinary display link operation, but the header itself does not enforce that separation.

## State Represented

The chunk models register state for several RAWLANE instances as bit-level constants:

- Lane control state: request/reset bits, rate selection, P-state, width, power state, divider state, transceiver mode, clock mode, and TX/RX direction-control fields.
- Calibration and adaptation state: fast RX startup/adapt/AFE/DFE/bypass/reference-level/IQ/VCO phases, continuous calibration/adaptation flags, common MPLL/RCAL init/done status, DCC flags/status, phase-2 calibration request/disable, and RX adaptation acknowledge/FOM fields.
- Override state: PMA/PCS override enable bits and override values for TX/RX request/reset/rate/P-state/width/power, loopback, electrical idle, termination, VBOOST, EQ modes, and RX data enable.
- Interrupt state: per-event IRQ status bits, matching `_CLR` bits, and mask bits, including broader `IRQ_MASK` fields and second TX-focused `IRQ_MASK_2` fields.
- Debug/test state: OCLA enable bits, ATE BIST/test-bus/scan/PRBS controls, forced TX/RX idle/data enables, and FSM memory/status monitor fields.
- Reserved fields: most 16-bit registers include explicit `RESERVED_*` shift and mask definitions, usually covering unused high bits such as `RESERVED_15_1`, `RESERVED_15_2`, or broader gaps.

## Dependencies

This header depends on the broader generated AMD ASIC register ecosystem:

- Matching DPCS 4.2.0 register address or offset definitions, likely in sibling generated headers, are required to pair these masks with actual MMIO addresses.
- AMDGPU display/link code must use the same macro naming convention to compose, update, and extract bitfields.
- Correctness depends on the hardware specification and generator inputs that produced both this `*_sh_mask.h` file and the corresponding offset/address file.
- Adjacent chunks are required for complete register definitions where this range begins or ends mid-register, and for comparing repeated RAWLANE blocks across all lane instances.

No local include, type, function, or global-data dependency is introduced by this chunk itself.

## Risks

- The line range starts with only `DPCSSYS_CR1_RAWLANE0_DIG_FSM_FAST_RX_PWRUP__RESERVED_15_1_MASK`; the field's comment and shift/mask for `FAST_RX_PWRUP` are outside the range. A per-file report must merge this with the previous chunk to avoid treating the register as incomplete.
- The line range ends after `DPCSSYS_CR1_RAWLANE2_DIG_IRQ_CTL_LANE_XCVR_MODE_IRQ_CLR__LANE_XCVR_MODE_IRQ_CLR__SHIFT`; its reserved shift and masks are outside the range.
- Many RAWLANE blocks are mechanically repeated. A generator or copy/paste mismatch between RAWLANE0, RAWLANE1, and RAWLANE2 would compile cleanly but could misprogram a lane field at runtime.
- The header cannot distinguish read-only status, write-one-to-clear, self-clearing, or ordinary read/write fields. Names such as `_IRQ_CLR`, `_STATUS`, `_DONE`, `_PENDING`, and `_OVRD` imply semantics that must be confirmed in register documentation or consumers.
- Most registers appear 16-bit-wide by mask shape, but the constants are represented as `L` suffixed integer masks. Consumer code must use the correct access width and avoid writing reserved bits when composing full register values.
- Debug/test fields such as ATE, OCLA, PRBS, BIST, scan, and forced idle controls are exposed with the same macro strength as normal operational controls. Incorrect use in production link setup could disrupt lane bring-up or calibration.
- Some fields encode multi-bit signed or range-like values, such as EQ deltas, TX coefficient controls, adaptation FOM, IQ phase offset, and lane number. This header only gives bit placement, not valid value ranges or encoding meaning.

## Unresolved Cross-Chunk References

- Previous chunk: needed to complete `DPCSSYS_CR1_RAWLANE0_DIG_FSM_FAST_RX_PWRUP` and to identify the RAWLANE0 FSM register blocks immediately preceding `FAST_RX_VCO_WAIT`.
- Previous chunk: needed to determine whether RAWLANE0 has the same leading PCS transmit/receive blocks that RAWLANE1 and RAWLANE2 show in this range.
- Next chunk: needed to complete `DPCSSYS_CR1_RAWLANE2_DIG_IRQ_CTL_LANE_XCVR_MODE_IRQ_CLR` and the rest of RAWLANE2 IRQ clear/status definitions.
- Next chunk: likely continues RAWLANE2 IRQ, PMA, TX/RX control, and PCS/ATE definitions that would make RAWLANE2 comparable with RAWLANE0 and RAWLANE1.
- External consumers: needed to establish which fields are polled, which are written as commands, which are read-only status, and whether reserved masks are ever used for preservation during read-modify-write.


### chunk_7c3d01443b36_0016 lines 35770-38172

# Chunk Research: chunk_7c3d01443b36_0016

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`  
Line range: 35770-38172

## Scope

This chunk is a generated AMD DPCS 4.2.0 register shift/mask header segment. It does not define C functions, structs, enums, storage, or executable control flow. Its API surface is preprocessor constants used by register access code elsewhere in the AMDGPU DRM driver to compose, extract, and preserve bitfields in 16-bit DPCS/CR1 lane registers.

The chunk starts inside the `DPCSSYS_CR1_RAWLANE2_DIG_IRQ_CTL_LANE_XCVR_MODE_IRQ_CLR` macro block: the field comment and first field shift are immediately before line 35770. It ends inside `DPCSSYS_CR1_RAWAONLANE1_DIG_RX_OVRD_OUT_3`: only the first two mask macros for that register are in range, while the remaining masks and next register begin after line 38172.

## Exported Macro API

The chunk contains 2,098 `#define` constants: 1,051 field `__SHIFT` constants and 1,047 field `_MASK` constants. Each register block is introduced by a `//<REGISTER>` comment and then emits one macro per field shift plus one macro per field mask. Consumers are expected to use the register-name/field-name convention:

- `DPCSSYS_CR1_<lane/register>__<field>__SHIFT` gives the bit offset.
- `DPCSSYS_CR1_<lane/register>__<field>_MASK` gives the pre-shifted bit mask.
- `RESERVED_*` fields mark bits that should normally be preserved or ignored by software.

Major register families visible in this chunk:

- `RAWLANE2`: IRQ status/clear bits, PMA transfer overrides, TX/RX control, PCS ATE overrides, and PCS TX override tail from lines 35770-36190.
- `RAWLANE3`: PCS TX/RX overrides and status, FSM calibration/status/fast flags, IRQ status/clear/mask bits, PMA transfer overrides, TX/RX control, and PCS ATE override blocks from lines 36191-37275.
- `RAWAONLANE0`: always-on lane analog/adaptation state and controls from lines 37276-37801.
- `RAWAONLANE1`: the same always-on lane analog/adaptation pattern begins at line 37802 and continues through the chunk end at line 38172.

## Functional Areas

### Interrupt Control

The chunk covers single-bit interrupt state and clear registers for lane events such as RX phase-2 calibration request/disable, RX-to-TX serial loopback enable, DCC on-demand, TX reset, and TX request. For `RAWLANE3`, it also includes reset-return request, RX reset/request/rate/pstate/adapt request/adapt disable, paired clear registers, and aggregate IRQ mask registers.

The macro shape is regular: event registers expose the event bit at bit 0 with `RESERVED_15_1`, while mask registers pack multiple event mask bits into low positions and reserve the upper range. Register-access code must choose the correct status, clear, or mask register; the header only provides bit positions.

### PMA Transfer and Override Controls

For `RAWLANE2` and `RAWLANE3`, `DIG_PMA_XF_*` macros describe the PCS/PMA interface:

- MPLL lane/supervisor state override inputs and PMA-observed state inputs.
- TX override output fields for request, reset, beacon, async drive/enable, DWORD clock sync, serial loopback, and PMA data enable.
- RX override output fields for request, reset, parallel loopback, and PMA data enable.
- PMA acknowledgement inputs for TX and RX, lane RTUNE request/acknowledge, MPHY PWM/term control override fields, and RX adaptation override output.

These constants are state-control API for low-level link bring-up, testing, and power/clock coordination. The fields are mostly 1-bit value/enable pairs, so callers must set both override value and override enable fields consistently.

### TX/RX Lane Control

`DIG_TX_CTL_*` and `DIG_RX_CTL_*` blocks define finite-state-machine overrides and status mirrors for TX/RX control. Visible fields include TX/RX request/reset override value and enable bits, forced request/reset bits, rate-change and PMA data-enable controls, clock control fields, DCC continuous status, off-channel/adaptation continuous status, LOS mask count, and OCLA/UPCS OCLA monitor values.

The `*_FSM_CTL` blocks are stateful control points: incorrect use can force reset/request states or bypass normal lane sequencing. The `*_STATUS` and `*_OCLA` fields are readback/monitor surfaces rather than procedural code.

### PCS Interface and ATE Overrides

The `DIG_PCS_XF_*` blocks expose PCS-facing fields for both normal lane operation and automated test equipment paths:

- TX override input fields include pstate, low-power detect, width, rate, MPLL selection/enables, master MPLL state override, async enable, beacon, preset, coefficients, de-emphasis, predriver, and TX data/async data override fields.
- RX override/input fields include pstate, termination, width, rate, MPLL selection/enables, master MPLL state override, polarity inversion, VGA/CTLE/DFE controls, adaptation controls, phase calibration, adaptation acknowledgements/FOM, and directed TX pre/main/post values.
- ATE override input blocks define high-density override controls for RX and TX analog/test fields, including termination, power, PLL, signal-detect, clock, data, reset, loopback, and PMA data enable controls.

The chunk transitions from `RAWLANE2` PCS TX override tail to `RAWLANE3` PCS blocks at line 36191. The `RAWLANE3` section is more complete in this chunk than the `RAWLANE2` view; earlier `RAWLANE2` PCS blocks are cross-chunk dependencies.

### FSM and Calibration Flags

`RAWLANE3_DIG_FSM_*` blocks define override and monitor bits for lane FSM behavior. Covered registers include FSM override control, memory address/status monitors, fast-path calibration controls for RX startup/adapt/AFE/DFE/bypass/reference/IQ/VCO and TX common-mode/RX-detect, common calibration MPLL/RCAL status, CR lock, TX DCC flags/status, TX equalization update flag, RX IQ phase offset, and combined fast flags.

These are not function calls, but they materially influence control flow in firmware/hardware state machines. Driver code using these masks can bypass or accelerate hardware calibration stages.

### Always-On Lane Analog/Adaptation Registers

The `RAWAONLANE0` and `RAWAONLANE1` sections define always-on lane masks for analog offsets, adaptation results, and calibration controls:

- AFE/CTLE IDAC offsets, RX IQ/adaptation FOM, DFE summer/phase/data/bypass/error offsets, DFE even/odd reference levels, phase adjust linear/map values, and RX IQ phase adjust.
- MPLLA/MPLLB coarse tune, MPLL disable, common calibration status, and initial power-up done bits.
- Adaptation readbacks for ATT/VGA/CTLE/DFE taps, adaptation done, generic `ADPT_CTL_0` through `ADPT_CTL_7`, and fast flag sets.
- TX/RX disable override, LOS mask count, signal-detect filter/statistics, RX signal-detect/squelch/termination override outputs, RX signal-detect calibration/code fields, RX VREF/DCC/calibration code fields, TX DCC bank/config fields, firmware config fields, and lane transceiver mode override/input fields.

`RAWAONLANE0` is complete through `TX_DCC_CONFIG` in this chunk. `RAWAONLANE1` mirrors the early and middle subset but is truncated during `RX_OVRD_OUT_3`.

## Control Flow and State

There is no CPU-side branch, loop, or call control flow in this chunk. The relevant control flow is indirect:

- Software includes this header and uses these constants in read/modify/write sequences against memory-mapped DPCS registers.
- Value/enable override pairs define whether hardware FSM state or software-forced values drive lane behavior.
- IRQ status/clear/mask fields feed interrupt handling flows in other source files.
- Calibration and fast flag masks alter hardware/firmware sequencing for link training, receiver adaptation, DCC, VREF, signal detect, and MPLL/RCAL state.

No mutable C state is declared here. Hardware register fields represented by the macros are the state. Reserved masks are part of the state contract because write paths must avoid unintentionally changing reserved bits.

## Dependencies

This header segment depends on the wider generated ASIC register header set for actual register offsets, include guards, and consumers:

- Register address definitions are expected in companion DPCS 4.2.0 offset/header files, not in this `_sh_mask.h` chunk.
- Callers in AMDGPU display/link code must pair these masks with register access helpers such as read/modify/write macros in the DRM AMD codebase.
- Macro naming and bit positions must remain synchronized with the hardware register database used to generate this file.
- Cross-lane repetition implies consumers may select lane-specific macro names directly rather than computing lane offsets from a generic field schema.

## Risks

- The chunk boundaries split two register blocks. A chunk merge must recover the missing `RAWLANE2...LANE_XCVR_MODE_IRQ_CLR` field shift from the previous chunk and the remaining `RAWAONLANE1...RX_OVRD_OUT_3` masks from the next chunk.
- Many override registers contain adjacent value/enable fields. Setting an override value without its enable, or enabling an override with a stale value, can produce misleading behavior during link training or hardware debug.
- Reserved fields are explicitly masked. Write code that constructs full register values without preserving reserved bits can corrupt undocumented hardware state.
- Similar names repeat across `RAWLANE2`, `RAWLANE3`, `RAWAONLANE0`, and `RAWAONLANE1`; copy/paste mistakes can target the wrong lane or the wrong side of the PCS/PMA boundary.
- Some field names carry generated spelling quirks such as `TRESH` and lowercase `data`. Consumers must use the exact macro spelling.
- The header has no type checking. Incorrectly combining a mask from one register with a shift from another register is a compile-time-valid logical bug.

## Unresolved Cross-Chunk References

- Previous chunk: the start of `DPCSSYS_CR1_RAWLANE2_DIG_IRQ_CTL_LANE_XCVR_MODE_IRQ_CLR` is outside this range, including the register comment and `LANE_XCVR_MODE_IRQ_CLR__SHIFT`.
- Previous chunk: earlier `RAWLANE2` IRQ mask and PCS interface definitions likely precede this chunk; this chunk only captures a tail subset before transitioning to `RAWLANE3`.
- Next chunk: `DPCSSYS_CR1_RAWAONLANE1_DIG_RX_OVRD_OUT_3` is incomplete at line 38172. Remaining masks for LF enable, HF value/enable, and reserved bits begin after the range, followed by additional `RAWAONLANE1` signal-detect/calibration definitions.
- Whole-file context: include guards, generation provenance, register offset pairing, and final `#endif` are outside this chunk.


### chunk_ea2fee33f021_0017 lines 38173-40609

# Chunk Research: chunk_ea2fee33f021_0017

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`
Line range: 38173-40609

## Scope

This chunk is a generated AMD DPCS 4.2.0 register shift/mask header slice. It contains only C preprocessor definitions for bitfield shifts and masks under `DPCSSYS_CR1_*` register names. There are no functions, structs, enums, inline helpers, executable statements, or direct MMIO offsets in this range.

The requested range starts in the middle of `DPCSSYS_CR1_RAWAONLANE1_DIG_RX_OVRD_OUT_3`: lines 38173-38177 contain only the final visible mask definitions for that register, while its comment, shift definitions, and first two masks are before the chunk. The range ends in the middle of `DPCSSYS_CR1_SUPX_ANA_MPLLA_CTR4`: lines 40598-40609 include all shifts and five masks, while the `ctr_rc_fiter` and reserved masks follow after the chunk.

Within the requested range there are 2,087 `#define` entries and 350 register-comment markers. The visible definitions split into 1,042 `__SHIFT` macros and 1,045 `_MASK` macros; the imbalance is caused by the chunk boundaries cutting through two register groups.

## APIs And Register Contracts

The exported API is a set of generated macros with the forms:

- `DPCSSYS_CR1_<REGISTER>__<FIELD>__SHIFT`
- `DPCSSYS_CR1_<REGISTER>__<FIELD>_MASK`

These macros are the field-level hardware contract for DPCS Control Register 1 (`CR1`) blocks. Driver code that includes this header uses a mask and shift pair to extract fields from register values or to encode values before writing registers through AMDGPU/DC register helpers.

The first visible block is the tail of `RAWAONLANE1` digital lane definitions. It covers signal-detect calibration and override fields, HF/LF signal-detect tuning codes, VREF generator enable/calibration, RX DCC calibration code registers for ICM/IDF/QCM/QDF code sets 0 and 1, TX DCC bank address/data/control/configuration, MPLL background control, signal-detect output override/status fields, firmware configuration fields, lane transceiver mode override/status fields, and RX signal-detect filter configuration.

The chunk then contains full repeated digital register layouts for `DPCSSYS_CR1_RAWAONLANE2`, `DPCSSYS_CR1_RAWAONLANE3`, and `DPCSSYS_CR1_RAWAONLANEX`. These groups define fields for:

- RX analog front-end and CTLE IDAC offsets.
- RX adaptation outputs for IQ, ATT, VGA, CTLE, DFE taps 1-5, adaptation figure-of-merit, and adaptation completion.
- DFE reference, phase, data, bypass, and error VDAC offset fields for even and odd paths.
- RX phase-adjust linear/map values and IQ phase adjust.
- MPLLA/MPLLB coarse tune values and lane MPLL disable/status bits.
- Initial power-up done bits and common calibration status bits for MPLL and RCAL.
- Fast-mode flags for RX startup calibration, RX adaptation, AFE/DFE/bypass/reference/IQ calibration, SUP handling, TX common mode, RX detection, power-up, VCO wait/calibration, continuous calibration/adaptation, TX common-mode transition, TX DCC, PLL calibration, and RX signal detection.
- Slicer control fields, eight generic adaptation-control registers, TX/RX override input fields, RX LOS mask control, RX signal-detect filter control, lane status bits, RX override output registers, signal-detect output override/status registers, firmware configuration words, lane transceiver mode control/status, RX signal-detect calibration/configuration, RX/TX DCC controls, and TX DCC configuration.

`RAWAONLANEX` repeats the `RAWAONLANE2`/`RAWAONLANE3` field layout with an `LANEX` prefix. From this chunk alone, `LANEX` appears to be a generic or broadcast lane register namespace, but its exact addressing semantics require the companion offset header and runtime register tables.

The `DPCSSYS_CR1_SUPX_DIG_*` portion defines supervisor digital register fields. It includes ID code words, reference-clock override inputs, MPLLA/MPLLB divided and HDMI clock override controls, MPLLA/MPLLB override inputs for enable/divider/VCO/calibration/fractional-N/SSC/quotient/remainder/denominator programming, charge-pump override and gear-shift fields, supervisor and prescaler override controls, override output/status fields, level override inputs, MPLLA/MPLLB ASIC input mirrors, divided/HDMI clock ASIC input mirrors, general ASIC input fields, level and bandgap ASIC inputs, and MPLLA/MPLLB charge-pump ASIC input fields.

The final visible `DPCSSYS_CR1_SUPX_ANA_*` portion defines supervisor analog controls. It covers prescaler control, RTUNE control, bandgap/reference selection (`BG1`, `BG2`, `BG3`), analog test/power-measure switch selection, and the start of MPLLA analog control registers: `MPLLA_MISC1`, `MPLLA_MISC2`, `MPLLA_OVRD`, `MPLLA_ATB1-3`, and `MPLLA_CTR1-4`.

## Control Flow

There is no runtime control flow in this chunk. The file is declarative:

- Comment lines mark register groups.
- Each group lists shift constants followed by matching mask constants.
- Lane groups are generator-repeated with different prefixes.
- MPLLA and MPLLB supervisor digital blocks use parallel field layouts where applicable.

Runtime sequencing is entirely outside this header. External driver code decides when to program lane power-up, RX adaptation, signal detection, PLL/MPLL configuration, fractional-N/SSC fields, DCC calibration, supervisor reference clocks, analog bandgap controls, and status polling. This header only supplies the bit positions used by that code.

## State And Data Effects

This chunk allocates no storage and mutates no state by itself. Its effect is indirect: when included by driver code, the macros determine which bits are read, written, cleared, or tested in DPCS hardware registers.

The visible field families govern hardware state for per-lane receiver calibration, adaptation, signal detect, VREF generation, RX/TX DCC, PLL/MPLL tuning, firmware-programmable configuration words, lane transceiver mode selection, reference clocks, HDMI/divided clock paths, fractional-N and spread-spectrum clocking controls, supervisor override routing, prescaler behavior, bandgap/reference selection, analog test-bus measurement, and MPLLA analog tuning.

Several fields are status or handshake fields rather than plain configuration values. Examples include `INIT_PWRUP_DONE`, `PH2_PWRUP_DONE`, `LANE_CMNCAL_MPLL_INIT`, `LANE_CMNCAL_MPLL_DONE`, `LANE_CMNCAL_RCAL_INIT`, `LANE_CMNCAL_RCAL_DONE`, `RX_ADAPT_DONE`, signal-detect output input fields, `STAGGERED_MODE`, `TX_CM_DONE`, `RXDET_STATUS`, and override-output bits. Callers must preserve the register-specific read/write semantics from hardware documentation and surrounding driver code; this header does not encode whether a bit is read-only, write-one-to-clear, latched, or side-effecting.

## Dependencies

This chunk depends on the file-level include guard and generated-header context that appear before line 38173.

Consumers need the companion DPCS 4.2.0 offset/base-index definitions, especially `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h`, because this `*_sh_mask.h` file supplies field positions but not MMIO addresses.

Driver code also depends on AMDGPU/DC register access helpers and generated register tables that pair these field macros with matching offset macros. The C preprocessor provides no type checking: a `RAWAONLANE3` mask can compile even if accidentally combined with a `RAWAONLANE2` or `SUPX` offset.

Most masks in this slice describe 16-bit register fields and use the `L` suffix. Callers should still use the existing unsigned register-sized helper types and avoid signed arithmetic assumptions, especially when combining fields or when adjacent chunks contain wider masks.

Hardware reset values, access permissions, timing requirements, required programming order, and side effects are not represented here. Those dependencies live in the DPCS hardware specification and in the AMDGPU/DC code that sequences link, lane, PLL, and analog initialization.

## Risks And Edge Cases

Boundary risk is explicit. The chunk starts after part of `RAWAONLANE1_DIG_RX_OVRD_OUT_3`; a local parser that expects each register group to contain both shifts and masks will see only five trailing masks for that first register. The chunk ends before the final two masks for `SUPX_ANA_MPLLA_CTR4`; local validation of that register is incomplete without the following lines.

Generated-header drift is high impact. A wrong shift or mask compiles cleanly but can program the wrong DPCS hardware bit, which may break RX adaptation, signal detection, PLL lock, clock generation, calibration, or analog reference behavior.

The lane blocks are highly repetitive. Prefix mistakes among `RAWAONLANE2`, `RAWAONLANE3`, and `RAWAONLANEX` are easy to miss in review, and a stale generated block could silently bind a correct-looking field layout to the wrong register address.

Override registers pair value bits with enable bits throughout the chunk. Writing a value without the matching override-enable bit may have no effect; setting an enable bit with the wrong value can force hardware away from its automatic lane, clock, PLL, or signal-detect control path.

The fast flag registers expose shortcuts for calibration/adaptation/power-up paths. Misprogramming these fields can change hardware sequencing and timing assumptions rather than merely changing a static configuration value.

Analog and PLL fields are especially sensitive. Fractional-N, SSC, charge-pump, bandgap/reference, prescaler, RTUNE, and MPLLA analog control masks may need strict value ranges and programming order that this header cannot express.

Reserved and `NC*` fields are still exposed as masks. Generic read-modify-write code should preserve reserved bits unless the hardware programming guide explicitly says otherwise.

## Unresolved Cross-Chunk References

The preceding chunk contains the comment, shift definitions, and first two masks for `DPCSSYS_CR1_RAWAONLANE1_DIG_RX_OVRD_OUT_3`, plus earlier `RAWAONLANE1` digital lane context.

The following chunk contains the remaining `DPCSSYS_CR1_SUPX_ANA_MPLLA_CTR4` masks, begins `DPCSSYS_CR1_SUPX_ANA_MPLLA_CTR5`, and likely continues the MPLLA reserved/DLL and MPLLB analog register families.

Register offsets and base-index definitions are outside this chunk, so this report cannot confirm whether `RAWAONLANEX` is broadcast, indexed, or another generated alias, nor can it verify exact MMIO pairing for each visible register prefix.

Runtime users are outside this header. This chunk alone cannot determine which generated fields are actively used by the Linux AMDGPU/DC DPCS programming paths and which are emitted for completeness.

Whole-file synthesis should reconcile the repeated lane layouts across `RAWAONLANE1`, `RAWAONLANE2`, `RAWAONLANE3`, `RAWAONLANEX`, and adjacent chunks to identify any intentional per-lane differences versus generator repetition.


### chunk_4fce1d924c7b_0018 lines 40610-42973

# Chunk Research: chunk_4fce1d924c7b_0018

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`  
Line range: `40610-42973`

## Scope

This chunk is a middle slice of the generated AMD DPCS 4.2.0 ASIC register shift/mask header. It contains C preprocessor constants for hardware register bitfields, not executable logic. The range starts with the final two masks for `DPCSSYS_CR1_SUPX_ANA_MPLLA_CTR4`, then covers complete and partial register groups through the early shift definitions for `DPCSSYS_CR1_LANEX_DIG_ANA_SIGDET_OVRD_OUT_2`.

The visible pattern is mechanical:

- `//<REGISTER>` comments delimit register field groups.
- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset of a field.
- `<REGISTER>__<FIELD>_MASK` gives the bit mask for that field.

Within the requested lines there are 2,133 visible `#define` lines: 1,068 shift definitions and 1,065 mask definitions. The count differs because the chunk begins and ends inside register groups. There are 231 visible register comments.

## APIs And Data Defined

This chunk exports only preprocessor macros. It declares no functions, structs, enums, variables, inline helpers, or callable APIs. The macros are intended for inclusion by AMDGPU display/link code and by generated register access tables that combine register addresses with field masks and shifts.

The first visible area continues supervisor/reference clock 1 MPLL analog definitions:

- `DPCSSYS_CR1_SUPX_ANA_MPLLA_CTR4` masks are completed from the previous chunk.
- `DPCSSYS_CR1_SUPX_ANA_MPLLA_CTR5`, `MPLLA_RESERVED1`, and `MPLLA_RESERVED2` define standby, spread/lock calibration, bypass, DLL, and reserved analog control fields.
- The `MPLLB` analog mirror follows with `MISC1`, `MISC2`, `OVRD`, `ATB1` through `ATB3`, `CTR1` through `CTR5`, and reserved blocks. These cover PLL bias/reference controls, analog test bus selection, PLL charge-pump/filter fields, calibration/lock controls, override-enable bits, and reserved fields.

The supervisor digital MPLL and clock/reset area defines:

- `DPCSSYS_CR1_SUPX_DIG_MPLLA_*` and `DPCSSYS_CR1_SUPX_DIG_MPLLB_*` power-control, status, DAC max-range, timer, calibration, analog DAC output, and spread-spectrum type fields.
- `DPCSSYS_CR1_SUPX_DIG_CLK_RST_*` background/reference power-up timing and reference voltage/power-hold fields.
- `DPCSSYS_CR1_SUPX_DIG_RTUNE_*` configuration, status, set-value, stat, count, and TX calibration-code fields for receiver/transmitter termination tuning.
- `DPCSSYS_CR1_SUPX_DIG_ANA_*` output override/status fields for MPLLA/MPLLB, rtune, bandgap, and PMIX analog control.

The lane digital ASIC interface area covers lane, TX, and RX handoff/override fields:

- `DPCSSYS_CR1_LANEX_DIG_ASIC_LANE_OVRD_IN` and `LANE_ASIC_IN` provide lane-level power, enable, reset, and status/sideband fields.
- TX override and ASIC input/output blocks include P-state selection, rate, width, drive, pre-emphasis, termination, loopback, DCC, equalization, TX idle/detect, and related override-enable fields.
- RX override and ASIC input/output blocks include RX power state, rate, width, CDR/VCO controls, equalization controls, termination, squelch/signal-detect, PWM/low-speed mode, adaptation and lock status, and related override-enable fields.
- `DPCSSYS_CR1_LANEX_DIG_ASIC_OCLA` exposes on-chip logic analyzer style selection/control fields.

The lane TX/RX control area defines link bring-up, test, calibration, and status bitfields:

- TX power-control P-state blocks `TX_PSTATE_P0`, `P0S`, `P1`, and `P2`, plus TX power-up timers, DCC CR-bank address/data, DAC control/range/select/ack/address, clock alignment, and TX LBERT control.
- RX power-control P-state blocks `RX_PSTATE_P0`, `P0S`, `P1`, and `P2`, plus RX power-up timers, VCO calibration controls/timers/status, XAUI common mask, RX LBERT control/error, CDR controls/status, DPLL frequency and bounds, adaptation configuration/status, and RX statistics match/counter/control fields.
- MPHY low-speed/PWM and termination fields appear near the end of the digital RX-stat section.

The lane digital-to-analog override/status area defines:

- TX analog override fields for clock shifting, RX detect, loopback, term-code output and self-clear clocking, EQ taps, and TX DCC/equalization override outputs.
- RX analog override fields for CTL, power, VCO, calibration muxes/DAC controls, AFE attenuation/VGA/CTLE, scope capture, slicer controls, IQ phase/sense controls, update pulses, status, termination-code overrides, MPHY controls, and signal-detect high/low-frequency threshold/calibration fields.

## Control Flow

There is no runtime control flow in this chunk. These macros are compile-time constants that are substituted by the C preprocessor.

The implicit consumer flow is:

1. Driver code or generated register tables choose a DPCS register, usually with a matching address macro from a sibling generated header.
2. A field value is shifted by the `__SHIFT` value and masked with the corresponding `_MASK`, or a read value is masked and shifted down.
3. Low-level MMIO helpers write or read the hardware register.
4. The hardware state affected is PLL, clock/reset, termination tuning, lane TX/RX power state, CDR/VCO calibration, adaptation, statistics, and analog override/status state.

This header does not perform branching, locking, validation, I/O, register reads, or register writes by itself.

## State And Data Effects

The macros have no storage and cause no direct state mutation. They describe bit positions in memory-mapped hardware registers. State represented by the visible definitions includes:

- MPLLA/MPLLB analog PLL state: bias/reference controls, charge pump/filter values, standby, lock/calibration, bypass modes, analog test bus selection, and reserved hardware bits.
- Supervisor digital PLL and clock state: MPLL power control/status, calibration/timer values, spread-spectrum selection, background/reference power-up sequencing, and rtune calibration/status.
- Lane ASIC interface state: TX/RX power states, reset/enable handoff, link rate/width, electrical settings, sideband values, override controls, and returned status fields.
- TX datapath state: P-state programming, power-up timing, DCC calibration CR-bank access, DAC control/range/selection, clock alignment, and TX LBERT testing.
- RX datapath state: P-state programming, VCO calibration, CDR/DPLL configuration, adaptation coefficients/status, statistics collection, LBERT testing, MPHY low-speed/PWM control, and termination controls.
- Analog lane override/status state: TX/RX termination, equalization, DCC, AFE, CTLE, slicer, scope, IQ phase, calibration DAC, signal detect, and status reporting.

Correctness relies on the invariant that every field's mask width and least-significant set bit match its shift. The file does not locally enforce that invariant with static assertions.

## Dependencies

This chunk depends on the broader generated AMDGPU register ecosystem:

- File-level include guards, license/provenance comments, and earlier/later register groups are outside this line range.
- Matching register address macros are not in this `_sh_mask.h` chunk; they are expected in sibling generated DPCS register header files.
- Consumers generally access these constants through AMDGPU/DC register helper macros and generated field tables rather than by calling anything in this file.
- Exact macro names are part of a generated hardware ABI surface. Downstream code can depend on the instance names (`SUPX`, `CR1`, `LANEX`, `MPLLA`, `MPLLB`) and on repeated field spellings.
- The authoritative source for the numeric masks and shifts is the hardware register database or generator input, not visible in this chunk.

## Risks And Invariants

- The chunk is not self-contained. It begins inside `DPCSSYS_CR1_SUPX_ANA_MPLLA_CTR4` with only masks visible, and it ends inside `DPCSSYS_CR1_LANEX_DIG_ANA_SIGDET_OVRD_OUT_2` with only early shift definitions visible.
- The file is generated and highly repetitive. A mistaken manual edit or bad generator row could compile cleanly while programming the wrong hardware bit.
- Several fields have similar names across MPLLA/MPLLB and TX/RX blocks. Cross-instance copy mistakes are hard to detect from C type checking because every macro is just an integer constant.
- Many fields are override-enable pairs, self-clear pulses, acknowledgement/status bits, or calibration controls. Incorrect masks can leave hardware in forced override mode, fail to clear a pulse, poll the wrong status bit, or corrupt calibration state.
- Reserved masks are explicitly defined throughout. Callers must preserve reserved bits when doing read/modify/write sequences unless hardware documentation says otherwise.
- The `L` suffix and hexadecimal widths should be preserved. Register helper expressions likely expect these constants to behave as C integer mask literals compatible with 32-bit MMIO values.
- Some field names appear to preserve generated spelling, such as `ctr_rc_fiter` and `ctr_upll_tunning`. Renaming to "fix" spelling would break consumers that use the generated identifiers.

## Unresolved Cross-Chunk References

- Lines before 40610 contain the `DPCSSYS_CR1_SUPX_ANA_MPLLA_CTR4` comment and shift definitions plus earlier MPLLA analog groups.
- Lines after 42973 continue `DPCSSYS_CR1_LANEX_DIG_ANA_SIGDET_OVRD_OUT_2`, including the remaining shifts and all masks for that register, followed by later analog TX/RX override definitions.
- Register address definitions corresponding to these field macros are outside this chunk and must be consulted to map each field group to an MMIO offset.
- The consuming AMDGPU link/display code that sequences MPLL power-up, rtune, TX/RX P-states, CDR/VCO calibration, adaptation, DCC, signal detect, and analog overrides is outside this source range.
- The generator inputs or hardware register specification needed to independently validate the bit layouts are not present in the visible chunk.


### chunk_c60667c58d72_0019 lines 42974-45356

# Chunk Research: chunk_c60667c58d72_0019

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`  
Line range: 42974-45356

## Scope

This chunk is a generated-style C preprocessor register bitfield header segment for AMD DPCS 4.2.0 register masks and shifts. It contains 2,131 `#define` entries: 1,064 `__SHIFT` constants and 1,067 `_MASK` constants. The chunk starts in the middle of the `DPCSSYS_CR1_LANEX_DIG_ANA_SIGDET_OVRD_OUT_2` register field group and ends in the middle of `DPCSSYS_CR2_SUP_ANA_MPLLB_CTR2`.

The declarations are compile-time API exports only. There are no C functions, types, variables, inline helpers, conditionals, or runtime initialization paths in this chunk.

## API Surface

The visible API consists of macro names following the convention:

- `DPCSSYS_<block>_<register>__<field>__SHIFT`
- `DPCSSYS_<block>_<register>__<field>_MASK`

The macros expose bit positions and bit masks for callers that compose, extract, or update hardware register fields. Values are mostly 16-bit field masks written as long integer constants, commonly with reserved upper byte fields such as `RESERVED_15_8_MASK 0x0000FF00L`.

Major visible register areas include:

- `DPCSSYS_CR1_LANEX_DIG_ANA_*`: lane analog override and measurement fields for TX/RX signal detect, DCC DAC, TX power, alternate bus, ATB, clock, termination, miscellaneous, and reserved registers.
- `DPCSSYS_CR1_LANEX_ANA_RX_*`: RX clock, CDR/deserializer, slicer control, power control, squelch, calibration, ATB measurement, and reserved fields.
- `DPCSSYS_CR1_RAWMEM_*`: raw memory ROM/RAM identifier fields.
- `DPCSSYS_CR1_RAWLANEX_DIG_PCS_XF_*`: raw lane PCS interface fields for TX/RX override inputs and outputs, PCS inputs, adaptation acknowledgements, figure-of-merit values, TX pre/main/post cursor controls, lane number, ATE override, RX EQ override, phase-2 calibration, and TX/RX termination controls.
- `DPCSSYS_CR1_RAWLANEX_DIG_FSM_*`: FSM override/status, fast calibration/adaptation sequences, PLL/RCAL status, flags, locks, DCC status, OCLA, and TX EQ update status fields.
- `DPCSSYS_CR1_RAWLANEX_DIG_IRQ_CTL_*`: interrupt status, clear, and mask fields for RX reset/request/rate/pstate/adaptation, lane transceiver mode, RX phase-2 calibration, loopback, DCC on-demand, and TX reset/request events.
- `DPCSSYS_CR1_RAWLANEX_DIG_PMA_XF_*`: PMA lane/supervisor/TX/RX override and input fields, lane rtune, MPHY, and RX adaptation output fields.
- `DPCSSYS_CR1_RAWLANEX_DIG_TX_CTL_*` and `RX_CTL_*`: TX/RX FSM controls, clock controls, continuous status, LOS mask, data enable override, and OCLA fields.
- `DPCSSYS_CR2_SUP_DIG_*`: supervisor digital ID, refclk override, MPLLA/MPLLB div and HDMI clock overrides, PLL override inputs, spread-spectrum peak/stepsize fields, charge pump override fields, supervisor override output, level override, ASIC input mirrors, bandgap, and PLL charge pump ASIC input fields.
- `DPCSSYS_CR2_SUP_ANA_*`: supervisor analog prescaler, rtune, bandgap, switch power measurement, MPLLA analog miscellaneous/override/ATB/control/reserved fields, and the beginning of MPLLB analog miscellaneous/override/ATB/control fields.

## Control Flow

There is no executable control flow. The only ordering is textual grouping by register comment headers. Each register group generally lists all `__SHIFT` macros first, then the matching `_MASK` macros for the same fields. Consumers are expected to use these constants with register access helpers elsewhere in the AMDGPU DRM driver tree.

One structural transition is visible at line 44521:

- `addressBlock: dpcssys_cr2_rdpcstxcrind`

Before that comment, the macros belong to `CR1` lane/raw lane register groups. After it, the macros belong to `CR2` supervisor digital and analog register groups.

## State

This chunk does not own mutable software state. It describes hardware register layout state: bit positions, field widths, reserved regions, override enables, calibration knobs, measurement selectors, interrupt state bits, and ASIC input mirror fields.

State categories represented by field names include:

- Override enable/state pairs such as `*_OVRD_EN`, `ovrd_*`, and corresponding `*_reg` fields.
- TX/RX calibration and adaptation state, including DCC calibration, RX AFE/DFE/IQ calibration, RX phase calibration, and continuous calibration/adaptation flags.
- PLL and supervisor state for MPLLA/MPLLB, including spread-spectrum controls, charge-pump controls, lock indicators, reset/calibration enables, ATB measurement selectors, and analog control registers.
- Interrupt status, clear, and mask state for lane and TX/RX events.
- Reserved fields that must be preserved or avoided by writers unless hardware documentation says otherwise.

## Dependencies

The chunk depends on C preprocessor inclusion semantics and the surrounding generated header contract. It does not include other files in this range and does not reference symbols defined outside the macros themselves.

Practical consumers depend on paired address-definition headers and register access helpers outside this chunk. This file supplies only masks and shifts, not register offsets, read/write functions, field packing helpers, or hardware sequencing rules.

## Risks

- The chunk begins and ends mid-register group. A per-file merge must reconcile adjacent chunks to avoid treating incomplete boundary groups as complete register definitions.
- Because these macros are generated hardware definitions, manual edits risk silent bitfield corruption. A wrong mask or shift can cause incorrect register programming, broken link training, bad calibration, missed interrupts, or writes into reserved bits.
- Many fields are reserved or hardware test/override controls. Callers must avoid changing reserved bits and should use read-modify-write patterns where appropriate.
- The API is macro-only and untyped. The compiler cannot validate that a mask is used with the intended register or that a shifted value fits within the mask.
- Repeated naming patterns across `MPLLA` and `MPLLB`, and across override/input/output groups, make copy/paste mistakes hard to spot in review.

## Unresolved Cross-Chunk References

- The opening lines are the tail of `DPCSSYS_CR1_LANEX_DIG_ANA_SIGDET_OVRD_OUT_2`; earlier shift definitions and the register header comment are outside this chunk.
- The closing lines contain only `DPCSSYS_CR2_SUP_ANA_MPLLB_CTR2__ctr_regs_pll__SHIFT` and `RESERVED_15_8__SHIFT`; the matching masks and likely later MPLLB analog control groups continue in the next chunk.
- Register offset definitions, include guards, generated-file provenance, and any top-level comments are outside this chunk.
- Consumers that use these masks and shifts are not visible here, so actual runtime access patterns, locking, sequencing, and validation must be resolved from other AMDGPU DPCS source files.


### chunk_7c7996061392_0020 lines 45357-47704

# Chunk Research: chunk_7c7996061392_0020

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`
Line range: 45357-47704

## Scope

This chunk is a generated-style slice of the AMD DPCS 4.2.0 shift/mask header. It contains preprocessor definitions only: no functions, structs, enums, storage objects, conditionals, includes, or executable statements.

The visible range contains 2,145 `#define` lines: 1,073 `__SHIFT` macros and 1,072 `_MASK` macros. The mismatch is from chunk boundaries: the range starts with two mask-only lines for `DPCSSYS_CR2_SUP_ANA_MPLLB_CTR2`, whose shifts are immediately before this chunk, and ends with the first three shift macros for `DPCSSYS_CR2_LANE1_DIG_RX_VCOCAL_RX_VCO_STAT_2`, whose remaining shift and mask macros continue after this chunk.

The register coverage moves from CR2 shared MPLL/RTUNE/analog-control registers into lane-specific DPCS register fields. It covers the tail of supervisor analog MPLLB controls, full supervisor digital MPLLA/MPLLB power-control and SSC fields, clock/reset and RTUNE fields, supervisor analog override/status outputs, a large block of lane 0 TX/RX status and analog TX fields, then lane 1 ASIC/TX/RX power and VCO calibration fields through the start of `RX_VCO_STAT_2`.

## APIs And Data Defined

This header exports C preprocessor constants for bitfield extraction and construction. The API convention is:

- `DPCSSYS_CR2_<REGISTER>__<FIELD>__SHIFT`: bit position for a field.
- `DPCSSYS_CR2_<REGISTER>__<FIELD>_MASK`: mask for that field before or after shifting.

Major visible register families:

- `DPCSSYS_CR2_SUP_ANA_MPLLB_*`: tail of MPLLB analog control, including `CTR2` masks, `CTR3` through `CTR5`, and reserved/control fields for PLL current, SPO, VINT, charge pump, standby, bypass, lock calibration, DLL mode, dividers, and related reserved bits.
- `DPCSSYS_CR2_SUP_DIG_MPLLA_*` and `DPCSSYS_CR2_SUP_DIG_MPLLB_*`: mirrored MPLL A/B digital power-control fields for override selection, feedback/PCLK enable, fast power-up/lock, DTB selection, divider enable, FSM/status bits, DAC range/input, lock/stable/power timers, calibration override, analog DAC readout, and SSC spread type override.
- `DPCSSYS_CR2_SUP_DIG_CLK_RST_*`: bandgap and reference power-up timing, fast-enable fields, and reference VPH/UD fields.
- `DPCSSYS_CR2_SUP_DIG_RTUNE_*`: RTUNE configuration, status, set values, stat values, count configuration, and TX calibration code fields.
- `DPCSSYS_CR2_SUP_DIG_ANA_*`: supervisor digital-to-analog override outputs and status for MPLLA/MPLLB, RTUNE, bandgap, and PMIX controls.
- `DPCSSYS_CR2_LANE0_DIG_ASIC_*`: lane 0 digital ASIC override/input/output fields for lane and TX-side signals, plus RX override/status output. These include TX detect, rate, invert, power state, electrical idle, EQ/pre-emphasis/swing/de-emphasis, training-pattern, data enable, DCC, FIFO reset, and lane enable style fields.
- `DPCSSYS_CR2_LANE0_DIG_TX_PWRCTL_*`: lane 0 TX P-state definitions for P0/P0s/P1/P2, TX power-up timing, DCC bank address/data, DAC control/range/select/ack/address, TX clock alignment, and TX LBERT control.
- `DPCSSYS_CR2_LANE0_DIG_RX_STAT_*`: lane 0 RX statistics/match control, data mask, sample/count registers, status counter control, clock compare control, and statistic stop fields.
- `DPCSSYS_CR2_LANE0_DIG_ANA_*` and `DPCSSYS_CR2_LANE0_ANA_TX_*`: lane 0 TX analog override/status, termination, equalization, DCC DAC, measurement, power override, alternate bus, ATB, term-code control, override clock, misc, and reserved TX analog fields.
- `DPCSSYS_CR2_LANE1_DIG_ASIC_*`: lane 1 lane/TX/RX digital ASIC overrides, ASIC inputs, outputs, RX EQ fields, RX CDR/VCO ASIC inputs, extra RX override input 6, TX override input/output 5/1, and OCLA selection.
- `DPCSSYS_CR2_LANE1_DIG_TX_PWRCTL_*`: lane 1 TX P-state and timing/DCC/LBERT fields, structurally matching the lane 0 TX power-control block.
- `DPCSSYS_CR2_LANE1_DIG_RX_PWRCTL_*`: lane 1 RX P0/P0s/P1/P2 power-state fields for AFE, clock regulator, analog clock, deserializer, CDR, VCO reset/calibration/continuous calibration, and digital clock enable, plus RX power-up timing fields.
- `DPCSSYS_CR2_LANE1_DIG_RX_VCOCAL_*`: lane 1 RX VCO calibration controls, VCO timing, and status fields through the first three shifts of `RX_VCO_STAT_2`.

## Control Flow

There is no runtime control flow in this chunk. There are also no preprocessor branches in the requested range. The only ordering is the generated register-map order:

1. Finish an already-open MPLLB analog register field list.
2. Define supervisor digital MPLL A/B, clock/reset, RTUNE, and analog override/status field macros.
3. Define lane 0 digital ASIC, TX power, RX statistics, digital analog, and analog TX field macros.
4. Define lane 1 digital ASIC and TX power field macros.
5. Start lane 1 RX power and RX VCO calibration/status field macros.

Runtime sequencing, polling, delays, and register writes are all in consumers that include this header and pair these field definitions with DPCS 4.2.0 register offsets.

## State And Data Effects

This chunk has no direct state effects. It does not allocate memory, read or write registers, mutate driver state, take locks, or issue barriers.

The constants indirectly affect hardware state when consumer code uses them with register read/modify/write helpers. Incorrect field definitions in this slice could alter:

- CR2 MPLL A/B power-up, lock, divider, calibration, DAC, SSC, and clock gating behavior.
- Supervisor clock/reset, bandgap/reference timing, RTUNE calibration, and analog override routing.
- Lane 0 TX power-state sequencing, TX analog equalization/termination/DCC behavior, and RX statistics collection.
- Lane 1 TX/RX power-state sequencing, RX ASIC override inputs, RX EQ/CDR/VCO inputs, and RX VCO calibration status interpretation.

The macros assume a 16-bit field map in many registers: most masks fit within `0x0000FFFFL`, with explicit `RESERVED_*` fields marking unused bits. Consumers are responsible for preserving reserved bits according to hardware requirements.

## Dependencies

Visible and inferred dependencies:

- The paired register offset header, likely `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h`, supplies register addresses for these shift/mask macros.
- AMDGPU DPCS/DC display code includes ASIC register headers and uses these macros through register helper patterns that combine an offset macro, a mask macro, and a shift macro.
- Hardware register database generation is an external dependency. The file layout and naming are generated-register metadata; local source alone cannot prove that a field meaning or mask matches silicon documentation.
- The macro namespace is global after inclusion. These definitions must remain synchronized with other DPCS 4.2.0 headers and must not be mixed with incompatible ASIC-family field headers in the same translation unit.
- Lane 0 and lane 1 blocks are instance-specific duplicates. Consumer code likely depends on the instance number embedded in the macro name rather than on a computed lane-index abstraction.

## Risks And Invariants

- Boundary risk: line 45357 starts with `DPCSSYS_CR2_SUP_ANA_MPLLB_CTR2__ctr_regs_pll_MASK` and `RESERVED_15_8_MASK`; the matching `CTR2` comment and shift macros are before the requested range.
- Boundary risk: line 47704 ends after `DPCSSYS_CR2_LANE1_DIG_RX_VCOCAL_RX_VCO_STAT_2__RX_VCO_CORRECT__SHIFT`; `RX_VCO_UP__SHIFT` and all `RX_VCO_STAT_2` masks are after this range.
- For complete registers in the range, each field should have a matching shift and mask. The chunk-local count is intentionally off by one because of the two boundary splits described above.
- Many registers include reserved masks. Consumers should avoid treating reserved fields as writable feature bits unless a hardware sequence explicitly requires it.
- The lane 0 and lane 1 TX power-control blocks are highly repetitive. Copy or generation errors can be hard to spot because field names differ mainly by lane number and P-state suffix.
- Several fields are control-plane sensitive: MPLL lock/power overrides, RX/TX P-state enables, VCO calibration reset/skip/done, CDR enable, DCC controls, and analog override outputs. A wrong mask can cause link-training failures, stuck clocks, bad equalization, false status polling, or writes to unrelated bits.
- Status and control fields share similar names in adjacent registers, such as VCO reset/calibration/continuous-calibration in RX P-state, VCO control, and VCO status registers. Consumers must use the field macro from the correct register namespace.
- These macros do not encode access type. Read-only status, write-only control, write-one-to-clear, sticky status, and reserved behavior must be known from consumer code or hardware documentation.

## Unresolved Cross-Chunk References

- The start of `DPCSSYS_CR2_SUP_ANA_MPLLB_CTR2`, including its comment anchor and both `__SHIFT` macros, is immediately before this chunk.
- The rest of `DPCSSYS_CR2_LANE1_DIG_RX_VCOCAL_RX_VCO_STAT_2`, including `RX_VCO_UP__SHIFT` and all mask definitions, is immediately after this chunk.
- Earlier supervisor analog MPLLB registers, MPLLA analog blocks, and any file-level include guard/license context are outside this range.
- Later lane 1 RX alignment, LBERT, CDR, remaining RX/analog fields, additional lanes, and the final `#endif` are outside this range.
- Register offsets, reset values, access permissions, hardware sequencing, and polling behavior are not visible in this shift/mask slice and must be resolved from paired offset headers, generated register documentation, and consumer driver code.


### chunk_e05024ec3189_0021 lines 47705-50067

# Chunk Research: chunk_e05024ec3189_0021

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`
Line range: 47705-50067

## Scope

This chunk is a middle slice of the generated DPCS 4.2.0 shift/mask header. It contains C preprocessor constants for bitfield shifts and masks under the `DPCSSYS_CR2` register namespace. The range is not a complete semantic unit: it starts in the tail of `DPCSSYS_CR2_LANE1_DIG_RX_VCOCAL_RX_VCO_STAT_2` and ends in the middle of `DPCSSYS_CR2_LANE2_DIG_RX_ADPTCTL_ADPT_CFG_8`.

The content is data-only register metadata. There are no functions, structs, enums, inline helpers, runtime branches, or direct MMIO operations in this chunk. The visible fields describe lane 1 receive/adaptation/analog/TX/RX blocks and then the start of lane 2 ASIC override, TX power/control, RX power/VCO/CDR/adaptation blocks.

This slice contains 2,139 `#define` lines and 224 register comment headers. The visible macros are mostly paired field definitions of the form `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.

## APIs And Data Defined

The public API surface is the macro namespace consumed by AMDGPU display/link code and generated register access tables:

- `DPCSSYS_CR2_LANE1_*__SHIFT` and `DPCSSYS_CR2_LANE1_*_MASK` constants for the end of lane 1 RX VCO status, lane 1 digital RX alignment/LBERT/CDR/DPLL/adaptation/status controls, lane 1 digital analog override/status controls, and lane 1 analog TX/RX controls.
- `DPCSSYS_CR2_LANE2_*__SHIFT` and `DPCSSYS_CR2_LANE2_*_MASK` constants for lane 2 ASIC input/output/override registers, TX power-state and DCC controls, TX clock/LBERT controls, RX power-state/VCO calibration, and the beginning of RX CDR/DPLL/adaptation controls.
- Each `__SHIFT` macro gives the bit offset for a field. Each `_MASK` macro gives the already-positioned bit mask, generally within 16-bit register payloads such as `0x0000FFFFL`.
- Reserved fields are included as first-class macros, for example `RESERVED_15_10`, `RESERVED_15_11`, and `RESERVED_15_15`. Consumers normally avoid writing meaningful values into these fields, but their masks help generated tooling describe full register layouts.

Major visible register families include:

- Lane 1 digital RX: XAUI comma alignment mask, LBERT mode/error, CDR control/status, DPLL frequency and bounds, adaptation configuration 0-9, reset, ATT/VGA/CTLE/DFE status, slicer levels, DAC select, CR bank access, and statistic/match/counter controls.
- Lane 1 MPHY and digital analog override: RX PWM/termination/stability controls, TX override outputs, TX termination/equalization overrides, RX control/power/VCO overrides, calibration, DAC, AFE, scope, slicer, phase/IQ calibration, analog status, MPHY and signal-detect overrides, and TX DCC override fields.
- Lane 1 analog TX/RX: TX measurement/power/alternate-bus/ATB/DCC/termination/clock/misc/reserved fields and RX clock/CDR/slicer/power/squelch/calibration/ATB/reserved fields.
- Lane 2 digital ASIC interface: lane, TX, RX, RX EQ, RX CDR/VCO ASIC input/output fields plus matching override input/output fields.
- Lane 2 TX/RX control: TX P-state fields, TX power-up timers, TX DCC DAC controls/ack/address, TX clock align and LBERT controls, RX P-state fields, RX power-up timers, RX VCO calibration controls/status, RX alignment/LBERT/CDR/DPLL controls, and RX adaptation config 0-8.

## Control Flow

There is no runtime control flow in this chunk. The macros influence control flow indirectly through compile-time register-access expressions in other code:

1. A source file includes this shift/mask header together with the matching DPCS 4.2.0 offset header.
2. Register helper macros paste the symbolic register and field names into `*_MASK` and `*__SHIFT` tokens.
3. Callers use the masks and shifts to compose values for MMIO writes, extract fields from MMIO reads, or update selected fields without disturbing neighboring bits.
4. Hardware then interprets those bitfields as lane-specific PHY, CDR, VCO, adaptation, LBERT, TX, RX, and analog override state.

Because these macros are pure preprocessor constants, all executable behavior is in consumers outside this chunk.

## State And Data Effects

This chunk itself has no mutable state and performs no reads or writes. Its constants describe hardware state that consumers can read or modify through register access helpers.

Visible state categories include:

- Lane training and receive alignment state: XAUI comma masks, LBERT synchronization/error count fields, statistic match/counter controls, and RX status counters.
- Clock/data recovery and PLL state: CDR phase detector controls, spread-spectrum on/off counters and gains, DPLL frequency/bounds, and CDR status fields.
- RX VCO calibration state: lane 1 status tail and lane 2 calibration control/time/status fields such as calibration mode, counter selection, settle/calibration timers, final counter value, too-fast indication, and up/correct flags.
- Adaptive equalization state: CTLE, VGA, attenuation, DFE tap thresholds/mu/status, error/data slicer offsets, adaptation reset, and TGG pattern/timing fields.
- Power-state and timing state: lane 2 TX and RX P0/P0S/P1/P2 fields, power-up timing fields, and TX/RX enable/reset/clock gating style bits.
- Analog override and measurement state: lane 1 digital-to-analog override outputs and analog TX/RX control fields for termination, equalization, power, ATB measurement, calibration DAC, slicer, squelch, and phase adjustment.

## Dependencies

- This header depends on C preprocessor inclusion by AMDGPU display/link code; it does not include other headers in this line range.
- The companion offset/address definitions live in the matching generated DPCS 4.2.0 offset header, likely adjacent to this file in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/`.
- The register names imply pairing with generated macros or tables that refer to the base register token `DPCSSYS_CR2_LANE{1,2}_...` and then select specific `__FIELD__SHIFT` and `__FIELD_MASK` macros.
- Consumers are expected to use AMD register access helpers that combine offset macros, masks, and shifts for read/modify/write operations. This chunk only supplies field geometry, not access policy or sequencing.
- Correct semantics also depend on the hardware register specification that generated this file. The source database for field meanings, reset values, access permissions, and reserved-bit rules is outside the repository slice visible here.

## Risks And Invariants

- The core invariant is exact generated bitfield fidelity. A one-bit change in a `__SHIFT` or `_MASK` macro can silently program the wrong hardware field while still compiling.
- Shift/mask pairs must stay coherent. For example, a field shifted by `0xa` should have a mask whose low set bit starts at bit 10; mismatches would break token-pasting field update helpers.
- Lane instance prefixes matter. Lane 1 and lane 2 register groups are structurally similar, but replacing `LANE1` with `LANE2` or copying values across the wrong register family can target the wrong physical lane.
- Reserved-field masks should not be treated as permission to write arbitrary values. They document occupied bit positions, but hardware may require preserved reset values.
- The chunk starts and ends mid-register, so local completeness checks will report false positives unless they account for neighboring chunks.
- Many registers are 16-bit shaped despite C macro values being ordinary integer constants with an `L` suffix. Consumers should avoid assuming 32-bit writable semantics just from the C literal type.
- This is generated code. Manual formatting changes, renamed tokens, or reordered suffixes can break consumers that rely on exact preprocessor names.

## Unresolved Cross-Chunk References

- Lines before 47705 contain the beginning of `DPCSSYS_CR2_LANE1_DIG_RX_VCOCAL_RX_VCO_STAT_2`, including at least some field definitions whose mask/shift pairing is only partially visible here.
- Lines after 50067 contain the remaining fields for `DPCSSYS_CR2_LANE2_DIG_RX_ADPTCTL_ADPT_CFG_8` and later lane 2 register groups.
- The matching offset header is required to map these field definitions to numeric MMIO addresses.
- Runtime access ordering, polling loops, reset sequencing, and per-ASIC policy are implemented in other AMDGPU display/link sources and cannot be inferred from this macro-only chunk.
- Field reset values, read/write permissions, and side effects such as sticky status clearing or write-one-to-clear behavior are not represented by the shift/mask macros in this range.


### chunk_5c5696d48a25_0022 lines 50068-52443

# Chunk Research: chunk_5c5696d48a25_0022

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`  
Line range: 50068-52443

## Scope

This chunk is a generated-style AMD DPCS 4.2.0 register bitfield header slice. It contains only C preprocessor `#define` constants for register field shifts and masks; it declares no functions, types, storage, or executable code. The exposed API is the macro namespace used by AMDGPU/DRM register access code to pack and unpack hardware MMIO fields.

The line range covers 2,376 physical lines, including 2,132 `#define` entries and 244 visible register-comment blocks. It begins inside the `DPCSSYS_CR2_LANE2_DIG_RX_ADPTCTL_ADPT_CFG_8` mask definitions, continues through lane-2 RX/adaptation/statistics/analog fields, covers lane-3 ASIC/TX/statistics/TX analog fields, and ends in common CR2 `RAWCMN` MPLL/RTUNE fields.

## APIs And Register Families

- Lane 2 RX adaptation control:
  - The opening lines are the tail of `DPCSSYS_CR2_LANE2_DIG_RX_ADPTCTL_ADPT_CFG_8`, exposing DFE1-DFE5 adaptation-step masks without the corresponding shifts in this chunk.
  - `ADPT_CFG_9` defines initial error-slicer values for even/odd paths: `ERR_SLE_ADPT_INIT` and `ERR_SLO_ADPT_INIT`.
  - `RST_ADPT_CFG` provides reset bits for ATT, VGA, CTLE boost/pole, and TAP1 adaptation.
  - Status registers expose adapted codes and completion flags for ATT, VGA, CTLE boost/pole, and DFE taps 1-5.
  - Offset/control registers cover DFE data and error VDAC offsets, even/odd RX slicer controls, error slicer level, `RESET_ASM1`, DAC-control selection, and adaptation CR bank address/data fields.
- Lane 2 RX statistic/sample engine:
  - `RX_STAT_LD_VAL_1`, `DATA_MSK`, `MATCH_CTL0-5`, `STAT_CTL0-2`, `SMPL_CNT1`, and `STAT_CNT_0-6` define sample-count loading, CR1A/CR1B pattern matching, data masks, correlation/statistic source selection, sample pause/clock/valid-loss control, and statistic counters.
  - `CAL_COMP_CLK_CTL` provides precharge/reference-divider timing fields, and `STAT_STOP` provides a sample-counter stop bit.
- Lane 2 digital-to-analog control and status:
  - `MPHY_RX_PWM_CTL`, `MPHY_RX_TERM_LS_CTL`, and `MPHY_RX_ANA_PWM_CLK_STABLE_CNT` define PWM mode, RX termination low-speed control, and PWM clock-stability count fields.
  - `DIG_ANA_TX_*` blocks expose digital override outputs for TX clock/data/refgen/VCM/serial/reset, MPLLA/MPLLB clock selection, data rate, TX detect, TX term code/clock update, TX equalization leg pull enables/directions, pre/post/main cursor controls, DCC calibration range/control/clock compensation, fast start, loopback clock, and ACJTAG.
  - `DIG_ANA_RX_*` blocks expose RX data rate, word clock, DFE/adaptation enable, AFE/clock/CDR/deserializer power, VCO startup/frequency tune/counter, RX calibration mux/comp/slicer settings, calibration DAC control, IQ phase adjustment, signal-change strobes, RX term code/clock, MPHY PWM/squelch overrides, signal-detect thresholds/calibration, and analog status readback.
- Lane 2 direct analog TX/RX registers:
  - `LANE2_ANA_TX_*` blocks define lower-level analog override and measurement fields for TX clock shift, VCM hold, pull-up/down, power/loopback/refgen/clock/data/serial enables, alternate bus/JTAG, ATB measurement muxes, DCC DAC and DCC control, term code/update/reset overrides, MPLL/word-clock overrides, vref selection, TX peaking/slew/vreg controls, and reserved scratch-style `NC*` fields.
  - `LANE2_ANA_RX_*` blocks define CDR/VCO startup and clock enable controls, IQ phase adjustment, loopback clock, word clock/deserializer fields, slicer controls, AFE/DFE/deserializer/loopback/fast-start power controls, squelch response/threshold, calibration mux and DFE tap enable fields, regref and ATB measurement controls, forced ATB calibration reference, and reserved fields.
- Lane 3 digital ASIC interface:
  - `LANE3_DIG_ASIC_*` blocks define lane loopback, ACJTAG, TX request/pstate/rate/width/MPLLB/data overrides, beacon/disable/enable/nyquist and cursor fields, pre/post cursor, HDMI mode enable, clock-ready/detect-RX/invert/LPD/DC-coupled/FIFO/MPHY/reset overrides, TX/RX ACK/status override outputs, direct ASIC input/output mirrors, and master-lane/repeater/digital-clock/shift synchronization controls.
- Lane 3 TX power, DCC, alignment, LBERT, statistics, and TX analog:
  - `TX_PWRCTL_TX_PSTATE_P0/P0S/P1/P2` define per-power-state TX analog refgen, VCM hold, clock, word clock, reset, serial, digital clock, data, RX detect, vboost, and DCC calibration enable fields.
  - `TX_PWRCTL_TX_PWRUP_TIME_0-5` define staged power-up timing for refgen, clock, VCM hold, vboost disable, ground-sense hold, RX detect, reset, serial enable, and fast RX detect.
  - `DCC_CR_BANK_ADDR/DATA`, `DCC_DAC_CTRL/RANGE/SEL/ACK/ADDR` expose lane-3 DCC DAC programming and handshake fields.
  - `TX_CLK_ALIGN_TX_CTL_0` defines 16b/20b shift counts and FIFO bypass; `TX_LBERT_CTL` defines LBERT mode, error trigger, and pattern field.
  - Lane-3 `RX_STAT_*` blocks mirror the lane-2 statistic/sample engine.
  - Lane-3 `DIG_ANA_TX_*` and `LANE3_ANA_TX_*` blocks mirror the TX-side digital analog and direct analog TX fields seen for lane 2, but this chunk does not include lane-3 direct analog RX blocks.
- Common CR2 RAWCMN digital registers:
  - `RAWCMN_DIG_CMN_CTL` exposes `PHY_FUNC_RST`.
  - `MPLLA_*` and `MPLLB_*` override blocks define word-div2, TX clock divider, div10/div8 clock enable, bandwidth override, SSC range/clock-select/enable, and fractional-N override fields.
  - `LANE_FSM_OP_XTND`, `CMN_CTL_1`, and `MPLL_STATE_CTL` expose lane FSM extension data, MPLL init-cal disable, RTUNE request, HDMI mode, TX PWM clock overrides, MPLL off/force-on timing, MPLLA/MPLLB state, and bank select.
  - `TX_CAL_CODE`, `SRAM_INIT_DONE`, `OCLA`, `SUP_ANA_OVRD`, `PCS_RAW_ID_CODE`, and `FW_ID_CODE_1/2` provide calibration, SRAM initialization status, OCLA probe controls, supply analog overrides, and ID-code fields.
  - `AON_CMN_RTUNE_RX_VAL_0-7`, `AON_CMN_RTUNE_TXDN_VAL_0-7`, and `AON_CMN_RTUNE_TXUP_VAL_0-7` expose always-on common RTUNE readback values for RX, TX pull-down, and TX pull-up legs. The chunk ends at `RTUNE_TXUP_VAL_7`.

## Control Flow

There is no runtime control flow in this chunk. Its effective flow is compile-time macro substitution: C code includes this header, then register helpers combine `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` constants to insert or extract bitfields from hardware register values.

The ordering is hardware-map order rather than algorithmic order. Within each register block, shift macros precede mask macros. Across the chunk, the register sequence moves from a partial lane-2 RX adaptation block into lane-2 RX/stat/analog controls, then lane-3 digital TX/stat/TX analog controls, then common RAWCMN digital controls.

## State Model

The chunk does not own software state. It names hardware state fields:

- Adaptive receiver equalization state: ATT/VGA/CTLE/DFE reset bits, adapted tap/code status, adaptation completion flags, slicer levels, and VDAC offsets.
- RX measurement state: sample load/start/stop state, pattern matching masks, statistic counters, correlation/source selection, and valid-loss/sample-count control.
- Lane analog state: TX and RX clock enables, refgen/VCM/reset/serial/data controls, term-code controls, TX equalization controls, DCC calibration controls, RX AFE/CDR/VCO/deserializer/slicer/calibration controls, ATB measurement selections, and signal-detect/squelch fields.
- ASIC interface state: lane loopback, TX request/pstate/rate/width, data enable, cursor settings, HDMI/MPHY modes, power/clock readiness, reset, RX detect, and ACK/status mirrors.
- Common PHY state: PHY reset, MPLLA/MPLLB clocking and spread-spectrum overrides, lane FSM extension, MPLL state/timing, SRAM initialization, calibration/ID readback, supply analog overrides, and RTUNE readbacks.

The macros encode bit layout only. Access direction, reset values, timing requirements, sticky behavior, and write-one-clear semantics are not represented here and must come from the hardware specification or consumer code.

## Dependencies

- This file depends on consumers also including the corresponding DPCS 4.2.0 register address/offset definitions; this chunk contains masks and shifts but no register addresses.
- The macro naming convention is the AMD generated register style: `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. Consumer helper code likely relies on exact spelling and paired field names.
- Lane-specific blocks depend on external lane instance mapping. The chunk names lane 2 and lane 3 fields but does not define how software chooses the base address, lane index, or broadcast behavior.
- Common `RAWCMN` fields are shared across lanes and likely interact with lane-local TX/RX controls. Correct programming depends on sequencing outside this header, especially for MPLL state, init-cal disable, RTUNE request, PWM clock selection, and PHY reset.
- Hardware interpretation is external. For example, `*_OVRD_EN` fields usually gate companion `*_OVRD_VAL` fields, `*_SELF_CLEAR_DISABLE` fields affect strobe lifetime, and `*_ACK`/`*_DONE` fields are status/handshake bits, but this header does not enforce those relationships.

## Risks

- Incorrect shifts or masks compile cleanly but can corrupt MMIO programming. Dense packed registers such as lane-3 ASIC TX overrides, lane-2/3 statistic controls, TX equalization, DCC controls, and RAWCMN MPLL overrides are especially sensitive.
- The chunk is visually repetitive across lanes. Lane-2 and lane-3 blocks are similar but not identical: lane 2 includes RX adaptation and direct analog RX blocks, while the visible lane-3 portion emphasizes ASIC/TX controls and omits direct analog RX. Mechanical consumers should not assume perfect symmetry from this slice alone.
- Boundary truncation is significant. The start lacks the `ADPT_CFG_8` comment and shift definitions, while the end stops immediately before later RAWCMN SRAM/power-gating blocks. A merged file report must recover those adjacent contexts.
- Reserved and `NC*` fields are exposed as masks. Writing them casually could alter undocumented hardware behavior; consumers should preserve reserved bits unless the generated register programming model explicitly says otherwise.
- Multiple fields are handshakes or strobes (`*_REQ`, `*_ACK`, `*_DONE`, `*_START`, `*_STOP`, `*_SELF_CLEAR_DISABLE`, update clocks). The header gives names but not polling, timeout, or ordering requirements.
- Lowercase field names in direct analog blocks, such as `ovrd_clk_shift` or `term_code_reg_70`, coexist with uppercase generated fields. Tooling that assumes uniform uppercase field tokens may miss or mishandle those macros.

## Unresolved Cross-Chunk References

- The preceding chunk should contain the beginning of `DPCSSYS_CR2_LANE2_DIG_RX_ADPTCTL_ADPT_CFG_8`, including its register comment and `DFE1_MU` through reserved shift definitions.
- Earlier chunks likely contain lane-2 RX adaptation configuration registers `ADPT_CFG_0-7` and possibly lane-2 ASIC/TX power-control fields that pair with the lane-2 analog and RX adaptation blocks visible here.
- Adjacent lane-3 chunks are needed to determine whether lane-3 has RX adaptation/direct analog RX blocks analogous to lane 2, or whether those were emitted before/after this slice.
- The next chunk should continue after `DPCSSYS_CR2_RAWCMN_DIG_AON_CMN_RTUNE_TXUP_VAL_7` with `RAWCMN` SRAM built-in logic, power-gating override, or additional common control/status fields.
- The file-level synthesis must reconcile these masks with the companion address header and with driver call sites to distinguish actively programmed fields from generated-but-unused register definitions.


### chunk_848bf1bef4a3_0023 lines 52444-54821

# Chunk Research: chunk_848bf1bef4a3_0023

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`
Line range: 52444-54821

## Scope

This chunk is a generated AMD DPCS 4.2.0 register field mask header segment. It contains no executable C logic; its public surface is preprocessor macros that describe bit shifts and masks for hardware register fields. The range contains 2,114 `#define` macros: 1,057 `__SHIFT` macros and 1,057 `_MASK` macros, grouped under 264 register-name comments.

The chunk starts at `DPCSSYS_CR2_RAWCMN_DIG_AON_CMN_SRAM_BL_CFG` and ends at `DPCSSYS_CR2_RAWLANE2_DIG_PCS_XF_TX_PCS_OUT`. The included register groups cover:

- 9 common CR2 AON/common registers.
- 125 `RAWLANE0` register groups.
- 125 `RAWLANE1` register groups.
- The first 5 `RAWLANE2` TX PCS register groups.

## APIs And Data Definitions

The API exported by this chunk is macro-only. Each field follows the same convention:

- `DPCSSYS_CR2_<register>__<field>__SHIFT` gives the least-significant bit position.
- `DPCSSYS_CR2_<register>__<field>_MASK` gives the field mask, generally expressed as a 16-bit value with an `L` suffix.

Consumers are expected to combine these definitions with register address/offset macros from companion AMD ASIC register headers. Typical usage is read/modify/write against MMIO registers using the mask to clear or isolate a field and the shift to place or extract a value. This chunk does not define accessors, register addresses, enum values, reset values, or semantic constants for encoded field values.

Common CR2 AON/common register definitions in this range cover:

- SRAM built-in/self-test or boot-loader style configuration: `SRAM_PGATE_BL_EN`, `SRAM_BL_ROM`, `SRAM_BL_BYPASS`, `SRAM_BL_START`.
- Power-gating override inputs and outputs: PMA/PCS power stable/enables, reset override value/enable, power-gating mode override, monitor-valid override, monitor pull-down, and analog isolation override.
- Common supply and PLL override control: MPLLA/MPLLB force-enable and force-ack override values/enables, plus reference clock enable override.
- VREF and resistance handshakes/status: `VREF_CAL_DONE`, `RES_REQ`, `RES_ACK`, ASIC-side request/ack fields.
- Reference range override and MPLL power-down timing.

Lane 0 and lane 1 definitions are largely mirrored. Each lane exposes the same classes of fields:

- PCS transmit interface fields for override and live PCS input/output: reset/request handshakes, `PSTATE`, low-power detect (`LPD`), link `WIDTH`, `RATE`, `MPLLB_SEL`, `MPLL_EN`, master MPLL state, detect-RX request/result, TX ACK, TX enable control, TX async/beacon/data controls, and TX-to-RX serial loopback controls.
- PCS receive interface fields for override and live PCS input/output: reset/request, adaptation request/continuous controls, CDR lock, signal detect, receiver valid, electrical idle, LFPS/loss-of-signal controls, VCO/ref load override values, RX rate/pstate/width, RX-to-TX serial loopback, and RX EQ controls.
- RX adaptation and equalization fields: FOM, TX pre/main/post direction requests, EQ delta IQ, EQ override, PH2 calibration, adaptation acknowledge, and continuous adaptation/off-cancel status.
- FSM monitor and fast-path calibration fields: override controls, memory/status monitor, startup calibration, RX adapt/AFE/DFE/bypass/reference/IQ calibration, TX common mode, TX RX detect, RX power-up, VCO wait/calibration, continuous calibration/adaptation phases, common calibration status, CR lock, DCC flags/status, OCLA, TX EQ update, RCAL status, and IQ phase offset.
- IRQ fields: per-condition IRQ status and clear registers, lane transceiver mode IRQ, RX PH2 calibration IRQs, RX-to-TX loopback IRQs, DCC on-demand IRQ, TX reset/request IRQs, and mask registers.
- PMA transfer fields: lane override inputs/outputs, supervisor PMA inputs, TX/RX PMA override outputs, MPHY override input/output, lane retune control, and RX adaptation override output.
- Lane-local TX/RX control fields: TX FSM and clock controls, DCC continuous status, TX/RX OCLA/UPCS OCLA, RX FSM control, RX LOS mask, RX data enable override, off-cancel/adapt continuous status.
- ATE-oriented PCS fields: ATE RX/TX override inputs, ATE TX override extension, master MPLL loop enable, ATE RX override extensions, and RX override output extension.

The lane 2 portion is partial in this chunk and only covers:

- `DPCSSYS_CR2_RAWLANE2_DIG_PCS_XF_TX_OVRD_IN`
- `DPCSSYS_CR2_RAWLANE2_DIG_PCS_XF_TX_OVRD_IN_1`
- `DPCSSYS_CR2_RAWLANE2_DIG_PCS_XF_TX_PCS_IN`
- `DPCSSYS_CR2_RAWLANE2_DIG_PCS_XF_TX_OVRD_OUT`
- `DPCSSYS_CR2_RAWLANE2_DIG_PCS_XF_TX_PCS_OUT`

## Control Flow

There is no runtime control flow in this chunk. The only structure is declarative: a comment names each register, followed by paired shift and mask macros for that register's fields.

Hardware control flow is implied by the register field names:

- Override registers generally pair a value bit or field with a matching override-enable bit. Software must set both consistently for the override to take effect.
- PCS/PMA handshake fields expose request/acknowledge paths such as `REQ`, `ACK`, `RESET`, `DETRX_REQ`, `DETRX_RESULT`, `RES_REQ`, and `RES_ACK`.
- IRQ status, clear, and mask registers imply the usual sequence of detecting a bit, optionally clearing it via a corresponding `_CLR` register, and controlling delivery through mask bits.
- Calibration/status fields expose FSM phase or completion state but do not implement polling or sequencing here.

Any actual sequencing, timing, retry behavior, or locking lives in source files that include this header.

## State

The macros describe hardware state surfaces, not C state. The visible state categories are:

- Common always-on/common state: SRAM boot/bypass/start controls, power-gating state/overrides, analog isolation, reference clock and MPLL force controls, VREF calibration status, resistance request/ack state, reference range selection, and MPLL power-down timing.
- Per-lane PCS TX/RX state: reset, request, acknowledge, link rate/width/pstate, low-power detect, PLL select/enable, master MPLL state, receiver detect, validity, signal detect, electrical idle, async/beacon/data enable, and serial loopback controls.
- Per-lane adaptation/calibration state: RX adaptation request/continuous state, FOM, EQ directions, PH2 calibration, VCO/ref load override, AFE/DFE/IQ/reference calibration phases, CR lock, RCAL and common calibration status.
- Per-lane interrupt state: individual IRQ status and clear bits plus mask bits.
- Per-lane PMA/MPHY state: lane power/reset/isolation-style overrides, TX/RX PMA outputs, supervisor inputs, MPHY override state, retune controls, and RX adaptation PMA outputs.
- Debug/observation state: OCLA, UPCS OCLA, FSM status monitor, TX DCC flags/status, TX EQ update, and IQ phase offset.

Most masks in this chunk occupy the low 16 bits and include explicit reserved fields such as `RESERVED_15_4`, `RESERVED_15_15`, or `RESERVED_15_2`. Those reserved masks are part of the exported generated interface, but consumers should not treat them as writable feature fields without hardware documentation.

## Dependencies

This header segment depends on standard C preprocessor behavior only. It has no local includes, functions, types, or compile-time expressions beyond literal integer masks and shifts.

Practical consumers depend on companion register address definitions and MMIO helpers elsewhere in the AMD DRM tree. The names in this chunk are field-level definitions; they are insufficient by themselves to locate a register. Correct use requires matching these masks to the corresponding DPCS 4.2.0 register offsets and to the relevant lane/common hardware block selected by higher-level driver code.

The `RAWLANE0` and `RAWLANE1` groups are structurally mirrored, so driver code may use per-lane tables or generated register-offset patterns outside this chunk. The lane 2 section begins here but is incomplete, so any lane-2-wide analysis must continue into the next chunk.

## Risks And Edge Cases

- The file appears generated. Manual edits risk breaking consistency between `__SHIFT` and `_MASK` pairs or diverging from the authoritative hardware register database.
- Many fields use value/enable override pairs. Setting only the value or only the enable bit may leave hardware under normal control or force an unintended state.
- Reserved bit masks are present. Read/modify/write users must preserve reserved bits according to hardware requirements and avoid blindly writing reserved masks as feature fields.
- Similar register names repeat across lanes and across PCS/PMA/FSM/IRQ domains. Copy/paste mistakes between `RAWLANE0`, `RAWLANE1`, and `RAWLANE2` macros would compile but target the wrong field names.
- Multi-bit fields such as `PSTATE`, `WIDTH`, `RATE`, `IBOOST_LVL`, VCO/ref load values, thresholds, and timing fields require callers to shift and range-check values correctly. The masks do not encode legal enum values.
- IRQ status and clear registers are split into separate macro groups. Confusing status bits with clear bits could miss interrupts or clear pending state unexpectedly.
- The chunk boundary ends in the middle of the lane-series expansion. Lane 2 has only TX PCS definitions here; RX, FSM, IRQ, PMA, TX/RX control, and ATE definitions are expected in following lines/chunks.

## Unresolved Cross-Chunk References

- Definitions before line 52444 likely contain earlier CR2 common/PMA/PLL or lane register groups needed to understand the full DPCS 4.2.0 mask namespace.
- Definitions after line 54821 are needed for the remainder of `RAWLANE2` and probably later lanes or common blocks.
- Register address/offset macros are not in this chunk; they must be resolved from companion ASIC register headers before these masks can be connected to actual MMIO addresses.
- Runtime users are not visible here. Cross-reference with AMD DRM DPCS/display PHY programming code is needed to identify which fields are actively used, which are debug-only, and which are generated but unused.


### chunk_d3d28846797b_0024 lines 54822-57219

# Chunk Research: chunk_d3d28846797b_0024

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`
Line range: 54822-57219

## Scope

This chunk is a generated AMD DPCS 4.2.0 register bitfield mask/shift header segment. It contains only C preprocessor constants: no functions, structs, enums, storage, or executable control flow. The constants form the field-level API used by driver code or generated register access helpers to pack and unpack 16-bit DPCS register fields.

The range covers:

- The RX-side PCS/PMA/FSM/IRQ/TX/RX control tail for `DPCSSYS_CR2_RAWLANE2`.
- A nearly complete matching block for `DPCSSYS_CR2_RAWLANE3`.
- The beginning of `DPCSSYS_CR2_RAWAONLANE0`, through the first fields of `DIG_RX_OVRD_OUT_1`; the next chunk continues that register.

## APIs And Register Groups

The public interface in this chunk is the macro naming contract:

- `DPCSSYS_CR2_<block>__<field>__SHIFT` gives the right-shift amount for a field.
- `DPCSSYS_CR2_<block>__<field>_MASK` gives the unshifted bit mask for that field.
- Most registers are 16-bit logical registers, with masks generally bounded by `0x0000FFFFL`.

Major `RAWLANE2` groups visible here:

- `DIG_PCS_XF_RX_*`: RX override/input/output handshake and adaptation fields, including rate, width, pstate, low-power detect, reset/request overrides, LOS threshold, AFE/DFE adaptation enables, VCO/ref load values, RX PCS input EQ fields, ACK/FOM, TX pre/main/post direction fields, lane number, reserved registers, ATE overrides, TX/RX termination controls, and phase-2 calibration fields.
- `DIG_FSM_*`: lane finite-state-machine override and status fields, fast-path RX/TX calibration controls, common calibration status, lock state, DCC flags/status, OCLA debug fields, TX EQ update flag, and RX IQ phase offset.
- `DIG_IRQ_CTL_*`: interrupt status, clear, and mask bitfields for RX reset/request/rate/pstate/adaptation/phase-2 events, lane mode and loopback changes, DCC on-demand, and TX reset/request events.
- `DIG_PMA_XF_*`: PMA lane/supervisor/TX/RX override and status fields, including PCLK change ACK, TX disable/deemphasis/boost/termination/common-mode controls, RX PMA controls, rtune status, MPHY state, and RX adaptation output.
- `DIG_TX_CTL_*` and `DIG_RX_CTL_*`: compact TX/RX control and debug fields for TX reset/enable/DCC, TX clock enables, RX reset/enable/LOS mask, RX data enable override, OFFCAN/adaptation continuous status, and UPCS OCLA selection.
- Additional ATE and master-MPLL loop override registers near the end of the `RAWLANE2` block.

Major `RAWLANE3` groups visible here mirror `RAWLANE2`:

- `DIG_PCS_XF_TX_*` and `DIG_PCS_XF_RX_*` provide TX/RX PCS override, PCS input, output ACK, lane loopback, async data, data-enable, adaptation, EQ, termination, and ATE controls.
- `DIG_FSM_*`, `DIG_IRQ_CTL_*`, `DIG_PMA_XF_*`, `DIG_TX_CTL_*`, and `DIG_RX_CTL_*` repeat the same lane-local FSM, interrupt, PMA, TX, and RX control layout with the `RAWLANE3` prefix.
- `DIG_PCS_XF_TX_OVRD_IN_2` is the final complete `RAWLANE3` register in this chunk and contains serial loopback, TX data enable, and TX async data override fields.

`RAWAONLANE0` begins at line 56897 and exposes always-on lane status/control fields:

- Analog/RX adaptation readings: AFE attenuation/CTLE IDAC offsets, IQ adaptation, adaptation FOM/done, DFE offsets/ref levels/taps, phase adjust, MPLLA/MPLLB coarse tune, ATT/VGA/CTLE adaptation, slicer control.
- Power/calibration state: `INIT_PWRUP_DONE`, common MPLL/RCAL init/done status, MPLL disable controls.
- Fast calibration flags: `FAST_FLAGS` and `FAST_FLAGS_2` for RX startup/adapt/AFE/DFE/bypass/ref/IQ, supervisor, TX common-mode/RX detect, RX power/VCO, continuous calibration/adaptation, DCC/VPHUD/VREF, skip TX rtune, and signal-detect calibration.
- Generic adaptation controls `ADPT_CTL_0` through `ADPT_CTL_7`, each exposing the full 16-bit `VAL` field.
- TX/RX disable override, RX LOS mask count, signal-detect filter control, and RX stats fields.
- `DPCSSYS_CR2_RAWAONLANE0_DIG_RX_OVRD_OUT_1` starts at line 57216 but is incomplete in this chunk; only its first three shift definitions are visible.

## Control Flow

There is no runtime control flow in this chunk. Hardware sequencing is implied by register naming:

- Override registers pair `*_OVRD_VAL` fields with `*_OVRD_EN` fields. Driver code must set the value and enable bit consistently when forcing PCS/PMA/ATE behavior.
- Handshake/status registers expose `REQ`, `ACK`, `DONE`, `INIT`, `LOCK`, `IRQ`, and `IRQ_CLR` fields. Consumers are expected to write request/clear bits and poll or handle corresponding status/acknowledge bits.
- IRQ status/clear/mask registers follow a parallel naming pattern. Mask constants must line up with status and clear constants for the same event name.

## State

The chunk has no software state. It describes hardware state encoded in DPCS register bits:

- Lane power and link state: `PSTATE`, `LPD`, `RESET`, `REQ`, `RATE`, `WIDTH`, `MPLL_EN`, `MPLLB_SEL`, master MPLL state, and disable bits.
- RX adaptation and calibration state: AFE/DFE adaptation enables, adaptation requests/continuous modes, FOM/done bits, EQ fields, DFE tap values, CTLE/ATT/VGA values, IQ/phase data, VCO/ref load values, and fast calibration flags.
- TX state: TX reset/request, TX disable/data enable/async data, VBOOST/IBOOST, beacon, detect-RX request/result, deemphasis, TX common mode, TX DCC status, and TX EQ update.
- PMA and lane status: PMA ACK/EN/disable, PCLK change ACK, rtune ACK, MPHY power states, lane XCVR mode, signal detect/filtering, LOS mask count, and VREF/squelch stats.
- Interrupt state: one-bit event, clear, and mask fields for RX, TX, adaptation, lane mode, loopback, phase-2 calibration, and DCC events.

## Dependencies

This header depends only on the C preprocessor and its include guard defined earlier in the file. It should be paired with the corresponding DPCS address header that defines register offsets; this chunk supplies only field positions and masks.

No direct uses of representative macros from this chunk were found with a repository-wide `rg` search, which suggests this file is either included for generated accessor compatibility, consumed indirectly by macros not searched here, or retained as part of a complete ASIC register header set.

The naming and layout depend on cross-file AMD GPU register conventions:

- Address headers provide register addresses.
- Accessor helpers normally combine address macros, `__SHIFT`, and `_MASK` macros for read-modify-write operations.
- Neighboring chunks define the immediately preceding `RAWLANE2` TX fields and the continuation of `RAWAONLANE0_DIG_RX_OVRD_OUT_1` and later always-on lane registers.

## Risks

- Bitfield drift is the main risk. A wrong shift or mask silently targets the wrong hardware bit and can break link training, calibration, interrupts, power sequencing, or test overrides.
- `RAWLANE2` and `RAWLANE3` are intentionally repetitive. Manual edits could easily update one lane and not the other, causing lane-specific behavior differences.
- Many fields are override value/enable pairs. Using a value mask without the matching enable mask, or leaving an enable asserted, can force hardware away from normal PCS/PMA control.
- Reserved masks are present and should not be treated as writable feature bits. Read-modify-write users must preserve reserved bits according to the hardware programming model.
- Interrupt clear fields may be write-sensitive. Confusing status, clear, and mask macros with the same event names can drop interrupts or leave them masked.
- The chunk boundary cuts through `DPCSSYS_CR2_RAWAONLANE0_DIG_RX_OVRD_OUT_1`, so any per-register analysis must merge the continuation from the next chunk before treating that register as complete.

## Unresolved Cross-Chunk References

- The start of the line range follows `DPCSSYS_CR2_RAWLANE2_DIG_PCS_XF_TX_PCS_OUT`; the preceding chunk contains the beginning of the `RAWLANE2` TX PCS override/input sequence and should be consulted for complete lane-2 TX coverage.
- `DPCSSYS_CR2_RAWAONLANE0_DIG_RX_OVRD_OUT_1` begins here but continues past line 57219. The complete field/mask pair set is unresolved in this chunk.
- The `RAWAONLANE0` block likely continues with more RX override outputs and always-on lane registers after this range.
- The semantic meaning of enumerated field values for multi-bit fields such as `RATE`, `WIDTH`, `PSTATE`, EQ gains, DFE taps, fast flags, and MPHY state is not defined in this mask header; it must come from hardware documentation or higher-level driver code.


### chunk_e6de598d59fa_0025 lines 57220-59668

# Chunk Research: chunk_e6de598d59fa_0025

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`  
Line range: 57220-59668

## Scope

This chunk is part of a generated AMD DPCS ASIC register shift/mask header. It contains preprocessor macros only: no C functions, structs, storage definitions, includes, or runtime branches. The visible API is the set of `#define` constants that name register bit positions (`__SHIFT`) and bit masks (`_MASK`) for DPCS CR2 raw always-on lane and supervisor registers.

The chunk contains 2,073 `#define` lines, split almost evenly between 1,036 shift constants and 1,037 mask constants across 377 visible register blocks. Register block comments use names such as `//DPCSSYS_CR2_RAWAONLANE1_DIG_FAST_FLAGS`, followed by field-level macros named `DPCSSYS_CR2_RAWAONLANE1_DIG_FAST_FLAGS__<FIELD>__SHIFT` and `DPCSSYS_CR2_RAWAONLANE1_DIG_FAST_FLAGS__<FIELD>_MASK`.

## APIs And Register Surface

The macros are consumed as compile-time constants by AMDGPU display/link code that performs register read-modify-write or bit extraction. The normal usage pattern is external to this chunk: callers combine an address macro from a companion register-offset header with these `_MASK` and `__SHIFT` macros to encode or decode hardware fields.

Visible register families:

- `DPCSSYS_CR2_RAWAONLANE0_*`: this chunk starts mid-block in lane0 `DIG_RX_OVRD_OUT_1`, then covers lane0 receive override, signal-detect, calibration-code, DCC, MPLL background, firmware config, transceiver-mode, and TX DCC config fields.
- `DPCSSYS_CR2_RAWAONLANE1_*`, `RAWAONLANE2_*`, and `RAWAONLANE3_*`: repeated per-lane definitions for analog front-end offsets, DFE offsets, RX adaptation values, fast-calibration flags, common calibration status, TX/RX override controls, LOS and signal-detect controls, stats, RX override outputs, calibration codes, DCC bank controls, firmware config, lane mode, and TX DCC config.
- `DPCSSYS_CR2_RAWAONLANEX_*`: a generic or indexed lane template mirroring the concrete lane blocks. It exposes the same field layout as the concrete lane register groups, likely used by code that computes per-lane register addresses or by generator tooling.
- `DPCSSYS_CR2_SUPX_*`: supervisor-level ID, reference-clock override, MPLLA/MPLLB divider and HDMI clock override, MPLLA override, spread-spectrum clocking, fractional-N, and charge-pump fields.

Key field groups and semantics visible from names:

- RX adaptation: `RX_ADPT_ATT`, `RX_ADPT_VGA`, `RX_ADPT_CTLE`, `RX_ADPT_DFE_TAP1` through `TAP5`, `RX_ADAPT_DONE`, and `RX_ADAPT_FOM`.
- DFE and slicer tuning: even/odd data, bypass, error, phase, and reference-level offsets plus `RX_SLICER_CTRL_EVEN` and `RX_SLICER_CTRL_ODD`.
- Calibration state and bypass controls: `FAST_FLAGS`, `FAST_FLAGS_2`, `LANE_CMNCAL_MPLL_STATUS`, `LANE_CMNCAL_RCAL_STATUS`, RX DCC calibration code registers, and TX DCC bank controls.
- Signal detect and squelch: `RX_SIGDET_CAL`, HF/LF code registers, `RX_SIGDET_CONFIG`, `RX_SIGDET_FILT_CTRL`, `SIGDET_OUT_OVRD`, `SIGDET_OUT_IN`, and `RX_OVRD_OUT_1` through `RX_OVRD_OUT_3`.
- Clocking and PLL controls: lane `MPLL_DISABLE`, lane coarse tune registers, supervisor `MPLLA/MPLLB_*_CLK_OVRD_IN`, `MPLLA_OVRD_IN_*`, SSC peak/stepsize registers, fractional-N quotient/remainder/denominator, and the start of `MPLLA_CP_OVRD_IN`.

## Control Flow

There is no executable control flow in this chunk. The file acts as a declarative hardware ABI: macro names encode register and field identity, while numeric literals encode bit positions and masks.

The logical flow is generated order:

1. Complete the visible tail of lane0 RX override definitions.
2. Emit lane0 remaining RX, DCC, firmware, and mode fields.
3. Emit full repeated register-field maps for lane1, lane2, lane3, and generic laneX.
4. Transition to supervisor-level `SUPX` clock/PLL field definitions.

Consumers impose control flow when they choose which lane or supervisor register to program. The per-lane repetition means driver code can apply the same field programming sequence to multiple physical lanes by selecting the corresponding lane register address and these field constants.

## State

The chunk defines no mutable software state. It models hardware state fields:

- One-bit enable, override-enable, done, init, and status flags.
- Multi-bit tuning fields for CTLE, DFE taps, VGA, attenuation, phase adjust, calibration codes, clock dividers, PLL multipliers, SSC peak/stepsize values, and fractional-N components.
- Reserved bit ranges, explicitly masked as `RESERVED_*`, which document unused or inaccessible bits in 16-bit register fields.

Most masks are within `0x0000ffffL`, indicating 16-bit register payloads or 16-bit accessible slices, despite being represented as C long integer constants. Some fields span the full 16 bits, such as `*_data_MASK`, `ADPT_CTL_*__VAL_MASK`, SSC low words, and fractional-N words.

## Dependencies

Direct dependencies are only the C preprocessor and the code generator conventions used for AMD ASIC register headers. The chunk depends on adjacent parts of the same header for complete register coverage and on companion files for register addresses. In AMDGPU register access code, these macros typically pair with:

- Register offset definitions from a matching `dpcs_4_2_0_offset.h` or similar generated header.
- Bitfield helper macros or inline functions that apply mask and shift constants.
- DisplayPort/HDMI link-training, PHY, clock, calibration, and diagnostics code that knows the valid hardware programming sequences.

No local include relationship is visible in the chunk itself because it is a middle slice of a large header.

## Risks

- The chunk starts and ends in the middle of register blocks. Any per-file merger must reconcile this chunk with neighboring chunks to avoid treating partial blocks as complete APIs.
- The constants are hardware ABI values. A single wrong shift or mask changes hardware programming behavior, which can break display link bring-up, signal detection, PLL configuration, or calibration.
- The lane0, lane1, lane2, lane3, and laneX groups are repetitive. Manual edits are high risk because copy/paste or search/replace errors can silently desynchronize one lane from the others.
- Reserved masks are part of the contract. Driver code should preserve reserved bits during writes unless the hardware specification says otherwise.
- Some field names contain generator spelling such as `TRESH` and `SIGDEF`; consumers must use the generated spelling, not corrected English names.
- Multiword fields, such as SSC peak/stepsize and fractional-N quotient/remainder/denominator, require external ordering and range rules not present in this chunk.

## Unresolved Cross-Chunk References

- The first visible line is inside `DPCSSYS_CR2_RAWAONLANE0_DIG_RX_OVRD_OUT_1`; the comment header and earlier shift definitions for `RX_PMA_SQ_CTRL_TRESH_OVRD_VAL`, `RX_PMA_SQ_CTRL_TRESH_OVRD_EN`, and `RX_PMA_SQ_CTRL_RESP_OVRD_VAL` are in the previous chunk.
- The chunk ends after `DPCSSYS_CR2_SUPX_DIG_MPLLA_CP_OVRD_IN__MPLLA_CP_PROP_MASK`. The remaining masks for `MPLLA_CP_INT` and `RESERVED_15_14`, plus any following supervisor PLL fields, are in the next chunk.
- Register address macros are not visible here and must be resolved from the matching offset header or earlier/later parts of the generated ASIC register set.
- Valid programming sequences, reset defaults, hardware access width, and per-ASIC feature gating are not encoded in this shift/mask header and must be derived from driver call sites or hardware documentation.


### chunk_785ff5e2833c_0026 lines 59669-62029

# Chunk Research: chunk_785ff5e2833c_0026

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`
Line range: 59669-62029

## Scope

This chunk is a generated bitfield shift/mask slice for the AMD DPCS 4.2.0 register block. It contains only C preprocessor constants for `DPCSSYS_CR2_*` register fields; there are no functions, structs, enums, inline helpers, or executable statements.

The range begins inside the prior register definition, with the final two masks for `DPCSSYS_CR2_SUPX_DIG_MPLLA_CP_OVRD_IN`, and then covers complete supervisor (`SUPX`) digital and analog PLL/control groups plus lane (`LANEX`) digital ASIC, power, clock, CDR, VCO calibration, and RX adaptation groups. It ends inside `DPCSSYS_CR2_LANEX_DIG_RX_ADPTCTL_DFE_DATA_ODD_VDAC_OFST`, before that register's reserved mask.

## APIs And Data Defined

- The public API surface is macro data shaped as `DPCSSYS_CR2_<block>__<field>__SHIFT` and `DPCSSYS_CR2_<block>__<field>_MASK`.
- The chunk has 2,141 `#define` lines: 1,070 shift constants and 1,071 mask constants. The one extra mask comes from the chunk opening with two trailing masks from the previous register and closing before the last register's final reserved mask.
- It has 220 visible register comment markers. Grouped by prefix, 89 are `DPCSSYS_CR2_SUPX_DIG_*`, 32 are `DPCSSYS_CR2_SUPX_ANA_*`, and 99 are `DPCSSYS_CR2_LANEX_DIG_*`.
- Early `SUPX_DIG` macros describe MPLLA/MPLLB digital override and ASIC input fields: enable, div5 clock, TX clock dividers, standby, VCO frequency, calibration force, fractional-N quotient/remainder/denominator, SSC enable/peak/stepsize, charge-pump proportional/integral controls, prescaler overrides, RTUNE handshakes, level/vboost/vref controls, bandgap controls, and HDMI/divided-clock controls.
- `SUPX_ANA` macros expose analog prescaler, RTUNE, bandgap, MPLLA/MPLLB misc/override/ATB/control/reserved fields. Field names are mostly lower-case hardware signal names such as `ctr_standby_mode`, `ovrd_pr_bypass`, `vbg_en`, `gearshift_reg`, and `ctr_upll_reserved`.
- MPLL power-control and SSC generator blocks appear for both MPLLA and MPLLB, including override bits, status bits, DAC max range, lock and pclk-stable timers, calibration fields, and analog DAC output fields.
- Later `SUPX_DIG` blocks define clock/reset power-up timers, RTUNE configuration/status/set/stat fields, TX calibration code, analog override-out groups for MPLLA/MPLLB, RTUNE override-out, analog status, bandgap override-out, and PMIX override-out fields.
- `LANEX_DIG_ASIC_*` macros define per-lane digital ASIC override and ASIC input/output fields for TX and RX. Visible fields include lane power state, TX/RX power good, reset, serial/parallel enable, data enable, impedance control, swing/emphasis/pre/post cursor settings, RX equalizer settings, VCO control, CDR control, detect/done/status bits, and OCLA selection.
- `LANEX_DIG_TX_PWRCTL_*` and `LANEX_DIG_RX_PWRCTL_*` macros define TX/RX power-state recipes (`P0`, `P0S`, `P1`, `P2`) and power-up timing fields. TX power control also includes DCC DAC bank/address/data/range/ack fields and TX clock-align/LBERT control.
- The ending `LANEX_DIG_RX_*` groups cover RX VCO calibration control/time/status, XAUI comma mask, LBERT control/error, CDR controls/status, DPLL frequency/bounds, adaptation configuration, adaptation reset bits, and adaptation status for ATT, VGA, CTLE, DFE taps 1-5, and even/odd DFE data VDAC offsets.

## Control Flow

There is no direct runtime control flow. Consumers include this header and use the constants in register update macros or MMIO helper code to extract, compose, or update register fields.

The typical consuming flow is:

1. A DPCS 4.2.0 source file includes this `*_sh_mask.h` header together with the matching offset header.
2. Register table macros paste a register and field name into the `__SHIFT` and `_MASK` macro names.
3. Read/modify/write helpers shift values by `__SHIFT`, constrain them with `_MASK`, and write the result to the hardware register address supplied by the offset header.
4. Status paths read registers, mask off fields such as PLL lock, RTUNE done, VCO calibration done, CDR lock, LBERT errors, or adaptation done bits, and branch in implementation code outside this chunk.

This chunk therefore influences control flow indirectly. Incorrect constants can make later polling loops observe the wrong status bit, make setup code program the wrong control bits, or make override enables affect unintended fields.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe hardware-visible state fields for PLLs, clocks, bandgap/RTUNE, power sequencing, TX/RX analog controls, CDR/DPLL, calibration, LBERT, and RX adaptation.
- Many registers have explicit `*_OVRD*`, `*_OVR_EN`, or `*_OVRD_EN` fields. Consumers must pair a value field with the corresponding override-enable bit; otherwise a write may not take effect or may unexpectedly bypass normal hardware control.
- Several fields are split across adjacent registers, such as SSC peak/stepsize high and low portions, fractional-N quotient/remainder/denominator, multi-register MPLL override-out groups, long power-up timers, DPLL bounds, and per-tap DFE status. Correct state interpretation depends on combining fields outside this header.
- Reserved fields are exposed with masks and shifts. They are part of the generated API but should generally be preserved during read/modify/write unless the hardware programming guide says otherwise.

## Dependencies

- The matching offset header is expected to provide the register addresses for these field definitions, likely `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h`.
- Consumers depend on AMDGPU/DC register helper macros that combine `__SHIFT` and `_MASK` values with MMIO read/write/update operations. This header does not define those helpers.
- The constants are ASIC-contract data for DPCS 4.2.0 CR2 supervisor and lane blocks. Their meaning depends on the hardware register database or generated source used to produce this header.
- Neighbor chunks in this same file define adjacent fields for the partially visible opening and closing registers, plus other DPCS instances/lanes with similar naming patterns.
- Driver code that programs DisplayPort/PHY link bring-up, PLL setup, power sequencing, CDR/VCO calibration, RX detection/equalization, and diagnostic LBERT/OCLA paths may include or indirectly reference this macro set.

## Risks And Invariants

- Numeric masks and shifts must match the generated hardware specification exactly. A single bit error can affect PHY bring-up, PLL lock, lane power state, TX output levels, RX adaptation, or status polling.
- Register and field names are part of the macro API. Token-pasting users can break at compile time if a suffix, instance prefix, or field spelling changes.
- `__SHIFT` and `_MASK` pairs must remain coherent. For most visible fields the mask equals the field width placed at the shift position; chunk-local validation must account for the opening and closing partial registers.
- `SUPX` and `LANEX` are generic instance-style prefixes. Consumers must bind them to the intended supervisor/lane instance via the offset/header inclusion pattern; these macros alone do not encode a concrete physical lane number.
- Override registers are especially sensitive because they can bypass normal hardware sequencing. Setting value bits without the matching enable bit may be ineffective; setting enable bits with stale values may force unsafe PHY behavior.
- Reserved masks should not be treated as safe writable fields. Generated headers expose them for completeness, but driver updates should preserve reserved bits unless explicitly specified.
- Repeated MPLLA/MPLLB and TX/RX P-state shapes are intentionally similar. Copy/paste or generator drift between A/B PLLs or P0/P0S/P1/P2 fields would compile while programming the wrong hardware behavior.
- This slice is not a standalone syntactic unit of the register map. It starts after the `DPCSSYS_CR2_SUPX_DIG_MPLLA_CP_OVRD_IN` shifts and ends before the final mask for `DPCSSYS_CR2_LANEX_DIG_RX_ADPTCTL_DFE_DATA_ODD_VDAC_OFST`.

## Unresolved Cross-Chunk References

- Lines before 59669 contain the beginning of `DPCSSYS_CR2_SUPX_DIG_MPLLA_CP_OVRD_IN`, including the register comment and shift definitions for the masks visible at this chunk's first two lines.
- Lines after 62029 contain the missing reserved mask for `DPCSSYS_CR2_LANEX_DIG_RX_ADPTCTL_DFE_DATA_ODD_VDAC_OFST` and the continuation of RX adaptation/remaining DPCS field definitions.
- Absolute register addresses and base-index/instance selection are outside this `*_sh_mask.h` slice and must be resolved through the matching DPCS 4.2.0 offset header and generated base-address data.
- Actual sequencing rules for PLL programming, RTUNE, power-state transitions, CDR/VCO calibration, RX adaptation, and LBERT/OCLA diagnostics are not present here; they must be inferred from consuming driver code and hardware documentation.
- The generator inputs for this ASIC register map are not visible in the chunk, so field naming quirks such as `ASM1_DON`, `ctr_rc_fiter`, and lower-case analog fields should be treated as generated contract names rather than corrected manually.


### chunk_0ba5ea0ae9c7_0027 lines 62030-64418

# Chunk Research: chunk_0ba5ea0ae9c7_0027

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`
Line range: 62030-64418

## Scope

This chunk is a middle slice of the generated DPCS 4.2.0 shift/mask header. It is data-only C preprocessor content: there are no functions, structs, enums, inline helpers, conditionals, or executable statements. The visible API is a run of `#define` constants that describe bit positions and bit masks for DPCS PHY/control/status registers.

The range starts mid-register with the final mask for `DPCSSYS_CR2_LANEX_DIG_RX_ADPTCTL_DFE_DATA_ODD_VDAC_OFST`, then covers the rest of many `DPCSSYS_CR2` lane/control blocks, transitions at line 64142 into `addressBlock: dpcssys_cr3_rdpcstxcrind`, and ends mid-register inside `DPCSSYS_CR3_SUP_DIG_SUP_OVRD_OUT`.

## APIs And Data Defined

- The public API surface is a set of field macros named `DPCSSYS_<block>__<field>__SHIFT` and `DPCSSYS_<block>__<field>_MASK`.
- The chunk contains 2,121 visible `#define` directives: 1,063 shift constants and 1,058 mask constants. The difference is caused by chunk boundaries, primarily the start line including a mask whose matching shift is in the prior chunk and the end line stopping before the remaining masks for `DPCSSYS_CR3_SUP_DIG_SUP_OVRD_OUT`.
- Most fields are 16-bit register fields, with masks such as `0x0000FFFFL`, `0x00008000L`, or packed subfields within `0x0000ffff`. The DPCS 4.2.0 variant uses 32-bit-looking zero-padded mask literals throughout this slice.
- Register comment anchors identify 266 visible register groups. They are not C symbols, but they structure the generated field definitions and are useful for pairing all `SHIFT` and `MASK` macros belonging to a register.
- The matching offset API is outside this file in `dpcs_4_2_0_offset.h`, where these register names appear as `ixDPCSSYS_*` indirect-register offsets. This chunk only gives field positions inside those registers.

Major visible register families include:

- CR2 RX adaptation and statistics: slicer controls, DFE error/data offsets, adaptation reset, DAC select controls, CR bank address/data, statistic load/sample/counter/match controls, statistic stop, and calibration comparator clock control.
- CR2 lane digital analog override/status controls: MPHY RX PWM/termination/stable count, ANA TX/RX override outputs, TX/RX termination-code clock overrides, TX equalization override outputs, RX VCO/AFE/CTLE/scope/slicer/IQ/calibration controls, status registers, signal-detect overrides, and TX DCC DAC overrides.
- CR2 lane analog controls: TX override measurement, TX power/alt-bus/ATB/DCC/term/misc/reserved controls, RX clock/CDR/slicer/power/squelch/calibration/ATB/force/reserved controls.
- CR2 raw memory and raw lane PCS/PMA interfaces: raw ROM/RAM fields, PCS TX/RX override inputs and outputs, PCS input/output status, RX adaptation acknowledgement/FOM/txpre/txmain/txpost direction registers, lane number and reserved fields, ATE overrides, RX equalization overrides, TX/RX termination controls, and PH2 calibration.
- CR2 raw lane FSM, IRQ, and control/status blocks: FSM override and monitor fields, fast calibration/adaptation state fields, flag/status/OCLA fields, IRQ status/clear/mask fields for RX/TX/reset/rate/pstate/adaptation/PH2/DCC/loopback events, PMA transfer fields, TX/RX control FSM fields, DCC/off-cancel/adaptation status, and UPCS OCLA.
- CR3 supervisor digital block: ID code fields, reference-clock override, MPLLA/MPLLB divided and HDMI clock override fields, MPLLA/MPLLB enable/divider/VCO/calibration/fractional/SSC/stepsize/charge-pump override fields, supervisor override input, prescaler override input, and the beginning of supervisor override output state fields.

## Control Flow

There is no runtime control flow in this chunk. These macros are consumed by C code through preprocessor expansion when building register read/write/update operations.

The typical consuming flow is:

1. A DCN/DPCS implementation includes `dpcs_4_2_0_offset.h` and this matching `dpcs_4_2_0_sh_mask.h`.
2. Register table or helper macros paste a register name into the `ixDPCSSYS_*` offset and `DPCSSYS_*__FIELD_MASK` or `DPCSSYS_*__FIELD__SHIFT` symbols.
3. The driver reads or writes the indirect DPCS register identified by the offset header and uses this chunk's masks/shifts to extract or update fields.
4. The resulting MMIO or indirect-register transaction programs or observes PHY lane state, analog settings, FSM/IRQ state, PLL/supervisor state, or debug/status counters.

This chunk therefore influences control flow indirectly. A wrong bit definition can make otherwise valid driver code branch on the wrong status bit, fail to clear an interrupt, enable the wrong override, or program a PHY/PLL setting into the wrong field.

## State And Data Effects

- The chunk has no mutable program state and performs no reads or writes by itself.
- Its constants describe hardware register layout for DPCS CR2 and CR3 state. Consumers use the constants to manipulate physical link/PHY hardware state.
- Hardware state represented here includes RX adaptation, DFE and slicer parameters, statistic/counter capture, analog TX/RX override paths, TX/RX termination and equalization, signal detect, raw PCS/PMA bridge state, finite-state-machine calibration/adaptation progress, interrupt status/clear/mask bits, MPHY state, and MPLLA/MPLLB supervisor/PLL controls.
- Several registers contain explicit override-enable pairs, for example clock, PLL, term-code, calibration, VCO, signal-detect, and supervisor-state fields. Those pairs imply a two-part state contract: a value field usually has effect only when the corresponding override/enable bit is asserted.
- Many status and IRQ groups have matching status, clear, and mask registers visible in the same slice. Consumers must treat status bits, write-to-clear bits, and mask bits as related but directionally different hardware state.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c` directly includes this header together with `dpcs/dpcs_4_2_0_offset.h`, `dcn/dcn_3_1_2_offset.h`, and `dcn/dcn_3_1_2_sh_mask.h`.
- The matching offset dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h`; for example this chunk's `DPCSSYS_CR2_RAWLANEX_DIG_IRQ_CTL_IRQ_MASK` fields correspond to `ixDPCSSYS_CR2_RAWLANEX_DIG_IRQ_CTL_IRQ_MASK` in the offset header.
- Register access depends on AMD display register helpers included after the generated headers, especially `reg_helper.h` and the resource/register-table setup code in the DCN 3.1 resource implementation.
- Neighbor generated DPCS headers such as `dpcs_4_2_2_sh_mask.h`, `dpcs_4_2_3_sh_mask.h`, and `dpcs_3_1_4_sh_mask.h` contain closely related field layouts. They are useful comparison points, but this file is the DPCS 4.2.0 contract used by the visible include site.
- Absolute access semantics are external to this chunk: this header supplies bit layout only, while the offset header supplies register addresses and the runtime accessors decide whether a field is read, written, read-modify-written, or write-one-to-clear.

## Risks And Invariants

- Numeric fidelity is the main invariant. Changing a `SHIFT` or `MASK` value can silently move a field update to the wrong bit while preserving compilation.
- `SHIFT` and `MASK` macros are expected to be paired by exact generated names. Chunk-local pair checks need to account for the start and end of this requested range cutting through registers.
- Register and field names are part of the API. Token-pasting consumers can depend on exact prefixes, instance numbers, and suffix shapes such as `__FIELD__SHIFT` and `__FIELD_MASK`.
- Reserved fields are still defined. Consumers should preserve them during writes unless the hardware programming sequence explicitly requires otherwise.
- IRQ blocks distinguish pending/status, clear, and mask registers. Reusing a mask bit from a status register against the corresponding clear or mask register is only safe when the generated field names and bit positions intentionally match.
- Override controls often contain value and enable bits side by side. Programming a value without its enable bit, or leaving an override enabled after a temporary sequence, can alter PHY behavior beyond the intended operation.
- The CR3 supervisor/PLL controls include clock, divider, SSC, fractional, charge-pump, calibration, and state override fields. Incorrect updates here can affect link clock generation rather than a purely local software flag.
- This is a generated hardware contract. Manual edits are high risk unless backed by the authoritative register database or a documented hardware correction.

## Unresolved Cross-Chunk References

- The first visible line is `DPCSSYS_CR2_LANEX_DIG_RX_ADPTCTL_DFE_DATA_ODD_VDAC_OFST__RESERVED_15_8_MASK`; its register comment and matching `DFE_DATA_ODD_VDAC_OFST` field shift/mask definitions are in the prior chunk.
- The chunk ends after `DPCSSYS_CR3_SUP_DIG_SUP_OVRD_OUT__MPLLB_STATE_OVRD_EN__SHIFT`. The remaining `DPCSSYS_CR3_SUP_DIG_SUP_OVRD_OUT` shifts and all corresponding masks for this register continue after line 64418.
- The rest of `dpcs_4_2_0_sh_mask.h` after this range contains additional CR3 supervisor and lane field definitions plus the closing include guard; this chunk is not a standalone complete header.
- Field meanings that require programming order, reset values, read/write permissions, or side effects are not encoded in this header. Those details must come from the hardware register database or the consuming DC/DPCS code.
- Runtime users of individual fields are not all visible from this chunk. The direct include site is known, but token-pasted macro use can obscure which exact fields are exercised by each resource, link encoder, PHY, IRQ, or clock path.


### chunk_9cf1d7571b2c_0028 lines 64419-66777

# Chunk Research: chunk_9cf1d7571b2c_0028

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`  
Line range: 64419-66777

## Scope

This chunk is a generated DPCS 4.2.0 shift/mask header slice for `DPCSSYS_CR3` register fields. It contains only C preprocessor macros and register-block comments. There are no functions, structs, enums, inline helpers, includes, conditionals, or executable statements in this range.

The chunk starts in the middle of `DPCSSYS_CR3_SUP_DIG_SUP_OVRD_OUT`, covers the rest of the CR3 supervisor digital/analog PLL and calibration area, covers most of CR3 lane 0 TX/control/status/analog TX fields, starts CR3 lane 1 ASIC TX/RX field groups, and ends in the middle of `DPCSSYS_CR3_LANE1_DIG_ASIC_RX_ASIC_IN_0`. The visible range has 2,147 `#define` lines: 1,083 visible `__SHIFT` constants and 1,072 visible `_MASK` constants across 212 visible register comments. The shift/mask count mismatch is expected because the first and last register blocks are partial.

## APIs And Data Defined

- The exported API is a macro namespace of generated constants named `DPCSSYS_CR3_<REGISTER>__<FIELD>__SHIFT` and `DPCSSYS_CR3_<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` constants define field bit positions. `_MASK` constants define the already-shifted bit masks for the same fields, mostly as 16-bit-style `0x0000....L` literals.
- This chunk does not define register addresses. Matching `ixDPCSSYS_CR3_*` address macros live in the companion offset header, especially `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h`.
- The field names are part of the generated API surface used by AMD display register helpers and token-pasting code.

Visible supervisor block families include:

- Digital override inputs/outputs for supervisor-level RTUNE, reference clock, bandgap, MPLLA/MPLLB state, voltage boost/VREF, prescaler, and override-enable bits.
- MPLLA and MPLLB ASIC input groups for PLL enable, standby, clock divider, VCO frequency, multiplier, fractional-N, spread-spectrum control, SSC peak/step values, divided clock, and HDMI clock dividers.
- Supervisor ASIC inputs and analog level/bandgap/charge-pump inputs for reset, reference clock, burn-in/powerdown test, RTUNE request/ack, PLL state, bandgap state, and calibration codes.
- Analog supervisor registers for prescaler, RTUNE control/status, bandgap controls, MPLLA/MPLLB misc/override/ATB/control/reserved fields, PLL power-control override/status/timer/calibration/DAC output fields, SSC spread type, clock/reset power-up timers, and RTUNE set/stat/count fields.
- Digital-to-analog override outputs and status for MPLLA/MPLLB analog controls, RTUNE outputs, bandgap override outputs, PMIX override outputs, and analog status readback.

Visible lane 0 block families include:

- ASIC lane, TX, and RX override/ASIC input/output groups for loopback, TX/RX reset/invert/data enable/request/low-power detect, pstate, rate, width, MPLLB select, RX detect, beacon, cursor/EQ values, async data, VREG bypass, HDMI mode, FIFO mode, PMA extended FIFO, DCC bypass, and ACK/status fields.
- TX power-control P-state programming for `P0`, `P0S`, `P1`, and `P2`, plus TX power-up timing registers, DCC CR bank address/data, DCC DAC control/range/selection/ack/address, clock alignment, and TX LBERT control.
- RX statistics and matching controls, including load values, data masks, match controls, statistic controls, sample counts, statistic counters, calibration comparator clock control, and statistic stop.
- Digital-to-analog TX override outputs for reset/clock/data/refgen/serialization, termination code, EQ controls, DCC DAC override outputs, status, and extra TX override outputs.
- Lane 0 analog TX direct-control fields for measurement override, power override, alternate bus/ATB, DCC DAC, DCC control, termination code/control, clock override, miscellaneous TX controls, and reserved registers.

Visible lane 1 block families include:

- ASIC lane and TX override/ASIC input/output groups similar to the lane 0 TX groups: loopback controls, TX reset/invert/data enable/request/low-power detect, pstate, rate, width, MPLLB select, RX detect request/result, beacon, cursor values, async controls, VREG bypass, HDMI mode, PMA extended FIFO, DCC bypass, and ACK/status.
- RX override groups for lane 1 begin in this range: RX request/control, CDR/VCO load fields, track/SSC/alignment/clock-shift/disable overrides, low-power detect, inversion, adaptation enables, termination, reset, EQ override fields, and RX output status.
- The final block, `DPCSSYS_CR3_LANE1_DIG_ASIC_RX_ASIC_IN_0`, is only partially visible. Its shifts and the first four masks are in this chunk; the remaining masks continue after line 66777.

## Control Flow

There is no runtime control flow in this chunk. Including translation units receive constants only.

The effective consuming flow is external:

1. A DPCS/DCN source includes `dpcs_4_2_0_offset.h` and `dpcs_4_2_0_sh_mask.h`.
2. Register helper macros combine an `ixDPCSSYS_CR3_*` offset with this chunk's field `__SHIFT` and `_MASK` definitions.
3. Driver code composes, updates, or decodes a register word by shifting field values and applying masks.
4. Hardware behavior occurs only when separate MMIO/indirect-register access code writes or reads the register.

The macros imply hardware sequencing protocols, but do not implement them: PLL enable/standby/calibration, RTUNE request/ack, DCC DAC request/ack, TX/RX P-state transitions, RX adaptation, RX statistics collection, and analog override enable/value programming.

## State And Data Effects

- This header owns no mutable software state and performs no I/O.
- The represented state is CR3 DPCS hardware state: supervisor PLL/reference/bandgap/RTUNE state, lane 0 TX/RX control and status state, and the beginning of lane 1 TX/RX control state.
- Fields named `*_OVRD_EN`, `*_OVRD`, `*_EN`, and paired value fields expose manual override gates. A value field may be inert unless its corresponding enable bit is asserted by consuming code.
- Fields named `REQ`, `ACK`, `START`, `STOP`, `RESET`, `CAL`, `DONE`, `VALID`, and `STAT` participate in command/status or pulse-style hardware protocols that must be sequenced by external code.
- Many fields are packed multi-bit values rather than booleans, including PLL multipliers/dividers, SSC peak/step values, HDMI/div clock settings, RTUNE timing counters, P-state/rate/width fields, TX cursor/EQ fields, DCC DAC controls, statistic masks/matches/counters, and analog calibration/measurement fields.
- Reserved fields are explicitly represented with masks. Consumers should generally preserve them in read-modify-write paths unless hardware documentation says otherwise.

## Dependencies

- The file-level include guard and license are outside the requested range; the guard is `_dpcs_4_2_0_SH_MASK_HEADER`.
- Companion address metadata is in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h`. For example, the offset header defines `ixDPCSSYS_CR3_SUP_DIG_RTUNE_CONFIG`, `ixDPCSSYS_CR3_LANE0_DIG_TX_PWRCTL_TX_PSTATE_P0`, and `ixDPCSSYS_CR3_LANE1_DIG_ASIC_RX_ASIC_IN_0`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c` includes both `dpcs/dpcs_4_2_0_offset.h` and `dpcs/dpcs_4_2_0_sh_mask.h`, making it a direct compilation consumer of this generated namespace.
- Exact sample macros from this chunk also appear in adjacent generated families such as `dpcs_4_2_2_sh_mask.h`, `dpcs_4_2_3_sh_mask.h`, and `dcn_4_1_0_sh_mask.h`. This suggests a generated, versioned register database with repeated CR/lane layouts across ASIC revisions.
- A targeted search outside generated ASIC register headers did not find direct textual users of sampled field macro names from this chunk. They may be consumed through token-pasted generated register tables, included for hardware coverage, or unused in this source snapshot.

## Risks And Invariants

- Numeric fidelity is the main invariant. A one-bit error in a mask or shift can program the wrong PLL, RTUNE, TX/RX, DCC, statistics, or analog override field.
- The range starts and ends mid-register. Parsers or validators must allow missing partner shift/mask definitions at both boundaries.
- Register names differ only by lane number, PLL letter, P-state suffix, or override direction. Copying a lane 0 macro into lane 1 code, or an MPLLA macro into an MPLLB path, can compile while targeting the wrong hardware field.
- Override groups often place a value field next to an enable bit. Setting only the value can have no effect; setting the enable bit with a stale value can force unintended PHY behavior.
- Request/ack and status fields such as RTUNE, DCC DAC, PLL power-control status, TX/RX ACK, and statistics counters require external polling/order guarantees. This header provides no ordering, delays, barriers, or timeout handling.
- `RESERVED_*`, `NC*`, and reserved masks should not be treated as ordinary writable feature fields without hardware documentation.
- Some logical values are split across multiple registers, such as SSC peak/step high/low parts, TX VCM hold and VBOOST timing parts, statistic counters, and analog output/control fragments. Consumers must combine the correct register halves.
- Masks use an `L` suffix and are mostly 16-bit values. Generic bitfield code should still avoid signed-promotion surprises and preserve type expectations in register helper macros.

## Unresolved Cross-Chunk References

- Lines before 64419 contain the comment and earlier shifts for `DPCSSYS_CR3_SUP_DIG_SUP_OVRD_OUT`, including `RTUNE_ACK`, `MPLLA_STATE`, and `MPLLB_STATE` shift definitions. This chunk begins at `BG_LANE_STATE__SHIFT`.
- The preceding supervisor override and prescaler override input blocks are outside this chunk, although their related output and downstream supervisor blocks are visible here.
- Lines after 66777 contain the remaining masks for `DPCSSYS_CR3_LANE1_DIG_ASIC_RX_ASIC_IN_0`, including `LPD`, `PSTATE`, `RATE`, `WIDTH`, adaptation, CDR tracking, and reserved masks.
- Later lane 1 RX ASIC input/EQ/status blocks and the rest of lane 1 power-control/analog RX/TX register definitions continue after this range.
- Register offsets, higher-level register-list structures, and the actual driver sequences for PLL setup, RTUNE, P-state transitions, DCC DAC handshakes, RX adaptation, and statistics collection are outside this chunk.


### chunk_8f29a01cf59d_0029 lines 66778-69134

# Chunk Research: chunk_8f29a01cf59d_0029

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`
Line range: 66778-69134

## Scope

This chunk is a generated DPCS 4.2.0 shift/mask header slice for DPCSSYS CR3 lane register fields. It contains only preprocessor constants and register-block comments. There are no functions, structs, enums, conditionals, includes, or executable statements in this range.

The range starts in the middle of `DPCSSYS_CR3_LANE1_DIG_ASIC_RX_ASIC_IN_0`, after its `__SHIFT` definitions and first masks, then continues through the rest of lane 1 digital/ASIC/TX/RX power, RX calibration/adaptation/statistics, digital-to-analog override, and analog TX/RX direct-control fields. It then begins lane 2, covering lane override, ASIC TX/RX override and actual-signal fields, ASIC output/OCLA fields, `TX_PSTATE_P0`, and the first visible masks of `TX_PSTATE_P0S`. The slice has 2,357 lines, 2,142 visible `#define` lines, 1,070 visible `__SHIFT` macros, 1,072 visible `_MASK` macros, and 215 visible register comments. The shift/mask count mismatch is expected because both boundaries cut through register definitions.

## APIs And Data Defined

- The API surface is generated C macros named `DPCSSYS_CR3_LANE[1|2]_<REGISTER>__<FIELD>__SHIFT` and `DPCSSYS_CR3_LANE[1|2]_<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` macros encode bit positions. `_MASK` macros encode the corresponding bit masks inside 16-bit register words, usually as long integer hex literals such as `0x00000001L`, `0x00000FFFL`, or `0x0000FFFFL`.
- The chunk defines field metadata only. It does not define the MMIO offsets, register base addresses, access helpers, or legal field values.
- Lane 1 visible groups include ASIC RX input tail, RX EQ and CDR/VCO fields, ASIC output status, RX/TX override plumbing, OCLA, TX power states and timing, TX DCC DAC controls, TX clock alignment and LBERT, RX power states and timing, RX VCO calibration, RX CDR/DPLL, RX adaptation, RX statistics, MPHY PWM/termination, digital analog override outputs, analog status, analog TX direct controls, and analog RX direct controls.
- Lane 2 visible groups include ASIC lane override, TX override inputs 0-5 and outputs, RX override inputs 0-6 and output, lane/TX/RX ASIC actual inputs and outputs, RX EQ/CDR/VCO fields, OCLA, `TX_PWRCTL_TX_PSTATE_P0`, and the partial `TX_PWRCTL_TX_PSTATE_P0S` block.

Important visible field families include:

- Request/acknowledge and status fields: `REQ`, `ACK`, `VALID`, `TX_ACK`, `EN_TX_ACK`, `DETRX_RESULT`, adaptation `ASM1_DONE` flags, VCO calibration done/status flags, statistic sample done flags, and DCC DAC `REQ`/`ACK`.
- Override enable/value pairs for TX/RX request, pstate, rate, width, data enable, reset, detect RX request, invert, low-power detect, DC coupling, PMA extended FIFO, MPHY mode, HDMI mode, DCC bypass, RX VCO tune, RX EQ, PWM, termination, analog power, signal detect, and TX/RX analog controls.
- TX power-state fields for P0/P0S/P1/P2 on lane 1 and P0 plus partial P0S on lane 2. These cover refgen, VCM hold, analog clocks, word clock, reset, serial enable, digital clock, data enable, RX detect allowance, VBOOST allowance where present, and DCC compensation calibration.
- RX power-state fields for lane 1 P0/P0S/P1/P2, including AFE enable, clock regulator, clock enable, deserializer, CDR, VCO frequency/calibration reset, continuous calibration, and digital clock enable.
- Calibration and tuning fields for TX DCC DAC control/range/selection, RX VCO calibration counters and tuning, RX DPLL frequency bounds, RX adaptation thresholds/mu values/status codes, DAC offsets/selectors, slicer controls, statistic counters, and analog calibration/ATB measurement controls.

## Control Flow

There is no direct control flow in this chunk. All behavior is indirect through code that includes this header and uses the macros with the matching offset header and register access helpers.

The implied consuming flow is:

1. A DPCS 4.2.0 AMD display/PHY source includes this shift/mask header with `dpcs_4_2_0_offset.h`.
2. Register helper macros paste register and field names to find a field's `__SHIFT` and `_MASK` constants.
3. Write paths shift field values, apply masks, and update MMIO registers.
4. Read paths mask and shift register values to recover hardware state.

The macro groups imply hardware sequencing but do not implement it here: TX/RX pstate transitions, DCC DAC request/ack handshakes, VCO calibration reset/run/poll flows, CDR/DPLL programming, RX adaptation reset/start/status collection, statistic sampling and counter stop flows, self-clearing pulse control, and override-enable/value programming.

## State And Data Effects

- This header slice has no mutable software state and performs no I/O by itself.
- Consumers use the constants to alter DPCSSYS CR3 lane hardware state through MMIO writes.
- Fields ending in `_OVRD_EN`, `_OVRD`, or containing override-style names are gates or override values. Value fields generally have no intended effect unless the paired override-enable bit is also programmed.
- `REQ`, `ACK`, `START`, `STOP`, `RESET`, `DONE`, `VALID`, `*_CLK`, and `*_SELF_CLEAR_DISABLE` fields represent command/status or pulse-style protocols. The header exposes bit positions but not required ordering, wait conditions, or timeout policy.
- Multi-bit values include pstate, rate, width, TX cursor/EQ fields, VCO load/tune counters, DPLL frequency fields, CTLE/VGA/DFE adaptation codes, DAC selectors, statistic counters, and timing windows. These must not be treated as booleans by consumers.
- Several logical values are split across fields or registers, for example RX reference load low/high bits, TX VCM hold and VBOOST timing pieces, TX EQ leg controls, RX DFE tap status families, statistics pattern/mask components, and analog measurement selectors.

## Dependencies

- The matching offset header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h`, is required to map these field layouts to register addresses.
- Consumers depend on AMD DRM display register helper conventions that combine register offsets with generated shift/mask macros.
- The file is generated register metadata; the authoritative register database or generator is outside this chunk.
- Correct use depends on hardware sequencing knowledge not present in the header, especially for TX/RX power transitions, VCO calibration, DCC DAC programming, adaptation engines, statistics capture, signal-detect calibration, and analog override paths.
- Lane 1 and lane 2 layouts visibly mirror each other for many ASIC and power-control registers. Consumers or generators may rely on lane-substitution patterns, but this chunk does not define such abstraction.

## Risks And Invariants

- Numeric fidelity is the central invariant. A one-bit mask or shift error can misprogram PHY power, clocks, reset, link training, equalization, DCC compensation, signal detect, calibration, or debug/statistics paths.
- Macro names are part of the source API. Token-pasting users require exact spelling, including lane number and hardware spellings such as `OVRD`, `ADPT`, `PTTRN`, `TRESH`, `DETRX`, and `OCLA`.
- Complete fields should have consistent `__SHIFT` and `_MASK` definitions, but validation must account for this chunk starting and ending in partial registers.
- Reserved, `NC*`, and `RSVD*` fields are explicitly masked. Consumers should preserve them during read-modify-write unless the hardware contract says a write is allowed.
- Override value bits and override enable bits are adjacent in many registers. Setting one without the other, or masking the wrong one, can make a write ineffective or force unintended analog behavior.
- Handshake and pulse fields need external sequencing. This header does not enforce waiting for `ACK`, `DONE`, `VALID`, statistic completion, or self-clearing pulse behavior.
- Cross-lane copy mistakes are plausible because lane 1 and lane 2 macros are highly repetitive. Using the wrong lane macro with a matching-looking register family could silently target the wrong field layout when paired with offsets.

## Unresolved Cross-Chunk References

- Lines before 66778 contain the comment, all visible `__SHIFT` definitions, and early masks for `DPCSSYS_CR3_LANE1_DIG_ASIC_RX_ASIC_IN_0`; this chunk only sees the mask tail beginning at `LPD_MASK`.
- Lines after 69134 contain the remaining masks for `DPCSSYS_CR3_LANE2_DIG_TX_PWRCTL_TX_PSTATE_P0S` and then later lane 2 power-control blocks.
- Register offsets and address-map placement are outside this chunk in the companion offset header.
- Driver code that consumes these macros is outside this chunk, so actual runtime flows, default values, legal field encodings, polling timeouts, and error handling cannot be resolved here.
- The lane 1 register sequence likely began in the previous chunk, and the lane 2 sequence continues in the next chunk; this slice should be merged with adjacent reports for full per-file lane coverage.


### chunk_cdc40d783a06_0030 lines 69135-71503

# Chunk Research: chunk_cdc40d783a06_0030

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`
Line range: 69135-71503

## Scope

This chunk is a middle slice of AMD DPCS 4.2.0's generated `*_sh_mask.h` register-field header. It contains C preprocessor constants only: `REGISTER__FIELD__SHIFT` bit positions and `REGISTER__FIELD_MASK` bit masks for DPCS CR3 lane registers. There are no functions, structs, enums, storage definitions, runtime branches, or direct MMIO operations in this range.

The visible range starts inside the mask list for `DPCSSYS_CR3_LANE2_DIG_TX_PWRCTL_TX_PSTATE_P0S`, then covers the remainder of many Lane2 digital/analog TX/RX field definitions, transitions into Lane3 digital ASIC override/input/output definitions, covers Lane3 TX power control, Lane3 RX statistics, and ends inside `DPCSSYS_CR3_LANE3_DIG_ANA_STATUS_0`. Within the requested lines there are 2,134 `#define` lines, 1,074 `__SHIFT` constants, 1,071 `_MASK` constants, and 235 register comment headers.

## APIs And Register Macro Surface

The public API surface is the macro namespace consumed by AMDGPU register helpers and token-pasting register tables. Each visible register field is exposed as a pair shaped like:

- `DPCSSYS_CR3_LANE*_...__FIELD__SHIFT`
- `DPCSSYS_CR3_LANE*_...__FIELD_MASK`

The Lane2 digital TX power-control surface includes:

- TX power states `TX_PSTATE_P1` and `TX_PSTATE_P2`, plus the tail masks for `TX_PSTATE_P0S`.
- Per-state enable/reset bits such as analog refgen, VCM hold, analog clock, word clock, analog reset, serial enable, digital clock, data enable, RX-detect allowance, DCC compensation calibration, and in P2 `ALLOW_VBOOST`.
- TX power-up timing registers `TX_PWRUP_TIME_0` through `TX_PWRUP_TIME_5` for refgen/clock timing, VCM-hold timing, VBOOST disable timing, RX-detect timing, reset timing, serial-enable timing, skip bits, and `DTB_SEL`.
- DCC DAC programming and acknowledgement registers: `DCC_CR_BANK_ADDR`, `DCC_CR_BANK_DATA`, `DCC_DAC_CTRL`, `DCC_DAC_RANGE`, `DCC_DAC_SEL`, `DCC_DAC_ACK`, and `DCC_DAC_ADDR`.
- TX clock alignment and LBERT controls: `TX_CLK_ALIGN_TX_CTL_0` and `TX_LBERT_CTL`.

The Lane2 digital RX surface includes:

- RX power states `RX_PSTATE_P0`, `P0S`, `P1`, and `P2`, with AFE, clock regulator, analog clock, deserializer, CDR, VCO reset/calibration/continuous-calibration, and digital-clock controls.
- RX power-up timing registers for AFE, clock, CDR, VCO calibration, deserializer, and skip controls.
- VCO calibration control, timing, and status registers: `RX_VCO_CAL_CTRL_0` through `_2`, `RX_VCO_CAL_TIME_0` through `_1`, and `RX_VCO_STAT_0` through `_2`.
- RX alignment and test fields such as `RX_ALIGN_XAUI_COMM_MASK`, `RX_LBERT_CTL`, and `RX_LBERT_ERR`.
- CDR/DPLL fields in `RX_CDR_CDR_CTL_0` through `_4`, `RX_CDR_STAT`, `RX_DPLL_FREQ`, and DPLL frequency bounds.
- Adaptation-control fields in `RX_ADPTCTL_ADPT_CFG_0` through `_9`, reset configuration, ATT/VGA/CTLE/DFE tap status, slicer controls, DFE DAC offsets, DAC control selectors, and adaptation CR-bank address/data registers.
- RX statistic/match-counter fields in `RX_STAT_*`, including load values, data masks, match controls, statistic enables, sample counters, statistic counters 0-6, calibration comparator clock controls, delayed data/scope controls, valid-loss clear, and statistic stop.
- MPHY RX low-speed/PWM and term controls.

The Lane2 digital analog-override surface includes:

- TX override outputs for analog clocks, data enable, refgen, VCM hold, MPLL clock enables, reset, serial enable, data rate, div4, RX detect, and override enable.
- TX termination, termination clock, equalization override, DCC DAC override, and alternate TX override outputs.
- RX override outputs for analog control, RX power, VCO, calibration, DAC selection, AFE ATT/VGA, CTLE, scope, slicer, IQ phase/sense, calibration DAC enable, phase-adjust clock, and analog-signal-change enables.
- Analog status fields for TX/RX detect results, loopback/clock-loopback, RX calibration/scope status, TX DCC calibration result, EQ mux, RX AFE/slicer/DAC status, and analog override status.
- MPHY and signal-detect override outputs.

The Lane2 analog register surface includes direct analog TX/RX field definitions:

- TX measurement, power override, alternate bus, ATB controls, DCC DAC/control, termination code/control/clock, and miscellaneous/reserved TX registers.
- RX clock, CDR/deserializer, slicer, power control, squelch, calibration, ATB/regref/measurement/force, and reserved RX registers.

The Lane3 surface begins at `DPCSSYS_CR3_LANE3_DIG_ASIC_LANE_OVRD_IN` and includes:

- Lane3 ASIC lane/TX/RX override input and output definitions, including override enables, power-state inputs, TX rate/width/margins/swing/deemphasis, equalization control, RX detect, PHY status, pipe controls, and ASIC-side lane/TX/RX inputs and outputs.
- Lane3 TX power-control registers analogous to the Lane2 TX P-state, power-up timing, DCC DAC, TX clock-align, and TX LBERT groups.
- Lane3 RX statistic registers analogous to Lane2 `RX_STAT_*`.
- The start of Lane3 digital analog TX override and status definitions: TX override output, TX term/equalization override outputs, and the beginning of `DIG_ANA_STATUS_0`.

## Control Flow

There is no executable control flow in this chunk. The macros influence runtime behavior only when included by AMDGPU code that computes field values for register read/modify/write helpers.

The implied consuming flow is:

1. DPCS 4.2.0 code includes this generated mask header with the matching register offset/address header.
2. Register access macros paste register and field names into `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` symbols.
3. Callers shift field values by the `__SHIFT` constant and mask or update them with the `_MASK` constant.
4. The resulting values are used in MMIO writes, field updates, polls, or status extraction for lane power sequencing, link training, calibration, analog overrides, LBERT testing, RX adaptation, and statistic collection.

Sequencing, locking, polling timeouts, access permissions, and error handling are not represented here. They must be supplied by the surrounding AMDGPU DPCS, PHY, link-training, or display code.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. It defines compile-time constants that describe hardware register bit layout.

The hardware state controlled or observed by consumers includes:

- Lane2 TX/RX power-state and power-up timing state, including analog and digital clock gates, resets, data enables, RX detect, VBOOST, VCM hold timing, and DCC calibration enables.
- Lane2 RX CDR, DPLL, VCO calibration, adaptation, slicer, DFE, CTLE, ATT, VGA, and statistic-counter state.
- Lane2 and Lane3 TX test/diagnostic state such as LBERT controls, DCC DAC selection/acknowledgement, and clock-alignment FIFO bypass/shift settings.
- Lane2 analog override and direct analog state for TX termination, equalization, DCC, RX AFE, RX calibration, signal detect, MPHY, ATB measurement, and status readback.
- Lane3 ASIC lane/TX/RX override state and Lane3 TX power-control/RX-statistic state.

Many fields named `RESERVED_*` are still assigned masks and shifts. Consumers should treat them as generated documentation of occupied bit positions, not as safe configuration API unless hardware documentation says otherwise.

## Dependencies

This header fragment depends only on the C preprocessor and the surrounding include guard, but it is meaningful only with generated DPCS 4.2.0 register offsets and the AMDGPU register helper conventions.

Important external dependencies include:

- The matching DPCS 4.2.0 offset/address header that defines the MMIO addresses for the same `DPCSSYS_CR3_LANE*_*` register names.
- AMDGPU/DC register helper macros that expect the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming convention.
- Display PHY/DPCS/link code that owns sequencing for TX/RX P-state transitions, RX adaptation, VCO/CDR/DPLL calibration, DCC DAC access, LBERT, and statistic collection.
- Hardware register database or ASIC documentation for reset values, read/write permissions, write-one-to-clear behavior, self-clearing bits, and reserved-bit requirements. These details are not encoded by the mask names alone.
- Neighbor lane chunks in the same generated file. Lane2 and Lane3 are repeated hardware instances, and much of the visible surface mirrors earlier or later lane definitions.

## Risks And Invariants

- Exact generated bit layout is the primary invariant. A wrong shift or mask can compile cleanly while causing a write to the wrong hardware field or corrupting an adjacent field.
- Shift/mask pairs must stay synchronized. The macro naming convention is part of the API; token-pasting consumers can fail to compile or silently use the wrong field if names are edited manually.
- This requested range starts in the middle of `DPCSSYS_CR3_LANE2_DIG_TX_PWRCTL_TX_PSTATE_P0S`; only tail masks are visible here, while the associated shifts and earlier masks are outside the chunk.
- This range ends in the middle of `DPCSSYS_CR3_LANE3_DIG_ANA_STATUS_0`; only the initial shifts and first masks for that register are visible here.
- Many register groups are repeated per lane. Copying a Lane2 field name or mask into a Lane3 table, or vice versa, can compile but target the wrong physical lane.
- Status, acknowledgement, reset, override-enable, and self-clearing fields cannot be classified safely from this file alone. Names such as `ACK`, `DONE`, `STATUS`, `RESET`, `CLR`, and `*_OVRD_EN` signal likely access-type constraints that must be confirmed in consuming code or hardware docs.
- High-bit masks are `L`-suffixed integer constants. New consumers should follow the existing AMD register helper patterns to avoid signedness-sensitive arithmetic or truncation.
- Reserved masks appear throughout the chunk. Read-modify-write helpers must preserve reserved fields unless the hardware contract explicitly allows programming them.

## Unresolved Cross-Chunk References

- Lines before 69135 contain the beginning of `DPCSSYS_CR3_LANE2_DIG_TX_PWRCTL_TX_PSTATE_P0S`, including its comment header, shifts, and earlier masks.
- Lines after 71503 contain the remainder of `DPCSSYS_CR3_LANE3_DIG_ANA_STATUS_0`, subsequent Lane3 analog/RX/MPHY/status definitions, and the rest of the generated header.
- Register offsets, base addresses, reset values, and access semantics are outside this `*_sh_mask.h` chunk and must be resolved from the matching offset header, generated register database, and AMDGPU implementation files.
- Runtime control paths for DPCS lane programming are not visible here. Any sequencing described above is inferred from generated field names and common AMD register-header conventions.


### chunk_3b6abaf2644d_0031 lines 71504-73890

# Chunk Research: chunk_3b6abaf2644d_0031

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`
Line range: 71504-73890

## Scope

This chunk is a middle slice of the generated DPCS 4.2.0 shift/mask header. It is data-only C preprocessor content: register-field comments followed by `#define` constants for bit shifts and masks. It contains no functions, structs, enums, inline helpers, executable code, or include-guard boundaries.

The range starts inside the `DPCSSYS_CR3_LANE3_DIG_ANA_STATUS_0` definition: the visible first lines are mask macros for that register, while its comment and shift macros are in the previous chunk. It then covers the tail of CR3 lane3 digital/analog TX controls, a large CR3 raw common block, all visible CR3 rawlane0 PCS/FSM/IRQ/PMA/TX/RX/ATE field definitions, and the beginning of the analogous CR3 rawlane1 block. The chunk ends inside `DPCSSYS_CR3_RAWLANE1_DIG_IRQ_CTL_IRQ_MASK`; the visible shift lines and some mask lines are present, but the register's remaining masks continue after line 73890.

## APIs And Data Defined

- The public API surface is a generated set of `#define` constants named like `DPCSSYS_CR3_<BLOCK>__<FIELD>__SHIFT` and `DPCSSYS_CR3_<BLOCK>__<FIELD>_MASK`.
- Lines 71504-73890 contain 2,113 `#define` directives: 1,055 `__SHIFT` constants and 1,058 `_MASK` constants under 274 visible register-comment markers.
- The macros encode field positions and bit ranges for 16-bit-style DPCS control/status registers. Most masks are bounded by `0x0000FFFFL`, with many reserved fields named `RESERVED_*`; a few fields use wider-looking 32-bit constants only as the C literal type/format.
- Visible prefix groups are:
  - `DPCSSYS_CR3_LANE3_DIG_ANA` and `DPCSSYS_CR3_LANE3_ANA`: lane3 TX analog/DCC/measurement/termination/clock/miscellaneous fields.
  - `DPCSSYS_CR3_RAWCMN_DIG`: raw common MPLL, common control, common calibration, SRAM, always-on common, reference/range/resistance, supply override, RTUNE, and power-gating fields.
  - `DPCSSYS_CR3_RAWLANE0_DIG`: rawlane0 PCS transfer, RX/TX override, equalization, FSM, IRQ, PMA bridge, TX control, RX control, and ATE fields.
  - `DPCSSYS_CR3_RAWLANE1_DIG`: matching rawlane1 PCS/FSM/IRQ definitions through the partial IRQ mask register at the end of the requested range.

Major visible register families include:

- Lane3 analog TX/DCC controls: `DIG_ANA_TX_DCC_DAC_OVRD_OUT`, `DIG_ANA_TX_DCC_DAC_OVRD_OUT_2`, `ANA_TX_DCC_DAC`, `ANA_TX_DCC_CTRL1`, TX power override, clock override, alternate-bus, ATB measurement, termination-code, and miscellaneous fields.
- CR3 raw common controls: MPLLA/MPLLB override inputs, bandwidth and spread-spectrum override fields, common control bits, MPLL state control, TX calibration code, SRAM init, OCLA, super-analog override, PCS/FW ID code fields, and always-on common RTUNE values for lanes 0-7.
- Always-on common override/status fields: SRAM bitline config, common power-gating override input/output, supply override input, VREF statistics, resistance override, ASIC in/out, reference-range override, and miscellaneous common config.
- Rawlane0 PCS transfer fields: TX and RX override inputs/outputs, PCS input/output status, RX adaptation acknowledgement and figure-of-merit fields, TX pre/main/post direction fields, lane number, ATE override inputs, RX EQ delta/IQ overrides, TX/RX termination controls, RX phase-2 calibration, and master MPLL loop fields.
- Rawlane0 FSM/status fields: FSM override control, memory/status monitors, fast RX startup/adapt/calibration shortcuts, continuous calibration/adaptation flags, common-calibration MPLL/RCAL status, register/memory lock bits, TX DCC flags/status, OCLA enables, TX EQ update flag, and RX IQ phase offset.
- Rawlane0 IRQ fields: reset/REQ/rate/P-state/adapt/phase-2/loopback/DCC/TX IRQ status bits, corresponding clear bits, and IRQ-mask fields.
- Rawlane0 PMA/TX/RX control fields: lane/super/PMA override bridges, TX/RX PMA in/out status, lane RTUNE control, MPHY override, TX FSM/clock/DCC status, and RX LOS/data-enable/offcan/adaptation status.
- Rawlane1 repeats the same PCS and FSM field shape as rawlane0 up to the IRQ mask register, indicating per-lane duplicated hardware register layouts.

## Control Flow

There is no runtime control flow in this chunk. The header contributes compile-time constants that are later consumed by AMDGPU/DC register-access code.

The typical consuming flow is:

1. A DPCS 4.2.0 implementation or register table includes `dpcs_4_2_0_sh_mask.h` together with the matching offset/address header.
2. Register programming helpers refer to symbolic field names and expand the generated `__SHIFT` and `_MASK` macros.
3. Callers build field values by shifting input bits by `__SHIFT`, masking with `_MASK`, and writing or read-modify-writing the associated DPCS register address.
4. Status paths read hardware registers and use these masks to extract calibration, lock, adaptation, interrupt, and analog/PMA state.

This chunk therefore affects execution indirectly. Any incorrect shift or mask changes how later code encodes register writes or decodes hardware status, which can change link bring-up, lane calibration, analog override behavior, interrupt handling, or diagnostics.

## State And Data Effects

- The chunk itself has no mutable state and performs no I/O.
- Its constants describe hardware state fields rather than owning state. Consumers use them to manipulate DPCS CR3 lane3, raw common, rawlane0, and rawlane1 registers.
- Visible fields touch several hardware state domains: MPLL and SSC setup, common calibration state, SRAM/common power-gating state, RTUNE values, TX/RX analog overrides, TX DCC calibration, RX adaptation/calibration, PMA/PCS handoff state, lane numbering, ATE/test controls, IRQ status/clear/mask state, and OCLA/debug capture enables.
- The repeated rawlane0/rawlane1 definitions imply per-lane state duplication. Code or generator logic must keep the same field layout while changing only the lane instance in the macro name.
- Reserved masks are part of the generated ABI. Consumers should avoid writing nonzero values to reserved fields unless hardware documentation says otherwise.

## Dependencies

- The matching register-offset header for this generated map supplies the actual register addresses. This chunk only provides bit positions and masks.
- Consumers depend on AMDGPU/DC register helper macros that combine a register address with field shift/mask definitions for read, write, and update operations.
- Token-pasting register-table macros likely depend on exact macro spelling, including the `DPCSSYS_CR3_` prefix, rawlane/lane instance numbers, register name, field name, and `__SHIFT`/`_MASK` suffix convention.
- Hardware semantics come from the DPCS 4.2.0 register specification or generator database, which is not visible in this chunk.
- Neighboring chunks are required for complete register definitions at both boundaries: the beginning of `DPCSSYS_CR3_LANE3_DIG_ANA_STATUS_0` is before this range, and the end of `DPCSSYS_CR3_RAWLANE1_DIG_IRQ_CTL_IRQ_MASK` is after this range.

## Risks And Invariants

- The primary invariant is exact generated-register-map fidelity. A one-bit shift or mask error can silently write the wrong hardware bit.
- Field names are part of the source-level API. Renaming `OVRD`, `PMA`, `PCS`, `FSM`, lane numbers, or IRQ suffixes can break token-pasting users even if numeric values stay unchanged.
- The chunk boundaries are not register-aligned. Local validators must not flag the initial extra masks or the final partial IRQ mask as generator corruption without checking adjacent chunks.
- Rawlane0 and rawlane1 blocks are highly repetitive. Copy/paste or generator mistakes can compile while targeting the wrong lane instance or carrying a field layout that belongs to a different lane.
- IRQ registers have separate status, clear, and mask forms with similar names. Confusing `*_IRQ`, `*_IRQ_CLR`, and `*_IRQ_MSK` fields would change whether code observes, clears, or suppresses events.
- Override-enable and override-value fields appear side by side throughout the analog, PCS, and PMA blocks. Programming a value field without its corresponding override enable, or vice versa, can produce no effect or force unintended hardware behavior.
- Reserved fields dominate many registers. Bulk writes must preserve reserved bits unless the consuming helper deliberately writes a documented reset value.

## Unresolved Cross-Chunk References

- Lines before 71504 contain the comment and shift macros for `DPCSSYS_CR3_LANE3_DIG_ANA_STATUS_0`; this chunk only sees that register's trailing mask lines.
- Lines after 73890 contain the remaining mask definitions for `DPCSSYS_CR3_RAWLANE1_DIG_IRQ_CTL_IRQ_MASK` and likely the rest of rawlane1 IRQ/PMA/TX/RX/ATE definitions.
- The associated offset header is needed to map these field masks to numeric MMIO/register addresses.
- The driver code paths that actually use these macros are outside this chunk, so read/write ordering, lock requirements, polling loops, and reset sequencing cannot be verified here.
- The ASIC generator input or hardware register database is external; this chunk cannot prove whether duplicated field layouts, reserved ranges, and partial-width fields are intentional beyond the generated naming pattern.


### chunk_abac4199e946_0032 lines 73891-76274

# Chunk Research: chunk_abac4199e946_0032

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`, lines 73891-76274.

## Scope

This chunk is a generated AMD DPCS 4.2.0 register shift/mask header fragment for `DPCSSYS_CR3_RAWLANE*` digital lane registers. It begins mid-definition in the `DPCSSYS_CR3_RAWLANE1_DIG_IRQ_CTL_IRQ_MASK` register, continues through the tail of RAWLANE1 interrupt/PMA/TX/RX/PCS definitions, covers a complete RAWLANE2 register-mask sequence from PCS through PMA/TX/RX/PCS, then enters RAWLANE3 and reaches partway through `DPCSSYS_CR3_RAWLANE3_DIG_PMA_XF_MPHY_OVRD_IN`.

The fragment contains only preprocessor metadata: field shift constants and pre-shifted masks. It does not contain executable code, register offsets, reset values, access attributes, or hardware programming sequences.

## APIs and Entry Points

No C functions, structs, enums, or runtime entry points are defined here. The public interface is a set of generated macros following the usual AMD register-header naming pattern:

- `<register>__<field>__SHIFT` gives the bit offset for a hardware field.
- `<register>__<field>_MASK` gives the field mask already positioned in the register word.
- Comment lines such as `//DPCSSYS_CR3_RAWLANE2_DIG_FSM_FAST_FLAGS` delimit register groups, but do not compile into symbols.

The macros are intended to be consumed with the corresponding offset/address header, for example `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h`, where matching `ixDPCSSYS_CR3_RAWLANE*...` register addresses are declared. Driver code elsewhere combines these shift/mask constants with MMIO read-modify-write helpers.

## Control Flow

There is no executable control flow. The ordering mirrors the generated hardware register-map order:

- Lines 73891-74347 finish RAWLANE1 definitions visible in this chunk. This begins inside `DIG_IRQ_CTL_IRQ_MASK`, continues through secondary TX interrupt masks, single-bit interrupt status/clear registers, PMA cross-interface override/status registers, TX/RX control status and OCLA registers, ATE PCS override registers, master MPLL loopback control, and final PCS TX/RX override definitions.
- Lines 74348-75432 cover RAWLANE2 from the PCS cross-interface register set through FSM, IRQ, PMA, TX/RX control, and ATE/PCS definitions. This is the most complete lane sequence in the chunk.
- Lines 75433-76274 cover RAWLANE3 from PCS cross-interface TX/RX registers through FSM and IRQ blocks, then into PMA cross-interface registers. The line range ends before `DPCSSYS_CR3_RAWLANE3_DIG_PMA_XF_MPHY_OVRD_IN` is complete.

The RAWLANE2 and RAWLANE3 sections repeat the same layout pattern: PCS TX/RX interface fields, FSM monitors and fast-state controls, interrupt status/clear/mask fields, PMA handshake/override fields, TX/RX control registers, and ATE/PCS override fields. RAWLANE1 is only partially represented because earlier RAWLANE1 PCS/FSM/IRQ definitions are in the previous chunk.

## State

The state represented by these macros is hardware register state rather than software-owned state.

Interrupt-related state includes RAWLANE1/2/3 RX reset/request/rate/pstate/adaptation interrupts, RX phase-2 calibration interrupts, lane transceiver mode interrupts, RX-to-TX serial loopback interrupts, DCC on-demand interrupts, and TX reset/request interrupts. The `*_IRQ_CLR` groups expose clear bits, and `*_IRQ_MASK` / `*_IRQ_MASK_2` expose mask bits for RX-side and TX-side interrupt sources.

PMA cross-interface state covers lane and supervisor overrides, MPLLA/MPLLB enable and state signals, TX and RX request/reset override values, beacon/async/data-enable override controls, PMA ACK bits, retune request/acknowledge bits, MPHY PWM/termination/asynchronous override controls, and RX adaptation IQ phase-adjust override fields.

TX/RX control state includes TX wait-MPLL-off timing, whether TX P1/P2 states allow RX detection, TX DWORD clock sync, TX DCC continuous calibration status, TX/RX OCLA probe fields, RX fast-startup enable, RX loss-of-signal mask control, RX data-enable override control, and RX off-cancel/adaptation continuous status.

PCS and ATE state includes TX and RX interface override inputs/outputs, PCS input/output visibility, lane-number reporting, RX adaptation ACK and figure-of-merit fields, TX pre/main/post cursor direction fields, reserved PCS words, ATE override enable/value bits, RX equalization delta/IQ override fields, TX/RX termination control overrides, RX phase-2 calibration control, and loopback/AFE/PCS test-facing signals.

FSM state includes override controls, memory address/status monitors, fast-state controls for RX startup/adaptation/AFE/DFE/bypass/reference-level/IQ/power/VCO/common calibration paths, common calibration MPLL/RCAL status, TX DCC flags/status, TX EQ update flags, CR lock indication, and RX IQ phase offset.

## Dependencies

This header fragment depends on external generated and driver conventions:

- Matching register offset macros live outside this file, in the companion DPCS offset header. This chunk only defines field positions.
- Register access helpers in the AMDGPU/DC stack must apply these `*_SHIFT` and `*_MASK` macros when composing or decoding MMIO values. No helper logic is defined in this chunk.
- Correct read/write direction, write-one-to-clear semantics, reserved-bit preservation, and sequencing are defined by hardware documentation and driver code outside this fragment.
- The lane structure is cross-chunk. RAWLANE1 starts earlier than this range, and RAWLANE3 continues after this range.
- The macro namespace is global C preprocessor state. Including this header exposes many thousands of symbols with no type checking or scoping.

## Risks and Edge Cases

- The line range begins inside `DPCSSYS_CR3_RAWLANE1_DIG_IRQ_CTL_IRQ_MASK`. The `RX_REQ_IRQ_MSK` and `RX_RATE_IRQ_MSK` shift macros and the register comment are just before the chunk; a consumer looking only at this slice sees their masks but not all matching shifts.
- The line range ends inside `DPCSSYS_CR3_RAWLANE3_DIG_PMA_XF_MPHY_OVRD_IN`. The last visible fields include `RX_PMA_TERM_CTL_R` and `RX_PMA_TERM_CTL_OVRD_EN`, but remaining shifts/masks for that register continue outside the chunk.
- Many registers have paired value/enable fields, for example `*_OVRD_VAL` and `*_OVRD_EN`. Setting a value bit without the matching enable bit, or enabling an override without preserving unrelated fields, can produce no effect or unintended hardware control.
- Interrupt clear registers are represented as ordinary one-bit masks; this header does not encode whether those fields are write-one-to-clear or have other side effects.
- Reserved masks are present throughout the generated output. Software should not infer that reserved bits are safe to write simply because masks are named.
- Some fields span multiple bits with nontrivial placement, such as `RX_PMA_TERM_CTL_R_MASK 0x000000C0L`, RX adaptation maps, FSM status fields, and PCS ATE vectors. Code that assumes all fields are single-bit flags would mis-handle these values.
- RAWLANE2 and RAWLANE3 are highly repetitive. Manual edits or generated drift between lanes would be hard to spot unless compared mechanically against adjacent lane blocks and the offset header.
- The macros use `L`-suffixed constants and do not provide width types. Consumers must use types wide enough for the masks and avoid signedness surprises in generic bit-manipulation code.

## Unresolved Cross-Chunk References

- The preceding chunk is needed for the start of RAWLANE1, including earlier PCS/FSM interrupt groups and the beginning of `DPCSSYS_CR3_RAWLANE1_DIG_IRQ_CTL_IRQ_MASK`.
- The following chunk is needed for the remainder of `DPCSSYS_CR3_RAWLANE3_DIG_PMA_XF_MPHY_OVRD_IN`, subsequent RAWLANE3 PMA/TX/RX/PCS definitions, and any later CR3 lane/register blocks.
- The corresponding offset declarations for `ixDPCSSYS_CR3_RAWLANE1/2/3_*` are outside this chunk in the generated DPCS offset header.
- Driver call sites that use these masks are outside the range, so the actual programming order for reset, calibration, adaptation, loopback, DCC, interrupt handling, and PMA/PCS override flows is not visible here.
- Hardware access policy for reserved fields, status-only registers, and clear-on-write interrupt bits must be resolved from hardware documentation or adjacent driver code rather than this generated mask header alone.


### chunk_5a28e04c8005_0033 lines 76275-78716

# Chunk Research: chunk_5a28e04c8005_0033

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`  
Line range: 76275-78716

## Scope

This chunk is a generated AMD DPCS 4.2.0 shift/mask header segment. It contains C preprocessor constants only: no functions, structs, enums, runtime branches, or executable statements. The exported API is the generated `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` macro namespace used by AMDGPU/DC register-access code to pack and unpack hardware register fields.

The range contains 2,073 visible `#define` lines: 1,034 `__SHIFT` constants and 1,039 `_MASK` constants. The mismatch is caused by the chunk starting in the mask half of an already-open register, `DPCSSYS_CR3_RAWLANE3_DIG_PMA_XF_MPHY_OVRD_IN`. By prefix, the visible macro definitions are distributed as 221 `RAWLANE3`, 444 each for `RAWAONLANE0`, `RAWAONLANE1`, `RAWAONLANE2`, and `RAWAONLANE3`, and 76 for the beginning of `RAWAONLANEX`.

## APIs And Register Field Constants

The first visible lines finish `DPCSSYS_CR3_RAWLANE3_DIG_PMA_XF_MPHY_OVRD_IN`, exposing masks for RX PMA PWM clock and termination-control override fields. The remainder of the `RAWLANE3` section covers:

- PMA/MPHY overrides: PWM enable, PWM clock select, async enable, and RX IQ phase-adjust override output.
- TX control fields: TX FSM wait and RX-detect permission in P2/P1/P0S/P0, TX clock enable/select and async beacon wait, DCC continuous-status enable, OCLA FSM enable, and UPCS OCLA data/clock enables.
- RX control fields: RX control FSM enable, rate-change-in-P1, LOS mask count, RX data-enable override count, internal reference tracking count, OFFCAN/adaptation continuous-status enables, and RX UPCS OCLA data/clock enables.
- PCS ATE and override fields: RX ATE rate/width/pstate/LPD and RX-to-TX parallel loopback overrides; TX ATE pstate/LPD/width/rate/MPLL/async overrides; DETRX, VBOOST, IBOOST, beacon, TX-to-RX serial loopback, and async-data overrides; master MPLL loop controls; RX adaptation/eye monitor/AFE overrides; RX VBOOST/IBOOST request overrides; RX PMA reserved override values; TX PCIe calibration request and TX state overrides.

The `RAWAONLANE0` through `RAWAONLANE3` sections repeat the same always-on raw-lane digital field layout for four concrete lanes. Each lane exposes analog, adaptation, calibration, and status surfaces:

- AFE/CTLE/DFE offset registers: ATT and CTLE IDAC offsets; DFE summer, phase, data high/low, bypass, and error VDAC offsets; even/odd reference levels; linear and mapped phase-adjust values; and IQ phase adjustment.
- RX adaptation readbacks: IQ, ATT, VGA, CTLE boost/pole, DFE taps 1 through 5, adaptation FOM, adaptation done, and generic adaptation-control words `ADPT_CTL_0` through `ADPT_CTL_7`.
- Lane and PLL status/control: MPLLA/MPLLB coarse tune, init power-up done including PH2 power-up done, lane common-calibration MPLL and RCAL init/done flags, MPLLA/MPLLB disable bits, and MPLL bandgap timing/delay controls.
- Fast-path control flags: `FAST_FLAGS` for startup, adaptation, AFE/DFE/bypass/reference/IQ calibration, supervisor, TX common mode, RX detect, RX power-up, RX VCO wait, and RX VCO calibration; `FAST_FLAGS_2` for continuous calibration/adaptation, TX/RX DCC, VPHUD/VREF, RTUNE skip, and RX signal-detect calibration.
- TX/RX and signal-detect controls: TX/RX disable overrides, RX LOS mask count, signal-detect filter/isolation controls, RX PMA squelch/vref/termination/signal-detect override outputs, signal-detect calibration thresholds and HF/LF code values, signal-detect output overrides/inputs, and RX signal-detect filter-counter configuration.
- Calibration and DCC storage: VREFGEN enable, IOFF/ICONST/VREFGEN calibration codes, RX DCC ICM/IDF/QCM/QDF code pairs for banks 0 and 1, TX DCC bank address/data, TX DCC continuous enable, and TX DCC config.
- Firmware and lane mode fields: firmware memory/adaptation/calibration config words, lane transceiver mode override/input fields, stats bits for RX VREFGEN master and RX PMA squelch output, slicer even/odd controls, and TX/RX DCC config words.

The final section starts the generic `RAWAONLANEX` lane-template namespace. Within this chunk it covers only the early portion of that template: AFE/CTLE IDAC offsets, RX adaptation IQ/FOM, DFE summer/phase/reference/phase-adjust/data/bypass/error offsets, and stops at the complete `DPCSSYS_CR3_RAWAONLANEX_DIG_DFE_ERROR_ODD_VDAC_OFST` register. The next `RAWAONLANEX` register, `RX_IQ_PHASE_ADJUST`, begins after the requested range.

## Control Flow

There is no runtime control flow. The effective flow is declarative and generated:

1. A comment names a register block.
2. One or more `__SHIFT` macros assign bit positions for the register's fields.
3. Matching `_MASK` macros define the unshifted bit masks for those fields.
4. The pattern repeats across lane instances and across lane-template aliases.

External driver code supplies all actual control flow: it includes this header, selects the matching register address from the paired offset header, reads or writes a register through AMDGPU access helpers, and uses these constants to isolate or compose fields.

## State

This header does not allocate or mutate software state. It encodes compile-time knowledge about hardware state layout:

- `RAWLANE3` macros describe CR3 raw lane 3 PCS/PMA/TX/RX control and test/override fields.
- `RAWAONLANE0` through `RAWAONLANE3` describe four concrete always-on raw-lane digital instances with identical field schemas.
- `RAWAONLANEX` describes a generic or indexed lane-X always-on raw-lane view, separate from the concrete lane-numbered symbols.
- Most registers are 16-bit field maps with reserved high bits represented explicitly by `RESERVED_*` shift/mask constants.
- Full-register or byte-sized data fields use simple `data`, `DATA`, `VAL`, or `ADDR` fields, commonly masked as `0x000000FFL`, `0x0000FFFFL`, or lane-specific narrower values.

The hardware state represented by these fields is low-level PHY/display-link state: PMA/PCS overrides, RX adaptation results, DFE and analog calibration codes, signal-detect thresholds, DCC calibration banks, firmware configuration words, PLL/common-calibration status, and lane enable/disable overrides.

## Dependencies

This chunk depends structurally on the rest of `dpcs_4_2_0_sh_mask.h` for the include guard, generated file context, and adjacent register groups. The first visible register starts before line 76275, so the heading and shift definitions for `DPCSSYS_CR3_RAWLANE3_DIG_PMA_XF_MPHY_OVRD_IN` are in the previous chunk.

The matching address/index API is in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h`. Cross-checks show corresponding offset macros such as `ixDPCSSYS_CR3_RAWLANE3_DIG_PMA_XF_MPHY_OVRD_IN` at `0x336a`, `ixDPCSSYS_CR3_RAWAONLANE0_DIG_AFE_ATT_IDAC_OFST` at `0x4000`, and `ixDPCSSYS_CR3_RAWAONLANEX_DIG_AFE_ATT_IDAC_OFST` at `0x7000`.

Runtime consumers are outside this chunk in AMDGPU display/PHY code. Those consumers provide register I/O helpers, hardware sequencing, locking, lane selection, and any abstraction that token-pastes or tables these generated macro names. The masks and shifts alone do not describe access permissions, reset values, side effects, or legal programming order.

## Risks And Edge Cases

- Boundary incompleteness at the start: lines 76275-76279 are only the final masks for `DPCSSYS_CR3_RAWLANE3_DIG_PMA_XF_MPHY_OVRD_IN`; its comment and all shift macros are before this chunk.
- Repetition across `RAWAONLANE0` through `RAWAONLANE3` is intentional. Mixing a mask from one lane prefix with an offset from another lane prefix will compile but target the wrong hardware lane.
- `RAWAONLANEX` is not a duplicate of a numbered lane. It is a separate generic/indexed lane namespace in the offset map; substituting it for `RAWAONLANE0-3` can select a different register aperture.
- Many fields directly control PHY calibration and override behavior. Incorrect values in DFE offsets, RX adaptation taps, signal-detect thresholds, DCC codes, MPLL disable bits, or TX/RX disable overrides can affect link training and stability without producing obvious compile-time or software-level errors.
- Reserved fields are explicitly named and masked. Register writes should preserve reserved bits according to the caller's read/modify/write discipline rather than assuming zero is always harmless.
- Several fields use generic names such as `data`, `VAL`, `ADDR`, `ENABLE`, or `EN`. These are only meaningful when paired with the full register prefix; any generated abstraction must retain the complete register namespace.
- Numeric masks are dense and visually repetitive. Manual edits or copy/paste repairs are high risk because wrong masks often remain syntactically valid and may only fail on specific link modes or lane instances.

## Unresolved Cross-Chunk References

- Lines before 76275 contain the start of `DPCSSYS_CR3_RAWLANE3_DIG_PMA_XF_MPHY_OVRD_IN`, including the register comment and shift definitions for PWM word clock, PWM data, PWM clock, termination control, and reserved bits.
- Earlier chunks contain the preceding `RAWLANE3` PCS/PMA definitions and the broader CR3 raw-lane context before the PMA MPHY override group.
- Lines after 78716 continue the `RAWAONLANEX` lane-template sequence with `DPCSSYS_CR3_RAWAONLANEX_DIG_RX_IQ_PHASE_ADJUST`, MPLL coarse tune, power-up/adaptation/fast-flag/control/status/signal-detect/DCC/firmware/lane-mode fields.
- The paired `dpcs_4_2_0_offset.h` header must be researched with this chunk to map every field group to its actual register index.
- Actual use sites, register helper macros, sequencing constraints, and hardware reset/access semantics are outside this generated header.


### chunk_d55177dfe7a0_0034 lines 78717-81093

# Chunk Research: chunk_d55177dfe7a0_0034

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`
Line range: 78717-81093

## Scope

This chunk is a data-only slice of the generated DPCS 4.2.0 shift/mask header. It defines C preprocessor bitfield constants for `DPCSSYS_CR3` registers, covering the end of the raw always-on lane-X digital region, most of the supervisor/PLL/analog support region, and the beginning of the lane-X ASIC and TX power-control region.

The chunk contains 2,133 `#define` lines grouped under 244 register comment headers. There are no functions, structs, enums, typedefs, includes, conditionals, or executable statements in this range.

The range starts cleanly at `DPCSSYS_CR3_RAWAONLANEX_DIG_RX_IQ_PHASE_ADJUST`. It ends inside `DPCSSYS_CR3_LANEX_DIG_TX_PWRCTL_TX_PWRUP_TIME_5`: only that register's shift macros are visible here, while its masks continue after line 81093.

## APIs And Data Defined

The public API surface is the generated macro contract used by AMDGPU display/DPCS register access code:

- `DPCSSYS_CR3_*__<FIELD>__SHIFT` gives a field's least significant bit position.
- `DPCSSYS_CR3_*__<FIELD>_MASK` gives the already-shifted field mask.
- Register comment lines, for example `//DPCSSYS_CR3_SUPX_DIG_MPLLA_OVRD_IN_0`, delimit related field macros but do not define symbols.
- Most layouts are 16-bit register shapes with masks ending in `L`; reserved fields are explicitly named, such as `RESERVED_15_8`, `RESERVED_15_2`, or `RESERVED_15_15`.

Major register families visible in this chunk:

- `DPCSSYS_CR3_RAWAONLANEX_DIG_*`: lane-X raw always-on digital fields for RX phase and PLL coarse tune, initial power-up status, RX adaptation values, fast calibration flags, signal-detect control/status, DCC calibration codes, firmware/adaptation/calibration configuration, and lane transceiver mode overrides.
- `DPCSSYS_CR3_SUPX_DIG_*`: supervisor digital fields for ID code, reference clock and MPLLA/MPLLB clock overrides, MPLLA/MPLLB override inputs, spread-spectrum parameters, charge-pump controls, ASIC inputs, bandgap/RTUNE controls, MPLL power-control status/timers/calibration, SSC spread type, and analog override outputs.
- `DPCSSYS_CR3_SUPX_ANA_*`: supervisor analog fields for prescaler, RTUNE, bandgap, switch power measurement, and MPLLA/MPLLB analog control/ATB/reserved registers.
- `DPCSSYS_CR3_LANEX_DIG_ASIC_*`: ASIC-facing lane/TX/RX override inputs and outputs, lane ASIC inputs, TX/RX ASIC input/status registers, RX EQ and CDR VCO inputs, and OCLA enable fields.
- `DPCSSYS_CR3_LANEX_DIG_TX_PWRCTL_*`: TX power-state controls for `P0`, `P0S`, `P1`, and `P2`, plus TX power-up timing registers `TX_PWRUP_TIME_0` through the shift half of `TX_PWRUP_TIME_5`.

Representative field patterns include single low-byte `data` fields with upper reserved bits, packed enable/value override pairs, two 8-bit timing or calibration fields in one register, full-width 16-bit values, and multi-bit state fields for lane mode, P-state, rate, width, PLL dividers, fractional-N configuration, RTUNE codes, and calibration counters.

## Control Flow

There is no runtime control flow in this chunk. Ordering follows the generated hardware register-map order.

The indirect consuming flow is:

1. Driver code includes this header with the matching DPCS 4.2.0 offset/header definitions.
2. Register helpers choose a register address from the offset definitions.
3. Field helper macros or token-pasting register accessors use the `__SHIFT` and `_MASK` symbols from this file to encode writes or decode reads.
4. The resulting MMIO operations program or inspect RX/TX calibration, PLL, signal-detect, lane override, ASIC interface, RTUNE, bandgap, and TX power-control hardware.

This chunk can affect runtime behavior only through compile-time constants. If a mask or shift is wrong, the actual read-modify-write logic elsewhere may touch the wrong hardware bits even though no executable code exists here.

## State And Data Effects

The chunk owns no mutable software state and performs no reads or writes. It describes hardware state fields that other code may access.

Hardware state represented by the macros includes:

- RX lane state: IQ phase adjustment, adaptation ATT/VGA/CTLE/DFE tap values, adaptation completion, fast RX calibration/adaptation flags, slicer control, common calibration status, LOS/signal-detect filtering, RX DCC calibration code banks, RX VREF generation, and lane transceiver mode.
- TX and lane state: TX DCC bank address/data/control, TX/RX override values, TX and RX ASIC bridge inputs/outputs, TX power states, TX reset/clock/data/serial enable timing, lane loopback, lane master/shift controls, and OCLA capture enables.
- PLL and supervisor state: MPLLA/MPLLB enable/divider/SSC/fractional-N/charge-pump settings, PLL power-control status and timers, analog DAC outputs, bandgap controls/status, reference clock and HDMI/div clock overrides, prescaler, RTUNE set/stat/calibration values, and analog PMIX override outputs.
- Firmware/configuration state: raw lane firmware memory/adaptation/calibration configuration fields and multiple override-input/override-output mirrors.

Repeated A/B structures are semantically important. MPLLA and MPLLB registers often have matching layouts but distinct prefixes and independent state. Similarly, override value bits are commonly paired with adjacent override-enable bits; consumers must set both correctly for the hardware override path to take effect.

## Dependencies

- The numeric values depend on the external ASIC register specification or generator that produced `dpcs_4_2_0_sh_mask.h`; the generator metadata is not visible in this chunk.
- Consumers need the matching DPCS 4.2.0 register offset definitions to map these field constants to actual MMIO addresses.
- AMDGPU/DC register helper code elsewhere supplies the include path, token-pasting conventions, read/write helpers, and read-modify-write behavior.
- The meaning of field names depends on hardware concepts defined outside this file: DPCS CR3, raw always-on lane-X, SUPX, LANEX, MPLLA/MPLLB, DCC, RTUNE, PMIX, bandgap, SSC, CDR, signal detect, RX EQ, and TX power states.
- Neighbor chunks are needed for field groups immediately before and after this range, and for confirming how repeated lane/supervisor regions relate to CR0/CR1/CR2/CR3 or other instances.

## Risks And Invariants

- Macro names are a compile-time API. Token-pasting call sites can fail to compile if any register or field suffix changes, even if the numeric bit layout is unchanged.
- Shift/mask pairs must remain consistent with each other and with the hardware manual. This generated header has no local validation.
- Reserved masks are still meaningful. Read-modify-write users must not infer that reserved fields are safe to write merely because named masks exist.
- Many registers pack value bits beside enable bits. Off-by-one shifts can silently convert a value update into an override enable, disable, reset, calibration force, or reserved-bit write.
- Repeated MPLLA/MPLLB and input/output mirror layouts are easy to copy incorrectly. The same mask value under a different prefix does not necessarily control the same hardware path.
- The chunk ends mid-register. Any completeness or balance check must account for `DPCSSYS_CR3_LANEX_DIG_TX_PWRCTL_TX_PWRUP_TIME_5` masks being outside this requested range.
- Because this is generated low-level hardware data, manual edits risk diverging from the ASIC database and making future generated diffs noisy or misleading.

## Unresolved Cross-Chunk References

- Lines before 78717 contain the preceding raw always-on lane-X DFE VDAC offset registers. This chunk begins with the next complete register, so no opening register block is missing here.
- Lines after 81093 contain the masks for `DPCSSYS_CR3_LANEX_DIG_TX_PWRCTL_TX_PWRUP_TIME_5`, specifically the masks for `TX_RXDET_TIME`, `FAST_TX_RXDET`, `TX_RESET_TIME`, `TX_SERIAL_EN_TIME`, and `RESERVED_15_15`.
- Later chunks are needed for the rest of the `LANEX_DIG_TX_PWRCTL` group, including DCC CR bank address/data, DAC controls, DAC selection/ack, and any subsequent TX power-control fields.
- Offset macros and call sites are outside this chunk, so this report cannot determine absolute register addresses, access permissions, reset values, legal enum values, or whether any field is read-only, write-only, latched, write-one-to-clear, or protected by sequencing constraints.
- Hardware sequencing for PLL power-up, RX/TX calibration, signal-detect filtering, RTUNE, and TX P-state transitions is not represented in this header and must be recovered from driver code or the register specification.


### chunk_9690004a93ec_0035 lines 81094-83476

# Chunk Research: chunk_9690004a93ec_0035

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`  
Line range: 81094-83476

## Scope

This chunk is a generated AMD DPCS 4.2.0 shift/mask header slice for `DPCSSYS_CR3` lane and raw-lane register fields. It contains preprocessor constants only; there are no C functions, types, allocations, loops, branches, or direct MMIO operations in this line range.

The slice starts mid-register at the mask half of `DPCSSYS_CR3_LANEX_DIG_TX_PWRCTL_TX_PWRUP_TIME_5` and ends mid-register while defining shift fields for `DPCSSYS_CR3_RAWLANEX_DIG_PMA_XF_RX_OVRD_OUT`. Within those boundaries it exports 2,121 `#define` constants across 263 visible register names.

## APIs and Exported Constants

The API surface is the generated register-field macro contract:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset for encoding or decoding a field.
- `<REGISTER>__<FIELD>_MASK`: bit mask for isolating a field.

The values are hardware ABI constants for register-helper macros such as `FD(...)`, `REG_SET`, `REG_UPDATE`, `REG_GET`, and related AMD display helpers. They do not define callable software APIs, but they are included by display resource code and paired with address constants from `dpcs_4_2_0_offset.h`.

Major exported register groups in this chunk:

- TX lane power/DCC/clock/test fields: tail masks for `TX_PWRUP_TIME_5`, DCC CR bank address/data, DCC DAC control/range/selection/ack/address, TX clock alignment FIFO/2UI shift controls, and TX LBERT mode/error-injection pattern controls.
- RX lane power and timing fields: `RX_PSTATE_P0`, `P0S`, `P1`, `P2` analog/digital enable bits, RX AFE/VREG/clock/fast-start timing, and RX reset/CDR/deserializer/VCO calibration enable/reset state fields.
- RX VCO calibration and CDR/DPLL fields: VCO calibration control, time, status, CDR control/status, DPLL frequency, and DPLL frequency bounds.
- RX adaptation fields: adaptation configuration registers `ADPT_CFG_0` through `ADPT_CFG_9`, reset/control, ATT/VGA/CTLE/DFE tap status, data/error slicer offsets, DAC selector controls, and adaptation CR bank address/data.
- RX statistic/match fields: load/mask/match control, statistic control, sample count, statistic counters `STAT_CNT_0` through `STAT_CNT_6`, calibration comparison clock control, extended match/control registers, and statistic stop.
- MPHY RX low-speed fields: PWM control, low-speed termination, and analog PWM clock-stable count.
- Digital analog override/status fields under `DPCSSYS_CR3_LANEX_DIG_ANA_*`: TX override, TX termination code override, TX equalization override, RX control/power/VCO overrides, RX calibration/DAC/AFE/scope/slicer/phase controls, analog status, RX termination overrides, MPHY overrides, signal-detect overrides, and TX DCC DAC overrides.
- Analog lane fields under `DPCSSYS_CR3_LANEX_ANA_*`: TX override measurement, TX power override, alternate bus/ATB controls, TX DCC DAC/control, TX termination/misc/reserved fields, RX clock/CDR/deserializer/slicer/power/squelch/calibration/ATB/force/reserved fields.
- Raw memory single-field descriptors: `DPCSSYS_CR3_RAWMEM_DIG_ROM_CMN0_B0_R0` and `RAM_CMN0_B0_R0`.
- Raw PCS cross-fabric fields under `DPCSSYS_CR3_RAWLANEX_DIG_PCS_XF_*`: TX/RX override-in and override-out controls, PCS input/output status, RX adaptation ack/FOM, transmitter pre/main/post direction controls, lane number, reserved registers, ATE override, RX EQ delta IQ override, TX/RX termination controls, RX EQ overrides, and RX phase-2 calibration.
- Raw FSM fields: FSM override control, memory address/status monitors, fast RX startup/adaptation/AFE/DFE/bypass/reference/IQ/power/VCO/continuous calibration flags, fast TX common-mode/RX-detect flags, common calibration MPLL/RCAL status, CR lock, TX DCC flags/status, OCLA, TX EQ update flag, and RX IQ phase offset.
- Raw IRQ control fields: reset-return request, RX reset/request/rate/pstate/adaptation IRQ status and clear bits, interrupt mask registers, lane mode IRQ, phase-2 calibration IRQs, loopback IRQ, DCC on-demand IRQ, and TX reset/request IRQ status and clear bits.
- Raw PMA cross-fabric fields at the end: lane MPLL override input/output, supervisor MPLL state override/input, TX override output, TX PMA ack input, and the first six shift fields of RX override output.

## Control Flow

There is no executable control flow in this chunk. Runtime control flow is indirect:

1. A DC resource or link module includes `dpcs_4_2_0_offset.h` and `dpcs_4_2_0_sh_mask.h`.
2. Register helper macros combine an address macro, a `__SHIFT`, and a `_MASK` to build read/modify/write or polling operations.
3. Hardware state changes occur in the DPCS block when callers program TX/RX power sequencing, calibration, adaptation, PCS/PMA overrides, IRQ masks/clears, or status probes.

In this repository, `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c` includes both the DPCS 4.2.0 offset and shift/mask headers. The exact symbols in this chunk are otherwise mostly referenced by generated headers and cross-generation copies rather than direct C call sites visible in this slice-level search.

## State

This chunk describes hardware register state, not software-owned state.

Key state represented by the exported fields:

- TX state: RX-detect timing, TX reset and serial-enable timing, DCC DAC bank/data/control/ack state, clock alignment settings, FIFO bypass, and TX LBERT test pattern state.
- RX power state: analog AFE, clock regulator, clock, deserializer, CDR, VCO frequency/calibration reset, continuous calibration, and digital clock enables for P0/P0S/P1/P2.
- RX calibration state: VCO calibration requests, reset/enable controls, timers, calibration done/fail/status fields, CDR lock/status, DPLL frequency value, and frequency bounds.
- Adaptation state: adaptation mode/configuration, reset, attenuation/VGA/CTLE/DFE tap results, even/odd DAC offsets, slicer levels, and adaptation DAC selector latches.
- Statistics state: match masks, match controls, statistic counters, sample counters, stop conditions, and calibration comparison clock controls.
- Analog and test state: override enable/value pairs for many TX/RX analog controls, termination codes, equalization taps, signal detect, VCO/power/calibration controls, alternate test bus selections, and analog status readbacks.
- PCS/PMA interface state: cross-fabric override enables/values, PCS input/output handshake/status, lane number, RX adaptation feedback, phase-2 calibration, TX/RX PMA request/reset/data/loopback override paths, and PMA ack inputs.
- FSM and IRQ state: fast-sequence flags, calibration and DCC status, CR lock, OCLA, TX EQ update, common calibration status, individual IRQ latches, clear bits, and mask bits.

Many registers are 16-bit field maps, with masks commonly ending at `0x0000FFFFL` or reserved high-bit masks such as `0x0000FFFEL`. Consumers need to preserve reserved bits unless the hardware specification explicitly requires writing them.

## Dependencies

Primary dependencies visible from this chunk:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h` supplies the corresponding register addresses, including `ixDPCSSYS_CR3_LANEX_DIG_RX_PWRCTL_RX_PSTATE_P0`, `ixDPCSSYS_CR3_RAWLANEX_DIG_IRQ_CTL_IRQ_MASK`, and `ixDPCSSYS_CR3_RAWLANEX_DIG_PMA_XF_TX_OVRD_OUT`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c` includes the DPCS 4.2.0 offset and shift/mask headers, making these constants available to the DC resource build.
- AMD display `reg_helper.h` conventions and local register-table macros use `__SHIFT`/`_MASK` pairs through `FD(...)`, `REG_*`, and similar helpers.
- Parallel generated headers for `dpcs_4_2_2`, `dpcs_4_2_3`, and `dcn_4_1_0` contain near-identical DPCSSYS CR3 field layouts. Those files are useful for drift checks but are not runtime dependencies of this specific header.

## Risks

- These macros are hardware ABI data. A wrong shift or mask can silently target the wrong bit, causing link training, PHY power sequencing, calibration, IRQ, or test-mode failures.
- The chunk begins and ends inside register definitions. Automated consumers of chunk reports must merge boundary context to avoid treating `TX_PWRUP_TIME_5` or `PMA_XF_RX_OVRD_OUT` as complete from this slice alone.
- Many fields are override enable/value pairs. Swapping enable and value masks can force unintended PHY behavior, especially for reset, request, loopback, data-enable, MPLL, VCO, or signal-detect paths.
- IRQ status and clear fields have similar names but different side effects. Using a clear mask while reading status, or writing a status bit as if it were a mask bit, can lose or wedge interrupt state.
- Power and calibration fields sequence analog hardware. Incorrect RX P-state, VCO calibration, CDR, DPLL, DCC, or PMA override masks can produce timing-sensitive failures that are difficult to debug from software logs.
- Reserved fields are explicitly exposed. Generic bit writes that do not mask values correctly may alter reserved hardware state.
- The header is highly repetitive across lanes and ASIC revisions. Copy-generation drift is plausible, and compile-time type checks will not catch semantically wrong bit assignments.

## Unresolved Cross-Chunk References

- Lines 81094-81098 contain only the `_MASK` half of `DPCSSYS_CR3_LANEX_DIG_TX_PWRCTL_TX_PWRUP_TIME_5`; its comment and `__SHIFT` definitions are in the previous chunk.
- Lines 83470-83476 contain only the first shift definitions for `DPCSSYS_CR3_RAWLANEX_DIG_PMA_XF_RX_OVRD_OUT`; remaining shift fields and all masks for this register continue in the next chunk.
- Address-block comments for the broader `dpcssys_dpcssys_cr3_dispdec`, lane, raw memory, raw PCS, raw FSM, IRQ, and PMA sections are outside or earlier than parts of this range. The offset header is required to pair these fields with actual register addresses.
- Runtime code deciding when to program DPCS CR3 lane fields is not visible in this chunk. The merged per-file or cross-file research should inspect the DC link/resource paths that include `dpcs_4_2_0_sh_mask.h`.
- Register definitions for other DPCS instances (`CR0`, `CR1`, `CR2`, `CR4`, etc.) are outside this slice; this report only covers the `CR3` portion visible in the requested range.


### chunk_160c2984f738_0036 lines 83477-85850

# Chunk Research: chunk_160c2984f738_0036

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`  
Line range: 83477-85850

## Scope And Shape

This chunk is a generated AMD DPCS 4.2.0 register shift/mask header slice. It contains preprocessor constants only: approximately 2,137 `#define` entries and 235 register-heading comments. There are no functions, structs, enums, include directives, or executable statements in this range.

The chunk begins in the middle of `DPCSSYS_CR3_RAWLANEX_DIG_PMA_XF_RX_OVRD_OUT` and later crosses into a new commented address block at line 83763, `dpcssys_cr4_rdpcstxcrind`. From there it defines CR4 supervisor, analog, lane0 ASIC, TX power-control, RX statistic, and lane0 analog TX masks. The last line starts `DPCSSYS_CR4_LANE0_DIG_ANA_TX_OVRD_OUT_2`, so that register's remaining fields continue in the next chunk.

## APIs And Exports

The public surface is a macro API for register field packing/extraction. For each register field, the header exports a pair:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

These constants are expected to be consumed by DRM/AMD register helpers that combine a register value with a field mask and shift. The `L` suffix on masks keeps these as long integer constants in C preprocessor expressions.

Visible exported macro families include:

- CR3 raw lane/X PCS/PMA field definitions for RX PMA acknowledgements, lane rtune request/acknowledge, MPHY PWM/term overrides, TX/RX FSM control, TX/RX OCLA, PCS ATE RX/TX override inputs, master MPLL loopback, and PCS RX/TX override fields.
- CR4 supervisor digital definitions under `DPCSSYS_CR4_SUP_DIG_*`, including IDCODE fields, reference-clock overrides, MPLLA/MPLLB divider and HDMI clock overrides, MPLL override inputs, SSC peak/stepsize registers, CP/GS controls, supervisor override in/out, prescaler/lvl controls, ASIC input status mirrors, MPLL power-control status/timers/calibration, clock/reset power-up timing, rtune configuration/statistics, and analog override/status bridges.
- CR4 supervisor analog definitions under `DPCSSYS_CR4_SUP_ANA_*`, including prescaler, rtune, bandgap, MPLLA/MPLLB miscellaneous/override/ATB/control/reserved fields.
- CR4 lane0 digital ASIC definitions under `DPCSSYS_CR4_LANE0_DIG_ASIC_*`, including lane-level, TX/RX override in/out, and ASIC in/out status fields.
- CR4 lane0 TX power/control definitions under `DPCSSYS_CR4_LANE0_DIG_TX_PWRCTL_*`, including P-state encodings for P0/P0S/P1/P2, power-up timers, and DCC DAC bank/address/control/range/selection/ack fields.
- CR4 lane0 RX statistic definitions under `DPCSSYS_CR4_LANE0_DIG_RX_STAT_*`, including pattern/mask match controls, sample/stat counters, statistic control bits, and stop control.
- CR4 lane0 analog TX definitions under `DPCSSYS_CR4_LANE0_DIG_ANA_*`, including TX analog override, termination-code override, EQ override, analog status, DCC DAC override, and the beginning of TX override out 2.

## Control Flow

There is no runtime control flow. Ordering is still semantically important because generated register headers normally follow hardware register order and are paired with sibling address headers. The control-like relationships visible in the names are hardware state-machine and calibration controls rather than C logic:

- TX/RX FSM macros expose policy bits for allowing RX detect in P2/P1/P0S/P0 and enabling RX control FSM behavior.
- MPLLA/MPLLB power-control macros expose override, status, lock, timer, calibration, and DAC fields that driver code may poll or program in a required hardware sequence.
- RTUNE macros expose request, acknowledge, code, count, and status fields. Correct use likely requires coordination between request bits and acknowledge/status fields.
- DCC and analog TX macros expose selection, load, acknowledgement, calibration range/control, and override-enable fields. These are likely used by low-level link bring-up, calibration, or diagnostics code.

## State Modeled By The Chunk

The chunk models hardware register state, not software-owned state. Major state categories visible here are:

- Override state: many fields are paired as value plus `_OVRD_EN` or `_OVRD_EN_MASK`, indicating software can force hardware signals such as clocks, resets, data enables, PWM signals, P-state, LPD, MPLL state, RTUNE controls, and analog controls.
- Status/acknowledge state: fields such as `ACK`, `RTUNE_ACK`, MPLL power-control status bits, DCC DAC acknowledgements, RX detect results, calibration results, and RX stat counters expose hardware feedback.
- Timing/count state: power-up times, stable timers, lock timers, wait counts, sample counts, mask counts, calibration counters, and prescaler/divider settings appear throughout the CR4 supervisor and lane0 sections.
- Analog tuning state: bandgap, MPLL control, spread-spectrum clocking, charge-pump/GS, EQ pre/post/leg-pull, termination code, and DCC calibration fields are represented as bit ranges.
- Reserved state: almost every register includes `RESERVED_*` masks. These are exported but risky to write unless callers preserve existing values or use documented reset values.

## Dependencies And Integration

This header chunk depends on generated naming consistency with adjacent AMDGPU ASIC register headers:

- A companion address/offset header should define register addresses with matching base names, while this `_sh_mask.h` file defines only bit positions and masks.
- Callers normally depend on common AMD register macros/helpers to apply these constants, for example by shifting field values and masking register reads/writes.
- The generated register names encode hardware domains: `CR3_RAWLANEX`, `CR4_SUP_DIG`, `CR4_SUP_ANA`, and `CR4_LANE0_DIG_*`. Cross-file consumers must choose the matching block/instance address before applying the field masks.
- The `addressBlock: dpcssys_cr4_rdpcstxcrind` marker at line 83763 indicates that macros after it belong to a different indexed register block than the preceding CR3 raw-lane section.

No local include dependency, type dependency, or symbol dependency is introduced within this chunk because it is pure preprocessor data.

## Risks

- Chunk boundary risk: line 83477 starts after earlier `DPCSSYS_CR3_RAWLANEX_DIG_PMA_XF_RX_OVRD_OUT` fields, so a standalone reader lacks the full register definition. Line 85850 starts a new register and omits its mask and remaining fields.
- Mask/shift correctness is hardware-contract critical. Any generated typo or manual edit can silently program the wrong bit and cause link bring-up, clock, PLL, calibration, or display-output failures.
- Many fields represent override enables. Writing an override-enable bit without the paired value field, or leaving an override asserted after calibration, can conflict with hardware FSM ownership.
- Reserved masks are present as named exports. Driver code that writes full register literals using these masks may accidentally touch reserved bits unless it uses read-modify-write patterns.
- Duplicate-looking MPLLA/MPLLB and P-state families are intentionally parallel. Copy/paste use in callers can accidentally select the wrong PLL or P-state register because field names differ only by `A`/`B`, `P0`/`P0S`/`P1`/`P2`, or `IN`/`OUT`.
- Several fields span multi-register logical values, such as SSC peak/stepsize, EQ leg-pull fields, and pattern match fields split across numbered registers. Callers must assemble the complete logical value from all related fields, not only the portion visible in one macro.

## Unresolved Cross-Chunk References

- The full definition of `DPCSSYS_CR3_RAWLANEX_DIG_PMA_XF_RX_OVRD_OUT` starts before line 83477; earlier fields and the register heading are outside this chunk.
- The CR3 raw-lane context before `DPCSSYS_CR3_RAWLANEX_DIG_PMA_XF_RX_PMA_IN` is outside this chunk, so the complete sequence of CR3 PMA/PCS override registers requires previous chunks.
- The CR4 address block begins at line 83763, but its register address constants are not in this `_sh_mask.h` slice and must be resolved in a sibling address header or another chunk.
- `DPCSSYS_CR4_LANE0_DIG_ANA_TX_OVRD_OUT_2` begins at line 85849 with only `TX_ANA_FAST_START__SHIFT` visible at line 85850; its remaining shift and mask constants continue after this chunk.
- This chunk covers only `LANE0` for the CR4 lane digital/analog sections. Equivalent lane1/lane2/lane3 definitions, if present, are outside the requested range.
- The intended legal values for encoded fields such as P-state, rate, width, MPLL states, divider controls, SSC settings, RTUNE codes, DCC ranges, and EQ controls are not described here. They must come from hardware documentation, generated XML, or higher-level AMDGPU driver logic.


### chunk_d8d154dd7f30_0037 lines 85851-88207

# Chunk Research: chunk_d8d154dd7f30_0037

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`  
Line range: 85851-88207

## Scope

This chunk is a generated AMD DPCS 4.2.0 register shift/mask header slice. It contains only C preprocessor constants: no functions, types, local variables, conditionals, includes, or executable statements. The exported surface is a set of `#define` macros for register bit positions and masks.

The range starts inside the `DPCSSYS_CR4_LANE0_DIG_ANA_TX_OVRD_OUT_2` register field list and continues through lane 0 analog TX definitions, nearly all visible lane 1 digital/analog TX and RX definitions, and ends at the final mask for `DPCSSYS_CR4_LANE1_ANA_RX_ATB_MEAS1`. The next register, `DPCSSYS_CR4_LANE1_ANA_RX_ATB_MEAS2`, begins after this chunk.

## APIs And Macro Surface

The public API in this chunk is the generated macro namespace used by AMDGPU display/DPCS register access code. Field constants follow the standard generated naming pattern:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

The chunk contains 1,069 shift macros and 1,075 mask macros, grouped by 213 register comments. The extra masks come from the chunk starting mid-register: the first visible register's comment and first shift macro are in the previous range.

Major register families visible here include:

- Tail of lane 0 digital-to-analog TX override output: `DPCSSYS_CR4_LANE0_DIG_ANA_TX_OVRD_OUT_2`.
- Lane 0 analog TX controls: measurement override, power override, alternate bus, ATB measurement selection, DCC DAC/control, termination code/control, clock override, miscellaneous fields, and reserved registers.
- Lane 1 digital ASIC override/input/output blocks: TX and RX override inputs, ASIC input/output mirrors, EQ and CDR/VCO ASIC fields, OCLA, and additional TX/RX override outputs.
- Lane 1 TX power-control blocks: TX p-state controls for P0/P0S/P1/P2, TX power-up timing, DCC bank access, DCC DAC control/range/select/ack/address, clock alignment, and LBERT control.
- Lane 1 RX power, VCO, CDR, DPLL, adaptation, statistics, and MPHY controls: RX p-state controls, RX power-up timing, VCO calibration control/status, XAUI communication mask, LBERT control/error, CDR control/status, DPLL frequency bounds, adaptation configuration/status, DFE/slicer offsets, stat-match/stat-count controls, and PWM/termination helpers.
- Lane 1 digital-to-analog TX/RX override outputs: analog TX overrides, TX termination and EQ overrides, analog RX control/power/VCO/CAL/DAC/AFE/scope/slicer/phase/signal-change controls, analog status registers, RX termination overrides, MPHY overrides, signal detect overrides, and TX DCC DAC override outputs.
- Lane 1 analog TX controls: same broad categories as lane 0 analog TX, including measurement, power, alternate bus, ATB, DCC, termination, clock, misc, and reserved blocks.
- Lane 1 analog RX controls through `ANA_RX_ATB_MEAS1`: CDR clock startup/enable controls, IQ phase/loopback clock controls, CDR deserializer, slicer controls, AFE/DFE/deserializer/loopback power controls, signal quality controls, calibration mux controls, register-reference overrides, and first ATB measurement selector.

There are no callable APIs. Consumers use these symbols as compile-time constants for packing, masking, updating, or decoding DPCS MMIO register fields.

## Control Flow

There is no runtime control flow in this chunk. The only sequencing is source-order grouping by register comment:

1. Finish the lane 0 `DIG_ANA_TX_OVRD_OUT_2` register started earlier.
2. Define the lane 0 analog TX register fields.
3. Define lane 1 digital ASIC override and ASIC mirror fields.
4. Define lane 1 TX and RX digital control/status fields.
5. Define lane 1 digital-to-analog override output fields.
6. Define lane 1 analog TX fields.
7. Define the beginning of lane 1 analog RX fields through `ANA_RX_ATB_MEAS1`.

Runtime ordering, polling, read/modify/write behavior, and side effects are handled by external register access code. This chunk only supplies bit offsets and masks.

## State Model

The macros describe hardware register state, not software-owned state. The state represented in this range includes:

- Override state: many `ovrd_*`, `*_OVRD_EN`, and `*_reg` fields select whether hardware-controlled signals are overridden by software-visible register values.
- Lane power state: TX/RX p-state controls, enable bits, reset/done bits, power-up timing fields, and fast-start/loopback/refgen/clock/data/serial enable fields.
- Analog TX state: ATB measurement routes, DCC DAC code and selection, termination code/update/reset controls, clock enables, VCM hold, pull-up/down, VREF, and miscellaneous low-voltage or ring-control fields.
- Analog RX state: CDR/VCO startup and calibration, deserializer and word-clock enable, slicer controls, AFE/DFE/CTLE/VGA/ATT fields, signal quality threshold/response, register-reference overrides, and ATB measurement selectors.
- Link test/debug state: LBERT enable/error fields, OCLA control, JTAG/ACJTAG fields, alternate bus controls, scope controls, statistics match/count controls, and clear/status fields.
- Adaptation and equalization state: RX adaptation configuration, ATT/VGA/CTLE/DFE tap statuses, DAC control selection, DFE data/error offset registers, and slicer level controls.

Most masks are 16-bit-limited register fields such as `0x0000FFFFL`, `0x000000FFL`, or narrower bitfield masks, though many control groups use only low bits and reserve the upper byte as `RESERVED_15_8`. The `L` suffix means consumers should use register-width-safe integer handling when composing values.

## Dependencies And Integration

This chunk has no local include dependencies or type dependencies. It depends on the C preprocessor and on the generated hardware register specification that produced the macro names and numeric values.

Integration dependencies are external to the slice:

- Companion DPCS 4.2.0 register offset/address headers provide the MMIO register addresses; this `*_sh_mask.h` file provides only field shifts and masks.
- AMDGPU display/DPCS register access helpers are responsible for applying masks and shifts consistently, usually through generated register tables or `REG_SET`/`REG_UPDATE`-style access patterns.
- The lane 0 and lane 1 naming patterns imply generated per-lane register replication. Consumers must pair lane-specific shift/mask macros with the matching lane-specific register offset macros.
- Hardware access semantics such as read-only, write-one-to-clear, reset value, latch timing, and volatile status behavior are not encoded in this chunk.

## Risks

- Boundary incompleteness: line 85851 starts after the `TX_ANA_FAST_START__SHIFT` definition and after the register comment for `DPCSSYS_CR4_LANE0_DIG_ANA_TX_OVRD_OUT_2`, so that register cannot be validated fully from this chunk alone.
- Boundary incompleteness at the end: this chunk ends cleanly at `DPCSSYS_CR4_LANE1_ANA_RX_ATB_MEAS1`, but the broader analog RX ATB measurement sequence continues in the next chunk with `ANA_RX_ATB_MEAS2` and later registers.
- Generated repetition across lanes and p-states is fragile. A wrong copied mask or shift can affect only one lane, one p-state, or one TX/RX path while neighboring fields remain valid.
- Override fields can force analog or digital hardware behavior. Incorrect consumers can disable clocks, power paths, calibration, loopback, DFE/AFE, or termination behavior by composing an otherwise syntactically valid register value.
- Status, clear, ack, and error fields appear near control fields. The header does not encode whether these are read-only, write-one-to-clear, self-clearing, latched, or timing-sensitive, so naive read/modify/write use may have hardware side effects.
- Reserved and `NC*` fields have masks like normal fields. Consumers should avoid programming them unless the hardware specification explicitly requires it.
- Masks use `L`-suffixed integer literals. Code that treats them as signed `long` instead of unsigned register masks can be risky on unusual build assumptions, especially when combining with wider generated constants elsewhere in the file.

## Unresolved Cross-Chunk References

- Previous chunk: the start of `DPCSSYS_CR4_LANE0_DIG_ANA_TX_OVRD_OUT_2` is outside this range, including the register comment and `TX_ANA_FAST_START__SHIFT`.
- Previous chunk: earlier lane 0 digital-to-analog override output registers, including the TX DCC DAC override output sequence, provide context for the lane 0 tail at this chunk's start.
- Next chunk: `DPCSSYS_CR4_LANE1_ANA_RX_ATB_MEAS2`, `ANA_RX_ATB_MEAS3`, and later lane 1 analog RX/register families continue after line 88207.
- Whole-file context: include guards, file provenance, companion offset macros, and any address-block comments are outside this exact line range.
- External hardware context: access permissions, reset defaults, field enumerations, side-effect semantics, and timing requirements must be resolved from the generated register source or higher-level AMDGPU display code.


### chunk_e7194c780276_0038 lines 88208-90565

# Chunk Research: chunk_e7194c780276_0038

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`
Line range: 88208-90565

## Scope

This chunk is a generated DPCS 4.2.0 shift/mask header slice for `DPCSSYS_CR4` lane PHY registers. It contains only C preprocessor constants: register comment groups followed by paired `__SHIFT` and `_MASK` macros for bitfields. There are no functions, structs, enums, executable statements, or include-guard transitions in this range.

The range starts at `DPCSSYS_CR4_LANE1_ANA_RX_ATB_MEAS2`, after earlier lane 1 analog RX/ATB context, and ends at the complete `DPCSSYS_CR4_LANE3_DIG_ASIC_LANE_ASIC_IN` group. It contains 217 register comment groups and 2,141 `#define` directives.

## APIs And Data Defined

- The API surface is the generated macro namespace `DPCSSYS_CR4_*__<FIELD>__SHIFT` and `DPCSSYS_CR4_*__<FIELD>_MASK`.
- Each group describes fields in a named indexed DPCS register. Most masks are formatted as 32-bit-looking hexadecimal constants with an `L` suffix, while the visible fields themselves generally occupy a 16-bit register layout.
- These macros are meant to be paired with address/index macros from `dpcs_4_2_0_offset.h`, for example `ixDPCSSYS_CR4_LANE2_DIG_TX_PWRCTL_TX_PSTATE_P0`, `ixDPCSSYS_CR4_LANE2_DIG_RX_ADPTCTL_ADPT_CFG_0`, and `ixDPCSSYS_CR4_LANE3_DIG_ASIC_LANE_OVRD_IN`.
- Reserved and not-connected fields are explicitly represented with names such as `RESERVED_15_8`, `RESERVED_15_4`, `NC7`, and `NC7_0`. They are generated layout markers, not ordinary feature controls.

Major visible register families:

- Lane 1 analog RX ATB tail: `ANA_RX_ATB_MEAS2` through `MEAS4`, `ANA_RX_ATB_FRC`, and `ANA_RX_RESERVED1`.
- Lane 2 digital ASIC override and observation registers: lane override input; TX override inputs 0-5 and outputs; RX override inputs 0-6, RX EQ override inputs, RX override output; ASIC lane/TX/RX/EQ/CDR/VCO in/out views; OCLA; and status/handshake fields such as `ACK`, `TX_ACK`, `DETRX_RESULT`, `ADAPT_STS`, async data, squelch weak-keep, and override enable bits.
- Lane 2 TX power and calibration control: TX P-state controls for `P0`, `P0S`, `P1`, and `P2`; TX power-up timing registers; DCC CR-bank address/data; DCC DAC control/range/select/ack/address; TX clock alignment; and TX LBERT control.
- Lane 2 RX power, VCO calibration, CDR, DPLL, adaptation, and statistics: RX P-state and power-up timers, VCO calibration controls/timers/status, RX alignment and LBERT, CDR controls/status, DPLL frequency and bounds, adaptation config/status/reset/DAC controls, statistic load/mask/match/control/sample/counter/stop registers, and calibration comparator clock controls.
- Lane 2 digital-to-analog override/status bridge: MPHY RX PWM/termination/stable-count controls; analog TX override, term-code, equalization, RX control/power/VCO/calibration/DAC/AFE/CTLE/scope/slicer/IQ/phase/signal-change/status, MPHY, signal-detect, and TX DCC/DAC override outputs.
- Lane 2 analog TX/RX register views: TX measurement, power, alternate bus, ATB, DCC DAC/control, termination, override clock, misc/reserved; RX clock/CDR/deserializer/slicer/power/squelch/calibration/ATB/regref and reserved controls.
- Lane 3 beginning: digital ASIC lane override, TX override inputs 0-4, TX override output, RX override output 0, and lane ASIC input. Full lane 3 programming continues after this chunk.

## Control Flow

There is no runtime control flow in this chunk. The consuming flow is compile-time macro expansion:

1. AMD display code includes the DPCS offset header and this shift/mask header for a supported ASIC family.
2. Register helper macros select an indexed register address such as an `ixDPCSSYS_CR4_*` constant.
3. Field helpers combine the selected register with the generated `__SHIFT` and `_MASK` macros to pack values, isolate read fields, or perform read-modify-write updates.
4. The resulting MMIO or indexed-register operation programs or observes PHY lane state.

Incorrect values in this chunk alter control flow only indirectly, by causing consumers to write or read the wrong hardware bits. A bad shift moves a value to the wrong field, a bad mask can overwrite adjacent or reserved bits, and a bad prefix can make token-pasted register access target the wrong lane or fail to compile.

## State And Data Effects

- The header does not mutate software state by itself.
- The constants describe mutable CR4 lane hardware state for TX/RX link bring-up, power sequencing, resets, PLL/CDR/VCO behavior, adaptation, equalization, termination, DCC/DAC calibration, analog test-bus routing, signal detect, LBERT, statistics, and diagnostic observation.
- Many fields follow a value-plus-enable convention, especially names ending in `*_OVRD_EN`, `*_OVRD`, `*_FORCE`, or paired override input/output groups. The macros do not enforce the required sequencing between value fields and enable bits.
- P-state groups encode power-domain state for analog reference generation, clocking, reset, serializer/data enablement, RX detection, DCC compensation calibration, and PHY sub-block power-down behavior.
- Status and counter groups such as `*_STAT_*`, `*_ACK`, `*_DONE`, `*_ERR`, `*_CNT_*`, `*_ASIC_OUT`, and `*_OVRD_OUT` are likely read/observe paths, while override, control, reset, calibration, and timing groups are likely write/update paths. Access permissions and sticky/self-clearing behavior are not encoded here.

## Dependencies

- The direct include site visible in this tree is `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c`, which includes both `dpcs/dpcs_4_2_0_offset.h` and this `dpcs/dpcs_4_2_0_sh_mask.h`.
- The required paired address definitions are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h`. Matching CR4 lane 2 and lane 3 offsets are also visible in nearby generated DPCS variants such as `dpcs_4_2_2_offset.h` and `dpcs_4_2_3_offset.h`.
- Runtime use depends on AMD display register helper infrastructure that token-pastes register and field names, performs indexed-register access, and supplies read/modify/write wrappers.
- Semantic validation depends on the external hardware register database or generator that produced this header. This chunk provides names, shifts, and masks only; it does not provide reset values, access type, legal value ranges, timing requirements, or programming recipes.

## Risks And Invariants

- Numeric fidelity is the main invariant. These macros are hardware ABI data, so a one-bit error can silently misprogram a PHY lane.
- Field pairs should remain consistent: each field normally has both a `__SHIFT` and a `_MASK` macro with the same register and field prefix.
- Topology prefixes are part of the contract. Confusing `LANE1`, `LANE2`, `LANE3`, `DIG`, `ANA`, `ASIC`, `PWRCTL`, `ADPTCTL`, or CR instance `CR4` can compile if another similarly named macro exists but access the wrong lane/block.
- Reserved and `NC*` masks should be preserved by consumers unless hardware documentation explicitly allows writing them. Several reserved fields cover large high-bit regions.
- Override and calibration fields are risk-sensitive. Reset overrides, lane loopback, power overrides, P-state controls, PLL/CDR/VCO controls, DPLL bounds, adaptation resets, DAC/DCC settings, signal-detect overrides, and analog test-bus selections can affect link stability, signal integrity, and power sequencing.
- The same macro style is used for write controls, read status, counters, and reserved fields. Callers must know the external register semantics before writing.
- The file is generated and very large. Manual edits risk divergence from the paired offset header, sibling DPCS revisions, and the original silicon register source.

## Unresolved Cross-Chunk References

- Lines before 88208 contain the beginning of lane 1 analog RX/ATB context, including `DPCSSYS_CR4_LANE1_ANA_RX_ATB_MEAS1` and earlier lane 1 RX calibration/register-reference fields.
- Lines after 90565 continue lane 3 with `DPCSSYS_CR4_LANE3_DIG_ASIC_TX_ASIC_IN_0` and later lane 3 digital/analog register definitions.
- Offset/address definitions are outside this chunk and must be read from `dpcs_4_2_0_offset.h`.
- Runtime programming sequences for TX/RX power state transitions, DCC/DAC calibration, RX adaptation, CDR/VCO setup, DPLL bounds, statistics collection, analog overrides, and signal-detect handling are implemented outside this generated header.
- Access permissions, reset values, valid field encodings, reserved-bit policy, and cross-lane duplication rules are not visible in this chunk.


### chunk_7ab16420e2ba_0039 lines 90566-92943

# Chunk Research: chunk_7ab16420e2ba_0039

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`  
Line range: 90566-92943

## Scope

This chunk is a generated AMD DPCS 4.2.0 register shift/mask header slice. It contains preprocessor constants only; there are no C functions, structs, branches, loops, allocations, or direct MMIO operations in the chunk itself.

The exported constants describe bit positions and masks for `DPCSSYS_CR4` DisplayPort/PHY control/status registers. The line window begins at the final reserved mask for `DPCSSYS_CR4_LANE3_DIG_ASIC_LANE_ASIC_IN`, then covers the rest of the lane 3 digital/analog TX-oriented field definitions, the RAW common control block, most of RAW lane 0 PCS/FSM/IRQ/PMA/TX/RX control field definitions, and the beginning of RAW lane 1 PCS TX field definitions. The chunk ends mid-register after `DPCSSYS_CR4_RAWLANE1_DIG_PCS_XF_TX_PCS_IN__MPLLB_SEL__SHIFT`; the remaining shifts and masks for that register continue in the next chunk.

## APIs and Exported Constants

The "API" provided here is the generated macro contract used by AMD display register helpers:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset for packing or extracting a field.
- `<REGISTER>__<FIELD>_MASK`: bit mask for preserving, clearing, or testing the field in a 16-bit-style DPCS register value carried in a 32-bit C constant.

This chunk contains 2,122 `#define` lines. Major exported groups are:

- `DPCSSYS_CR4_LANE3_DIG_ASIC_*`: lane 3 ASIC-facing TX/RX inputs, outputs, and overrides. Fields include TX clock-ready, reset, invert, data enable, request, low-power detect, power state, rate, width, MPLL-B selection, detect-RX request, disable, main/pre/post cursor controls, beacon enable, async TX controls, TX ack, detect-RX result, RX ack/valid/adaptation status, and lane loopback masks.
- `DPCSSYS_CR4_LANE3_DIG_TX_PWRCTL_*`: lane 3 TX power-state programming for `P0`, `P0S`, `P1`, and `P2`; TX power-up timing registers; and DCC DAC control/address/range/selection/ack fields.
- `DPCSSYS_CR4_LANE3_DIG_TX_CLK_ALIGN_*` and `DPCSSYS_CR4_LANE3_DIG_TX_LBERT_CTL`: TX clock alignment and LBERT/test controls.
- `DPCSSYS_CR4_LANE3_DIG_RX_STAT_*`: RX statistics, match controls, sample counts, statistic counters, compare clock control, and statistic stop fields.
- `DPCSSYS_CR4_LANE3_DIG_ANA_*` and `DPCSSYS_CR4_LANE3_ANA_TX_*`: digital-to-analog TX override/status fields, TX termination code overrides, equalization overrides, DCC DAC override fields, analog TX override measurement/power/clock/misc/reserved fields, alternate bus fields, ATB controls, DCC controls, and termination code controls.
- `DPCSSYS_CR4_RAWCMN_DIG_*`: RAW common DPCS controls for MPLL-A/MPLL-B override inputs, bandwidth and SSC controls, lane FSM extension, common control, MPLL state control, TX calibration code, SRAM init done, OCLA, supervisor analog override, raw PCS/FW ID codes, AON common RTUNE values for RX/TXDN/TXUP banks 0-7, SRAM bitline config, power-gate/supervisor/resistor/reference-range overrides, VREF status, and miscellaneous config.
- `DPCSSYS_CR4_RAWLANE0_DIG_PCS_XF_*`: RAW lane 0 PCS transfer controls for TX/RX override inputs, PCS inputs/outputs, adaptation request/ack/FOM, TX pre/main/post direction, lane number, ATE override controls, RX EQ/phase calibration, TX/RX termination controls, and extra ATE-specific override registers.
- `DPCSSYS_CR4_RAWLANE0_DIG_FSM_*`: lane 0 FSM override/status/fast-sequence fields for RX startup/adaptation/calibration, TX common mode and RX detect, continuous calibration/adaptation, flags, CR lock, TX DCC flags/status, OCLA, TX EQ update, common calibration status, and RX IQ phase offset.
- `DPCSSYS_CR4_RAWLANE0_DIG_IRQ_CTL_*`: lane 0 interrupt request/status/clear/mask fields for RX reset/request/rate/pstate/adaptation, lane transceiver mode, RX PH2 calibration, RX2TX serial loopback, DCC on-demand, TX reset, and TX request.
- `DPCSSYS_CR4_RAWLANE0_DIG_PMA_XF_*`: PMA transfer controls for lane, supervisor, TX, RX, RTUNE, MPHY, and RX adaptation override paths.
- `DPCSSYS_CR4_RAWLANE0_DIG_TX_CTL_*` and `DPCSSYS_CR4_RAWLANE0_DIG_RX_CTL_*`: lane 0 TX/RX control FSM timing, clock, DCC continuous status, LOS masking, data-enable override, offcan/adaptation continuous status, and OCLA fields.
- `DPCSSYS_CR4_RAWLANE1_DIG_PCS_XF_TX_*`: start of RAW lane 1 PCS TX override input and PCS input definitions, mirroring the lane 0 field layout for TX state/rate/width/MPLL controls and ATE-style overrides.

## Control Flow

There is no direct runtime control flow in this chunk. The constants become control-flow inputs when included by AMDGPU display code and passed through register helper macros that compose read-modify-write operations, status polls, or interrupt clears.

The practical runtime flow is indirect:

1. `dpcs_4_2_0_sh_mask.h` provides bitfield metadata.
2. A consumer includes the generated header; repository search shows `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c` includes this exact header.
3. Register address headers, such as the related DPCS offset headers, identify the MMIO/indexed register addresses.
4. Display link/PHY resource code can combine offset constants with these shift/mask constants to program lane power state, clocking, MPLL, DCC, equalization, loopback, RX adaptation, PMA/PCS overrides, and interrupt/status behavior.

Because the file contains only macro definitions, sequencing requirements are not encoded here. Correct sequencing must be enforced by the runtime DPCS/PHY/link-training code that uses the constants.

## State

This chunk describes hardware state and control fields, not software-owned state.

Important hardware state categories visible in the line range include:

- Lane 3 TX datapath input state: clock-ready, reset, invert, data-enable, request, power state, link rate, lane width, MPLL selection, detect-RX request, disable, beacon, cursor, async data, and loopback selection.
- Lane 3 TX power state and timing: analog reference generator, VCM hold, analog and word clocks, analog reset, serial enable, digital clock enable, data enable, RX detect allowance, DCC compensation calibration, per-state `P0/P0S/P1/P2` controls, and multiple power-up timing registers.
- Lane 3 DCC and analog TX state: DCC CR bank address/data, DAC range/selection/address/ack, TX termination code, equalization overrides, ATB controls, analog power overrides, and analog status bits.
- Lane 3 RX/statistical observation state: load values, data masks, match controls, sample counts, statistic counters, compare-clock control, and stop controls.
- RAW common state: MPLL-A/MPLL-B overrides, SSC controls, common lane FSM extension, MPLL state control, SRAM initialization status, calibration code, AON RTUNE values, power-gate and supervisor overrides, resistor/VREF/reference range status and controls.
- RAW lane 0 PCS/FSM/PMA state: TX/RX PCS inputs and outputs, override enables and override values, adaptation controls, RX equalization controls, PH2 calibration, termination controls, fast FSM phase markers, IRQ latches/clears/masks, PMA transfer controls, TX/RX FSM controls, LOS/data-enable overrides, and continuous calibration/adaptation status.
- RAW lane 1 TX PCS state: initial TX override and TX PCS input controls for reset, request, power state, low-power detect, width, rate, MPLL selection, and related override values.

Many fields follow an `*_OVRD_VAL` plus `*_OVRD_EN` pattern. That pattern indicates a hardware override value paired with an enable bit; consumers must update both fields coherently to avoid leaving stale override values active or writing values that are ignored because the enable bit remains clear.

## Dependencies

The chunk depends on the generated AMD DPCS register model. Its field constants must remain consistent with:

- DPCS offset/address headers for the same register block. Repository search shows related addresses in files such as `dpcs_4_2_3_offset.h`; this chunk itself supplies masks and shifts only.
- Runtime AMDGPU display code that includes `dpcs_4_2_0_sh_mask.h`; in this tree, `display/dc/resource/dcn31/dcn31_resource.c` includes the exact header.
- AMD display register helper conventions, where `_SHIFT` and `_MASK` constants are consumed by macros and field tables for MMIO/indexed register updates.
- Hardware documentation or generated register databases for the DPCS CR4 PHY/common/lane blocks. These constants are effectively ABI data between the driver and the display PHY hardware.

The register naming also encodes structural dependencies:

- Lane 3 ASIC/TX/ANA groups are instance-specific and should line up with lane 3 offset definitions.
- RAW common groups are shared across raw lanes and MPLL/common calibration state.
- RAW lane 0 and RAW lane 1 groups should retain matching bit layouts where the hardware repeats a per-lane register family.

## Risks

- A wrong mask or shift can silently program the wrong hardware bit. In this chunk that can affect link training, PHY power sequencing, TX equalization, RX adaptation, loopback/test mode, MPLL selection, interrupt handling, or analog calibration.
- The file is highly repetitive and generated. Copy-generation drift is a practical risk, especially across lane 0/lane 1 mirrored register groups and across repeated RTUNE banks 0-7.
- Override pairs are easy to misuse. Setting an `*_OVRD_VAL` field without the matching `*_OVRD_EN`, or clearing an enable while leaving a value stale, can produce behavior that is difficult to diagnose from software traces.
- Status, clear, and mask fields share similar names in the IRQ groups. Confusing an IRQ status register with a clear register or mask register could drop events, leave interrupts asserted, or mask required link/PHY events.
- Power-state fields combine analog clocks, reset, serial enable, data enable, RX detect allowance, and DCC calibration. Incorrect use can race powered-down analog blocks or prevent link bring-up.
- The chunk starts and ends mid-register family, so local validation cannot prove complete definitions for `DPCSSYS_CR4_LANE3_DIG_ASIC_LANE_ASIC_IN` or `DPCSSYS_CR4_RAWLANE1_DIG_PCS_XF_TX_PCS_IN`.
- Most masks use 16-bit ranges in 32-bit C constants. Consumers must preserve reserved bits and avoid assuming full 32-bit field width.

## Unresolved Cross-Chunk References

- Lines before 90566 contain the comment and active loopback field shifts/masks for `DPCSSYS_CR4_LANE3_DIG_ASIC_LANE_ASIC_IN`; this chunk begins only at its `RESERVED_15_2_MASK`.
- The next chunk is needed for the rest of `DPCSSYS_CR4_RAWLANE1_DIG_PCS_XF_TX_PCS_IN`, including additional shifts after `MPLLB_SEL` and all masks for that register.
- Later RAW lane 1 PCS/PMA/FSM/IRQ/TX/RX control definitions are not visible in this chunk and likely continue after line 92943.
- Address offsets, register block bases, and any per-lane register tables are outside this shift/mask chunk. The merged per-file research should cross-reference the matching offset headers and runtime code that maps DPCS lanes to display link/PHY instances.
- This chunk does not show whether generated DPCS 4.2.0 field layouts are intentionally reused with 4.2.3 offset headers or whether there are ASIC-specific deltas elsewhere; that requires cross-file comparison.


### chunk_b8231a9cf451_0040 lines 92944-95326

# Chunk Research: chunk_b8231a9cf451_0040

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`
Line range: 92944-95326

## Scope

This chunk is a middle slice of the generated DPCS 4.2.0 shift/mask header. It contains C preprocessor constants for CR4 raw-lane digital PCS/PMA/FSM/IRQ/TX/RX fields. The range starts inside `DPCSSYS_CR4_RAWLANE1_DIG_PCS_XF_TX_PCS_IN`, covers the tail of raw lane 1, covers a full raw lane 2 register-field sequence, and ends inside `DPCSSYS_CR4_RAWLANE3_DIG_PCS_XF_ATE_OVRD_IN`.

The chunk is data-only. It defines no functions, structs, enums, inline helpers, or executable code. The visible API is 2,111 `#define` lines: 1,057 `*_SHIFT` constants and 1,054 field-mask constants, plus generated register-group comment markers.

## APIs And Data Defined

- Public macro names follow `DPCSSYS_CR4_RAWLANE<n>_<block>__<field>__SHIFT` and `DPCSSYS_CR4_RAWLANE<n>_<block>__<field>_MASK`.
- Numeric `*_SHIFT` values are bit positions within 16-bit-style register fields, commonly `0x0` through `0xf`.
- Numeric `*_MASK` values are hexadecimal masks, usually with an `L` suffix and commonly bounded to `0x0000FFFFL`.
- The visible lane coverage is 1,025 lines for `RAWLANE1`, 1,085 lines for `RAWLANE2`, and 273 lines for the opening portion of `RAWLANE3`.
- `RAWLANE1` in this range begins with the remaining `TX_PCS_IN` fields: `MPLL_EN`, `MSTR_MPLLA_STATE`, `MSTR_MPLLB_STATE`, `DETRX_REQ`, and `RESERVED_15_15`, followed by the corresponding full `TX_PCS_IN` masks.
- `RAWLANE1` and `RAWLANE2` cover repeated PCS transfer groups: TX override/input/output, RX override/input/output, RX PCS input/output, adaptation status/FOM, RX-directed TX pre/main/post controls, lane number, reserved registers, ATE override, EQ overrides, TX/RX termination controls, and RX phase-2 calibration.
- `RAWLANE1` and `RAWLANE2` also cover digital FSM monitor/control fields, fast calibration/adaptation state flags, common-calibration status, CR lock, TX DCC state, OCLA capture selectors, TX EQ update flag, and RX IQ phase offset.
- `RAWLANE1` and `RAWLANE2` include IRQ status, IRQ clear, and IRQ mask field definitions for reset, request, rate, pstate, adaptation request/disable, RX phase-2 calibration, lane loopback, DCC on-demand, TX reset, and TX request events.
- `RAWLANE1` and `RAWLANE2` include PMA interface field definitions for lane/supervisor overrides, PMA TX/RX input and output buses, lane retune control, MPHY overrides, and RX adaptation override output.
- `RAWLANE1` and `RAWLANE2` include local TX/RX control status groups such as `TX_FSM_CTL`, `TX_CLK_CTL`, `TX_DCC_CONT_STATUS`, `RX_FSM_CTL`, `RX_LOS_MASK_CTL`, `RX_DATA_EN_OVRD_CTL`, `OFFCAN_CONT_STATUS`, `ADAPT_CONT_STATUS`, and UPCS/OCLA control.
- `RAWLANE3` in this chunk contains the beginning of the same repeated pattern from `PCS_XF_TX_OVRD_IN` through the first ten shift constants of `PCS_XF_ATE_OVRD_IN`.

## Control Flow

There is no runtime control flow in this chunk. The constants become compile-time inputs to register access code that includes `dpcs_4_2_0_sh_mask.h`.

Typical consuming flow is:

1. `dcn31_resource.c` includes `dpcs/dpcs_4_2_0_offset.h` and this matching shift/mask header.
2. Register definitions use `ixDPCSSYS_CR4_RAWLANE*...` offsets from the offset header and `DPCSSYS_CR4_RAWLANE*...__FIELD_MASK` / `__FIELD__SHIFT` macros from this header.
3. AMD display register helpers read, mask, shift, update, and write DPCS fields through indirect DPCS register addresses.

The field names imply hardware handshakes rather than software branches: request/ack pairs, override enable/value pairs, IRQ status/clear/mask pairs, calibration/adaptation state flags, and TX/RX data enable controls.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Consumers use these constants to mutate or observe CR4 DPCS raw-lane hardware state.
- TX state represented here includes reset/request, pstate, low-power disable, width, rate, MPLL selection/enable/state, beacon enable, DETRX request/result, voltage/current boost overrides, data enable, common-mode, RX detection, DCC, TX EQ update, and TX clock control.
- RX state represented here includes reset/request, rate, width, pstate, low-power disable, CDR/VCO load and low-frequency state, AFE/DFE adaptation enable/request/continuous controls, loss-of-signal thresholds, data enable, RX adaptation FOM/ack, phase-2 calibration, EQ gains/taps, and IQ phase offset.
- PMA/FSM/IRQ state represented here includes lane/supervisor override state, MPHY override status, RX adaptation override output, fast-startup/calibration state-machine flags, common calibration status, IRQ mask/clear/status bits, and OCLA debug capture fields.
- Several fields use paired value/enable conventions, for example `*_OVRD_VAL` with `*_OVRD_EN` or `*_ATE_OVRD_VAL` with `*_ATE_OVRD_EN`; consumers must set both fields consistently for an override to take effect.

## Dependencies

- This file depends on its include guard and generated naming convention from the surrounding header. The chunk is not standalone.
- The matching offset definitions are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h`; visible related offsets include `ixDPCSSYS_CR4_RAWLANE1_DIG_PCS_XF_TX_PCS_IN 0x3102`, `ixDPCSSYS_CR4_RAWLANE2_DIG_IRQ_CTL_IRQ_MASK 0x324d`, and `ixDPCSSYS_CR4_RAWLANE3_DIG_PCS_XF_ATE_OVRD_IN 0x3318`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c` includes this header for DCN 3.1 / Yellow Carp resource setup.
- Register access depends on AMD display register-helper code, indirect DPCS address/data programming, and generated token-pasting macros that expect the exact field names and suffixes.
- Neighbor DPCS headers such as `dpcs_4_2_2_offset.h` and other `dpcs_*_sh_mask.h` variants show the same repeated lane/register shape for related ASIC revisions, but this file remains the DPCS 4.2.0 contract.

## Risks And Invariants

- The main invariant is exact hardware-register-map fidelity. A changed shift or mask can silently program the wrong hardware bit while still compiling.
- `*_SHIFT` and `*_MASK` pairs must stay aligned. For example, a multi-bit field such as `RATE`, `WIDTH`, `PSTATE`, `VCO_LD_VAL`, or `IBOOST_LVL` depends on both the low-bit shift and the mask width.
- The repeated lane blocks must preserve lane numbers. Copying a `RAWLANE1` macro name or mask into the `RAWLANE2` or `RAWLANE3` area would create either duplicate macro definitions or register programming against the wrong lane.
- Reserved fields are still part of the generated API. Consumers may use reserved masks for whole-register preservation, so removing or renaming them can break token-pasted code or generated validation.
- IRQ groups use status/clear/mask naming patterns. Mixing `*_IRQ`, `*_IRQ_CLR`, and `IRQ_MASK` fields can cause missed interrupts, uncleared latched events, or unintentionally masked lane events.
- Override value/enable fields are high-risk because setting only the value or only the enable bit can leave hardware controlled by a stale override value.
- The chunk boundaries split register groups: the first visible lines are the middle of `RAWLANE1_DIG_PCS_XF_TX_PCS_IN`, and the final visible lines stop before the masks and remaining fields for `RAWLANE3_DIG_PCS_XF_ATE_OVRD_IN`.

## Unresolved Cross-Chunk References

- Lines before 92944 contain the start of `DPCSSYS_CR4_RAWLANE1_DIG_PCS_XF_TX_PCS_IN`, including earlier shifts for `RESET`, `REQ`, `PSTATE`, `LPD`, `WIDTH`, `RATE`, and `MPLLB_SEL`.
- Lines after 95326 contain the rest of `DPCSSYS_CR4_RAWLANE3_DIG_PCS_XF_ATE_OVRD_IN`, including later shifts and all masks, followed by the rest of raw lane 3 and later file content.
- Absolute register addresses require the matching offset header and the indirect DPCS addressing path; this chunk only supplies bitfield positions and masks.
- The generated source database for DPCS 4.2.0 is not visible here, so semantic meanings beyond field names, reserved bits, and repeated register structure must be verified against external hardware documentation or neighboring implementation code.


### chunk_46782b2534f7_0041 lines 95327-97759

# Chunk Research: chunk_46782b2534f7_0041

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`
Line range: 95327-97759

## Scope

This chunk is a generated bitfield mask/shift slice for the DPCS 4.2.0 register map. It is C preprocessor data only: no functions, structs, enums, inline helpers, or executable statements are defined here.

The range starts in the middle of the `DPCSSYS_CR4_RAWLANE3_DIG_PCS_XF_ATE_OVRD_IN` field list, continues through many complete `RAWLANE3` PCS/FSM/IRQ/PMA/TX/RX control blocks, then covers repeated `RAWAONLANE0`, `RAWAONLANE1`, and `RAWAONLANE2` analog-on lane field definitions. It ends in the middle of the `DPCSSYS_CR4_RAWAONLANE3_DIG_DFE_ODD_REF_LVL` block.

The chunk contains 355 visible register-comment blocks, 1,035 visible `__SHIFT` defines, and 1,072 visible `_MASK` defines. The mismatch is expected for this line slice because both boundaries cut through register field groups.

## APIs And Data Defined

- The public API surface is a set of `#define` constants named as `<register>__<field>__SHIFT` and `<register>__<field>_MASK`.
- The constants describe 16-bit indexed DPCS fields. Masks are mostly `0x0000....L` values; shifts are small hex bit positions such as `0x0`, `0x8`, or `0xf`.
- Consumers pair these field constants with register-offset macros from `dpcs_4_2_0_offset.h`, whose corresponding names use the `ixDPCSSYS_CR4_*` prefix.
- `RAWLANE3` blocks in this range define PCS/XF override and status fields, RX equalization overrides, termination control, phase-2 calibration handshakes, FSM override/status/fast flags, IRQ status/clear/mask bits, PMA/XF override fields, TX/RX control status, ATE override inputs, and master MPLL loop fields.
- `RAWAONLANE0`, `RAWAONLANE1`, and `RAWAONLANE2` blocks repeat a largely identical lane schema: AFE/CTLE IDAC offsets, RX adaptation values, DFE tap/reference/slicer/DCC calibration data, fast flags, common calibration status, TX/RX overrides, signal-detect controls, firmware config words, lane transceiver mode fields, and TX DCC config.
- The tail begins the same `RAWAONLANE3` analog-on schema, covering only the first few offset/reference registers before the chunk ends.

Representative field groups include:

- Override enable/value pairs such as `*_OVRD_VAL` and `*_OVRD_EN` for RX/TX resets, requests, data enable, signal detect, lane mode, and PMA/PCS controls.
- One-bit status and fast-path flags such as `FAST_RX_*`, `FAST_TX_*`, `RX_ADAPT_DONE`, `INIT_PWRUP_DONE`, `CMD_RDY`, IRQ flags, and clear bits.
- Multi-bit tuning or calibration fields such as `RX_EQ_DFE_TAP*`, `RX_EQ_CTLE_BOOST`, `RX_ADPT_ATT`, `RX_ADPT_VGA`, `RX_ADPT_CTLE`, `RX_DCC_CAL_*_CODE_*`, `MPLLA_COARSE_TUNE`, and `MPLLB_COARSE_TUNE`.
- Opaque full-register payload fields named `data`, `DATA`, `ADDR`, or `FW_*`, typically masking the whole low byte or whole 16-bit register.

## Control Flow

There is no runtime control flow in this chunk. The macros participate in control flow only when compiled into driver register access code.

Typical consuming flow:

1. DCN 3.1 resource or PHY-related code includes `dpcs_4_2_0_offset.h` and this matching `dpcs_4_2_0_sh_mask.h`.
2. Register table macros select an `ixDPCSSYS_CR4_*` register address and one or more `<register>__<field>_MASK` / `<register>__<field>__SHIFT` constants.
3. MMIO helper code reads or writes the indexed DPCS register, masking and shifting field values according to these constants.
4. Hardware state changes occur in the DPCS/PHY block, such as lane reset sequencing, RX adaptation, TX/RX termination, FSM control, interrupt handling, PMA overrides, signal-detect calibration, and DCC calibration.

Incorrect constants here can redirect otherwise correct driver logic to the wrong bit positions without changing C control flow.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe hardware state layout for lane 3 digital PCS/FSM/PMA/IRQ/TX/RX controls and analog-on lane 0-3 calibration/status registers.
- Consumer writes can affect reset/request handshakes, RX/TX data enables, adaptation enables, equalization values, DFE tap values, phase calibration, lane transceiver mode, signal detect thresholds, DCC calibration bank access, MPLL state control, and interrupt mask/clear behavior.
- Consumer reads can observe FSM state, command readiness, calibration completion, lock status, fast flags, IRQ latches, adaptation figure-of-merit, RX signal-detect state, and lane calibration codes.
- Repeated `RAWAONLANE*` fields imply per-lane replicated hardware state. The same field layout across lanes must remain numerically consistent unless the ASIC register database intentionally diverges.

## Dependencies

- Direct include found in `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c`, which uses this generated DPCS 4.2.0 mask header for DCN 3.1 resource definitions.
- The paired offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h`; it supplies the `ixDPCSSYS_CR4_RAWLANE3_*` and `ixDPCSSYS_CR4_RAWAONLANE*_*` register addresses that these field masks qualify.
- Register access depends on AMD display/DC indexed-register helpers and register table macros outside this header. This chunk supplies only field layout constants, not accessors.
- Neighbor chunks in the same file define the start of `DPCSSYS_CR4_RAWLANE3_DIG_PCS_XF_ATE_OVRD_IN`, the remainder of `DPCSSYS_CR4_RAWAONLANE3_DIG_DFE_ODD_REF_LVL`, later `RAWAONLANE3` fields, and the include guard closure.

## Risks And Invariants

- Exact generated-register-map fidelity is the main invariant. Changing a shift or mask can silently program the wrong DPCS bitfield.
- Mask and shift pairs must agree. A field mask should cover the bit range implied by its shift and field width; mismatches can truncate values or leak writes into reserved bits.
- Reserved fields are still defined with masks. Consumers should avoid treating `RESERVED_*` constants as writable feature fields unless hardware documentation explicitly requires it.
- The boundary at line 95327 is not a complete register definition: the early `DPCSSYS_CR4_RAWLANE3_DIG_PCS_XF_ATE_OVRD_IN` shift definitions are above this chunk.
- The boundary at line 97759 is not a complete register definition: `DPCSSYS_CR4_RAWAONLANE3_DIG_DFE_ODD_REF_LVL` masks are below this chunk.
- Repeated lane blocks invite copy/paste or generation drift. A wrong lane number in a macro name would compile but make token-pasting consumers address the wrong lane's field definitions.
- IRQ clear/status/mask registers use very similar field names with different register prefixes. Mixing `*_IRQ`, `*_IRQ_CLR`, and `*_IRQ_MASK` constants would compile in many macro contexts but change interrupt behavior.
- Override value and override enable fields appear next to each other. Setting a value bit without the enable bit, or using an enable mask as a value mask, can produce confusing no-op or forced-hardware behavior.

## Unresolved Cross-Chunk References

- Lines before 95327 contain the `DPCSSYS_CR4_RAWLANE3_DIG_PCS_XF_ATE_OVRD_IN` comment and initial shift definitions for reset/request and AFE adaptation fields.
- Lines after 97759 contain the masks for `DPCSSYS_CR4_RAWAONLANE3_DIG_DFE_ODD_REF_LVL` and the rest of the `RAWAONLANE3` analog-on lane schema.
- Offset values and indexed-register addressing are resolved only by `dpcs_4_2_0_offset.h`; this chunk cannot prove absolute register addresses by itself.
- Runtime semantics for each bitfield depend on hardware documentation and the DCN 3.1 DPCS/PHY programming sequences outside this generated header.
- The generator or ASIC register database that produced this header is not visible in the chunk, so intentional reserved ranges, aliases, and lane-to-lane differences cannot be validated locally.


### chunk_500be90d4e96_0042 lines 97760-100166

# Chunk Research: chunk_500be90d4e96_0042

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`
Line range: 97760-100166

## Scope

This chunk is a generated AMD DPCS 4.2.0 shift/mask header slice. It contains only C preprocessor register-field constants and register-name comments; there are no functions, structs, enums, inline helpers, executable statements, or include guards in this range.

The requested span starts in the middle of the `DPCSSYS_CR4_RAWAONLANE3_DIG_DFE_ODD_REF_LVL` field group, continues through the rest of the `RAWAONLANE3` lane-3 receive/adaptation/calibration field map, repeats the same broad field family for generic `RAWAONLANEX`, then covers a large `SUPX` shared/supervisor block for reference clock, MPLL A/B, spread-spectrum, analog bandgap, RTUNE, power, and override/status fields. It ends in the middle of the generic `LANEX` ASIC TX override input register family at `DPCSSYS_CR4_LANEX_DIG_ASIC_TX_OVRD_IN_1`.

Within the requested range there are 2,110 `#define` lines: 1,058 `__SHIFT` definitions and 1,052 `_MASK` definitions, under 297 visible register-comment blocks. The shift/mask counts are intentionally unbalanced because the chunk boundaries split two register groups: the first two lines are masks for a group that begins before line 97760, and the last group has shifts plus only the first three masks before line 100166.

## APIs And Data Defined

- The public API is a generated macro table named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Consumers include this header alongside `dpcs_4_2_0_offset.h`; the offset header supplies `ix<REGISTER>` address/index macros, while this file supplies field positions and masks.
- The constants use integer literals with an `L` suffix. Most fields in this chunk describe 16-bit raw CR register fields with masks like `0x0000FFFFL`; some fields still use 32-bit-style masks such as `0xFFFF0000L` or `0x00008000L` depending on the register field width.
- `RAWAONLANE3` coverage includes RX phase adjustment, DFE VDAC/reference levels, MPLL coarse tune, startup/adaptation done flags, adaptation control words, fast flags, MPLL disable, signal-detect filtering/calibration, RX override outputs, DCC calibration codes, firmware configuration bits, lane transceiver mode, and TX DCC controls.
- `RAWAONLANEX` repeats the generic lane version of the same RX/adaptation/calibration surface. It includes additional early groups visible in this chunk such as `AFE_ATT_IDAC_OFST`, `AFE_CTLE_IDAC_OFST`, `RX_ADPT_IQ`, `RX_ADAPT_FOM`, DFE phase/ref-level offsets, then the same fast flags, override, signal-detect, DCC, firmware, and transceiver-mode fields.
- `SUPX` digital coverage includes ID code fields, reference-clock override input, MPLLA/MPLLB div/HDMI clock override input, MPLLA/MPLLB override input fields, SSC peak/step-size fields, charge-pump override fields, supervisor override input/output, level override/input, ASIC input mirrors, MPLLA/MPLLB power-control status/timers/calibration/DAC output, clock/reset power-up timing, RTUNE configuration/status/set values, and analog override outputs.
- `SUPX` analog coverage includes prescaler control, RTUNE control, bandgap controls, switch power measurement, MPLLA/MPLLB analog misc/override/ATB/control/reserved registers, PMIX controls, charge-pump settings, and analog status fields.
- The ending `LANEX` coverage begins the generic lane ASIC override block: `ASIC_LANE_OVRD_IN`, full `ASIC_TX_OVRD_IN_0`, and partial `ASIC_TX_OVRD_IN_1`.

These macros are data definitions rather than callable APIs. Their spelling is still ABI-like inside the driver because AMD register helper macros rely on exact token pasting of register names, field names, `__SHIFT`, and `_MASK`.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time behavior is macro substitution.

The typical consuming flow is:

1. Display/DC resource code includes `dpcs_4_2_0_offset.h` and this matching `dpcs_4_2_0_sh_mask.h`.
2. Register helpers choose a DPCS register address or CR index from the offset header.
3. Field helpers paste the register and field tokens to locate the `__SHIFT` and `_MASK` constants from this file.
4. Read-modify-write code clears a field with `_MASK`, shifts a new value by `__SHIFT`, and writes the combined register value.
5. Read paths mask and shift hardware values back into logical field values.

The chunk therefore affects runtime behavior indirectly. A bad constant here would not create control-flow branches in this file, but it could make later PHY programming code touch the wrong hardware bit or misinterpret status.

## State And Data Effects

- The header itself has no mutable software state and no side effects.
- The constants describe mutable DPCS hardware state in CR4 raw always-on lane, generic lane, and supervisor PHY registers.
- RX state represented here includes signal-detect setup and results, LOS mask control, slicer controls, VGA/CTLE/ATT/DFE adaptation values, DFE tap readbacks, DCC calibration codes, VREF/IOFF/ICONST calibration values, RX IQ/phase-adjust values, and fast-adaptation status flags.
- TX state represented here includes TX/RX lane override inputs, TX DCC bank address/data/control/config, generic `LANEX` TX request/pstate/rate/width/MPLLB/data-enable overrides, and partial `ASIC_TX_OVRD_IN_1` fields for nyquist data, disable, beacon enable, transmit enable, main cursor, async driver, and VREG driver bypass override.
- Supervisor state represented here includes reference clock selection/status, MPLLA/MPLLB enable/reset/calibration/divider/SSC/PMIX controls, clock-gating and power-up timing, bandgap and RTUNE calibration controls, analog override outputs, ASIC input mirrors, and power-control state-machine/status bits.
- Many groups follow paired value/override-enable conventions, such as `*_OVRD_VAL` plus `*_OVRD_EN`, clock override value plus enable, and TX control value plus `*_OVRD_EN`. Consumers must program these pairs coherently for an override to be effective.
- Several groups expose readback/status rather than programmable controls, for example `*_STAT`, `*_ASIC_IN`, `*_OVRD_OUT`, `*_DONE`, `*_ACK`, `*_STATE`, calibration code, and analog status fields.

## Dependencies

- The direct companion address table is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h`. For example, it defines offsets for `ixDPCSSYS_CR4_SUPX_DIG_RTUNE_CONFIG` at `0x8081`, `ixDPCSSYS_CR4_SUPX_DIG_ANA_MPLLA_OVRD_OUT_0` at `0x808c`, and `ixDPCSSYS_CR4_LANEX_DIG_ASIC_TX_OVRD_IN_1` at `0x9002`.
- In this tree, `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c` includes both `dpcs/dpcs_4_2_0_offset.h` and `dpcs/dpcs_4_2_0_sh_mask.h`.
- Related generated DPCS variants such as `dpcs_4_2_2_sh_mask.h` and `dpcs_4_2_3_sh_mask.h` contain matching register families with similar field names. Those files are useful for comparison but are separate ASIC/IP revisions.
- The chunk depends on AMD display register-helper conventions that construct field macro names by token pasting. Changing register prefixes such as `DPCSSYS_CR4_RAWAONLANE3`, `DPCSSYS_CR4_RAWAONLANEX`, `DPCSSYS_CR4_SUPX`, or `DPCSSYS_CR4_LANEX` would break those consumers.
- Hardware sequencing rules, firmware ownership, timing delays, polling behavior, and valid value encodings are outside this generated header. This chunk only records bit layout.

## Risks And Invariants

- The primary invariant is register database fidelity. Any wrong shift or mask can silently target the wrong PHY bit.
- `RAWAONLANE3` and `RAWAONLANEX` are distinct naming scopes. The former appears lane-specific, while the latter is a generic indexed lane surface. Consumers must not conflate the two when selecting offsets or indexed register access.
- `MPLLA` and `MPLLB` fields are heavily mirrored. Copying or editing generated constants across A/B blocks risks programming the wrong PLL path.
- Override controls are high risk because a value bit without its matching override-enable bit, or an enable without a sensible value, can leave the physical lane, PLL, reference clock, RTUNE, or analog control path in an unexpected mode.
- Status/readback fields must not be treated as normal writable controls unless the hardware specification says so. Names containing `STAT`, `ASIC_IN`, `OVRD_OUT`, `DONE`, `ACK`, `RESULT`, `STATE`, or calibration-code readbacks are especially likely to be read-only or hardware-owned.
- Reserved masks are explicitly named throughout the chunk. They document bit occupancy but not safe programmable state; consumers should preserve reserved bits in read-modify-write operations.
- The end boundary creates a local false mismatch for `DPCSSYS_CR4_LANEX_DIG_ASIC_TX_OVRD_IN_1`; complete validation must include lines after 100166 for the remaining masks.
- The start boundary creates another local false mismatch for `DPCSSYS_CR4_RAWAONLANE3_DIG_DFE_ODD_REF_LVL`; its comment and shifts occur before the requested range.

## Unresolved Cross-Chunk References

- Lines before 97760 contain the `DPCSSYS_CR4_RAWAONLANE3_DIG_DFE_ODD_REF_LVL` comment and `__SHIFT` definitions. This chunk starts only with its `data_MASK` and `RESERVED_15_8_MASK`.
- Earlier chunks are needed for the preceding `RAWAONLANE3` AFE/DFE setup fields such as DFE phase/ref-level groups that lead into this range.
- Lines after 100166 contain the remaining masks for `DPCSSYS_CR4_LANEX_DIG_ASIC_TX_OVRD_IN_1`, then continue with `ASIC_TX_OVRD_IN_2`, `ASIC_TX_OVRD_IN_3`, and later generic lane TX/RX override blocks.
- Later chunks are needed to see the rest of the generic `LANEX` register family and the file's closing section.
- The driver code that sequences these DPCS fields is outside this chunk, so legal ordering for MPLL power control, RTUNE calibration, bandgap setup, signal-detect calibration, lane adaptation, and TX override programming remains unresolved from this slice alone.


### chunk_587f33075392_0043 lines 100167-102525

# Chunk Research: chunk_587f33075392_0043

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`
Line range: 100167-102525

## Scope

This chunk is a generated AMD DPCS 4.2.0 shift/mask header segment. It contains preprocessor constants only: no functions, structs, enums, storage, runtime branches, or direct register access helpers. The public API exposed by this slice is the set of `#define` symbols that encode field low-bit positions (`__SHIFT`) and already-shifted bit masks (`_MASK`) for CR4 lane and raw-lane DPCS registers.

Within the requested line range there are 2140 visible `#define` entries: 1067 shift constants and 1073 mask constants, with 374 constants referring to reserved fields. The range begins mid-register in `DPCSSYS_CR4_LANEX_DIG_ASIC_TX_OVRD_IN_1` and ends mid-register in `DPCSSYS_CR4_RAWLANEX_DIG_PCS_XF_RX_ADAPT_ACK`.

## API Surface

The exported interface is macro-only. Consumers include this header to build field values, isolate field values from register reads, or preserve unrelated bits during read/modify/write sequences. Register addresses are not supplied here; callers need the matching DPCS 4.2.0 offset header, usually `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h`, for `ix...` or `reg...` address macros.

The naming contract is consistent across the chunk:

- `REGISTER__FIELD__SHIFT` gives the low-bit index for `FIELD`.
- `REGISTER__FIELD_MASK` gives the shifted field mask for `FIELD`.
- Most CR4 lane and raw-lane fields are 16-bit register layouts with masks bounded by `0x0000FFFFL`.
- `RESERVED_*` macros expose reserved bit ranges so generated tables preserve the full hardware layout, but they are not semantic feature flags.

The visible register families are:

- `DPCSSYS_CR4_LANEX_DIG_ASIC_*`: CR4 per-lane digital ASIC override, ASIC input, and ASIC output views for TX, RX, lane loopback, equalization, CDR/VCO, and OCLA state.
- `DPCSSYS_CR4_LANEX_DIG_TX_*`: TX power-control, power-state, DCC DAC, clock alignment, and LBERT fields.
- `DPCSSYS_CR4_LANEX_DIG_RX_*`: RX power-control, VCO calibration, alignment, LBERT, CDR, DPLL, adaptation-control, and statistics fields.
- `DPCSSYS_CR4_LANEX_DIG_ANA_*`: digital-facing analog override/status fields for TX, RX, MPHY, signal detect, DAC, slicer, calibration, phase, and status paths.
- `DPCSSYS_CR4_LANEX_ANA_*`: analog TX/RX register field maps for override measurement, power override, ATB/alternate buses, DCC, term-code control, clocks, CDR/deserializer, slicer, power, signal detect, calibration, ATB measurement, and reserved registers.
- `DPCSSYS_CR4_RAWMEM_DIG_*`: raw memory ROM/RAM common bank reserved fields.
- `DPCSSYS_CR4_RAWLANEX_DIG_PCS_XF_*`: raw-lane PCS/XF TX and RX override, PCS input/output, and the beginning of RX adaptation acknowledgement fields.

## Register Groups And State

Lines 100167-100236 finish the CR4 lane TX override region that started before this chunk. The visible portion completes `ASIC_TX_OVRD_IN_1`, then defines `ASIC_TX_OVRD_IN_2`, `ASIC_TX_OVRD_IN_3`, `ASIC_TX_OVRD_IN_4`, and `ASIC_TX_OVRD_OUT`. These macros model TX override controls for cursor settings, HDMI mode, clock-ready and detect-RX request overrides, inversion, low-power disable, DC-coupling, FIFO/MPHY mode, reset override, TX acknowledgement, and detect-RX result reporting.

Lines 100237-100365 define CR4 lane RX override inputs and outputs. `ASIC_RX_OVRD_IN_0` covers request, data enable, power state, rate, and width override fields. `ASIC_RX_OVRD_IN_1` and `_2` expose reference-load and VCO-load override values. `ASIC_RX_OVRD_IN_3` and `_4` cover CDR tracking/SSC, alignment, clock shift, disable, low-power disable, inversion, AFE/DFE adaptation enables, and termination controls. `ASIC_RX_OVRD_IN_5` provides reset override. `ASIC_RX_OVRD_EQ_IN_0` and `_1` expose equalization attenuation, AFE gain, CTLE boost, DFE tap fields, and `EQ_OVRD_EN`. `ASIC_RX_OVRD_OUT_0` reports acknowledgement, data enable, request, and RX state.

Lines 100366-100505 define observed ASIC-side lane, TX, RX, and equalization inputs/outputs. `ASIC_LANE_ASIC_IN` exposes loopback and RX AC-JTAG state. `ASIC_TX_ASIC_IN_*` maps TX request, state, rate, width, MPLL selection, data enable, nyquist data, disable, beacon, main/pre/post cursor, HDMI mode, and VREG bypass. `ASIC_TX_ASIC_OUT` exposes TX acknowledgement. `ASIC_RX_ASIC_IN_*`, `ASIC_RX_EQ_ASIC_IN_*`, and `ASIC_RX_CDR_VCO_ASIC_IN_*` expose RX request/data/pstate/rate/width, RX reference/VCO load values, CDR/SSC/alignment/termination/adaptation state, equalization settings, and VCO low-frequency state. `ASIC_RX_ASIC_OUT_0` reports RX acknowledgement, data enable, and state.

Lines 100506-100580 add later CR4 lane override registers not adjacent to their earlier family. `ASIC_RX_OVRD_IN_6` covers off-channel calibration, RX-to-TX parallel loopback, RX data enable override, and 8b/10b/10b-pcs mode override fields. `ASIC_TX_OVRD_IN_5` covers TX 8b/10b modes, TX-to-RX serial loopback, gearbox enable, 20-bit data enable, TX user spare bits, and PMA user spare bits. `ASIC_TX_OVRD_OUT_1` reports 10b mode, gearbox enable, 20-bit data enable, and spare-bit outputs. `ASIC_OCLA` exposes OCLA pattern and mask fields.

Lines 100588-100756 define TX power-control state. `TX_PWRCTL_TX_PSTATE_P0`, `P0S`, `P1`, and `P2` describe per-power-state TX settings: main/pre/post cursor values, VREG bypass, bias/driver configuration, pre/post/main override enable fields, async driver control, and related reserved bits. `TX_PWRCTL_TX_PWRUP_TIME_0` through `_5` expose sequencing timers for TX power-up, reset, PLL-to-data, beacon, disable, and margin timings. The `TX_PWRCTL_DCC_*` registers expose CR-bank address/data access, DCC DAC control/range/selection, DAC acknowledgement, and DAC address fields.

Lines 100757-100774 cover TX clock alignment and TX LBERT. `TX_CLK_ALIGN_TX_CTL_0` defines TX word clock alignment, mask, enable, and select fields. `TX_LBERT_CTL` exposes LBERT reset, enable, PRBS select, and seed mode controls.

Lines 100775-100905 define RX power-control state. `RX_PWRCTL_RX_PSTATE_P0`, `P0S`, `P1`, and `P2` encode RX rate, width, data enable, reference-load, VCO-load, VCO low-frequency, CDR tracking, SSC, alignment, clock shift, disable, adaptation enable, and termination behavior for multiple power states. `RX_PWRCTL_RX_PWRUP_TIME_1` through `_3` expose RX sequencing timers for power-up, data request, PLL, calibration, tracking, data enable, adaptation, and related wait windows.

Lines 100906-100997 define RX VCO calibration controls and status. Control registers expose calibration enable/reset, calibration request, direct load values, VCO select, V2I trim, comparator selection, reference settings, range checks, and calibration timers. Status registers report done/ack/timeout/fail state, comparator output, VCO range flags, load values, frequency delta, and fine flags.

Lines 100998-101089 define RX alignment, LBERT, CDR, and DPLL state. The fields include XAUI comma masks, RX LBERT reset/enable/PRBS select, LBERT error count, CDR tracking gains, threshold and phase controls, SSC configuration, PI step and range fields, CDR lock status, DPLL frequency, and frequency bounds.

Lines 101090-101329 define RX adaptation-control configuration and status. `RX_ADPTCTL_ADPT_CFG_0` through `_9` cover AFE/DFE adaptation enables, fixed adapt settings, calibration offset controls, comparator/slicer and PI adjustment enables, adaptation mode, loop gain, timer, step-size, window, accumulation, and termination control fields. `RST_ADPT_CFG` and `ADPT_RESET` expose reset and restart controls. Status registers report attenuation, VGA, CTLE, DFE taps 1-5, data/error VDAC offsets, slicer controls, and error slicer level. DAC selector and CR-bank address/data registers provide indirect access to adaptation DAC controls.

Lines 101332-101488 define RX statistics and match/counter registers. These fields cover load value, data mask, match controls, statistic-control selection, enable, source selection, modes, counters 0-6, sample count, calibration compare clock control, additional match controls, and statistic stop. The counters and masks are state-bearing read or sample controls from the hardware perspective, but this header does not identify access type.

Lines 101489-101505 define MPHY RX controls for PWM and low-speed termination, including PWM enable/disable-style fields, LS termination enable, and analog PWM stable count.

Lines 101506-101886 define digital-facing analog override and status outputs. TX analog override fields cover TX enable/ack, main/pre/post levels, HDMI/MPHY/LPD/invert/clock-ready/detect-RX/reset/data/rate/width/pstate controls, termination code override, TX EQ override, and DCC DAC override outputs. RX analog override fields cover RX request/data/state/rate/width/pstate, reference/VCO load, CDR state, adaptation controls, termination, calibration, DAC selection, AFE/CTLE, scope, slicer, IQ phase/sense, calibration DAC enable, phase-adjust clocking, signal-change enables, analog status, RX termination code, MPHY overrides, signal detect overrides, and additional TX DCC/TX override outputs.

Lines 101887-102290 define CR4 analog lane fields proper. TX analog groups include override measurement, power override, alternate/ATB buses, DCC DAC, DCC control, termination code and clock override control, and miscellaneous TX power/driver/bias fields. RX analog groups include clocks, CDR/deserializer control, slicer control, RX power control, signal detect, calibration, ATB reference and measurement controls, forced ATB selection, and a reserved analog register.

Lines 102291-102296 define raw memory reserved ROM/RAM common bank fields. Each visible raw-memory register is a single full-width 16-bit reserved field.

Lines 102297-102525 start the CR4 raw-lane PCS/XF region. TX override input registers expose reset, request, power state, low-power disable, width, rate, MPLL selection/enable, master MPLL state, detect-RX request, data width/mode, EQ, inversion, and beacon override controls. TX PCS input/output registers expose equivalent PCS-facing state and acknowledgement/result bits. RX override input registers expose RX rate/width/pstate/LPD, AFE/DFE adaptation, loopback, data enable, reset/request override, LOS threshold, adaptation request/continuous/off-channel controls, VCO/ref-load overrides, and low-frequency override. RX PCS input registers expose request, rate, width, pstate, LPD, CDR low-frequency, adaptation, reset, ref-load, VCO-load, and equalization fields. The chunk ends at `DPCSSYS_CR4_RAWLANEX_DIG_PCS_XF_RX_ADAPT_ACK` after its shift definitions, before the corresponding masks.

## Control Flow

There is no executable control flow in this chunk. The effective ordering is generated declaration order:

1. A `//REGISTER` comment introduces a register group when the group starts inside the chunk.
2. The generator emits all visible `__SHIFT` constants for the register.
3. The generator emits the matching `_MASK` constants.
4. The next register group begins.

Runtime sequencing is external. Driver code must combine these constants with register access helpers and hardware-specific ordering rules elsewhere in AMDGPU/DC code. The header alone does not say when to assert overrides, which fields are read-only, which are self-clearing, or which timers/counters require polling.

## Dependencies

This chunk depends on generated-register naming conventions rather than C-level includes. Its field macros are only useful with matching register-address definitions from the DPCS 4.2.0 offset header and with register access helpers elsewhere in the driver.

Hardware semantics are external. Names such as `PSTATE`, `RATE`, `WIDTH`, `MPLL*`, `CDR_TRACK_EN`, `EQ_*`, `RTUNE`, `RX_ADAPT_*`, `LBERT`, `VCO_LD_VAL`, `LOS`, and `ATB` describe hardware concepts, but valid values, units, signedness, reset values, side effects, and access permissions are not encoded in this file.

The chunk also depends on the surrounding file for include guards and generation metadata. Since this is a middle slice, it cannot establish whether these definitions are conditionally guarded, generated from an IP database, or accompanied by warning comments elsewhere in the header.

Related DPCS version headers under `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/`, such as `dpcs_4_2_2_sh_mask.h` and `dpcs_4_2_3_sh_mask.h`, likely contain homologous register families. They are useful for comparison but are not interchangeable because bit assignments and field presence can drift by ASIC version.

## Risks

- Boundary risk: line 100167 starts inside `DPCSSYS_CR4_LANEX_DIG_ASIC_TX_OVRD_IN_1`. The chunk contains only the later masks for that register; its comment, shift definitions, and earlier masks are in the previous chunk.
- Boundary risk: line 102525 stops inside `DPCSSYS_CR4_RAWLANEX_DIG_PCS_XF_RX_ADAPT_ACK`. The shift definitions are visible, but the `RX_ADAPT_ACK_MASK` and reserved mask continue after this chunk.
- Pairing risk: chunk-local tooling that assumes each register has complete shift/mask pairs will misclassify the first and last register groups.
- Hardware corruption risk: incorrect use of these constants can write analog, PLL, CDR, DCC, or power-control fields. A wrong mask may compile cleanly while changing link-training behavior, signal integrity, clock recovery, or power sequencing.
- Reserved-bit risk: the generated header exposes reserved fields. Downstream code should generally preserve reserved bits or leave them untouched unless an AMD hardware sequence explicitly requires a value.
- Access-type risk: the same macro style is used for controls, overrides, acknowledgements, counters, and status fields. This chunk does not distinguish read-only, write-only, write-one-to-clear, sticky, latched, or self-clearing fields.
- Width/encoding risk: many fields are multi-bit encodings (`PSTATE`, `RATE`, `WIDTH`, `EQ_*`, `VCO_LD_VAL`, counters, timers, ATB selections). The masks show bit placement but not legal enumerants or units.
- Variant risk: CR4 lane macro names are highly repetitive across TX/RX, override/ASIC/PCS, and analog/digital blocks. Copying a CR0/CR1/CR2/CR3 or DPCS 4.2.2/4.2.3 symbol into CR4 DPCS 4.2.0 code could compile only if the name exists, but still target the wrong lane or ASIC variant.

## Unresolved Cross-Chunk References

- Previous chunk: `DPCSSYS_CR4_LANEX_DIG_ASIC_TX_OVRD_IN_1` begins before line 100167. The missing fields include its register comment, shift definitions, and earlier masks for the same register.
- Next chunk: `DPCSSYS_CR4_RAWLANEX_DIG_PCS_XF_RX_ADAPT_ACK` continues after line 102525 with its mask definitions, followed by additional raw-lane PCS/XF RX adaptation and lane-number/reserved/ATE fields.
- Whole-file context: include guards, generator provenance, and any top-level warnings are outside this slice.
- Offset context: the matching CR4 register offset definitions are outside this header and must be researched in `dpcs_4_2_0_offset.h` or equivalent generated address headers.
- Call-site context: no driver usage is visible here, so the report cannot resolve which macros are actively used by AMDGPU/DC, which are generated but unused, or which require specific lock, polling, or delay sequences.


### chunk_13a11c1bf455_0044 lines 102526-103385

# Chunk Research: chunk_13a11c1bf455_0044

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`
Line range: 102526-103385

## Scope

This chunk is the closing slice of the generated DPCS 4.2.0 shift/mask header. It contains bitfield `__SHIFT` and `_MASK` preprocessor constants for `DPCSSYS_CR4_RAWLANEX_DIG_*` lane, PCS, FSM, IRQ, PMA, TX control, RX control, and ATE override registers, then closes the header with `#endif`.

The range is data-only C preprocessor content. It contains no functions, structs, enums, inline helpers, or executable statements. It starts inside the `DPCSSYS_CR4_RAWLANEX_DIG_PCS_XF_RX_ADAPT_ACK` register definition: the two `__SHIFT` macros for that register are on lines 102524-102525 outside this chunk, while the two `_MASK` macros are visible here. It ends at the file-level include guard close.

## APIs And Data Defined

- The public API surface is generated `#define` constants named like `DPCSSYS_CR4_RAWLANEX_DIG_<BLOCK>_<REGISTER>__<FIELD>__SHIFT` and `DPCSSYS_CR4_RAWLANEX_DIG_<BLOCK>_<REGISTER>__<FIELD>_MASK`.
- Visible constants describe bit positions and masks within 16-bit CR-style DPCS registers. Most masks occupy low 16 bits and use the `L` suffix, commonly with reserved fields covering the unused upper bits of each register.
- The chunk contains 748 visible `#define` lines and 108 visible register comment headers. Because the first register is entered mid-definition, the visible comment count does not include `DPCSSYS_CR4_RAWLANEX_DIG_PCS_XF_RX_ADAPT_ACK`.
- Register fields follow a repeated value/enable override idiom: `*_OVRD_VAL` or signal value bits are paired with `*_OVRD_EN` bits, allowing test, ATE, firmware, or control logic to force TX/RX/PMA/PCS behavior.

Major visible register families include:

- PCS-XF receive adaptation and equalization: `RX_ADAPT_ACK`, `RX_ADAPT_FOM`, `RX_TXPRE_DIR`, `RX_TXMAIN_DIR`, `RX_TXPOST_DIR`, `LANE_NUMBER`, RX EQ delta IQ override, RX/TX termination control, RX equalizer override registers, phase-2 calibration, RX valid override, and ATE RX/TX override registers.
- PCS-XF ATE and reserved registers: broad ATE override bits for RX/TX reset, request, adaptation enable, data enable, rate, width, pstate, low-power detect, loopback, VCO/ref load values, LOS/LFPS thresholding, continuous adaptation, TX async/beacon/vboost/iboost controls, and master MPLL loop bits.
- Digital FSM control and status: FSM jump/override/break control, memory-address monitor, state/status flags, fast-path RX startup/adaptation/calibration flags, common-calibration status, continuous calibration/adaptation selectors, DCC flags/status, OCLA enables, TX EQ update flag, CR register/memory locks, and RX IQ phase offset.
- IRQ control: one-bit status and clear registers for RX reset/request/rate/pstate/adapt events, TX reset/request events, lane transceiver mode, RX phase-2 calibration request/disable, lane RX-to-TX serial loopback enable, DCC on-demand IRQ, plus two IRQ mask registers.
- PMA-XF bridge and lane control: lane MPLL A/B override input/output, supervisor state override and PMA input, TX/RX PMA request/reset/data/async/beacon/loopback overrides, PMA ACK inputs, lane retune request and acknowledge, MPHY PWM/term/async overrides, and RX adaptation phase-adjust mapping.
- TX/RX control: TX FSM and clock controls, DCC continuous status, TX/RX OCLA observability controls, RX FSM enable/rate-change policy, LOS mask count, RX data-enable override timing, and RX off-cancel/adaptation continuous status.

## Control Flow

There is no runtime control flow in this chunk. The macros become compile-time constants used by register access helpers, register-table definitions, or bitfield update macros in AMD display code.

The typical consuming flow is:

1. A DCN/DPCS implementation includes `dpcs_4_2_0_offset.h` for `ixDPCSSYS_CR4_RAWLANEX_DIG_*` register indices and this header for field shifts/masks.
2. Token-pasting helper macros build a field name from a register and field symbol, then use the `__SHIFT` and `_MASK` constants to compose, extract, or update a bitfield.
3. MMIO or indirect-register helpers use the corresponding `ix...` offset from `dpcs_4_2_0_offset.h` and the mask/shift from this file to read, modify, or write DPCS hardware state.

Incorrect constants in this chunk can therefore redirect later branch decisions indirectly: a status poll can test the wrong bit, an IRQ mask can suppress or expose the wrong event, or an override write can force the wrong lane/TX/RX/PMA signal even though this header itself contains no branches.

## State And Data Effects

- The chunk itself has no mutable software state and performs no reads or writes.
- Its constants define the compile-time contract for hardware register bit layout.
- Hardware state reached through consumers includes lane request/reset handshakes, RX/TX data enable, adaptation and calibration requests, equalization parameters, termination settings, lane/MPLL supervision, PMA retune, TX/RX clocking, IRQ status/clear/mask state, FSM debug/override state, and ATE/test-mode controls.
- Many registers have explicit reserved masks. Consumers should preserve reserved bits during read-modify-write operations and should not treat reserved fields as available software state.
- Several fields are single-bit status, clear, mask, or enable bits at bit 0, but not all registers are one-bit: multi-bit value fields include RX adaptation figure-of-merit, TX pre/main/post direction, termination controls, equalizer override values, FSM jump address, IRQ mask aggregates, wait/count controls, LOS thresholds, VCO/ref load values, and PMA phase-adjust maps.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c` includes both `dpcs/dpcs_4_2_0_offset.h` and `dpcs/dpcs_4_2_0_sh_mask.h` for DCN 3.1 resource/register setup.
- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h`; it supplies `ixDPCSSYS_CR4_RAWLANEX_DIG_*` register indices such as `ixDPCSSYS_CR4_RAWLANEX_DIG_FSM_FAST_FLAGS`, `ixDPCSSYS_CR4_RAWLANEX_DIG_IRQ_CTL_IRQ_MASK`, and `ixDPCSSYS_CR4_RAWLANEX_DIG_PMA_XF_TX_OVRD_OUT`.
- Consumers depend on AMD display register helper macros that paste register and field names into the generated `__SHIFT`/`_MASK` symbols. Exact spelling and suffix shape are therefore part of the API.
- Neighbor generated DPCS revisions, including `dpcs_4_2_2_sh_mask.h` and `dpcs_4_2_3_sh_mask.h`, contain closely related field layouts. They can help compare generated style but are separate ASIC contracts.

## Risks And Invariants

- Numeric fidelity is the core invariant. A wrong mask or shift can silently corrupt hardware programming while still compiling cleanly.
- Shift/mask pairs must remain aligned. For each field, `MASK` should cover exactly the bit range implied by `SHIFT` and field width; mismatches would break field composition/extraction macros.
- The chunk begins mid-register. Local validation must account for `DPCSSYS_CR4_RAWLANEX_DIG_PCS_XF_RX_ADAPT_ACK__RX_ADAPT_ACK__SHIFT` and `...__RESERVED_15_1__SHIFT` being outside this line range.
- The file closes at line 103385, so no later chunk completes any definitions after `DPCSSYS_CR4_RAWLANEX_DIG_PCS_XF_TX_OVRD_IN_2`.
- Reserved masks are intentional and should usually be preserved on writes. Treating `RESERVED_*` fields as writable feature bits is risky.
- Status and clear registers have similar names but different semantics, for example `RX_REQ_IRQ` versus `RX_REQ_IRQ_CLR`. Token-pasting or manual selection mistakes can convert a status read into a clear write target, or mask the wrong interrupt source.
- Override value and override enable bits are often adjacent but semantically distinct. Setting only a value bit without the enable bit, or setting an enable bit with an unintended value, can leave hardware behavior unchanged or force an unintended lane state.
- Several independent control domains share similar signal names across PCS, PMA, TX_CTL, RX_CTL, ATE, and IRQ blocks. Prefix preservation is important because fields like loopback, reset, data enable, async enable, and adaptation request recur in different hardware paths.
- Manual edits are high risk because this is a generated register-map header. Corrections should normally come from the authoritative register database or a clearly documented hardware erratum.

## Unresolved Cross-Chunk References

- Lines before 102526 contain the include guard, license, earlier DPCS register families, and the missing `__SHIFT` macros for the opening `DPCSSYS_CR4_RAWLANEX_DIG_PCS_XF_RX_ADAPT_ACK` register.
- Runtime code that actually reads or writes these fields is outside this chunk; this report only sees the generated bit layout, not the call sites or sequencing requirements.
- Field semantics beyond the symbolic names, including reset values, read/write permissions, write-one-to-clear behavior, and hardware side effects, require hardware documentation or consuming code review.
- Absolute register access requires the corresponding `ix...` offsets from `dpcs_4_2_0_offset.h` plus the indirect/MMIO access mechanism used by the DCN 3.1 display code.
- The generator source for this ASIC register header is not visible in the chunk, so the reason for reserved gaps, duplicated idioms, and exact register ordering remains external.

