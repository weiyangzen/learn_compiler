# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_9da2c9beb67a_0001: lines 1-2379
- chunk_1b693a191392_0002: lines 2380-4737
- chunk_102bc8e218ef_0003: lines 4738-7222
- chunk_efdc223e6b86_0004: lines 7223-9584
- chunk_ac86db6bb5ed_0005: lines 9585-11944
- chunk_4cda12461937_0006: lines 11945-14322
- chunk_883af6d9da0e_0007: lines 14323-16703
- chunk_667a8366213a_0008: lines 16704-19125
- chunk_0bd13702d792_0009: lines 19126-21543
- chunk_87a483c1b597_0010: lines 21544-23904
- chunk_d7f5930b0ba3_0011: lines 23905-26296
- chunk_bb4d8a3adf7d_0012: lines 26297-28647
- chunk_92f7da9fdab5_0013: lines 28648-31014
- chunk_f0517628e26a_0014: lines 31015-33377
- chunk_34b0207d1be7_0015: lines 33378-35765
- chunk_5c99a0ae6caa_0016: lines 35766-38171
- chunk_bd4d6fcd1c1d_0017: lines 38172-40610
- chunk_1a83d3200446_0018: lines 40611-42974
- chunk_9d2f3349da5d_0019: lines 42975-45359
- chunk_bd7264729f8a_0020: lines 45360-47711
- chunk_75964d23129e_0021: lines 47712-50069
- chunk_f6e29fd82153_0022: lines 50070-52438
- chunk_ca42f3a78536_0023: lines 52439-54829
- chunk_b1a17b46ff7c_0024: lines 54830-57219
- chunk_8d96dd2c8efb_0025: lines 57220-59666
- chunk_b36c12aac14d_0026: lines 59667-62032
- chunk_dde6fd8f20f1_0027: lines 62033-64416
- chunk_26576d0de69f_0028: lines 64417-66785
- chunk_22f3ca9f4403_0029: lines 66786-69143
- chunk_9aaf83a93853_0030: lines 69144-71503
- chunk_fa78ced2415f_0031: lines 71504-73886
- chunk_7222fd921158_0032: lines 73887-76276
- chunk_f44ad1de8b84_0033: lines 76277-78710
- chunk_6a144c3dc4bf_0034: lines 78711-81104
- chunk_62b37df7f624_0035: lines 81105-83478
- chunk_12bd46210b16_0036: lines 83479-85853
- chunk_460238683934_0037: lines 85854-88216
- chunk_43e08a3f96eb_0038: lines 88217-90576
- chunk_523bef826931_0039: lines 90577-92957
- chunk_861388501669_0040: lines 92958-95334
- chunk_86d784a973c9_0041: lines 95335-97758
- chunk_31bf1e8c2341_0042: lines 97759-100179
- chunk_283b8f12cd34_0043: lines 100180-102539
- chunk_4bf177adb457_0044: lines 102540-103633

## Synthesized Findings

### chunk_9da2c9beb67a_0001 lines 1-2379

# Chunk Research: chunk_9da2c9beb67a_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`  
Line range: 1-2379

## Scope and Role

This chunk is the opening segment of the generated AMD DPCS 4.2.2 register field header. It contains the MIT license header, the `_dpcs_4_2_2_SH_MASK_HEADER` include guard, and C preprocessor definitions for hardware register field shifts and masks. It is not executable code; its public surface is a large set of `#define` constants consumed by AMDGPU display code when composing or decoding memory-mapped register values.

The visible range contains 2,170 `#define` directives: one include-guard macro, 1,090 field `__SHIFT` definitions, and 1,079 field `MASK` definitions. The one-count mismatch is expected in this chunk because the range ends in the middle of `RDPCSTX3_RDPCSTX_CLOCK_CNTL`: its later shift definitions and masks are outside the requested range.

## Visible APIs

- Lines 8-9 define the include guard `_dpcs_4_2_2_SH_MASK_HEADER`.
- Lines 12-54 define CR address/data field masks for `DPCSSYS_CR0` through `DPCSSYS_CR4`. Each CR address and data register exposes a 16-bit field at shift `0x0`.
- Lines 57-228 define `PWRSEQ0` panel/backlight power-sequencer fields for GPIO enable/control/mask/readback, panel sequencing control/state, power-up and power-down delays, reference dividers, backlight PWM control, PWM period, PWM group locking, and a full-width spare register.
- Lines 229-400 repeat the same power-sequencer API shape for `PWRSEQ1`.
- Lines 401-1038 define a full `RDPCSTX0` transmitter/register block under `dpcssys_dpcs0_rdpcstx0_dispdec`.
- Lines 1040-1677 define the same full transmitter field set for `RDPCSTX1`.
- Lines 1679-2316 define the same full transmitter field set for `RDPCSTX2`.
- Lines 2318-2379 begin `RDPCSTX3`, completing `RDPCSTX3_RDPCSTX_CNTL` and starting `RDPCSTX3_RDPCSTX_CLOCK_CNTL`; this register continues beyond the chunk.

The macros follow the local AMD register-header naming convention:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset to shift an unmasked field value.
- `<REGISTER>__<FIELD>_MASK` gives the already-positioned bit mask.
- Register names are instance-qualified (`PWRSEQ0`, `PWRSEQ1`, `RDPCSTX0`, `RDPCSTX1`, `RDPCSTX2`, `RDPCSTX3`) so callers can select the intended hardware block at compile time.

## Register Families

The `PWRSEQ0` and `PWRSEQ1` blocks expose panel power and backlight state. The GPIO registers define controls for `VARY_BL`, `DIGON`, and `BLON`, including enable bits, TX/RX/pull-up configuration, mask and receive fields, and A/Y output/readback bits. The panel sequencing registers define target state, sync enable, digital-on, backlight-on, override, polarity, current state, done status, delay timers, and reference dividers. The backlight PWM registers expose active count, fractional mode, enable, frame-start synchronization, post-frame-start update delay, period, period bit count, lock/update-pending state, update-at-frame-start, readback selection, and master-lock override.

The `RDPCSTX*` blocks define a replicated transmitter control surface. In the complete instances visible here (`RDPCSTX0`, `RDPCSTX1`, `RDPCSTX2`), the API covers:

- Core transmitter control: CBUS/SRAM/TX soft resets, lane bit-order and byte-order controls, per-lane FIFO enables, FIFO start/delay, interrupt masking, TX PLL update request/pending, CR/non-DPALT register block enables, and DPALT block status.
- Clocking: external reference clock enable, per-lane TX clock enables, TX/SRAM/OCLA clock gate controls, clock-on status bits, SRAM clock bypass, and alternate PHY reference clock enable.
- Interrupts: register FIFO overflow, DPALT disable/4-lane toggles, per-lane TX FIFO errors, clear bits, and mask bits.
- CR/PLL/SRAM access: PLL update data/address override, 16-bit CR address/data fields, SRAM memory power disable/force/state, and CR conversion FIFO status.
- Debug and access arbitration: scratch/spare registers, debug selector/count fields, DMCU DPALT disable/force-TX-clock-dis controls, driver access allow/blocked status, OCLA debug source selection, and PHY generic input/output buses.
- PHY controls: reset, TCA/APB reset, HDMI mode, reference range, RTUNE request/ack, reference-clock detection, SRAM init/load/bypass status, power-gating controls, loopback controls, per-lane reset/disable/clock-ready/data-enable/request/ack bits, termination/invert/equalization/high-protection controls, rate/width/detect-RX fields, lane p-state/MPLL/reference-clock controls, MPLLB fractional-N/SSC/multiplier/divider/calibration fields, fuse/equalization fields, RX load values, and VREG/pre-driver controls.

The repeated `RDPCSTX0`, `RDPCSTX1`, and `RDPCSTX2` definitions appear structurally identical in this chunk apart from the instance prefix. `RDPCSTX3` starts with the same pattern but is not complete in this range.

## Control Flow

There is no runtime control flow in this header. The effective control flow is at compile time:

1. A C source includes the ASIC-specific register offset header and this `*_sh_mask.h` header.
2. Register access helpers use offset macros from the companion offset header together with these shift/mask macros.
3. Writers position field values with the `__SHIFT` constants and constrain them with the matching mask.
4. Readers mask a register value and shift it back down to recover field values or status bits.

The hardware-facing sequencing implied by the field names is important even though it is not implemented here. For example, power sequencing code must coordinate panel target-state bits with done/state readbacks and delay/reference-divider registers; transmitter code must coordinate resets, clock enables, FIFO start, PLL update request/pending, PHY request/ack, and DPALT access/status bits in a safe order. This chunk only names those state bits.

## State Encoded by the Macros

All visible state is encoded as compile-time constants for 32-bit register fields, with most masks written using an `L` suffix. The macros describe writable controls, read-only or status-like fields, and bidirectional handshake fields:

- Reset and enable state: `*_SOFT_RESET`, `*_CLK_EN`, `*_FIFO_EN`, `*_PWR_EN`, `*_PANEL_PWRSEQ_EN`, `*_BL_PWM_EN`.
- Status and handshake state: `*_CLOCK_ON`, `*_PENDING`, `*_DONE`, `*_STATE`, `*_ACK`, `*_STABLE`, `*_CLK_RDY`, `*_RESULT`, `*_DRIVER_ACCESS_BLOCKED`.
- Timing and divider state: panel power-up/down delays, minimum power-down length, PWM period/count, reference dividers, SSC peak/step size, MPLL fractional fields, and byte-order fields.
- Per-lane state: lane 0-3 FIFO enable, bit/byte/pack order, PHY TX reset/disable/data-enable/request/ack, termination, invert, equalization, rate, width, p-state, and generic bus fields.
- Spare/debug state: scratch/spare full-width fields, debug selectors/counters, DMCU DPALT reserved mirrors, and OCLA source selectors.

Because this is generated register metadata, the literal field positions are the state contract. A one-bit shift or mask error would silently target the wrong hardware field.

## Dependencies

- This file depends on the AMDGPU display register-access convention that pairs `*_sh_mask.h` files with matching `*_offset.h` files. The matching offset file in this directory is `dpcs_4_2_2_offset.h`; this chunk does not define register addresses itself.
- It is part of the Linux AMD DRM include tree under `drivers/gpu/drm/amd/include/asic_reg/dpcs`, alongside other DPCS revisions such as `dpcs_4_2_0`, `dpcs_4_2_3`, and older `dpcs_2_*`/`dpcs_3_*` headers.
- Consumers are expected to use Linux/AMDGPU register helper macros or inline code that combines field masks, shifts, and MMIO offsets. Those helpers are outside this chunk.
- The repeated instance prefixes imply dependency on higher-level display topology code deciding which DPCS/RDPCSTX/PWRSEQ instance maps to a connector, PHY, link, or panel at runtime.
- The CR address/data definitions depend on a separate indirect control/register access protocol: this chunk exposes 16-bit fields but not the protocol timing, polling, or error handling.

## Risks and Invariants

- The file is generated hardware ABI data. Manual edits are high risk because mask/shift values must match the ASIC register specification exactly.
- `*_MASK_MASK` names are intentional where the field itself is named `..._MASK`; scripts or readers must not collapse duplicate-looking `MASK` tokens.
- Identically shaped instance blocks should not be deduplicated mechanically unless the entire driver include strategy changes. The instance prefix is part of the macro API and preserves compatibility with generated offset names and register-access call sites.
- Several fields are status or handshake bits (`*_ACK`, `*_PENDING`, `*_CLOCK_ON`, `*_DONE`, `*_STABLE`). Treating them as normal write-only controls in callers could cause broken polling, stalled hardware sequencing, or lost error information.
- Full-width masks such as `0xFFFFFFFFL` appear for scratch, spare, and PLL update override data. On platforms where `long` is wider than 32 bits this is still a 32-bit register mask by convention, so users should keep register values in fixed-width or driver-standard register types.
- This chunk starts the header but does not close the include guard. Any standalone extraction of only lines 1-2379 is not a compilable header fragment.
- The line range ends mid-register in `RDPCSTX3_RDPCSTX_CLOCK_CNTL`, after the `RDPCS_SRAMCLK_EN__SHIFT` macro and before the remaining shift definitions and all masks for that register.

## Unresolved Cross-Chunk References

- `RDPCSTX3_RDPCSTX_CLOCK_CNTL` continues after line 2379. The following chunk is needed for its remaining shifts and masks.
- The rest of the `RDPCSTX3` block, and likely later `RDPCSTX*`/DPCS blocks, are not visible here. Full instance coverage cannot be concluded from this chunk alone.
- The include guard terminator and any trailing generated definitions are outside this range.
- The companion register offsets in `dpcs_4_2_2_offset.h` are not part of this chunk, so this report cannot map any field macro to a concrete MMIO address.
- The actual call sites that read or write these fields are outside the header. Determining access ordering, lock context, polling timeouts, and valid field values requires cross-referencing AMDGPU display code and the hardware specification.


### chunk_1b693a191392_0002 lines 2380-4737

# Chunk Research: chunk_1b693a191392_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`
Line range: 2380-4737

## Scope

This chunk covers generated shift and mask macros for the AMD DPCS 4.2.2 register header. It contains 2,177 `#define` entries: 1,083 `__SHIFT` macros and 1,094 `_MASK` macros. There is no executable C control flow in this range; the exported surface is the set of preprocessor constants used by AMD display/DC register access code to encode and decode hardware register fields.

The chunk starts in the middle of the `RDPCSTX3_RDPCSTX_CLOCK_CNTL` register field list and ends in the middle of the `DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED*` reserved-register sequence. It also contains complete address-block sections for `dpcssys_dpcs0_rdpcstx4_dispdec`, `dpcssys_dcio_dcio_dispdec`, and `dpcssys_dcio_dcio_chip_dispdec`, plus the beginning of `dpcssys_dcio_dcio_uniphy1_dispdec`.

## APIs and Exported Constants

- Register-field APIs are generated as paired constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. Consumers can compute a field value with `(reg & MASK) >> SHIFT` or prepare a write value with `(value << SHIFT) & MASK`.
- `RDPCSTX3_*` macros continue the third RDPCS TX block. Visible registers include clock control, interrupt control, TX PLL update data/address/data, SRAM control, scratch/spare, `CNTL2`, DMCU DPALT block control, debug config, PHY control registers `PHY_CNTL0` through `PHY_CNTL17`, PHY fuse registers, PHY RX load value, DPALT PHY control, DPALT control, `DEBUG_CONFIG2`, `RDPCS_CNTL3`, and TX PLL update override registers.
- `RDPCSTX4_*` macros provide the equivalent register-field namespace for the fourth RDPCS TX block. Unlike `RDPCSTX3`, this chunk includes the full `RDPCSTX4_RDPCSTX_CNTL` register from its first shift field through the later PHY, DPALT, debug, and PLL override blocks.
- `DC_GENERICA`, `DC_GENERICB`, `DCIO_CLOCK_CNTL`, `DC_REF_CLK_CNTL`, `UNIPHY[A-E]_*`, `DCIO_WRCMD_DELAY`, `DC_PINSTRAPS`, `INTERCEPT_STATE`, `DCIO_BL_PWM_FRAME_START_DISP_SEL`, GSL/genlock pad controls, and `DCIO_SOFT_RESET` define general DCIO/display decode field masks.
- `DC_GPIO_*` macros define GPIO, DDC, HPD, GENLK, power-sequence, pad-strength, AUX, RX enable, pull-up, and related field masks for the DCIO chip block. These include register families such as `DC_GPIO_GENERIC_*`, `DC_GPIO_DDC[1-5]_*`, `DC_GPIO_DDCVGA_*`, `DC_GPIO_GENLK_*`, `DC_GPIO_HPD_*`, `DC_GPIO_PWRSEQ[0-1]_EN`, `DC_GPIO_TX12_EN`, `DC_GPIO_AUX_CTRL_[0-5]`, `DC_GPIO_RXEN`, and `DC_GPIO_PULLUPEN`.
- `PHY_AUX_CNTL` and `DC_GPIO_AUX_CTRL_5` fields are directly shaped for the AMD DC DDC/AUX register tables. For example, `ddc_regs.h` composes `DC_GPIO_AUX_CTRL_5__DDC_PAD##cd##_I2CMODE##mask_sh` through DDC mask/shift list macros.
- `AUXI2C_PAD_ALL_PWR_OK` exports per-AUX/I2C PHY power-good status bits for PHY 1 through PHY 6.
- `DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED0` through `RESERVED14` expose full-register reserved fields with shift `0x0` and mask `0xFFFFFFFFL`; the sequence continues beyond this chunk.

## Control Flow

There is no runtime control flow, function call, branching, or data-structure mutation in this chunk. The effective control-flow contract is compile-time macro expansion:

1. ASIC-specific register list headers include this file through the AMD display register stack.
2. Higher-level macros such as `REG(...)`, `SF_DDC(...)`, `REG_FIELD(...)`, and register-list initializers paste register and field names.
3. The pasted names resolve to the `__SHIFT` and `_MASK` constants from this header.
4. Runtime register helpers use those constants to build masks, shifts, and typed register tables for MMIO read/write paths.

The ordering in the file is still meaningful for maintainability and generation validation: comments introduce address blocks and registers, followed by all shift definitions and mask definitions for that register. Repeated RDPCS TX blocks are structurally parallel, so consumers can select a transmitter instance by using the matching register namespace.

## State and Data Model

- This chunk does not allocate or mutate state. It defines preprocessor symbols in the global include namespace guarded by the file-level include guard declared earlier in the file.
- The represented state is hardware register layout: bit positions, bit widths, lane numbering, status bits, control bits, reset/power-gate controls, FIFO controls, DPALT controls, AUX/DDC pad controls, HPD GPIO state, and reserved register words.
- Single-bit fields have masks with one set bit at the corresponding shift. Multi-bit fields use contiguous masks, for example lane control bundles, voltage/pre-emphasis tuning fields, TX width fields, AUX hysteresis/VOD tuning fields, and GPIO mux/strength controls.
- `RDPCSTX3` and `RDPCSTX4` state is lane-oriented. Many fields repeat for TX lanes 0-3 with regular spacing, especially reset/disable/clock-ready/data-enable/request/acknowledge fields and per-lane training/tuning controls.
- DCIO GPIO state is connector-oriented. DDC, HPD, AUX, and pull-up fields repeat across logical connectors or PHY pads, with masks for enable, input/output value, mask, pull-down/pull-up, receive enable, and I2C/AUX pad mode.

## Dependencies

- This header depends only on the C preprocessor and the outer include guard in `dpcs_4_2_2_sh_mask.h`; this chunk itself has no includes.
- It is paired with address/register offset headers for the same ASIC family, typically `dpcs_4_2_2_offset.h`, because shift/mask constants are useful only with the matching MMIO register addresses.
- AMD display/DC register table code depends on the exact generated names. Token-pasting helpers in headers such as `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/ddc_regs.h` derive symbol names like `DC_GPIO_DDC1_MASK__DC_GPIO_DDC1DATA_PD_EN_MASK` and `DC_GPIO_AUX_CTRL_5__DDC_PAD1_I2CMODE__SHIFT`.
- Register access helpers elsewhere in the AMDGPU driver assume Linux fixed-width integer types and 32-bit register values; masks in this chunk are written with an `L` suffix and are intended to fit in 32-bit register fields.
- Hardware semantics for each bit are external to this generated header. The comments and names identify registers/fields, but valid sequencing, reset timing, read-only versus write-one-to-clear behavior, and side effects are determined by DCN/DPCS hardware documentation and driver code outside this chunk.

## Risks and Invariants

- Name stability is a hard ABI between generated headers and driver token-pasting macros. Renaming a register or field macro without updating all generated register-list users will fail compilation or, worse, select an unintended field if a similarly named macro exists.
- Shift/mask pairing must remain exact. A bad mask, stale shift, or off-by-one lane field can corrupt unrelated register bits in MMIO writes.
- This chunk starts after the first several `RDPCSTX3_RDPCSTX_CLOCK_CNTL` shift fields. Any validator or merge step must combine this chunk with the previous chunk before judging the completeness of that register.
- `RDPCSTX3` and `RDPCSTX4` are near-duplicate namespaces. Copy-generation mistakes are easy to miss because the field shapes are intentionally similar but refer to different hardware transmitter instances.
- Multi-bit fields require callers to mask shifted values before writes. The header only defines the valid bit window; it does not constrain values.
- Several registers include status or clear fields, such as interrupt FIFO errors, update-pending bits, power-stable bits, clock-ready bits, and error-clear fields. Treating all fields as ordinary read/write controls would be unsafe; the correct access behavior is external.
- Reserved full-register masks for `DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED*` expose `0xFFFFFFFFL` fields. Driver code should not infer that writing arbitrary values is safe merely because the mask covers all bits.
- Generated headers are usually not hand-edited. Manual edits risk desynchronizing this file from AMD's register database and sibling ASIC versions.

## Unresolved Cross-Chunk References

- Lines before 2380 contain the beginning of `RDPCSTX3_RDPCSTX_CLOCK_CNTL` and all of `RDPCSTX3_RDPCSTX_CNTL`; this chunk only has the tail of the clock-control shifts plus all clock-control masks.
- Lines after 4737 continue `DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED15` and later reserved entries. The complete size and end of the `dpcssys_dcio_dcio_uniphy1_dispdec` address block are outside this chunk.
- The file-level include guard, SPDX/license block, and early address-block context are outside this chunk but apply to it.
- The matching register offset definitions and the higher-level AMD display register initialization tables are outside this chunk. They are needed to map these masks and shifts to actual MMIO addresses and runtime structs.
- Semantic sequencing for PHY power, DPALT mode, PLL updates, FIFO control, AUX/DDC pad selection, GPIO enables, and interrupt clearing is not encoded here and must be researched in the driver code that consumes these constants.


### chunk_102bc8e218ef_0003 lines 4738-7222

# Chunk Research: chunk_102bc8e218ef_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`
Line range: 4738-7222

## Scope

This chunk is a middle slice of the generated AMD DPCS 4.2.2 shift/mask header. It contains only C preprocessor `#define` constants and register-block comments; there are no functions, structs, enums, executable statements, or include-guard boundaries in this range.

The chunk starts inside the `DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED*` macro series at reserved register 15 and continues through complete reserved macro-control blocks for `UNIPHY2`, `UNIPHY3`, and `UNIPHY4`. It then enters the `dpcssys_cr0_rdpcstxcrind` address block and defines bit shifts and masks for CR0 supervisor digital/analog PLL, reference clock, RTUNE, ASIC interface, lane0 TX override, TX power control, DCC DAC, clock alignment, LBERT, and the start of RX statistic match-control fields.

The requested range ends mid-register at `DPCSSYS_CR0_LANE0_DIG_RX_STAT_MATCH_CTL0`: its four `__SHIFT` macros are visible in this chunk, while the matching `*_MASK` macros begin on line 7223 outside the range.

## APIs And Data Defined

- The public API is a generated macro namespace of `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` constants.
- Shift constants are small bit positions such as `0x0`, `0x8`, or `0xf`; mask constants are hexadecimal bit ranges with an `L` suffix, commonly 16-bit masks for CR0 register fields and full 32-bit masks for UNIPHY reserved macro-control registers.
- The chunk contains 2,077 visible `#define` lines spanning 396 visible register names. Most complete fields appear as paired shift/mask definitions, except the final partial `DPCSSYS_CR0_LANE0_DIG_RX_STAT_MATCH_CTL0` boundary.
- `DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED15` through `RESERVED57`, and all `DCIO_UNIPHY2/3/4_UNIPHY_MACRO_CNTL_RESERVED0` through `RESERVED57`, each expose one full-register field named `UNIPHY_MACRO_CNTL_RESERVED` at shift `0x0` with mask `0xFFFFFFFFL`.
- `DPCSSYS_CR0_SUP_DIG_*` macros expose supervisor digital control/status fields for ID code, reference clock override, prescaler override, PLL A/B override and ASIC input state, spread-spectrum clocking peak/stepsize values, charge-pump controls, supervisor override input/output, level controls, debug selection, bandgap, RTUNE, and analog override outputs.
- `DPCSSYS_CR0_SUP_ANA_*` macros expose analog control fields for prescaler, RTUNE, bandgap, switch power measurement, MPLLA/MPLLB miscellaneous controls, override controls, ATB measurement selectors, PLL control registers, and reserved analog control registers.
- `DPCSSYS_CR0_SUP_DIG_MPLLA_MPLL_PWR_CTL_*` and matching `MPLLB` macros define MPLL power-control override, status, DAC max range, lock/stable/power timers, calibration, analog DAC output, and spread-type fields.
- `DPCSSYS_CR0_LANE0_DIG_ASIC_*` macros define lane0 ASIC-facing override/input/output bitfields for lane loopback, TX request/pstate/rate/width/data enable, MPLLB select, RX detect, disable/reset/invert/LPD, TX cursor/pre/post controls, HDMI mode, DC coupling, PMA FIFO, MPHY mode, repeater/master-lane signalling, shift acknowledgement, and RX override/status fields.
- `DPCSSYS_CR0_LANE0_DIG_TX_PWRCTL_*` macros define TX power-state bitfields for P0, P0s, P1, and P2, plus TX power-up timing, RX-detect timing, DCC CR bank address/data, DCC DAC controls, DAC range/select/ack/address.
- The final visible TX/RX utility macros cover TX clock alignment (`TX_NUM_2UI_SHIFTS_*`, `TX_FIFO_BYPASS`), TX LBERT pattern/error controls, RX statistic load value, RX data mask, and the first four shift definitions for RX statistic match control 0.

## Control Flow

There is no runtime control flow inside this chunk. It is compile-time data used by driver code that reads, writes, or updates hardware registers.

The typical consuming flow is:

1. DPCS/DCN AMDGPU display code includes this `*_sh_mask.h` header together with the corresponding DPCS offset header.
2. Register helper macros token-paste register and field names to find `__SHIFT` and `_MASK` constants.
3. Callers use the shift/mask constants to construct field values, isolate field values from MMIO reads, or update bitfields without disturbing neighboring bits.
4. Hardware state changes occur only in the consuming register-access code, not in this header.

Because these macros are consumed through preprocessor token construction, naming is part of the API. A field rename can break compilation even when the numeric mask stays unchanged.

## State And Data Effects

- This chunk has no mutable state and performs no reads or writes.
- Consumers use the constants to affect DPCS hardware state, especially UNIPHY macro reserved registers, CR0 supervisor PLL/reference-clock control, analog PLL and bandgap state, RTUNE calibration, lane0 TX/RX overrides, and TX power sequencing.
- Many supervisor and lane override registers pair a value field with an override-enable field, for example `*_OVRD_EN`, `*_OVRD_IN_EN`, or `EN_*`. Consuming code must set both value and enable bits consistently for manual override behavior.
- Status-style fields such as MPLL FSM/lock/status, RTUNE status, clock-detect results, TX acknowledgements, RX adaptation status, and DCC DAC acknowledgement are read-facing state descriptions. The header does not specify read/write permissions.
- Timing fields such as MPLL lock/stable timers, BG/ref power-up timers, RTUNE counters, and TX power-up/RX-detect timers encode hardware sequencing delays. Incorrect field placement in consumers can alter analog bring-up timing.
- Reserved fields are explicitly represented in many registers. These masks are useful for full-field decode but are risky as write targets unless the hardware specification explicitly permits writing those bits.

## Dependencies

- The matching register-offset header for this ASIC/IP block is expected to provide register addresses for the names whose fields are defined here, likely alongside this file under `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/`.
- Consuming code depends on AMDGPU display register helpers that combine offset constants with these field masks/shifts for MMIO read-modify-write operations.
- The macro naming convention depends on AMD generated-header patterns: `<REG>__<FIELD>__SHIFT` and `<REG>__<FIELD>_MASK`.
- Hardware semantics depend on the DPCS 4.2.2 register database, not this header alone. This file exposes bit positions but not reset values, access permissions, side effects, or required sequencing.
- The CR0 lane0 definitions imply parallel lane/register blocks elsewhere in the oversized header for other lanes or later CR instances; this chunk covers only the visible CR0/lane0 portion.

## Risks And Invariants

- The main invariant is exact bitfield fidelity. A one-bit shift or mask error can silently program the wrong analog, PLL, clock, or lane control bit.
- Shift/mask pairs must remain synchronized. For a field with shift `n`, its mask must cover the same bit range at position `n`; generated consumers usually trust this pairing.
- The final register in range is intentionally incomplete at the chunk boundary. `DPCSSYS_CR0_LANE0_DIG_RX_STAT_MATCH_CTL0__PTTRN_MSK_CR1A_4_0__SHIFT`, `PTTRN_CR1A_4_0__SHIFT`, `DATA_MSK_19_16__SHIFT`, and `SCOPE_DLY__SHIFT` appear here, but their masks are outside this chunk.
- UNIPHY reserved macro-control registers use full 32-bit masks. Automated tooling must not assume all registers in this file are 16-bit just because many CR0 fields use masks no wider than `0x0000FFFFL`.
- A/B PLL blocks are highly symmetric. Copy/paste or generator drift between `MPLLA` and `MPLLB` names can compile but route controls to the wrong PLL.
- Value/override-enable pairs are easy to misuse: setting only the value bitfield without the corresponding override-enable field may have no hardware effect, while setting an override-enable bit with stale value bits can force unintended state.
- Timing and power-control fields affect analog bring-up and link stability; bulk writes that include reserved bits or stale timer fields are higher risk than narrow read-modify-write updates.
- Lowercase analog field names such as `ctr_*`, `ovrd_*`, and `sup_*` coexist with uppercase digital field names. Case changes are ABI-visible to token-pasting macros.

## Unresolved Cross-Chunk References

- Lines before 4738 contain the beginning of the `DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED*` series, including reserved registers 0-14 and the larger context for the `UNIPHY1` address block.
- Lines after 7222 contain the missing masks for `DPCSSYS_CR0_LANE0_DIG_RX_STAT_MATCH_CTL0` and continue into later RX statistic/control registers.
- Register offsets and base indices are not present in this chunk, so absolute MMIO addresses cannot be resolved from this report alone.
- Reset values, access types, volatile/latched behavior, and hardware sequencing requirements are not encoded by these macros and must be taken from the ASIC register specification or consuming driver code.
- Similar definitions for other lanes, CR instances, or DPCS blocks may appear in other chunks; cross-lane symmetry should be verified before assuming lane0 fields apply universally.


### chunk_efdc223e6b86_0004 lines 7223-9584

# Chunk Research: chunk_efdc223e6b86_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`
Line range: 7223-9584

## Scope

This chunk is a generated-style slice of the AMD DPCS 4.2.2 shift/mask header. It is preprocessor data only: there are no functions, structs, enums, conditionals, storage definitions, or executable C statements in the requested range.

The range contains 2,137 `#define` lines, split into 1,067 `__SHIFT` macros and 1,070 `_MASK` macros, plus 225 register-comment markers. The small excess of masks is caused by the chunk starting inside `DPCSSYS_CR0_LANE0_DIG_RX_STAT_MATCH_CTL0`, where several field shifts are immediately before line 7223 while their masks are visible here.

The visible register definitions cover the tail of lane 0 RX statistic/match control, the lane 0 digital and analog TX control/status tail, and most of lane 1 DPCS digital/analog control from ASIC override inputs through RX adaptation/statistics and analog RX/TX override/status groups. The chunk ends after the complete `DPCSSYS_CR0_LANE1_ANA_TX_DCC_CTRL1` definition and before later lane 1 analog TX termination/clock/misc registers.

## APIs And Data Defined

The public API is the macro namespace consumed by AMD display register helpers:

- `DPCSSYS_CR0_LANE*_...__FIELD__SHIFT` gives the bit position of a field.
- `DPCSSYS_CR0_LANE*_...__FIELD_MASK` gives the field mask.
- The matching address macro is not in this file; consumers pair these names with `ixDPCSSYS_...` offsets from `dpcs_4_2_2_offset.h`.

Major visible register families:

- Lane 0 RX statistic block tail: `DIG_RX_STAT_MATCH_CTL1`, `STAT_CTL0/1/2`, `SMPL_CNT1`, `STAT_CNT_0` through `STAT_CNT_6`, `CAL_COMP_CLK_CTL`, `MATCH_CTL2` through `MATCH_CTL5`, and `STAT_STOP`. These define pattern matching, data masks, sample/stat counters, correlation/statistic source selection, valid-loss clear/control, clock enable, sample-count disable, and stop bits.
- Lane 0 digital analog TX override/status: `DIG_ANA_TX_OVRD_OUT`, TX termination code override and clock override, TX equalization override registers 0 through 5, `DIG_ANA_STATUS_0`, DCC DAC override registers, and secondary TX override controls. Fields include TX analog clock/data/refgen/word/MPLL enables, reset/serial enable, data rate, RX detect, override enable, EQ main/pre/post/pull controls, DCC calibration controls, fast start, loopback, and ACJTAG.
- Lane 0 analog TX low-level controls: `ANA_TX_OVRD_MEAS`, `ANA_TX_PWR_OVRD`, `ANA_TX_ALT_BUS`, `ANA_TX_ATB1/2`, `ANA_TX_DCC_DAC`, `ANA_TX_DCC_CTRL1`, `ANA_TX_TERM_CODE`, `ANA_TX_TERM_CODE_CTRL`, `ANA_TX_OVRD_CLK`, `ANA_TX_MISC1/2/3`, and reserved registers. These expose ATB measurement selects, loopback/power/clock/data override bits, DCC DAC controls, termination-code update/reset override bits, vreg/peaking/slew options, and reserved/non-connected fields.
- Lane 1 digital ASIC override and observation blocks: `DIG_ASIC_LANE_OVRD_IN`, TX/RX override inputs and outputs, RX EQ override registers, ASIC input/output readbacks, RX CDR/VCO ASIC input readbacks, added RX/TX override registers 5/6, OCLA clock/data enable, and repeater/master-lane synchronization fields.
- Lane 1 TX power/control and test blocks: TX p-state registers `P0`, `P0S`, `P1`, `P2`; TX power-up timing registers 0 through 5; DCC CR bank address/data and DCC DAC control/range/select/ack/address; TX clock alignment; and TX LBERT control.
- Lane 1 RX power/control and clock recovery blocks: RX p-state registers `P0`, `P0S`, `P1`, `P2`; RX power-up timing registers; RX VCO calibration controls/timing/status; XAUI comma mask; RX LBERT control/error counter; CDR controls/status; DPLL frequency and frequency-bound registers.
- Lane 1 RX adaptation blocks: `DIG_RX_ADPTCTL_ADPT_CFG_0` through `_9`, reset/adaptation status registers for ATT/VGA/CTLE/DFE taps, even/odd DFE data/error VDAC offsets, slicer controls, error slicer level, adaptation reset, DAC control selects, and CR bank address/data.
- Lane 1 RX statistic block: load value, data mask, match controls, stat controls, sample/stat counters, calibration clock control, extended match masks/patterns, and stop control. This mirrors the lane 0 RX statistic block.
- Lane 1 MPHY and analog RX/TX controls: MPHY RX PWM and termination low-speed controls, PWM clock stable counter, analog TX overrides, RX control/power/VCO/calibration/DAC/AFE/scope/slicer/IQ controls, status registers, RX termination and signal-detect overrides, TX DCC DAC overrides, TX override 2, and analog TX measurement/power/ATB/DCC controls through `ANA_TX_DCC_CTRL1`.

## Control Flow

There is no runtime control flow in this chunk. The only sequencing is generated register-map order:

1. Finish an already-open lane 0 RX statistic match register.
2. Finish lane 0 RX statistic controls and lane 0 TX analog override/status/control groups.
3. Define lane 1 ASIC-side override, readback, power, timing, calibration, test, CDR/DPLL, adaptation, statistic, MPHY, analog RX, and analog TX groups.
4. Stop after `DPCSSYS_CR0_LANE1_ANA_TX_DCC_CTRL1`, before subsequent lane 1 analog TX registers.

Runtime sequencing is handled by display/DCN resource and hardware-access code that includes this header and writes MMIO registers through register helper macros.

## State And Data Effects

This chunk has no direct state effects. It does not read or write hardware, allocate memory, take locks, mutate driver objects, or perform validation.

The constants indirectly define how consumers access DPCS hardware state. Fields in this range can affect TX/RX power states, analog clock/data/refgen/reset/serial enables, loopback paths, data rates and lane widths, RX/TX override request/ack paths, RX CDR/VCO/DPLL behavior, adaptation state machines, equalization/termination/DCC calibration, signal detection, MPHY low-speed controls, LBERT test state, counters/status readbacks, and CR-bank/DCC DAC indirect accesses.

Because the file supplies masks and shifts only, correctness depends on pairing these constants with matching offsets and base addresses. A correct field mask used with the wrong `ixDPCSSYS_...` offset can still program unrelated hardware bits.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn315/dcn315_resource.c` includes both `dpcs/dpcs_4_2_2_offset.h` and this `dpcs/dpcs_4_2_2_sh_mask.h`, alongside DCN 3.1.5 offset/mask headers.
- `dcn315_resource.c` also defines `DPCS_BASE__INST0_SEG*` constants used with offset macros to produce absolute register addresses for this DPCS block.
- The matching offset file `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h` contains offsets for registers visible here, for example `ixDPCSSYS_CR0_LANE0_DIG_ANA_TX_OVRD_OUT`, `ixDPCSSYS_CR0_LANE1_DIG_RX_STAT_MATCH_CTL1`, and `ixDPCSSYS_CR0_LANE1_ANA_TX_DCC_CTRL1`.
- The broader AMD display stack consumes these definitions through generated register-access macros and token-pasting conventions; this chunk itself does not identify each final call site because the field names are usually assembled by macro lists rather than referenced as plain text.
- Neighboring ASIC versions such as `dpcs_4_2_0_sh_mask.h`, `dpcs_4_2_3_sh_mask.h`, and `dcn_4_1_0_sh_mask.h` contain analogous DPCS field names and layouts, useful for generation consistency checks but not authoritative for this version.

## Risks And Invariants

- The core invariant is exact pairing between every `__SHIFT` and `_MASK` macro for the same register field. Token-pasted consumers are sensitive to spelling, suffix casing, and numeric bit positions.
- The chunk starts inside `DPCSSYS_CR0_LANE0_DIG_RX_STAT_MATCH_CTL0`; the visible masks for `PTTRN_MSK_CR1A_4_0`, `PTTRN_CR1A_4_0`, `DATA_MSK_19_16`, and `SCOPE_DLY` depend on shift definitions immediately before the requested range.
- Register names are heavily instance-qualified. Lane 0 and lane 1 blocks share many layouts, so copy/generation mistakes can compile while programming the wrong lane or using the wrong field width.
- Several fields are readback/status/ack bits (`*_ACK`, `*_DONE`, `*_STATUS`, `*_RESULT`, `*_VALID`, counter done bits). Treating these as ordinary persistent writable controls would be a consumer-side hardware bug.
- Many fields are override enables paired with override values. Consumers need to set both pieces coherently; writing only the value or only the `*_OVRD_EN` bit can leave hardware-controlled state unchanged or force stale values.
- Power-state and analog control fields influence clocking, reset, refgen, CDR/VCO, DPLL, termination, signal detect, and DCC calibration. Incorrect masks in these areas can cause link-training failure, display instability, hangs, or hard-to-debug analog behavior.
- Indirect CR-bank/DCC DAC controls include address/data/select/request/ack/update fields. Wrong sequencing or mask use can target the wrong internal calibration register.
- Reserved and `NC*` fields are explicitly exposed as masks. Consumers should avoid relying on them unless required by hardware documentation.
- Mixed field-name casing appears in this chunk: generated digital blocks generally use uppercase field names, while some analog TX registers use lowercase names such as `ovrd_dcc_dac_ctrl_sel`. Token-pasting code must preserve exact spelling.

## Unresolved Cross-Chunk References

- The beginning of `DPCSSYS_CR0_LANE0_DIG_RX_STAT_MATCH_CTL0` is before this range, including the shifts paired with the first four masks in this chunk.
- Lane 0 definitions before this range include earlier digital ASIC override, TX/RX power, CDR/DPLL, and adaptation groups that contextualize the visible lane 0 tail.
- Lane 1 analog TX registers after `DPCSSYS_CR0_LANE1_ANA_TX_DCC_CTRL1`, starting with `DPCSSYS_CR0_LANE1_ANA_TX_TERM_CODE`, continue outside this chunk.
- Later lanes and/or file trailer content, including the final include-guard close, are outside this range.
- The authoritative register offsets, base-address expansion, and MMIO accessor behavior are outside this chunk in the offset header and display resource/register helper code.
- Hardware-required ordering for power transitions, calibration, adaptation reset/status polling, LBERT operation, CDR/DPLL setup, signal-detect tuning, and indirect DCC/CR-bank access is not encoded in this macro-only slice.


### chunk_ac86db6bb5ed_0005 lines 9585-11944

# Chunk Research: chunk_ac86db6bb5ed_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`  
Line range: 9585-11944

## Scope

This chunk is a generated AMD DPCS 4.2.2 register shift/mask header slice. It contains C preprocessor `#define` constants only: bit-field `__SHIFT` values and corresponding `_MASK` values for DPCS CR0 lane registers. There are no functions, structs, enums, runtime statements, local variables, or preprocessor conditionals in this line range.

The range starts in the middle of `DPCSSYS_CR0_LANE1_ANA_TX_DCC_CTRL1` definitions, after that register's comment and first field are already outside the chunk. It then completes the tail of lane 1 analog TX/RX definitions, covers most of lane 2 digital and analog shift/mask definitions, and ends in the middle of `DPCSSYS_CR0_LANE2_ANA_RX_PWR_CTRL2` after only its first five `__SHIFT` definitions.

Within the requested range there are 2,142 macro definitions and 218 visible register comment anchors. The surface is mostly lane 2: 193 visible anchors are `LANE2`, while 25 are the lane 1 analog tail. By macro namespace, the range contains both digital (`DIG`, 1,600 macro definitions) and analog (`ANA`, 542 macro definitions) register fields.

## APIs And Register Surface

The exported API is macro-only. Each visible field is exposed through generated tokens of these forms:

- `DPCSSYS_CR0_<LANE>_<REGISTER>__<FIELD>__SHIFT`
- `DPCSSYS_CR0_<LANE>_<REGISTER>__<FIELD>_MASK`

These macros are intended for AMDGPU register helpers and generated register tables that combine a register address from companion offset headers with a field shift/mask from this header.

Major visible register surfaces:

- Lines 9585-9892: tail of `LANE1` analog TX/RX definitions. This includes TX DCC control, termination code and termination clock/control overrides, TX clock override, TX misc/reserved fields, RX clock/CDR/deserializer/slicer/power/squelch/calibration/ATB measurement fields, and RX reserved fields.
- Lines 9893-10364: `LANE2_DIG_ASIC_*` definitions. These expose ASIC-facing lane override input/output and normal ASIC input/output fields for TX, RX, RX EQ, RX CDR/VCO, lane-level signals, OCLA, and extra override output groups.
- Lines 10365-10551: `LANE2_DIG_TX_*` definitions. These include TX power-state programming (`P0`, `P0S`, `P1`, `P2`), TX power-up timing, DCC CR-bank address/data windows, DCC DAC control/range/select/ack/address fields, clock alignment control, and TX LBERT control.
- Lines 10552-10866: `LANE2_DIG_RX_*` power, VCO calibration, alignment, LBERT, CDR, DPLL frequency, and DPLL frequency-bound definitions.
- Lines 10867-11108: `LANE2_DIG_RX_ADPTCTL_*` definitions. These configure and report RX adaptation for ATT, VGA, CTLE, DFE taps, slicer offsets, error levels, adaptation reset, DAC control selection, and adaptation CR-bank address/data windows.
- Lines 11109-11265: `LANE2_DIG_RX_STAT_*` definitions. These define RX statistic/match/load/mask/control/sample-count/stat-count/calibration-comparator/stop fields.
- Lines 11266-11282: `LANE2_DIG_MPHY_*` definitions for RX PWM, low-speed termination, and analog PWM clock-stable count.
- Lines 11283-11663: `LANE2_DIG_ANA_*` definitions. These are digital-to-analog override/status surfaces for TX override outputs, TX termination/equalization/DCC outputs, RX control/power/VCO/calibration/DAC/AFE/scope/slicer/phase/signal-change controls, analog status, RX termination, MPHY, signal-detect, and secondary TX override outputs.
- Lines 11664-11944: `LANE2_ANA_*` definitions. These expose direct analog TX measurement, power override, alternate bus, ATB, DCC DAC/control, termination, TX clock/misc/reserved, RX clock/CDR/slicer, and the beginning of RX power-control fields.

## Control Flow

There is no executable control flow in this chunk. The only ordering is generated register grouping:

1. A register comment names the hardware register.
2. One or more `__SHIFT` macros define bit positions for fields in that register.
3. Matching `_MASK` macros define the bit masks for those fields.
4. The next register comment starts the next group.

Runtime flow is external. Driver code includes this header, selects a register offset from a matching `*_offset.h` file, and uses these shift/mask macros in read/modify/write helpers. Hardware side effects are determined by the target DPCS register, not by this header. Fields named `*_ack`, `*_status`, `*_reset`, `*_ovrd`, `*_en`, `*_pstate`, and indexed CR-bank address/data pairs are especially dependent on downstream access ordering and hardware semantics.

## State Model

This chunk describes hardware-visible state layout rather than software-owned state.

The lane 1 tail models analog PHY state for TX DCC/termination/clocking, TX misc/reserved bits, RX clock/CDR/slicer/power/squelch/calibration, and analog test bus measurement controls. Because the lane 1 `DPCSSYS_CR0_LANE1_ANA_TX_DCC_CTRL1` block begins before line 9585, this chunk does not contain a complete local view of that register.

The lane 2 digital ASIC groups model the boundary between digital lane logic and analog/ASIC-facing control signals. Many fields are explicit override/data pairs, such as `ovrd_*` plus `*_reg` or `*_en` fields. Correct state programming usually requires enabling the override bit and programming the paired data bit or multi-bit value consistently.

The lane 2 TX and RX power/control groups model power-state sequencing, power-up timers, CDR/DPLL/VCO calibration, RX adaptation, built-in link test/error reporting, RX statistic collection, and MPHY low-speed/PWM controls. Several groups are status-oriented, while others are timing or sequencing controls.

The lane 2 digital-to-analog and direct analog groups model the analog PHY state that ultimately drives or observes TX/RX circuitry: TX power, EQ, termination, DCC DAC, ATB measurement, RX AFE/CTLE/VGA/DFE/slicer, signal-detect, CDR/deserializer, VCO, calibration, scope, and phase-adjust controls.

Reserved and `NC*` fields are part of the generated bit layout. They should not be treated as free software state without hardware documentation.

## Dependencies

Direct dependencies are preprocessor-level and external to this chunk:

- Companion generated DPCS 4.2.2 offset headers provide the register addresses corresponding to these field masks/shifts.
- AMDGPU/DC register access macros and helper APIs consume the `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` pairs when packing, masking, updating, or extracting hardware fields.
- Generated register naming must stay synchronized with the ASIC register database and any tables that use token concatenation or exact macro names.
- Hardware documentation or generated metadata outside this file is required for reset values, access permissions, read/write side effects, legal enum values, timing requirements, and whether a field is status-only, write-one-to-clear, latched, indexed, or self-clearing.
- Neighbor chunks provide the incomplete register groups at both boundaries: the beginning of `LANE1_ANA_TX_DCC_CTRL1` before this range and the remaining `LANE2_ANA_RX_PWR_CTRL2` fields after this range.

## Risks And Fragility

- Boundary incompleteness is material. The chunk starts after the `DPCSSYS_CR0_LANE1_ANA_TX_DCC_CTRL1__NC0__SHIFT` and register comment, and it ends before `DPCSSYS_CR0_LANE2_ANA_RX_PWR_CTRL2` masks and later fields. Local shift/mask counts differ because both boundary registers are partial.
- The header is generated and highly repetitive. Manual edits to spelling, lane numbers, field names, or suffixes can break downstream token-concatenation users even if the numeric mask still appears plausible.
- Lane 2 repeats many patterns already present for lane 0/lane 1 in other chunks. Copying code between lanes without changing every `LANE*` token can target the wrong PHY lane.
- Override programming is easy to misuse. Many `ovrd_*` fields only select software-controlled values; the paired `*_reg`, `*_en`, `*_sel`, or value field must be programmed consistently for the override to have the intended effect.
- Indexed CR-bank address/data definitions (`DCC_CR_BANK_ADDR`/`DATA`, adaptation `CR_BANK_ADDR`/`DATA`) imply ordering requirements not represented by masks alone.
- Status and acknowledge-looking fields (`*_ACK`, `*_STATUS`, statistic counters, LBERT errors, VCO status, adaptation status) may have read-clear, write-one-clear, or latch behavior that cannot be inferred from the macro names.
- Reserved and `NC*` masks are visible and numerically valid, but writing them can be unsafe on hardware revisions where reserved bits have undocumented behavior.
- The macros use `L`-suffixed constants and mostly sub-32-bit masks. Consumers must still use the register helper types expected by AMDGPU; ad hoc casts or signed arithmetic can create subtle packing bugs.

## Unresolved Cross-Chunk References

- Previous chunk: the start of `DPCSSYS_CR0_LANE1_ANA_TX_DCC_CTRL1`, including its register comment and `NC0` shift definition, is outside this range.
- Previous chunks: earlier lane 1 analog and digital definitions are needed to understand the full lane 1 register layout and to compare repeated lane patterns.
- Next chunk: `DPCSSYS_CR0_LANE2_ANA_RX_PWR_CTRL2` continues after line 11944 with the remaining shift definitions and all masks, followed by later lane 2 analog RX registers.
- Companion offset/default headers are needed to map these field definitions to register addresses, base indices, and reset values.
- Runtime driver call sites are outside this header. The final per-file report should connect these macros to the AMDGPU/DC DPCS register tables and helper macros that perform actual MMIO reads/writes.


### chunk_4cda12461937_0006 lines 11945-14322

# Chunk Research: chunk_4cda12461937_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`
Line range: 11945-14322

## Scope

This chunk is a generated AMD DPCS 4.2.2 shift/mask header slice. It contains preprocessor constants for hardware register bit fields, not executable C. The visible API is a sequence of `#define` macros whose names encode the DPCS block, register, field name, and whether the value is a `__SHIFT` or `_MASK` constant.

The range starts inside `DPCSSYS_CR0_LANE2_ANA_RX_PWR_CTRL2`: the first four shift fields for that register are before this chunk, while the later shift fields and all masks are visible here. It ends inside `DPCSSYS_CR0_RAWLANE0_DIG_TX_CTL_TX_FSM_CTL`: only that register's shift macros are visible, and its masks continue after this line range.

## APIs And Data Defined

- Defines 2,125 macros in this range: 1,063 `__SHIFT` macros and 1,062 `_MASK` macros. The shift/mask count differs because of the partial `DPCSSYS_CR0_RAWLANE0_DIG_TX_CTL_TX_FSM_CTL` block at the end.
- Covers 254 register prefixes from `#define` names. Of those, 253 have visible register comment headers in this range; `DPCSSYS_CR0_LANE2_ANA_RX_PWR_CTRL2` is a boundary continuation from the previous chunk.
- Defines the trailing part of lane 2 analog RX control. This includes the visible `PWR_CTRL2` fields for loopback, fast-start, DFE, deserializer, and reserved bits, followed by full lane 2 RX squelch, calibration mux, ATB register-reference, ATB measurement/force, and reserved register fields.
- Defines lane 3 ASIC digital interface fields for lane loopback, ACJTAG, TX override inputs, TX override outputs, RX override outputs, TX/RX ASIC-side inputs and outputs, and secondary TX override outputs. Fields include request, power state, rate, width, MPLL selection, data enable, reset, clock-ready, detect-RX request, invert, low-power detect, HDMI/MPHY mode, TX cursor values, async controls, VREG bypass, ACK/status, and serial/parallel loopback controls.
- Defines lane 3 TX power-control and calibration support fields. These include `TX_PSTATE_P0`, `P0S`, `P1`, and `P2` controls, TX power-up timing registers, DCC CR bank address/data, DCC DAC control/range/selection/ack/address, TX clock-alignment control, and LBERT enable/mode fields.
- Defines lane 3 RX statistic and matcher fields. These include load/data masks, match controls, statistic controls, sample/count registers, calibration-comparator clock control, additional match/stat controls, and statistic stop control.
- Defines lane 3 digital-to-analog and analog TX fields. These cover digital analog TX override outputs, TX termination-code overrides, TX EQ override outputs, analog status, DCC DAC override outputs, measurement overrides, TX power overrides, alternate bus/ATB controls, DCC DAC/control registers, termination-code controls, override clock controls, TX miscellaneous fields, and reserved analog TX placeholders.
- Defines RAW common (`RAWCMN`) fields for common digital control, MPLLA/MPLLB override inputs, bandwidth and spread-spectrum override controls, lane FSM extended operation, common control 1, MPLL state control, TX calibration code, SRAM init done, OCLA, supervisor analog override, PCS/FW ID codes, AON common RX/TXDN/TXUP RTUNE values for indexes 0-7, SRAM bitline config, power-gate/supervisor/resource overrides, VREF stats, reference-range override, and miscellaneous configuration.
- Defines RAW lane 0 PCS transfer fields for TX/RX override inputs, PCS inputs/outputs, RX adaptation acknowledgements and figure-of-merit, directed TX pre/main/post cursor values, lane number, ATE override inputs, RX EQ delta/IQ overrides, TX/RX termination controls, RX phase-2 calibration, and extra RX EQ override inputs.
- Defines RAW lane 0 FSM fields for override control, memory/status monitors, fast-path RX startup/adaptation/AFE/DFE/bypass/reference/IQ calibration timing, fast supervisor and TX common-mode/RXDET timing, RX power-up/VCO wait/VCO calibration, common-calibration MPLL status, continuous calibration/adaptation timing, aggregate fast flags, CR lock, TX DCC flags/status, OCLA, TX EQ update flags, RCAL status, and RX IQ phase offset.
- Defines RAW lane 0 interrupt-control fields for RX reset/request/rate/pstate/adaptation IRQs, corresponding clear registers, IRQ mask registers, lane transceiver mode IRQs, RX phase-2 calibration IRQs, lane loopback IRQs, DCC on-demand IRQ, and TX reset/request IRQs plus clears.
- Defines RAW lane 0 PMA transfer fields for lane override in/out, supervisor override/PMA inputs, TX/RX PMA override and PMA input fields, lane RTUNE control, MPHY override in/out, and RX adaptation override output.
- Begins RAW lane 0 TX control with `DPCSSYS_CR0_RAWLANE0_DIG_TX_CTL_TX_FSM_CTL` shift fields for MPLL-off wait time and whether RX detection is allowed in TX power states P2, P1, P0S, and P0.

## Control Flow

There is no runtime control flow in this chunk. The header contributes compile-time constants that are consumed by AMDGPU display/DPCS register access code.

The implicit runtime flow is external:

1. Driver code selects the DPCS 4.2.2 register table for an ASIC/display PHY instance.
2. Companion address macros identify a target MMIO register.
3. Register helper macros use these `__SHIFT` and `_MASK` values to pack field values into writes or extract fields from reads.
4. Hardware responds by changing lane TX/RX state, common PLL state, analog/PMA tuning, calibration state, interrupt state, or diagnostic/status outputs.

Because this file only contains constants, the ordering of the blocks here is organizational rather than an executable sequence.

## State And Data Effects

- This chunk declares no storage, functions, structs, or enums, and it mutates no C state directly.
- The constants indirectly affect MMIO state when included by driver code. Incorrect masks or shifts would route field values into wrong hardware bits while still compiling normally.
- Many fields are override/value pairs, usually following the pattern `<FIELD>` plus `<FIELD>_OVRD_EN` or `<FIELD>_OVRD_VAL` plus `<FIELD>_OVRD_EN`. Runtime callers must set the enable bit consistently with the intended override value.
- Several blocks expose status/ack/clear semantics by name, including TX/RX ACK, detect-RX result, RX adaptation status, DCC DAC ACK, IRQ clear bits, calibration status, and continuous calibration/adaptation status. Consumers must preserve hardware-specific read/clear/write-one semantics defined outside this header.
- Repeated timing/count fields are width-sensitive. Examples include TX power-up timing, RX statistic counters, FSM fast timing controls, IRQ masks, LOS-related IRQ state, MPHY override fields, and TX FSM RX-detect allow bits.
- Lane-instance naming is significant. `LANE2` fields are analog RX lane 2 fields, `LANE3` fields are lane 3 digital/analog TX/RX fields, and `RAWLANE0` fields target raw lane 0. Similar field layouts across lanes should not be treated as interchangeable without the matching address macro.

## Dependencies

- Depends on companion DPCS 4.2.2 register address headers that provide offsets for the register names shown in the comments and macro prefixes.
- Depends on AMDGPU/DC register access helpers that combine offsets, masks, and shifts, such as generated `REG_SET`, `REG_UPDATE`, `REG_GET`, or equivalent call-site macros.
- Depends on the generated AMD hardware register database. This file does not encode legal enum values, reset values, access permissions, or side effects.
- Depends on the naming convention `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`; consumers rely on those generated names matching address/register lists and field programming tables.
- Cross-file users must understand the DPCS domains represented here: lane analog RX calibration and ATB controls, ASIC lane interfaces, TX power/calibration, RX statistic capture, analog TX controls, common MPLL/AON controls, PCS/PMA transfer interfaces, FSM timing/status, and lane interrupt controls.

## Risks And Invariants

- Manual edits are high risk. These macros are hardware ABI data, and most mistakes compile cleanly while causing silent MMIO misprogramming.
- Each complete field should have a matching `__SHIFT` and `_MASK`. This chunk intentionally violates full local pairing at both boundaries: the first visible register has missing earlier shifts from the previous chunk, and the last visible register has masks in the next chunk.
- Reserved and `NC*` masks must remain reserved. Using those fields in normal programming can set undocumented hardware bits.
- Override enable bits must not be confused with override values. A value mask without its corresponding enable may have no effect; an enable bit with a stale value may force unintended PHY behavior.
- Analog, PMA, MPLL, DCC, RTUNE, VBOOST, IBOOST, termination, EQ, loopback, and RX adaptation fields are electrically sensitive. Bad values can destabilize link bring-up, calibration, or signal integrity.
- IRQ clear and mask fields are behaviorally sensitive. Writing the wrong clear/mask bit can drop lane events or leave interrupt sources asserted.
- Counter/timing fields use fixed masks that imply limited bit widths. Callers must clamp or validate values before packing them into these fields.
- Repetition across lane/common/raw-lane blocks should stay generator-synchronized unless the hardware database intentionally diverges layouts.

## Unresolved Cross-Chunk References

- Lines before 11945 contain the `DPCSSYS_CR0_LANE2_ANA_RX_PWR_CTRL2` comment and its first shift macros: `ovrd_dfe_en`, `dfe_en_reg`, `ovrd_deserial_en`, `deserial_en_reg`, and `ovrd_loopback_en`.
- Lines after 14322 contain the masks for `DPCSSYS_CR0_RAWLANE0_DIG_TX_CTL_TX_FSM_CTL`, including `TX_WAIT_MPLL_OFF_TIME`, `TX_P2_ALLOW_RXDET`, `TX_P1_ALLOW_RXDET`, `TX_P0S_ALLOW_RXDET`, `TX_P0_ALLOW_RXDET`, and `RESERVED_15_11`. The next `DPCSSYS_CR0_RAWLANE0_DIG_TX_CTL_TX_CLK_CTL` block also begins after this range.
- Companion register offset definitions are outside this chunk, so this report cannot map these field names to concrete MMIO addresses.
- Driver call sites are outside this chunk, so exact programming sequences for lane power states, PLL selection, DCC calibration, AON tuning, PCS/PMA override handshakes, FSM timing, and IRQ handling remain cross-file references.
- Legal enumerations and reset/default values for fields such as `PSTATE`, `RATE`, `WIDTH`, MPLL selection, EQ/cursor settings, RTUNE values, VBOOST/IBOOST levels, IRQ modes, ATB selections, DCC settings, and calibration modes are not defined here and must be resolved from hardware documentation or higher-level driver tables.


### chunk_883af6d9da0e_0007 lines 14323-16703

# Chunk Research: chunk_883af6d9da0e_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`
Line range: 14323-16703

## Scope

This chunk is a generated-style slice of the AMD DPCS 4.2.2 shift/mask register header. It contains C preprocessor constants for `DPCSSYS_CR0_RAWLANE*` digital lane register fields. There are no functions, structs, enums, variables, include directives, conditional compilation blocks, or executable C statements in this range.

The API surface is macro-only:

- `<REGISTER>__<FIELD>__SHIFT` gives a field's starting bit.
- `<REGISTER>__<FIELD>_MASK` gives the already-positioned bit mask.

The range contains 2,111 `#define` lines over 271 visible register names: 1,053 shift macros and 1,058 mask macros. The imbalance is caused by chunk boundaries. The first visible lines are only masks for the tail of `DPCSSYS_CR0_RAWLANE0_DIG_TX_CTL_TX_FSM_CTL`, while the final line is only the first shift for `DPCSSYS_CR0_RAWLANE3_DIG_PCS_XF_TX_OVRD_IN`.

## APIs And Data Defined

Major macro families visible in this chunk:

- `DPCSSYS_CR0_RAWLANE0_DIG_TX_CTL_*` and `DPCSSYS_CR0_RAWLANE0_DIG_RX_CTL_*`: tail of lane 0 TX/RX control definitions. The visible fields cover TX FSM wait/RX-detect masks, TX clock enable/selection and async beacon wait time, TX DCC continuous status, TX OCLA/UPCS observation enables, RX FSM enable and rate-change behavior, RX LOS mask timing, RX data-enable override timing, RX off-cancel/adaptation continuous status, and RX UPCS observation.
- `DPCSSYS_CR0_RAWLANE0_DIG_PCS_XF_ATE_*` and related PCS tail registers: lane 0 ATE and secondary override fields for RX/TX rate, width, P-state, low-power-detect, loopback, MPLL, async TX enable/data, DETRX request, VBOOST, IBOOST level, TX beacon, LOS LFPS/threshold, adaptation/off-cancel controls, VCO/reference load overrides, RX valid override, and secondary TX data/async/serial-loopback override inputs.
- `DPCSSYS_CR0_RAWLANE1_DIG_PCS_XF_*`: full lane 1 PCS cross-interface block. It defines TX and RX override inputs, live PCS inputs and outputs, ACK/valid/FOM fields, RX-directed TXPRE/TXMAIN/TXPOST fields, lane number, reserved registers, ATE overrides, RX equalization override values, RX phase-2 calibration handshake fields, TX/RX termination controls, master MPLL loop enables, RX valid override output, and secondary TX override inputs.
- `DPCSSYS_CR0_RAWLANE1_DIG_FSM_*`: lane 1 FSM, debug, fast-path, lock, and calibration status fields. These include FSM jump address/enable/start/override/break controls, memory address and FSM status monitors, one-bit fast RX/TX calibration controls, continuous RX calibration/adaptation fast controls, `FAST_FLAGS`, CR register/memory locks, TX DCC flags/status, OCLA selectors, TX equalization update flag, common-calibration RCAL status, and RX IQ phase offset.
- `DPCSSYS_CR0_RAWLANE1_DIG_IRQ_CTL_*`: lane 1 IRQ status, clear, and mask registers. Visible events include RX reset, RX request, RX rate, RX P-state, RX adaptation request/disable, lane transceiver mode, RX phase-2 calibration request/disable, RX-to-TX serial loopback enable, DCC on-demand, TX reset, and TX request. Most per-event registers expose bit 0 plus reserved upper bits; `IRQ_MASK` and `IRQ_MASK_2` pack multiple mask bits.
- `DPCSSYS_CR0_RAWLANE1_DIG_PMA_XF_*`: lane 1 PMA cross-interface fields for lane override/input/output, support override/input, TX PMA output and PMA input signals, RX PMA output/input signals, lane RTUNE control, MPHY override input/output fields, and RX adaptation PMA output state.
- `DPCSSYS_CR0_RAWLANE1_DIG_TX_CTL_*` and `DPCSSYS_CR0_RAWLANE1_DIG_RX_CTL_*`: lane 1 TX/RX control and status fields corresponding to lane 0's visible control schema, including TX FSM timing, clock control, DCC continuous status, OCLA/UPCS observation, RX FSM behavior, LOS masking, RX data-enable override timing, and off-cancel/adaptation continuous status.
- `DPCSSYS_CR0_RAWLANE1_DIG_PCS_XF_ATE_*`: lane 1 manufacturing/test override fields for RX/TX rate, width, P-state, LPD, loopback, MPLL, async TX, DETRX, VBOOST, IBOOST, TX beacon, LOS, adaptation/off-cancel, VCO/reference load, RX valid, and secondary TX override paths.
- `DPCSSYS_CR0_RAWLANE2_DIG_PCS_XF_*`, `DPCSSYS_CR0_RAWLANE2_DIG_FSM_*`, `DPCSSYS_CR0_RAWLANE2_DIG_IRQ_CTL_*`, `DPCSSYS_CR0_RAWLANE2_DIG_PMA_XF_*`, `DPCSSYS_CR0_RAWLANE2_DIG_TX_CTL_*`, `DPCSSYS_CR0_RAWLANE2_DIG_RX_CTL_*`, and `DPCSSYS_CR0_RAWLANE2_DIG_PCS_XF_ATE_*`: lane 2 repeats the lane 1 schema with the lane index changed. The visible groups cover complete PCS, FSM, IRQ, PMA, TX control, RX control, ATE override, MPLL loop, RX valid override, and secondary TX override definitions for lane 2.
- `DPCSSYS_CR0_RAWLANE3_DIG_PCS_XF_TX_OVRD_IN`: the chunk ends at the first shift macro for lane 3 TX PCS override input, `PSTATE__SHIFT`. The rest of this register and the subsequent lane 3 blocks are outside this range.

## Control Flow

There is no runtime control flow. The requested lines are unconditional preprocessor declarations and register group comments. The only ordering is generated register-map ordering: a `//<REGISTER>` comment is followed by that register's shift macros and then its mask macros.

Downstream behavior is supplied by AMDGPU/DC code that includes this header, pairs these field constants with matching DPCS 4.2.2 register offsets, and uses register read/write or read-modify-write helpers to program hardware.

## State And Data Effects

This chunk has no direct state effects. It does not access MMIO, allocate memory, mutate driver data, acquire locks, poll hardware, or define storage.

The macros indirectly describe hardware state layout:

- PCS and PMA cross-interface fields describe override and observed signal paths for reset, request, P-state, LPD, width, rate, data enable, async data, valid, clock, ACK, loopback, term, equalization, and PMA control/status signals.
- ATE fields expose test/manufacturing override value and enable bits. Most override registers pair a value bit or small value field with an `*_OVRD_EN` bit.
- IRQ fields define status, clear, and mask bit locations for lane state changes and calibration/link events.
- FSM fields expose debug and calibration sequencing controls, including forced jumps, command start, break, state monitoring, CR locks, fast-path calibration controls, and status flags.
- TX/RX control fields define lane bring-up and observation bit locations for FSM enables, clock selection, LOS timing, data-enable timing, DCC/off-cancel/adaptation continuous status, and OCLA/UPCS observation.

Incorrect constants would compile normally but can cause runtime register accesses to touch the wrong lane field or reserved bits.

## Dependencies

Visible and inferred dependencies:

- The matching register address macros for these names live in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h`, for example `ixDPCSSYS_CR0_RAWLANE1_DIG_PCS_XF_TX_OVRD_IN`, `ixDPCSSYS_CR0_RAWLANE2_DIG_IRQ_CTL_IRQ_MASK`, and `ixDPCSSYS_CR0_RAWLANE3_DIG_PCS_XF_TX_OVRD_IN`.
- Runtime consumers depend on AMDGPU/DC register access helpers that combine the `ix*` address constants with these `*_MASK` and `*__SHIFT` constants.
- The macro namespace is global after inclusion. It assumes translation units do not mix incompatible ASIC shift/mask headers that define the same register field names differently.
- Semantic correctness depends on the external AMD ASIC register database or generator that produced the header. This source slice cannot independently prove the silicon bit assignments.
- `RAWLANE1` and `RAWLANE2` are mechanically repeated lane instances. The header does not provide an indexed abstraction, so callers must select the correct lane-specific offset and field macros.

## Risks And Invariants

- Boundary risk: line 14323 starts inside `DPCSSYS_CR0_RAWLANE0_DIG_TX_CTL_TX_FSM_CTL`. The register comment and all shift macros for this register are before this chunk; only the masks for `TX_WAIT_MPLL_OFF_TIME`, the RX-detect allow bits, and reserved bits are visible.
- Boundary risk: line 16703 starts `DPCSSYS_CR0_RAWLANE3_DIG_PCS_XF_TX_OVRD_IN` with only `PSTATE__SHIFT`. The rest of the lane 3 TX override register, including all masks, is in the next chunk.
- Shift/mask pairs must remain synchronized. A correct-looking macro name with a stale shift or mask would silently corrupt register field operations.
- Many registers include explicit `RESERVED_*` masks. Consumers should preserve reserved bits during read-modify-write sequences unless hardware documentation states otherwise.
- Override fields commonly require both a value and an enable bit. Setting an enable with a stale value, or writing a value without enabling the override, can leave lane state different from caller intent.
- IRQ clear/status names do not encode access semantics such as write-one-to-clear or read-only. Those semantics must come from the hardware documentation or consumer code.
- FSM fast, skip, override, jump, and lock fields can alter calibration sequencing. This header exposes bit positions only; it does not define safe ordering, delays, or readiness checks.
- Repeated RAWLANE schemas are high risk for mechanical edits. A lane-number typo can target the wrong physical lane while preserving a plausible macro name.
- The masks use the `L` suffix and are formatted as 16-bit field masks, often with leading zeroes. Consumers should combine them with appropriately sized register values and avoid sign-sensitive arithmetic assumptions.

## Unresolved Cross-Chunk References

- The file-level license, include guard, generated-file metadata, earlier register families, and most RAWLANE0 definitions are outside this range.
- The beginning of `DPCSSYS_CR0_RAWLANE0_DIG_TX_CTL_TX_FSM_CTL` precedes line 14323; a merged report must stitch its shift definitions and comment from the previous chunk.
- RAWLANE3 continues after line 16703, including the rest of `DPCSSYS_CR0_RAWLANE3_DIG_PCS_XF_TX_OVRD_IN` and subsequent lane 3 PCS/FSM/IRQ/PMA/control groups.
- Matching address constants are outside this file chunk in `dpcs_4_2_2_offset.h`; any caller analysis must pair this shift/mask header with that offset header.
- Runtime sequencing for lane bring-up, IRQ handling, calibration fast paths, ATE overrides, loopback, PMA/PCS handshakes, and reserved-bit preservation is defined by consumer C code or hardware documentation, not by this header slice.


### chunk_667a8366213a_0008 lines 16704-19125

# Chunk Research: chunk_667a8366213a_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`  
Line range: 16704-19125

## Scope

This chunk is part of a generated AMD DPCS 4.2.2 shift/mask register header. It contains preprocessor constants only: no C functions, structs, enums, runtime branches, or executable statements. The visible API is 2,086 `#define` macros: 1,043 `__SHIFT` constants and 1,043 `_MASK` constants across 337 visible register-name groups.

The range begins inside the `DPCSSYS_CR0_RAWLANE3_DIG_PCS_XF_TX_OVRD_IN` register group and ends after the first `__SHIFT` macro for `DPCSSYS_CR0_RAWAONLANE2_DIG_TXRX_OVRD_IN`. It covers:

- Most of the `RAWLANE3` digital PCS/PMA lane interface, FSM, IRQ, TX control, RX control, and ATE override field definitions.
- Complete `RAWAONLANE0` analog/always-on lane field definitions visible from AFE/DFE adaptation through signal-detect, firmware config, lane transceiver mode, and TX DCC config.
- Complete `RAWAONLANE1` analog/always-on lane field definitions for the same visible pattern as lane 0.
- The first half of `RAWAONLANE2`, from AFE/DFE adaptation fields through `LANE_CMNCAL_RCAL_STATUS`, plus the first shift of `TXRX_OVRD_IN`.

## APIs

The exported API is a flat macro namespace used by AMDGPU register programming code:

- `REGISTER__FIELD__SHIFT` gives the bit position for a hardware register field.
- `REGISTER__FIELD_MASK` gives the matching mask, usually for a 16-bit register payload within a 32-bit C literal with the `L` suffix.
- Register ownership is encoded in long generated names such as `DPCSSYS_CR0_RAWLANE3_DIG_PCS_XF_*`, `DPCSSYS_CR0_RAWLANE3_DIG_FSM_*`, `DPCSSYS_CR0_RAWLANE3_DIG_IRQ_CTL_*`, and `DPCSSYS_CR0_RAWAONLANE0/1/2_DIG_*`.

Important macro families in this chunk:

- `RAWLANE3_DIG_PCS_XF_*`: PCS cross-function TX/RX request, reset, P-state, rate, width, low-power, MPLL selection/enable/state, DETRX, beacon, vboost, iboost, RX adaptation, VCO/reference load overrides, lane number, reserved fields, ATE override fields, RX EQ controls, phase-2 calibration, TX/RX termination controls, loopback, data-enable, and async-data override fields.
- `RAWLANE3_DIG_FSM_*`: FSM override controls, memory address and status monitors, fast-path calibration/adaptation controls, fast flags, common calibration MPLL/RCAL status, CR lock, TX DCC flags/status, OCLA, TX EQ update flag, and RX IQ phase offset fields.
- `RAWLANE3_DIG_IRQ_CTL_*`: IRQ status and clear fields for reset return, RX reset/request/rate/P-state/adaptation/phase-2 calibration, lane transceiver mode, RX-to-TX serial loopback, DCC on-demand, and TX reset/request, plus IRQ mask registers.
- `RAWLANE3_DIG_PMA_XF_*`: PMA lane/supervisor/TX/RX override and input fields, lane retune control, MPHY override fields, and RX adaptation override outputs.
- `RAWLANE3_DIG_TX_CTL_*` and `RAWLANE3_DIG_RX_CTL_*`: TX/RX FSM controls, clock controls, DCC/offset-continuous adaptation status, LOS masking, data-enable override, and UPCS/OCLA fields.
- `RAWAONLANE0_DIG_*` and `RAWAONLANE1_DIG_*`: AFE offset, RX adaptation, DFE reference/offset/tap, RX phase/IQ, MPLL coarse tune and disable, power-up done, calibration status, fast flags, adaptation controls, TX/RX disable override, LOS and signal-detect filters, RX override output status, signal-detect calibration/code, VREF/calibration code, RX DCC code banks, TX DCC bank access, MPLL bandgap control, firmware config, lane transceiver mode, RX signal-detect config, and TX DCC config fields.
- `RAWAONLANE2_DIG_*`: the same AFE/DFE/adaptation/fast-flag/common-calibration prefix as lanes 0 and 1, but only up through the first `TXRX_OVRD_IN` shift in this chunk.

These macros do not expose register addresses. They must be paired with the companion `dpcs_4_2_2_offset.h` address definitions and with AMDGPU register helper code that packs or extracts values using the generated shift/mask pair.

## Control Flow

There is no executable control flow in this chunk. The practical compile-time flow is:

1. Driver code includes the DPCS 4.2.2 offset and shift/mask headers for a supported ASIC.
2. Callers choose a register address from the companion offset header.
3. Callers use the matching `__SHIFT` and `_MASK` macros from this file to compose MMIO writes, extract MMIO reads, or update individual fields.

The definition order follows generated hardware register order rather than runtime call order:

1. Continue from the previous chunk into `RAWLANE3` PCS TX override input definitions.
2. Define `RAWLANE3` PCS RX/TX, ATE, FSM, IRQ, PMA, TX control, and RX control field groups.
3. Define `RAWAONLANE0` analog/adaptation/calibration/status/control groups.
4. Repeat the same `RAWAONLANE1` group layout.
5. Start the same `RAWAONLANE2` group layout, ending in the middle of `TXRX_OVRD_IN`.

Within a register group, generated `__SHIFT` macros normally appear before the matching `_MASK` macros. The first group is partial because its comment header and first two shift macros are just before the requested line range. The last group is also partial because only `RX_DISABLE_OVRD_VAL__SHIFT` is inside the requested range.

## State

This header describes hardware register state, not mutable C state. Visible state categories include:

- Link/lane PCS state: TX/RX request and acknowledge, resets, P-state, low-power disable, data width, rate, master MPLL state, MPLL A/B selection/enable, DETRX request/result, and lane number.
- Override state: PCS/PMA override enable/value pairs for reset, request, DETRX, VBOOST, IBOOST, beacon, data enable, async data, serial loopback, RX equalization, TX/RX termination, signal detect, VCO/reference load, TX/RX disable, lane transceiver mode, and MPHY-related controls.
- Calibration and adaptation state: RX AFE/DFE adaptation flags, RX adaptation request/continuous/offcan controls, RX adaptation FOM/IQ/tap/CTLE/VGA/ATT values, phase and slicer controls, fast calibration flags, continuous calibration flags, common MPLL/RCAL status, DCC controls and DCC calibration code banks.
- IRQ state: per-event IRQ bits, clear bits, and mask bits for RX, TX, lane-mode, phase-2 calibration, adaptation, serial loopback, DCC, and reset-return events.
- Monitoring/debug state: FSM memory address and status monitor, OCLA and UPCS OCLA controls, CR lock, stats, firmware MM/adaptation/calibration config fields, and generated reserved fields.
- Analog/power state: MPLL coarse tune, MPLL disable, MPLL bandgap control, initial power-up done, RX VREF generator enable, IOFF/ICONST/VREF calibration codes, signal-detect filters and outputs.

The state transitions implied by names such as reset, request, IRQ clear, calibration start/done, power-up done, DCC control, and override enable are not implemented here. This header only gives field positions and masks; ordering, side effects, polling semantics, write-one-to-clear behavior, and legal values are defined in hardware documentation and driver code outside this chunk.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h` supplies the corresponding register addresses.
- AMDGPU low-level register helper macros/functions are needed to combine these masks and shifts with MMIO read/write operations.
- ASIC-specific display/link training and PHY control code supplies sequencing, lane selection, register access locking, delay/polling, reset ordering, IRQ handling, and value validation.
- Hardware generator metadata or register documentation is required for legal values of multi-bit fields such as `PSTATE`, `WIDTH`, `RATE`, `IBOOST_LVL`, RX LOS thresholds, VCO/reference load values, adaptation control words, DCC code values, signal-detect filter fields, firmware config bits, and lane transceiver mode.
- Adjacent chunks are required to complete the first and last register groups in this line window.

## Risks And Edge Cases

- The first visible register group is incomplete: `DPCSSYS_CR0_RAWLANE3_DIG_PCS_XF_TX_OVRD_IN__RESET__SHIFT` and `__REQ__SHIFT`, plus the register comment, are in the previous chunk. Consumers must not infer a two-field omission from this chunk alone.
- The final visible register group is incomplete: only `DPCSSYS_CR0_RAWAONLANE2_DIG_TXRX_OVRD_IN__RX_DISABLE_OVRD_VAL__SHIFT` appears here; the remaining shifts and all masks are in the next chunk.
- Macro names are very repetitive across `RAWLANE3` versus `RAWAONLANE0/1/2` and across AFE/DFE/DCC calibration banks. A mismatched lane prefix can compile while programming the wrong hardware lane.
- Generated reserved fields such as `RESERVED_15_4` and `RESERVED_15_15` have masks, but writing non-reset values to reserved bits can be unsafe unless the driver has explicit hardware guidance.
- Many fields are side-effecting controls or status acknowledgements, especially reset, IRQ clear, DCC control, calibration, power, and override enable bits. The mask header does not encode read-only/write-only/write-one-to-clear/latch semantics.
- The macros are untyped integer constants. Callers must mask values before shifting, preserve the expected register width, and avoid sign or width assumptions from the `L` suffix.
- Similar field layouts repeat across DPCS generations in sibling headers. Reusing field names or masks across ASIC versions without matching the correct offset and sh/mask header can introduce silent register programming bugs.

## Unresolved Cross-Chunk References

- Previous chunk `chunk_883af6d9da0e_0007` contains the start of `DPCSSYS_CR0_RAWLANE3_DIG_PCS_XF_TX_OVRD_IN`, including the register comment and the `RESET` and `REQ` shift macros immediately before line 16704.
- Previous chunk `chunk_883af6d9da0e_0007` also contains the end of `RAWLANE2`, so whole-file synthesis should distinguish the `RAWLANE2` tail from the `RAWLANE3` body that starts in this chunk.
- Next chunk `chunk_0bd13702d792_0009` continues `DPCSSYS_CR0_RAWAONLANE2_DIG_TXRX_OVRD_IN` with the remaining disable override shifts and masks, then likely continues the rest of the `RAWAONLANE2` pattern.
- Later chunks are needed to determine whether `RAWAONLANE3` repeats the lane 0/1/2 analog pattern and to summarize the full lane coverage of the oversized header.
- Runtime use sites and the companion offset header are needed to determine which of these generated fields are actively programmed by the driver and which are exposed only for completeness.


### chunk_0bd13702d792_0009 lines 19126-21543

# Chunk Research: chunk_0bd13702d792_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`
Line range: 19126-21543

## Scope

This chunk is a generated AMD DPCS 4.2.2 register shift/mask header slice. It contains preprocessor constants for 16-bit-oriented hardware register fields: `*_SHIFT` macros give field bit positions and `*_MASK` macros give raw masks, usually with an `L` suffix. There are no C functions, structs, enums, variables, includes, or executable statements in this range.

The requested range starts in the middle of `DPCSSYS_CR0_RAWAONLANE2_DIG_TXRX_OVRD_IN`, continues through the tail of lane 2, all visible lane 3 definitions, all visible generic `RAWAONLANEX` definitions, and then enters the shared `SUPX` supervisor/PLL/register-control area. It ends inside `DPCSSYS_CR0_SUPX_DIG_CLK_RST_REF_VPHUD`; the following `RTUNE` register blocks are outside this chunk.

## APIs And Data Defined

The API surface is the macro namespace consumed by AMDGPU DPCS register access code. The visible macros follow the generated forms:

- `DPCSSYS_CR0_<BLOCK>_<REGISTER>__<FIELD>__SHIFT`
- `DPCSSYS_CR0_<BLOCK>_<REGISTER>__<FIELD>_MASK`

The chunk contains 316 register comment blocks and 2,102 `#define` lines: 1,052 shift definitions, 1,056 mask definitions, and a few boundary/other field definitions caused by arbitrary chunk boundaries. Major groups visible here:

- Tail of `RAWAONLANE2`: TX/RX disable override, RX loss-of-signal mask count, signal-detect filter and status, RX PMA override outputs, RX signal-detect thresholds/calibration code, VREFGEN enable, IOFF/ICONST/VREFGEN calibration code, RX DCC calibration ICM/IDF/QCM/QDF code registers for bank 0 and 1, TX DCC bank address/data/control, MPLL bandgap control, signal-detect output override/input, firmware/adaptation/calibration config words, lane transceiver mode override/input, RX signal-detect config, and TX DCC config.
- `RAWAONLANE3`: a full per-lane register set for lane 3. It starts with AFE attenuation/CTLE offsets and covers RX adaptation IQ/FOM, DFE summer/phase/data/bypass/error offsets, even/odd reference levels, phase-adjust linear/map values, MPLLA/MPLLB coarse tuning, initial power-up done, ATT/VGA/CTLE/DFE tap adaptation values, adaptation-done status, fast startup/calibration flags, slicer controls, common calibration MPLL/RCAL status, adaptation control words 0-7, MPLL disable, TX/RX disable overrides, LOS/signal-detect controls, RX PMA overrides, calibration code banks, TX DCC access, firmware config, lane mode, and signal-detect/TX-DCC config.
- `RAWAONLANEX`: a generic or broadcast-style lane register set mirroring the lane 3 per-lane layout and field names under the `LANEX` prefix. It provides the same AFE/RX adaptation/DFE/slicer/calibration/override/TX-DCC/firmware/lane-mode/signal-detect macro families for code that targets a lane-agnostic register block.
- `SUPX_DIG`: supervisor digital controls. This includes ID code words; reference clock override; MPLLA/MPLLB divider and HDMI clock override inputs; MPLLA/MPLLB override inputs 0-5; SSC peak and step-size words; charge-pump override and gear-shift override fields; common supervisor override/prescaler/level/debug fields; ASIC input readback fields for MPLLA/MPLLB, divider clocks, HDMI clocks, bandgap, charge pump, level, and general supervisor inputs.
- `SUPX_ANA`: analog supervisor and PLL controls. Visible blocks include prescaler and RTUNE control, bandgap controls, power-measurement switch, MPLLA/MPLLB miscellaneous controls, override controls, ATB measurement selectors, PLL control words, and reserved/test/bypass fields for both MPLL instances.
- `SUPX_DIG_MPLLA/MPLLB_MPLL_PWR_CTL`: digital MPLL power-control/status/timing fields for both MPLLA and MPLLB. These define override selection, feedback/pixel clock enables, fast power-up/lock controls, debug test bus selection, `DIV10_EN`, FSM state, lane select status, output/fb/pclk enable status, calibration/reset/analog-enable/lock status, DAC max range/input, lock/stable timers, gearshift/preset timers, PCLK stable enable/disable and power-down timers, calibration override, analog DAC output, and SSC spread type.
- `SUPX_DIG_CLK_RST_*`: beginning of clock/reset power-up timing controls for bandgap and reference domains, including bandgap supervisor enable, lane enable, kick-start timing/state-update enable, reference VREG fast-start timing, fast wait flags, and the start of reference VPHUD selection/enable.

## Control Flow

There is no local control flow. These macros are compile-time constants only.

Expected consuming flow outside this chunk is:

1. Pick a DPCS register address from the matching generated address header.
2. Use the matching `SHIFT` and `MASK` constants with AMDGPU/DC register helpers for field packing, read/modify/write updates, or readback decoding.
3. For lane blocks, code programs or reads receiver adaptation, DFE, signal detect, DCC, PMA override, lane mode, and calibration state for a concrete lane instance or generic lane selector.
4. For `SUPX` blocks, code programs or reads shared reference clock, PLL, bandgap, prescaler, RTUNE, SSC, charge pump, and MPLL power sequencing state.

This header does not encode legal enum values, register addresses, reset values, access permissions, polling loops, write-one-to-clear behavior, or required hardware sequencing.

## State And Data Effects

This chunk has no storage and changes no software or hardware state by itself. Its constants describe stateful hardware fields that consumers may use to drive DPCS PHY behavior:

- Per-lane RX adaptation and DFE fields describe equalization/calibration values, adaptation completion, and fast-calibration bypass or acceleration flags.
- PMA, signal-detect, LOS, VREFGEN, termination, slicer, and TX/RX disable override fields can force or observe physical receiver/transmitter behavior.
- RX and TX DCC calibration fields expose or program calibration code banks and TX DCC banked address/data access.
- MPLLA/MPLLB lane coarse tune, disable, common-calibration status, and supervisor PLL controls influence clock generation and lane PLL availability.
- Supervisor digital and analog fields describe clock-source overrides, HDMI/divider clock controls, SSC parameters, charge-pump parameters, bandgap/reference power-up timing, RTUNE/prescaler controls, ATB/test measurement selection, and MPLL power-state/status/timing.

Incorrect masks or shifts would not produce compiler errors but can corrupt adjacent hardware fields during read/modify/write operations. Likely symptoms include failed link bring-up, bad receiver adaptation, wrong lane mode, disabled TX/RX paths, unstable signal-detect behavior, broken DCC/RTUNE calibration, incorrect PLL frequency/lock behavior, or unsafe analog override settings.

## Dependencies

- The direct language dependency is the C preprocessor; the file contributes globally visible macros after inclusion.
- These field macros depend on companion DPCS 4.2.2 register address definitions, normally generated in the matching `dpcs_4_2_2_d.h`-style header. This slice does not define MMIO offsets.
- Consumers depend on AMDGPU Display Core/DPCS register helper conventions that pair `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` with address macros and generated register tables.
- Semantic correctness depends on AMD DPCS 4.2.2 hardware metadata. This chunk records bit layout only, not field meanings beyond names, reset defaults, legal values, side effects, access types, or sequencing constraints.
- The repeated lane instances are an important generated contract: lane 3 and `LANEX` mirror earlier lane layouts, and shared code may rely on the same field names under different register prefixes.
- MPLLA and MPLLB supervisor blocks are paired and mostly symmetric. Code that parameterizes over PLL instance depends on these names and field layouts staying aligned.

## Risks And Invariants

- The range is not self-contained. It begins after the first `RAWAONLANE2_DIG_TXRX_OVRD_IN` shift (`RX_DISABLE_OVRD_VAL__SHIFT`) and after that register's comment. It ends after `SUPX_DIG_CLK_RST_REF_VPHUD` masks, just before `SUPX_DIG_RTUNE_DEBUG`.
- Bitfield integrity is the core invariant. Every `*_MASK` must match its corresponding `*_SHIFT` and field width; many registers pack multiple adjacent fields into a 16-bit value, so an incorrect mask can silently alter neighboring hardware controls.
- Reserved masks are part of the generated register shape. Consumers should generally preserve reserved bits through read/modify/write unless the hardware programming guide says otherwise.
- The `L` suffix and hexadecimal mask widths should be preserved. Some masks use full 16-bit ranges such as `0x0000FFFFL`; changing signedness or width assumptions can affect macro arithmetic in register helpers.
- Some field names are generated with inconsistent casing or spelling, such as `data`, `sup_*`, `ctr_*`, `TRESH`, and `tunning`. These names are API, despite spelling issues; hand-normalizing them would break consumers.
- Override fields commonly appear as value/enable pairs. Programming a value bit without the corresponding override-enable bit, or using a lane-specific macro with a shared/broadcast address, can create hard-to-debug hardware behavior.
- `RAWAONLANEX` appears to be a generic lane form, not a simple duplicate of lane 3. Its relationship to concrete lane addressing must be resolved through address headers and call sites.
- Analog supervisor and MPLL control fields are high risk because they can affect PLL lock, calibration, power sequencing, reference generation, or test paths. The header gives no safety rails around legal values.

## Unresolved Cross-Chunk References

- The beginning of `DPCSSYS_CR0_RAWAONLANE2_DIG_TXRX_OVRD_IN`, including its comment and `RX_DISABLE_OVRD_VAL__SHIFT`, is before line 19126.
- Earlier `RAWAONLANE2` AFE/adaptation/DFE/fast-flag context is outside this chunk.
- `SUPX_DIG_RTUNE_DEBUG`, `SUPX_DIG_RTUNE_CONFIG`, and later RTUNE status/set-value blocks begin after line 21543.
- The include guard, file license, and any top-of-file generation metadata are outside this range.
- Matching register address macros are outside this slice, so this report cannot map these fields to offsets or determine whether `LANEX` is broadcast, indirect, or another concrete instance.
- Runtime use sites in AMDGPU/DC DPCS code are outside this chunk; they are needed to determine which fields are actively programmed, which are read-only status, and what sequencing is required.
- Hardware metadata is outside this chunk; valid enum values, reset defaults, access permissions, side effects, and silicon validation expectations remain unresolved.


### chunk_87a483c1b597_0010 lines 21544-23904

# Chunk Research: chunk_87a483c1b597_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`
Line range: 21544-23904

## Scope

This chunk is a middle slice of the generated AMD DPCS 4.2.2 shift/mask header. It defines C preprocessor constants for DPCS system, supervisor, lane digital, and lane analog register bitfields in the `DPCSSYS_CR0_*` namespace.

The range is data-only. It has no functions, structs, enums, executable statements, branches, or include-guard logic. It starts at the `DPCSSYS_CR0_SUPX_DIG_RTUNE_DEBUG` register marker and ends inside `DPCSSYS_CR0_LANEX_ANA_RX_ATB_MEAS1`, after the first mask line for `master_atb_en`.

## APIs And Data Defined

- The public API surface is a generated set of `#define` constants named like `DPCSSYS_CR0_<block>__<field>__SHIFT` and `DPCSSYS_CR0_<block>__<field>_MASK`.
- This line range contains 2,140 `#define` lines across 221 visible register groups.
- Most register groups expose paired shift and mask constants for each field. Masks are 16-bit layouts stored as long integer literals, usually formatted as 32-bit hex with an `L` suffix, such as `0x00000001L` or `0x0000FF00L`.
- Many groups include `RESERVED_*`, `NC*`, or `RSVD_*` fields. These document the bit layout but are not evidence that driver code should write those bits.
- `DPCSSYS_CR0_SUPX_DIG_RTUNE_DEBUG` is visible with only shift constants in this chunk; there are no corresponding mask constants before the next register marker in this file slice.

Major visible register families:

- Supervisor RTUNE and analog control: `SUPX_DIG_RTUNE_*` calibration debug/config/status/set-value fields; `ANA_MPLLA_*` and `ANA_MPLLB_*` override fields for PLL clock enables, output enables, reset, calibration, feedback, gearshift, standby, charge-pump/integrator settings, and PMIX controls; analog RTUNE override and status fields; bandgap/reference fast-start and reset override fields.
- Lane digital ASIC override and ASIC input/output: `LANEX_DIG_ASIC_*` fields for lane loopback, TX/RX request, pstate, rate, width, data enable, low-power detect, inversion, reset, clock ready, detect RX request, beacon, async data, CDR/adaptation/termination controls, equalizer fields, ACK/status override fields, and cross-lane master/shift synchronization controls.
- TX digital power and calibration: `LANEX_DIG_TX_PWRCTL_*` pstate definitions for P0/P0S/P1/P2, TX analog clock/data/reset/serial enable state, RX detect allowance, VBOOST/DCC options, power-up timing, and DCC DAC address/data/control/range/select/ack fields.
- RX digital power, VCO, CDR, DPLL, adaptation, and statistics: `LANEX_DIG_RX_PWRCTL_*`, `RX_VCOCAL_*`, `RX_CDR_*`, `RX_DPLL_*`, `RX_ADPTCTL_*`, and `RX_STAT_*` register fields for RX analog enables, CDR/deserializer/VCO state, calibration timing/status, spread-spectrum counters/gains, DPLL bounds, adaptive CTLE/VGA/ATT/DFE settings, adaptation status, slicer levels, pattern matching, counters, sample control, and stop/control fields.
- MPHY and digital-to-analog override bridges: MPHY RX PWM/termination fields and `LANEX_DIG_ANA_*` controls that drive or override TX/RX analog knobs, including TX output and EQ controls, RX CTL/PWR/VCO/CAL/DAC/AFE/scope/slicer/term controls, status readbacks, signal detect overrides, TX DCC DAC overrides, and MPHY analog override fields.
- Lane analog TX/RX controls: `LANEX_ANA_TX_*` measurement, power override, ATB, DCC, termination, clock, miscellaneous, and reserved fields, followed by `LANEX_ANA_RX_*` clock/CDR/slicer/power/squelch/calibration and ATB measurement fields.

## Control Flow

There is no runtime control flow in this chunk. These macros affect execution only when included by AMD display/DPCS code that uses generated register helper macros to construct MMIO reads, writes, masks, and field updates.

The typical consuming flow is:

1. DCN 3.1.5 resource code includes `dpcs_4_2_2_offset.h` and this matching `dpcs_4_2_2_sh_mask.h`.
2. Register-list and mask/shift-list macros, such as the DPCS DCN31 link-encoder lists, paste register and field names into `__SHIFT` and `_MASK` symbols.
3. Driver register helpers combine an `ix...` offset from the offset header with the field mask and shift from this header.
4. Runtime code then programs or polls the hardware register state: TX/RX power states, resets, PLL enables, clock alignment, RX adaptation, DCC/RTUNE calibration, analog overrides, status counters, and debug/ATB measurements.

Any actual sequencing, timeout handling, IRQ behavior, polling, firmware handoff, or link-training decision logic lives outside this generated header.

## State And Data Effects

- This chunk has no mutable software state and performs no reads or writes.
- The constants describe hardware-visible state layout. Downstream consumers can use them to alter DPCS supervisor and lane state through MMIO.
- The state represented here includes RTUNE RX/TX calibration values, MPLLA/MPLLB and bandgap/reference enables, lane TX/RX request and pstate controls, TX/RX analog power sequencing, RX VCO/CDR/DPLL calibration state, RX adaptation and equalization values, RX statistics and pattern-match counters, MPHY low-speed/PWM controls, analog TX EQ/termination/DCC settings, analog RX slicer/squelch/power controls, and ATB measurement selection.
- Override fields are a recurring state convention. Many registers pair a value field with an `*_OVRD_EN`, `ovrd_*`, or `override_*` field. The value bitfield alone may be inert unless its paired override-enable bit is asserted by consumer code.
- Status/readback fields such as ACK, valid, calibration done, VCO status, adaptation status, error levels, counters, and measurement outputs are mixed with control fields in adjacent generated groups; consumers need the matching offset and register access semantics to know whether a field is writable, read-only, write-one-clear, or self-clearing.

## Dependencies

- The matching address/offset definitions are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h`; this chunk defines field positions and masks only, not register addresses.
- Direct tree inclusion of this exact header was found in `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn315/dcn315_resource.c`, alongside the matching offset header.
- `dcn315_resource.c` feeds DPCS register offsets and masks into link encoder register tables through `DPCS_DCN31_REG_LIST(id)` and `DPCS_DCN31_MASK_SH_LIST(__SHIFT/_MASK)`.
- The DPCS list macros are declared in `sources/linux/drivers/gpu/drm/amd/display/dc/dio/dcn31/dcn31_dio_link_encoder.h`; this chunk's field definitions are a lower-level hardware map consumed indirectly by those generated tables and by AMD register helper macros.
- Nearby generation variants exist in the same directory, including DPCS 3.1.4, 4.2.0, and 4.2.3 shift/mask headers. Similar symbol names may have different masks, capitalization, reserved fields, or field availability across generations.

## Risks And Invariants

- Exact macro spelling is API-significant. Token-pasting register helpers rely on the generated names, suffixes, and field capitalization matching the offset tables and consuming macros.
- Shift/mask consistency is the core invariant. A field mask must cover the bit positions implied by its shift and width. Changing either side independently can corrupt adjacent fields in MMIO updates.
- Most fields appear to be 16-bit register layouts, even though masks are printed as 32-bit hex literals. Consumers must not infer a wider writable register just from the literal width.
- Reserved and not-connected masks should be treated as layout documentation, not as permission to write those bits.
- Override-enable patterns are operationally risky. Forcing stale or inconsistent override values for reset, request, PLL, clock, adaptation, DCC, RTUNE, TX/RX termination, or analog power controls can break lane bring-up or leave hardware/firmware handshakes inconsistent.
- TX and RX pstate groups repeat similar bit layouts across P0, P0S, P1, and P2. Manual edits to one pstate without corresponding generated changes to the others would create hard-to-debug power sequencing differences.
- Status, clear, enable, control, and data fields are adjacent in the generated file. Downstream code must rely on the hardware spec and access helpers, not the field name alone, to decide how to read or write a register safely.
- Cross-generation duplication is easy to confuse. This DPCS 4.2.2 file is included by DCN 3.1.5 resource code, while other DCN/DPCS generations carry similar `DPCSSYS_CR0_*` symbols with different formatting or field sets.

## Unresolved Cross-Chunk References

- The previous chunk ends with `DPCSSYS_CR0_SUPX_DIG_CLK_RST_REF_VPHUD`; that register is complete before this chunk, but its surrounding clock/reset supervisor context is outside this range.
- `DPCSSYS_CR0_SUPX_DIG_RTUNE_DEBUG` has only shift definitions visible here. If consumers require masks for those fields, their absence must be understood from the generator or surrounding hardware contract, not from this chunk alone.
- `DPCSSYS_CR0_LANEX_ANA_RX_ATB_MEAS1` continues after line 23904. The masks for `meas_atb_vp`, `meas_atb_gd`, `meas_atb_vreg_vco`, `meas_atb_vreg_clk`, `meas_atb_vreg_iqc`, `regs_fb_div_ctrl`, `rx_vreg_clk_bypass`, and `RESERVED_15_8` are in the next chunk.
- Register offsets for all fields are outside this file slice in `dpcs_4_2_2_offset.h`.
- The runtime users that decide sequencing, access type, polling, firmware coordination, and link-training behavior are outside this header chunk.
- The generator or authoritative hardware database that produced these constants is not visible in the requested range.


### chunk_d7f5930b0ba3_0011 lines 23905-26296

# Chunk Research: chunk_d7f5930b0ba3_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`
Line range: 23905-26296

## Scope

This chunk is a middle slice of the generated DPCS 4.2.2 shift/mask header. It is data-only C preprocessor content: no functions, structs, enums, inline helpers, or executable statements appear in the requested range.

The range starts mid-register with the remaining mask definitions for `DPCSSYS_CR0_LANEX_ANA_RX_ATB_MEAS1`, continues through CR0 lane analog RX ATB fields, raw memory data fields, raw lane PCS/PMA/FSM/IRQ/TX/RX control fields, and then crosses into the `dpcssys_cr1_rdpcstxcrind` address block. The CR1 portion covers supervisor digital and analog fields for reference clocks, MPLLA/MPLLB overrides, spread-spectrum controls, bandgap/prescaler/RTUNE, power-control timers, and the start of analog MPLL override-output fields. The chunk ends partway through `DPCSSYS_CR1_SUP_DIG_ANA_MPLLB_OVRD_OUT_0`.

## APIs And Data Defined

- The public surface is a set of generated `#define` constants named like `DPCSSYS_<register>__<field>__SHIFT` and `DPCSSYS_<register>__<field>_MASK`.
- The chunk contains 2,123 visible `#define` directives: 1,064 `__SHIFT` macros and 1,059 `_MASK` macros. The count mismatch is expected because the requested range begins after several `DPCSSYS_CR0_LANEX_ANA_RX_ATB_MEAS1` shift definitions and ends before the mask definitions for `DPCSSYS_CR1_SUP_DIG_ANA_MPLLB_OVRD_OUT_0`.
- `__SHIFT` macros provide bit positions, usually in the low 16 bits of indirect DPCS registers. `_MASK` macros provide the corresponding bit masks, commonly full-width `0x0000FFFFL`, byte-sized masks such as `0x000000FFL`, nibble fields, single-bit control flags, and explicit reserved ranges.
- This header is the field-definition companion to `dpcs_4_2_2_offset.h`, where the same register names are defined as `ixDPCSSYS_*` indirect register addresses. For example, this chunk's `DPCSSYS_CR0_RAWLANEX_DIG_PCS_XF_TX_OVRD_IN__*` fields pair with `ixDPCSSYS_CR0_RAWLANEX_DIG_PCS_XF_TX_OVRD_IN`, and the CR1 RTUNE fields pair with `ixDPCSSYS_CR1_SUP_DIG_RTUNE_*`.

Major visible field families include:

- CR0 analog RX ATB measurement/force fields: `ANA_RX_ATB_MEAS2` through `MEAS4`, `ANA_RX_ATB_FRC`, and `ANA_RX_RESERVED1`, plus trailing masks for `ANA_RX_ATB_MEAS1`.
- CR0 raw memory fields: ROM/RAM `DATA` fields for common block bank 0 row 0.
- CR0 raw lane PCS transfer fields: TX/RX override inputs and PCS inputs/outputs, reset/request/pstate/rate/width controls, MPLL selection/enables, detect-RX request/result, loopback, data enable, adaptation controls, equalization override, termination, ATE override, lane number, and reserved fields.
- CR0 raw lane FSM and fast-calibration fields: override controls, memory/status monitors, startup/adaptation/AFE/DFE/bypass/reference/IQ/continuous calibration flags, common calibration status, CR lock, DCC flags/status, OCLA, TX EQ update, RCAL status, and RX IQ phase offset.
- CR0 IRQ control fields: reset/request/rate/pstate/adaptation IRQ latches and clears, lane transceiver-mode IRQs, phase-2 calibration IRQs, loopback IRQs, DCC on-demand IRQ, TX IRQs, and IRQ mask fields.
- CR0 PMA and lane digital controls: PMA lane/supervisor/TX/RX override and ASIC input/output fields, MPHY overrides, RX adaptation override outputs, TX/RX FSM controls, clock controls, data-enable/LOS controls, and status/OCLA fields.
- CR1 supervisor digital fields: ID code, reference-clock and MPLL clock overrides, MPLLA/MPLLB override inputs, SSC peak/stepsize fields, charge-pump controls, supervisor and level overrides, debug, ASIC input mirrors, and clock/divider input mirrors.
- CR1 supervisor analog fields: prescaler, RTUNE, bandgap, switch power measurement, MPLLA/MPLLB analog misc/override/ATB/control/reserved fields, MPLL power-control override/status/timer/calibration fields, SSC spread type, clock/reset power-up timers, RTUNE status/set/config counters, and analog MPLLA/MPLLB override outputs.

## Control Flow

There is no runtime control flow in this chunk. Consumers use the macros during compilation to form register bitfield operations against DPCS indirect registers.

The typical consuming flow is:

1. A DCN 3.1.5 source file includes `dpcs_4_2_2_offset.h` and `dpcs_4_2_2_sh_mask.h`.
2. Register-table or access macros select an `ixDPCSSYS_*` offset from the offset header and field `__SHIFT`/`_MASK` values from this header.
3. MMIO or indirect-register helpers read, modify, and write the target register using the mask to clear or isolate the field and the shift to pack or unpack the field value.
4. Hardware behavior changes in the DPCS PHY/PCS/PMA/supervisor block, not in this header.

Because the macros are consumed by token pasting and register helper conventions, control-flow impact is indirect: a wrong shift or mask can make otherwise valid driver code program the wrong bits during link bring-up, PHY calibration, PLL programming, interrupt setup, test/ATE override, or status polling.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe hardware bit layout for DPCS CR0 lane and CR1 supervisor registers.
- Consumer-visible hardware state includes RX/TX reset and request handshakes, power states, lane widths/rates, MPLL selection and state, clock enables, analog test bus measurement paths, RX adaptation and equalization controls, termination/RTUNE settings, IRQ masks/latches, fast-calibration state machines, PLL/SSC/prescaler/bandgap controls, and analog override outputs.
- Reserved and `NC` masks are part of the state contract. Consumers must preserve those bits unless the hardware programming guide explicitly says otherwise.
- Many fields are override/value pairs, such as `*_OVRD_VAL` plus `*_OVRD_EN`; correct state programming usually requires value and enable fields to be updated consistently.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn315/dcn315_resource.c` directly includes both `dpcs/dpcs_4_2_2_offset.h` and this mask header for DCN 3.1.5 resource/register definitions.
- The companion offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h`; it supplies `ixDPCSSYS_*` register addresses such as `ixDPCSSYS_CR0_RAWLANEX_DIG_PCS_XF_TX_OVRD_IN` and `ixDPCSSYS_CR1_SUP_DIG_RTUNE_CONFIG`.
- DPCS base segment definitions are visible near the include site in `dcn315_resource.c` as `DPCS_BASE__INST0_SEG*`; this chunk supplies field positions only, not base addresses.
- The broader AMD display register-helper stack supplies the actual read/write/update behavior. This generated header depends on those helpers preserving the convention that `__SHIFT` and `_MASK` names match a register and field token exactly.
- Neighbor generated DPCS headers such as `dpcs_4_2_0_sh_mask.h`, `dpcs_4_2_3_sh_mask.h`, and `dpcs_3_1_4_sh_mask.h` define related ASIC variants, but this file is the specific DPCS 4.2.2 field contract used by the DCN 3.1.5 path.

## Risks And Invariants

- Numeric fidelity is the main invariant. A one-bit shift or mask error can silently corrupt a neighboring hardware field while the driver still compiles.
- Shift/mask pairs must stay aligned by register and field name. This chunk deliberately violates local pairing at its boundaries: it begins with masks whose shifts are above line 23905, and it ends with shifts whose masks are below line 26296.
- The register prefix encodes hardware topology. Confusing `CR0_RAWLANEX` lane fields with `CR1_SUP` supervisor fields, or MPLLA fields with MPLLB fields, can compile if token names are changed in several places but target the wrong control path.
- Override fields are especially risky because many require a value bitfield and a separate enable bit. Setting only one side can leave stale hardware state or make an override appear ineffective.
- Status, IRQ latch, and IRQ clear fields have different semantics despite similar names. Treating `*_IRQ`, `*_IRQ_CLR`, and `*_IRQ_MASK` as interchangeable would be a behavioral bug in consumers.
- Reserved and `NC` fields should not be repurposed by hand edits. Generated reserved masks document occupied bit positions that access helpers should normally preserve.
- The file is generated and very broad. Manual edits are high risk unless they are traceable to the authoritative ASIC register database or a documented hardware workaround.

## Unresolved Cross-Chunk References

- Lines before 23905 contain the comment and shift definitions for `DPCSSYS_CR0_LANEX_ANA_RX_ATB_MEAS1`, plus the `master_atb_en` mask at line 23904. This chunk only sees the remaining masks for that register.
- Lines after 26296 contain the rest of `DPCSSYS_CR1_SUP_DIG_ANA_MPLLB_OVRD_OUT_0`, including the remaining shifts and all corresponding masks, followed by additional CR1 supervisor/lane definitions and the eventual end of the generated header.
- Field macros in this chunk cannot identify absolute register addresses without `dpcs_4_2_2_offset.h` and the DPCS base definitions used by consumers.
- Runtime users of many individual fields are not visible in this chunk. The requested range documents the register contract; the link-training, PHY, PLL, calibration, IRQ, and debug flows that decide when to touch these fields live outside the header.
- The generator source or hardware register database is not present here, so the reason for specific reserved gaps, field widths, and ASIC-variant differences remains external.


### chunk_bb4d8a3adf7d_0012 lines 26297-28647

# Chunk Research: chunk_bb4d8a3adf7d_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`
Line range: 26297-28647

## Scope

This chunk is a generated AMD DPCS 4.2.2 ASIC register shift/mask header segment. It contains C preprocessor constants only: each visible hardware register field is represented by a `__SHIFT` macro and a matching `_MASK` macro, grouped by register comment headers such as `//DPCSSYS_CR1_LANE1_DIG_RX_CDR_CDR_CTL_0`.

The range starts inside `DPCSSYS_CR1_SUP_DIG_ANA_MPLLB_OVRD_OUT_0`: the register comment and first four shift macros are just before the requested slice, while this chunk begins at `MPLLB_CLK_EN_OVRD_EN__SHIFT`. It ends inside `DPCSSYS_CR1_LANE1_DIG_RX_STAT_STAT_CTL1`: later masks for `SC_PAUSE`, `STAT_CLK_EN`, `DATA_DLY_SEL`, `VLD_LOSS_CLR`, and `VLD_CTL` continue after line 28647.

Within the requested lines there are 2,143 `#define` lines, grouped under 208 visible register comment markers. The content covers the end of common CR1 support analog override fields, a broad lane 0 transmit/stat/analog register span, and the beginning-to-middle of lane 1 ASIC/TX/RX control, calibration, adaptation, and statistic fields.

## APIs And Data Defined

The chunk exposes preprocessor constants consumed by AMDGPU display/PHY register access code. It defines no functions, types, storage objects, inline helpers, or executable APIs.

The visible macro API convention is consistent:

- `DPCSSYS_CR1_...__FIELD__SHIFT` gives the bit offset for a field.
- `DPCSSYS_CR1_...__FIELD_MASK` gives the already shifted bit mask, usually with an `L` integer suffix.
- Register names are encoded in the macro prefix, while field names are encoded after the double underscore.

Major visible register families include:

- Common support analog controls: `SUP_DIG_ANA_MPLLB_OVRD_OUT_*`, `RTUNE_OVRD_OUT`, `ANA_STAT`, `BG_OVRD_OUT`, and MPLLA/MPLLB PMIX override fields. These describe MPLL B clocks, reset/calibration, charge-pump/current fields, RTUNE, bandgap/reference regulator, and analog status bits.
- Lane 0 digital ASIC interface: lane loopback/enable fields, TX override input banks 0-5, TX override outputs, RX override output, lane ASIC inputs, TX ASIC input/output reflections, and RX ASIC output reflections.
- Lane 0 TX power/control and diagnostics: TX power states `P0`, `P0S`, `P1`, `P2`, power-up timing registers, DCC CR bank address/data, DCC DAC control/range/select/ack/address, TX clock alignment, and TX LBERT controls.
- Lane 0 RX statistic blocks: load values, data masks, pattern match controls, statistic controls, sample counters, statistic counters 0-6, compare clock control, additional match controls, and statistic stop controls.
- Lane 0 analog TX blocks: digital analog TX override outputs, termination-code overrides, TX equalization overrides, analog status, DCC DAC overrides, TX power/measurement/alternate test bus fields, DCC control, term-code controls, override clock, and miscellaneous/reserved analog TX registers.
- Lane 1 digital ASIC interface: matching lane/TX override and ASIC reflection groups plus RX override input groups, RX equalization override groups, RX CDR/VCO ASIC inputs, OCLA fields, and TX override outputs.
- Lane 1 TX power/control diagnostics: the same TX power state, timing, DCC DAC, clock alignment, and TX LBERT families visible for lane 0.
- Lane 1 RX power, calibration, and clock recovery: RX power-state and power-up timing fields, VCO calibration controls/timers/status, XAUI comma mask, RX LBERT control/error, CDR control/status, DPLL frequency and bound registers.
- Lane 1 RX adaptation and statistics: adaptation config registers 0-9, reset adaptation config, ATT/VGA/CTLE/DFE status, slicer controls, DFE VDAC offsets, adaptation reset, DAC control selection, adaptation CR bank address/data, and the first RX statistic controls through the partial `STAT_CTL1` group.

## Control Flow

There is no executable control flow in this chunk. The ordering is declarative and follows the hardware register database or generator order.

The implied runtime flow belongs to consumers outside this header:

1. Driver register helpers include these macros with matching register address definitions.
2. Callers compose a register value by shifting a field value by `__SHIFT` and masking it with `_MASK`, or extract fields from hardware reads with the same constants.
3. Override-enable fields select whether a software-provided value replaces normal hardware control for clocks, resets, TX/RX state, equalization, DCC DACs, or adaptation parameters.
4. Status/readback fields expose hardware state for analog calibration, power state, LBERT, CDR/DPLL, VCO calibration, adaptation, and RX statistics.

The lane 0 and lane 1 blocks are parallel hardware instances rather than branches. Lane 1 includes RX-side groups that are not visible in the lane 0 portion of this chunk because of the selected line range.

## State And Data Effects

The header itself mutates no state. Its constants describe bit layout for memory-mapped DPCS hardware registers.

State affected by downstream users includes:

- Shared analog CR1 state: MPLLB clock/output enables, reset, calibration, standby, PMIX selection, RTUNE behavior, bandgap and reference-regulator overrides, and analog status observations.
- Per-lane TX state: request/power-state/rate/width/data enables, MPLLB selection, TX disable/enable/beacon/nyquist controls, main/pre/post cursor values, TX slew, de-emphasis, termination, equalization, and HDMI mode overrides.
- Per-lane RX state: RX enable/standby/termination/equalization/CDR/DPLL/adaptation parameters, VCO calibration controls, slicer levels, DFE tap/status/VDAC offsets, and RX power-state timing.
- Diagnostics and counters: LBERT controls/errors, RX statistic pattern matching, statistic source/clock/control selections, sample counters, statistic counters, OCLA controls, and calibration/status readbacks.
- DCC and CR bank access: address/data fields and DAC selection/control/ack fields used by indirect low-level analog or calibration programming.

Many field names imply access policy, but the macro layer does not enforce it. `*_STATUS`, `*_STAT`, `*_ACK`, `*_DONE`, `*_BUSY`, and `*_OUT` fields are likely readback/status in consumers, while `*_OVRD_IN`, `*_OVRD_EN`, `*_RESET`, `*_EN`, `*_SEL`, and `*_CTL` fields are likely control inputs. The authoritative read/write semantics are outside this chunk.

## Dependencies

This chunk depends on the surrounding generated header for include guards, complete register groups, and consistency with the rest of the DPCS 4.2.2 macro namespace. It is only useful with companion register address definitions for the same ASIC block, typically in a related generated offset/address header.

Downstream dependencies are AMDGPU Display Core or PHY code paths that include this header directly or indirectly and pair these constants with register access helpers such as register-set, register-update, and register-get style macros.

The visible namespace depends on several cross-file or cross-section contracts:

- `DPCSSYS_CR1_*` register names must match corresponding address macros elsewhere.
- Every visible `__SHIFT` and `_MASK` pair must remain consistent for field packing and extraction.
- Lane 0 and lane 1 repeated groups should remain structurally aligned where the hardware instances are equivalent.
- Reserved masks such as `RESERVED_15_*` preserve the generated register layout and should not be repurposed without hardware database changes.

## Risks And Invariants

- The chunk starts and ends mid-register. A per-file merge must combine adjacent chunks to describe the full `MPLLB_OVRD_OUT_0` and `LANE1_DIG_RX_STAT_STAT_CTL1` groups.
- Manual edits are high risk because these generated macro names are compile-time API. Renaming a field breaks callers; changing a mask or shift silently changes hardware programming.
- A mismatched shift/mask pair can corrupt neighboring hardware fields. This is especially sensitive in packed 16-bit register layouts where many fields are adjacent one-bit override controls.
- Several fields control analog PHY behavior, PLL clocks, resets, calibration, CDR/DPLL, DFE, and TX equalization. Incorrect downstream use can cause link training failures, unstable clocks, or hard-to-debug display/PHY behavior.
- Reserved field masks are present throughout the chunk. Consumers should avoid writing arbitrary values into reserved bits unless existing register helpers preserve them or hardware documentation says otherwise.
- Status and clear/ack fields are not type-distinguished in this header. Driver code must know which fields are read-only, write-one-to-clear, latch/ack, or normal read/write.
- The `L` suffix and exact hexadecimal widths are part of the generated style and should be preserved for C preprocessor/type behavior.

## Unresolved Cross-Chunk References

- Lines 26292-26296 contain the `DPCSSYS_CR1_SUP_DIG_ANA_MPLLB_OVRD_OUT_0` comment and the first four shift macros, immediately before this chunk.
- Lines 28648-28652 contain the remaining masks for `DPCSSYS_CR1_LANE1_DIG_RX_STAT_STAT_CTL1`, immediately after this chunk, followed by `DPCSSYS_CR1_LANE1_DIG_RX_STAT_SMPL_CNT1`.
- Earlier chunks likely contain preceding CR1 support analog/MPLLA definitions and any file-level include guard or generated-header boilerplate.
- Later chunks continue lane 1 RX statistic counters and any remaining DPCS register blocks.
- Companion offset/address headers and driver call sites that give semantic meaning to these shift/mask macros are outside this requested slice.
- The hardware register database or generator that produced this header is not visible here, so field access permissions and reset values cannot be verified from this chunk alone.


### chunk_92f7da9fdab5_0013 lines 28648-31014

# Chunk Research: chunk_92f7da9fdab5_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`  
Line range: 28648-31014

## Scope

This chunk is a generated AMD DPCS 4.2.2 ASIC register field mask header slice. It exports C preprocessor constants only: `__SHIFT` bit offsets and `_MASK` bit masks for hardware register fields. There are no functions, types, runtime branches, loops, locks, allocations, or direct MMIO accesses in this range.

The range starts mid-register in `DPCSSYS_CR1_LANE1_DIG_RX_STAT_STAT_CTL1`, containing only the final mask definitions for that register, then covers the tail of CR1 lane1 digital RX-stat, MPHY, analog TX/RX, signal-detect, DCC, and analog lane control/status definitions. It then begins CR1 lane2 and covers lane2 digital ASIC override/ASIC input-output fields, TX/RX power-control, TX clock/LBERT, RX VCO calibration, CDR/DPLL/adaptation/statistics fields, MPHY fields, and early analog TX override fields. The range ends mid-register in `DPCSSYS_CR1_LANE2_DIG_ANA_RX_CTL_OVRD_OUT`, after the first five shift definitions and before the remaining shifts and masks.

## Exported APIs and Macro Families

- `DPCSSYS_CR1_LANE1_DIG_RX_STAT_*` tail macros describe lane1 RX-stat sample counters, seven statistic counters, pattern match controls, statistic control bits, clocking, sampling delay, valid-loss clearing, and statistic stop control. The first visible lines are only masks for the already-started `STAT_CTL1` register.
- `DPCSSYS_CR1_LANE1_DIG_MPHY_RX_*` macros expose lane1 MPHY low-speed RX controls: PWM polarity/data polarity, low-speed termination count, and analog PWM clock-stable count.
- `DPCSSYS_CR1_LANE1_DIG_ANA_TX_*` and `DPCSSYS_CR1_LANE1_ANA_TX_*` macros cover lane1 TX analog override and native analog controls. Visible fields include clock/data/refgen/reset/serial enables, data-rate and div4 controls, RX-detect enable, termination code/source overrides, EQ leg pull enables/directions, pre/post EQ controls, DCC DAC controls, TX power override, ATB measurement controls, misc/reserved registers, and override clocks.
- `DPCSSYS_CR1_LANE1_DIG_ANA_RX_*` and `DPCSSYS_CR1_LANE1_ANA_RX_*` macros cover lane1 RX analog override and native analog controls. Visible fields include RX data-rate, word clock, div4, DFE taps, adaptation enable, loopback clock, override enable, power/VCO/calibration overrides, DAC control selection, AFE ATT/VGA and CTLE values, scope and slicer controls, IQ phase/sense controls, term-code controls, CDR/deserializer, RX power, squelch, calibration, ATB reference/measurement/force controls, and reserved state.
- `DPCSSYS_CR1_LANE1_DIG_ANA_STATUS_*`, `DPCSSYS_CR1_LANE1_DIG_ANA_MPHY_OVRD_OUT`, and `DPCSSYS_CR1_LANE1_DIG_ANA_SIGDET_*` expose lane1 analog readback/override surfaces for TX/RX status, MPHY signaling, signal detect thresholds, detection state, power, calibration, and DCC DAC override.
- `DPCSSYS_CR1_LANE2_DIG_ASIC_*` macros begin the lane2 digital interface. They define lane-level, TX, RX, EQ, CDR/VCO, override input, ASIC input, and ASIC output field layouts, including valid/done/status bits, power/data-rate/clock/reset controls, termination/EQ/DFE-related fields, and OCLA visibility.
- `DPCSSYS_CR1_LANE2_DIG_TX_PWRCTL_*` and `DPCSSYS_CR1_LANE2_DIG_RX_PWRCTL_*` macros define lane2 TX/RX power-state programming fields for P0/P0S/P1/P2, power-up timing fields, and DCC DAC CR-bank address/data/control/range/select/ack/address fields.
- `DPCSSYS_CR1_LANE2_DIG_RX_VCOCAL_*`, `DPCSSYS_CR1_LANE2_DIG_RX_CDR_*`, and `DPCSSYS_CR1_LANE2_DIG_RX_DPLL_*` macros cover lane2 RX VCO calibration controls/timers/status, CDR control/status, and DPLL frequency/bound fields.
- `DPCSSYS_CR1_LANE2_DIG_RX_ADPTCTL_*` macros expose lane2 RX adaptation configuration and readback state: adaptation config registers 0-9, reset-adaptation config, ATT/VGA/CTLE/DFE tap status, even/odd data and error VDAC offsets, slicer levels, adaptation reset, DAC control selections, and adaptation CR-bank address/data.
- `DPCSSYS_CR1_LANE2_DIG_RX_STAT_*` macros expose lane2 RX-stat load/data masks, pattern match controls, statistic controls, sample/stat counters, calibration comparator clock control, and stop control.
- `DPCSSYS_CR1_LANE2_DIG_MPHY_RX_*` and `DPCSSYS_CR1_LANE2_DIG_ANA_TX_*` macros repeat the lane1 MPHY/analog TX override structure for lane2 through `DIG_ANA_TX_EQ_OVRD_OUT_5`. The last visible register, `DPCSSYS_CR1_LANE2_DIG_ANA_RX_CTL_OVRD_OUT`, is incomplete in this chunk.

## Control Flow and Programming Model

This header has no executable control flow. The implied programming model is register composition by consumers elsewhere: select a companion MMIO register offset, shift a field value by the `__SHIFT` macro, mask it with the corresponding `_MASK`, and preserve or update neighboring bits according to hardware semantics.

Several hardware flows are visible from field naming:

- RX-stat flows configure pattern match masks and statistic controls, optionally gate statistic clocks or sampling, then read sample/stat counters and completion bits.
- Override flows use `*_OVRD_IN`, `*_OVRD_OUT`, and explicit `*_OVRD_EN` fields to force analog or ASIC-facing lane state instead of normal hardware-controlled values.
- Power-state flows program P0/P0S/P1/P2 control fields and timing counters for TX/RX bring-up, then rely on adjacent status/ack fields in related blocks.
- Calibration and adaptation flows configure VCO calibration, CDR/DPLL bounds, adaptation settings, DAC selections, and reset controls, then observe status and tap/offset readback fields.
- DCC/CR-bank flows expose address/data/control/ack style registers, implying sequenced register-bank access outside this header.

## State Represented

The macros represent hardware bit layouts rather than software-owned state. Visible state categories include:

- Lane1 RX-stat counter state, sample completion, pattern matching, valid loss, statistic enable/stop, and sampling delay controls.
- Lane1 TX analog state for clocking, reset, serialization, data rate, termination, driver source, equalization leg pull settings, DCC DAC, power override, ATB measurement, and miscellaneous analog controls.
- Lane1 RX analog state for power, VCO, calibration, AFE/CTLE/slicer/scope behavior, IQ adjustment, term codes, squelch, CDR/deserializer, ATB measurement, and status readback.
- Lane2 digital ASIC boundary state for lane/TX/RX override inputs, ASIC inputs, ASIC outputs, EQ inputs, CDR/VCO status, OCLA visibility, and normal-vs-override signal paths.
- Lane2 TX/RX power-management state, including per-power-state controls and power-up timing.
- Lane2 RX calibration/adaptation state, including VCO calibration status, CDR/DPLL values, adaptation configuration, ATT/VGA/CTLE/DFE tap readbacks, DAC offsets, slicer levels, and CR-bank access.
- Lane2 RX statistic and MPHY state, followed by partial lane2 analog TX/RX override state at the end of the chunk.

## Dependencies and Consumers

This slice depends only on C preprocessor inclusion and the generated AMD ASIC register-header naming convention. It is intended to be paired with the matching DPCS 4.2.2 register offset/base-index headers that define the actual MMIO addresses for the `DPCSSYS_CR1_LANE*` registers.

Consumers are AMDGPU DRM/DC/DPCS register-access code and generated register helper macros that combine offsets, masks, and shifts to read, write, poll, or compose fields. This chunk does not define enum meanings for multi-bit fields, reset values, legal value ranges, units for timing/count fields, write-one-to-clear behavior, or sequencing constraints for power, reset, calibration, adaptation, and override operations.

## Risks

- The chunk starts mid-register at line 28648. The shifts and first masks for `DPCSSYS_CR1_LANE1_DIG_RX_STAT_STAT_CTL1` are outside this range, so this chunk alone cannot fully describe that register.
- The chunk ends mid-register at line 31014. `DPCSSYS_CR1_LANE2_DIG_ANA_RX_CTL_OVRD_OUT` continues after the requested range with additional shifts and masks, so any generated consumer documentation from this chunk alone would be incomplete for that register.
- Many definitions target analog, power, calibration, CDR/DPLL, adaptation, and override controls. Wrong field values or missing preserve-mask behavior in consumers could alter adjacent bits and destabilize physical-link bring-up or training.
- Repeated lane1/lane2 structures invite copy/paste assumptions. Similar field names do not prove identical valid values, timing requirements, or side effects across lanes.
- Status, ack, reset, stop, clear, override-enable, and reserved fields are adjacent throughout the slice. Driver code must know which fields are read-only, write-one-to-clear, self-clearing, or reserved from hardware documentation outside this header.
- Multi-bit masks expose widths but not encodings. Data-rate, EQ, DAC, DFE tap, VCO, CDR, DPLL, power-state, and CR-bank fields need companion specifications or driver code to interpret safely.

## Unresolved Cross-Chunk References

- Lines before 28648 contain the beginning of `DPCSSYS_CR1_LANE1_DIG_RX_STAT_STAT_CTL1`, including the register marker, all shift definitions, and earlier masks.
- Earlier chunks likely cover the beginning of CR1 lane1 and are needed to compare the full lane1 digital ASIC, TX/RX power, VCO calibration, CDR/DPLL, and adaptation layout against the lane2 layout visible here.
- Lines after 31014 continue `DPCSSYS_CR1_LANE2_DIG_ANA_RX_CTL_OVRD_OUT` with the remaining shifts and all masks, then likely continue the lane2 analog RX/TX register families mirroring the lane1 tail in this chunk.
- Companion `dpcs_4_2_2_offset.h` or related generated address headers are required to bind these field macros to actual register addresses.
- Driver source outside this header is required to resolve semantic questions about enum values, calibration/adaptation ordering, CR-bank transaction sequencing, power/reset timing, and status/ack/clear behavior.


### chunk_f0517628e26a_0014 lines 31015-33377

# Chunk Research: chunk_f0517628e26a_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`
Line range: 31015-33377

## Scope

This chunk is a generated AMD DPCS 4.2.2 register shift/mask header slice. It contains C preprocessor constants for DPCS lane/common/raw-lane bitfields, not executable driver logic.

The range starts inside `DPCSSYS_CR1_LANE2_DIG_ANA_RX_CTL_OVRD_OUT`, continues through late lane 2 analog/RX definitions, covers a large lane 3 digital/analog definition block, covers common RAWCMN PHY/MPLL/AON controls, and ends inside `DPCSSYS_CR1_RAWLANE0_DIG_PCS_XF_ATE_OVRD_IN`. Both chunk boundaries split register groups, so this chunk is not a standalone generated unit.

## APIs And Data Defined

- Public API surface is 2,142 `#define` macros in the generated form `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- The visible macros consist of 1,072 shift definitions and 1,070 mask definitions. The mismatch is caused by the starting boundary missing early shifts for `DPCSSYS_CR1_LANE2_DIG_ANA_RX_CTL_OVRD_OUT` and the ending boundary including only part of `DPCSSYS_CR1_RAWLANE0_DIG_PCS_XF_ATE_OVRD_IN`.
- Register comments identify 221 visible register groups.
- Lane 2 coverage is mainly analog RX/TX tail data: RX control/power/VCO/calibration/DAC/AFE/scope/slicer/IQ/term-code, MPHY and signal-detect overrides, TX DCC/override outputs, analog TX measurement/power/ATB/DCC/term-code/misc/reserved registers, and analog RX clock/CDR/slicer/power/squelch/calibration/ATB/reserved registers.
- Lane 3 coverage is broader and includes ASIC-facing digital lane/TX/RX override and status fields, TX power-control pstate and timing fields, DCC DAC bank/control fields, TX clock-align and LBERT control, RX statistic match/control/sample/counter/stop fields, digital analog TX/status/term/DCC/equalization fields, and analog TX measurement/power/ATB/DCC/term-code/misc/reserved fields.
- RAWCMN coverage defines common PHY controls: `PHY_FUNC_RST`, MPLLA/MPLLB clock divider, bandwidth, spread-spectrum, fractional-N, state-control, SRAM/OCLA, supervisor analog overrides, firmware/raw ID fields, RTUNE values for lanes 0-7, AON power-gate/supervisor/reservation/ref-range/misc controls, and common reset/resource handshake fields.
- RAWLANE0 coverage begins the raw PCS transfer interface for TX/RX: TX override inputs, TX PCS input/output, RX override inputs, RX PCS input/output, RX adaptation acknowledgment/FOM, RX TX-pre/main/post direction fields, lane number, reserved registers, and part of ATE override input fields.

## Control Flow

There is no runtime control flow in this chunk. These definitions are compile-time register metadata.

The typical consuming flow is:

1. DCN 3.1.5 resource code includes `dpcs_4_2_2_offset.h` for register addresses and this header for field shifts/masks.
2. AMD display register helper macros token-paste register and field names to obtain `__SHIFT` and `_MASK` constants.
3. Callers pack, mask, read, or update DPCS hardware fields through MMIO read/write/update helpers.

This chunk affects runtime behavior indirectly. If a macro value is wrong, code can still compile while programming the wrong lane state, PLL control, analog power bit, calibration field, test/ATE override, or status/ack bit.

## State And Data Effects

- The chunk has no mutable state and performs no reads or writes itself.
- It defines compile-time layout for DPCS hardware state on DCN 3.1.5-era AMD display hardware using DPCS 4.2.2.
- Consumer-visible state includes lane 2 analog RX/TX calibration and measurement settings, lane 3 TX/RX request/ack/pstate/rate/width/loopback/HDMI-mode controls, DCC calibration and DAC controls, RX statistic counters and match masks, common MPLLA/MPLLB clocking and spread-spectrum controls, PHY reset/state/power-gate handshakes, RTUNE values, raw-lane PCS TX/RX transfer controls, RX adaptation status/FOM, and ATE override controls.
- Repeated lane/register families are instance-specific compile-time data. Prefixes such as `LANE2`, `LANE3`, `RAWCMN`, and `RAWLANE0` are part of the API and select different hardware blocks.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn315/dcn315_resource.c` includes this header together with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h`.
- The matching offset header supplies `ix...` register addresses. This chunk supplies only field positions and masks.
- `dcn315_resource.c` also includes `dcn_3_1_5_offset.h` and `dcn_3_1_5_sh_mask.h`; DPCS register metadata is combined with broader DCN register metadata in resource construction and register helper tables.
- Runtime semantics depend on AMD display MMIO helper macros and on code paths that choose field values and sequencing. Those consumers are outside this generated header slice.
- The authoritative source for these constants is the generated ASIC register database, not visible in this chunk.

## Risks And Invariants

- Exact numeric values are the main invariant. A one-bit shift or mask error can silently corrupt hardware programming.
- Shift/mask pairs should remain aligned at file scope. Apparent missing pairs at this chunk's first and last lines are boundary artifacts, not necessarily file-level defects.
- Token spelling is API. Renaming prefixes, fields, `__SHIFT`, or `_MASK` suffixes can break token-pasted consumers even if the numeric values remain unchanged.
- Lane-specific prefixes must not be mixed. Using a `LANE2` field with a `LANE3` offset, or a `RAWLANE0` field with a different raw-lane address, would target the wrong physical or logical block.
- Override fields often come in value/enable pairs, such as `*_OVRD_VAL` and `*_OVRD_EN`; consumers must set both consistently.
- Status/ack/readback fields such as TX/RX acknowledgments, RX adaptation status, DCC DAC acknowledgment, calibration results, power-stable signals, and statistic counters may have hardware timing, latch, or clear semantics not represented in this header.
- `RESERVED`, `NC`, and lowercase generated field names such as `data`, `ovrd_*`, and `*_reg` are intentional generated names and should not be normalized without regenerating all related headers and consumers.

## Unresolved Cross-Chunk References

- Lines before this chunk contain the beginning of `DPCSSYS_CR1_LANE2_DIG_ANA_RX_CTL_OVRD_OUT`, including its comment and early shifts for `RESERVED`, `RX_ANA_DATA_RATE`, `RX_ANA_WORD_CLK_EN`, `RX_ANA_DIV4_EN`, and `RX_ANA_DFE_TAPS_EN`.
- Lines after this chunk complete `DPCSSYS_CR1_RAWLANE0_DIG_PCS_XF_ATE_OVRD_IN` with the remaining masks, then continue into `RX_EQ_DELTA_IQ_OVRD_IN`, `TXRX_TERM_CTRL_*`, and later raw-lane fields.
- Earlier chunks likely contain the start of lane 2 digital ASIC, TX power-control, RX power-control, VCO/calibration, RX adaptation, RX statistics, and digital analog TX equalization definitions that this chunk continues after.
- Later chunks likely continue RAWLANE0 and possibly additional raw-lane/common replicated blocks.
- Register offsets, helper macros, and the code that sequences link training, power state changes, analog calibration, DCC updates, RX statistics, RTUNE handling, and ATE/test overrides are outside this chunk.


### chunk_34b0207d1be7_0015 lines 33378-35765

# Chunk Research: chunk_34b0207d1be7_0015

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`
Line range: 33378-35765

## Scope

This chunk is a generated register bitfield slice from the AMD DPCS 4.2.2 shift/mask header. It is data-only C preprocessor content: there are no functions, structs, enums, inline helpers, or executable statements.

The range covers part of the `DPCSSYS_CR1` raw-lane register map. It begins in the middle of `DPCSSYS_CR1_RAWLANE0_DIG_PCS_XF_ATE_OVRD_IN`, continues through the rest of `RAWLANE0`, all visible `RAWLANE1`, and the beginning of `RAWLANE2`, then stops in the middle of `DPCSSYS_CR1_RAWLANE2_DIG_FSM_FAST_FLAGS`.

## APIs And Data Defined

The public API surface is a set of `#define` constants named as:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

These macros describe bit positions and bit masks for 16-bit DPCS register fields. Consumers combine them with the matching register-offset macros from `dpcs_4_2_2_offset.h` to build read/modify/write operations against lane-local DPCS MMIO or indexed-register space.

Visible register groups include:

- `RAWLANE0` tail coverage: PCS/XF RX equalization, termination, phase-2 calibration, FSM control/status/fast-calibration flags, IRQ request/clear/mask registers, PMA override and PMA input/output bridges, TX/RX control status, and late PCS ATE override registers.
- Complete visible `RAWLANE1` coverage in the same pattern: PCS TX/RX override/input/output fields, RX adaptation and FOM fields, lane number and reserved registers, ATE override fields, FSM status and fast flags, IRQ registers, PMA bridge registers, TX/RX control registers, and late PCS ATE override fields.
- `RAWLANE2` early coverage: PCS TX/RX override/input/output fields, RX adaptation/FOM and TX coefficient direction fields, lane number/reserved fields, ATE override fields, RX equalization and termination controls, phase-2 calibration, FSM override/status registers, and early FSM fast-calibration fields through part of `FSM_FAST_FLAGS`.

Common field themes visible in this chunk:

- Override value/enable pairs, usually named `*_OVRD_VAL` and `*_OVRD_EN`, for RX/TX reset, request, data enable, async data, adaptation, loopback, VCO/reference load, AFE/DFE/equalization, termination, and PMA-facing controls.
- Status and monitor fields such as `RX_ADAPT_ACK`, `RX_ADAPT_FOM`, `RX_VALID`, `TX_READY`, `TX_DCC_DONE`, `CMD_RDY`, `ALU_OVFLW`, `WAIT_CNT_EQ0`, `CMNCAL_*_DONE`, and IQ/phase offset values.
- IRQ state, clear, and mask fields for RX reset/request/rate/pstate/adaptation, lane transceiver mode, phase-2 calibration, loopback enable, DCC on-demand, TX reset, and TX request events.
- FSM fields for manual override and observation: jump address, jump enable, command start, override enable, break, memory address monitor, state, lock bits, OCLA/PC enable, and fast calibration/adaptation booleans.
- PMA bridge fields for lane power state, resets, requests, rate, MPLL selection, TX/RX data enables, beacon/low-power signaling, TX coefficients, termination, loopback, receive clock/data/valid status, and MPHY adaptation outputs.

## Control Flow

There is no runtime control flow inside this chunk. The macros influence driver control flow only when included by code that programs DPCS registers.

The typical consuming flow is:

1. A DCN/DPCS implementation includes `dpcs_4_2_2_offset.h` and `dpcs_4_2_2_sh_mask.h`.
2. Register-table or field-helper macros paste symbolic register and field names into `ixDPCSSYS_*`, `*_SHIFT`, and `*_MASK` constants.
3. The driver reads a register, clears the field mask, shifts the desired value by `__SHIFT`, applies `_MASK`, and writes the updated register.
4. Status and IRQ paths read the same fields to poll or acknowledge hardware state.

The chunk therefore affects link bring-up, lane training, calibration, interrupt handling, and test/ATE override behavior indirectly through compile-time constants.

## State And Data Effects

The chunk has no mutable state and performs no reads or writes. Its constants define how consumers interpret and modify hardware register bits.

Hardware state represented by these fields includes:

- Per-lane PCS state for TX/RX resets, requests, power states, rates, widths, data enables, async data, and loopback controls.
- RX adaptation/equalization state, including AFE/DFE enablement, equalization gain/attenuation/DFE tap/CTLE boost, IQ delta, FOM, phase-2 calibration request/acknowledge, and adaptation status.
- Per-lane FSM state and fast-calibration shortcuts for RX startup, AFE/DFE calibration, bypass/reference/IQ calibration, supply calibration, TX common-mode/RX-detect, VCO wait/calibration, continuous calibration/adaptation, DCC/VPHUD/VREF/SIGDET flags, and common calibration status.
- IRQ latch, clear, and mask state for lane events.
- PMA-facing state for TX/RX overrides, PMA inputs/outputs, lane RTUNE, MPHY override/output, and RX adaptation output reporting.

Because these are generated bit definitions, the main data invariant is exact agreement between each `__SHIFT` value and its corresponding `_MASK` value.

## Dependencies

- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h`; it defines the `ixDPCSSYS_CR1_RAWLANE*...` register addresses that pair with these fields.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn315/dcn315_resource.c` includes both `dpcs_4_2_2_offset.h` and `dpcs_4_2_2_sh_mask.h`, making DCN 3.1.5 display resource code the visible in-tree consumer for this generated DPCS 4.2.2 map.
- Register access depends on AMD display/DPCS helper macros and MMIO or indexed-register read/write helpers outside this header. This chunk supplies only field-level constants.
- Neighbor generated DPCS/DCN headers define similar lane patterns for other ASIC versions; those similarities are useful for comparison but are not authoritative for DPCS 4.2.2.

## Risks And Invariants

- Token-pasting consumers require exact macro spelling. Renaming a register, field, lane number, or suffix would break builds even if the numeric value were unchanged.
- Numeric changes are high risk. A wrong mask or shift can silently write the wrong bit, especially in packed override registers where adjacent value/enable pairs control resets, requests, or calibration behavior.
- Many fields are hardware-control bits rather than passive status. Incorrect use can force resets, disable RX/TX data, mask or clear interrupts, bypass calibration, alter termination/equalization, or lock CR register/memory access.
- Reserved masks are part of the generated hardware contract. Consumers should avoid setting reserved bits unless an existing hardware sequence explicitly requires it.
- Lane blocks are highly repetitive. Copy/paste or regeneration errors between `RAWLANE0`, `RAWLANE1`, and `RAWLANE2` can compile cleanly while targeting the wrong lane or interpreting a similar register with the wrong field map.
- The chunk is not self-contained at either boundary: the first visible lines are masks without the matching `__SHIFT` definitions in this range, and the final visible register has only part of its mask set in this range.

## Unresolved Cross-Chunk References

- Lines before 33378 contain the start of `DPCSSYS_CR1_RAWLANE0_DIG_PCS_XF_ATE_OVRD_IN`, including its register comment and the earlier shift/mask definitions for RX/TX reset and request fields.
- Lines after 35765 contain the remaining masks for `DPCSSYS_CR1_RAWLANE2_DIG_FSM_FAST_FLAGS`, followed by `RAWLANE2` `FSM_CR_LOCK`, DCC status, OCLA, IRQ, PMA, TX/RX control, and later lane/register groups.
- Field behavior beyond what can be inferred from macro names requires the DPCS hardware specification or the generated register database used to create this header.
- The exact runtime paths that program each field are outside this chunk; this report only identifies the constants and the likely register-control domains visible here.


### chunk_5c99a0ae6caa_0016 lines 35766-38171

# Chunk Research: chunk_5c99a0ae6caa_0016

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`
Line range: 35766-38171

## Scope

This chunk is generated-style AMD DPCS 4.2.2 register field metadata. It exposes C preprocessor constants only: for each visible register comment, one or more `__SHIFT` macros define the bit offset and matching `_MASK` macros define the bit mask. The range contains 2,406 lines, 312 register comment markers, 1,044 shift definitions, and 1,050 mask definitions.

The chunk spans four visible register families:

- `DPCSSYS_CR1_RAWLANE2_DIG_*`: tail of RAWLANE2 digital FSM/IRQ/PMA/TX/RX/PCS field macros.
- `DPCSSYS_CR1_RAWLANE3_DIG_*`: a large RAWLANE3 digital PCS/FSM/IRQ/PMA/TX/RX block.
- `DPCSSYS_CR1_RAWAONLANE0_DIG_*`: RAWAONLANE0 analog-on digital adaptation, calibration, signal-detect, DCC, firmware-config, and lane-mode field macros.
- `DPCSSYS_CR1_RAWAONLANE1_DIG_*`: beginning of RAWAONLANE1 analog-on digital adaptation and calibration field macros.

## APIs

The public API surface is the macro namespace consumed by AMDGPU display/PHY code and related generated register access helpers. No functions, structs, enums, or inline helpers are declared here.

Macro conventions visible in this chunk:

- Register groups are introduced by comments such as `//DPCSSYS_CR1_RAWLANE3_DIG_IRQ_CTL_IRQ_MASK`.
- Field shift constants use `REGISTER__FIELD__SHIFT`, for example `DPCSSYS_CR1_RAWLANE3_DIG_FSM_CR_LOCK__CR_REG_LOCK__SHIFT`.
- Field masks use `REGISTER__FIELD_MASK`, for example `DPCSSYS_CR1_RAWLANE3_DIG_FSM_CR_LOCK__CR_REG_LOCK_MASK`.
- Most registers are 16-bit logical fields, with reserved masks ending at bit 15 such as `RESERVED_15_1_MASK`, `RESERVED_15_2_MASK`, or `RESERVED_15_8_MASK`.
- Several fields use generic generated names such as `data`, `VAL`, or `reserved`; callers need the matching address/header context to understand hardware semantics.

Major API groups:

- RAWLANE2 FSM/IRQ/PMA/control/PCS macros: lock bits, TX DCC status and flags, OCLA enables, IQ phase offset, RX/TX IRQ status and clear bits, IRQ mask registers, PMA transfer override/input/output bits, TX/RX controller bits, and ATE/PCS override fields.
- RAWLANE3 PCS macros: TX/RX PCS override inputs, PCS inputs/outputs, RX adaptation acknowledgements/FOM, TX pre/main/post direction fields, lane number/reserved registers, ATE override inputs, RX EQ override inputs, and RX phase-2 calibration controls.
- RAWLANE3 FSM and IRQ macros: FSM override control, memory/status monitors, fast calibration/adaptation single-bit controls, combined fast flag bitfields, calibration status bits, CR lock bits, DCC flags/status, IRQ status/clear bits, and IRQ mask registers.
- RAWLANE3 PMA/TX/RX control macros: lane/supervisor/MPHY override fields, PMA input/output observation bits, TX FSM/clock/DCC/OCLA controls, RX FSM/LOS/data-enable controls, and continuous OFFCAN/adaptation status bits.
- RAWAONLANE0 and RAWAONLANE1 calibration/adaptation macros: AFE/DFE offsets, IQ adaptation, adaptation FOM/done, phase adjust, MPLL coarse tuning, initial power-up done, adaptation ATT/VGA/CTLE/DFE tap values, slicer controls, and common calibration status.
- RAWAONLANE0-only later groups in this chunk: adaptation control registers `ADPT_CTL_0` through `ADPT_CTL_7`, MPLL disable, `FAST_FLAGS_2`, RCAL status, TX/RX overrides, LOS and signal-detect controls, RX override outputs, VREF/DCC calibration code fields, TX DCC bank address/data/control/config, MPLL bandgap control, firmware MM/adaptation/calibration config, and lane transceiver mode override/input fields.

## Control Flow

There is no executable control flow in this chunk. Preprocessing makes these constants available at compile time; runtime behavior appears only in external code that reads, writes, masks, or shifts hardware register values with these macros.

Logical hardware flow implied by naming:

- FSM macros expose state-machine override, monitor, lock, fast-calibration, and calibration-complete fields.
- IRQ macros expose status bits, clear bits, and mask bits for RX/TX reset/request/rate/pstate/adaptation/phase-calibration/lane-mode/DCC events.
- PMA and PCS override macros expose handoff points between digital control logic and PHY/PCS lanes.
- RAWAON adaptation macros expose calibration outputs and knobs used by RX adaptation, signal detection, DFE, CTLE, VGA, IQ, DCC, and MPLL flows.

## State

This file owns no storage or mutable C state. The state represented is hardware register state encoded as bitfields:

- One-bit status/control fields include reset/request IRQs, clear bits, lock bits, done/init bits, enable/disable bits, and override enables.
- Multi-bit fields include mode, rate, pstate, TX pre/main/post, DFE tap values, CTLE boost/pole, VGA/ATT values, FOM, offset codes, calibration code values, and monitor values.
- Reserved fields are explicitly represented with masks; preserving or avoiding writes to reserved bits is left to callers.
- RAWLANE2 and RAWLANE3 contain parallel lane-specific digital state definitions, while RAWAONLANE0 and RAWAONLANE1 contain analog-on per-lane adaptation/calibration state definitions.

## Dependencies

Direct dependencies are minimal because this is a standalone macro header:

- It depends on C preprocessor inclusion by AMDGPU display/register code.
- It depends on sibling generated headers for register addresses and base indexes; this chunk provides field shifts/masks but not register offsets.
- It depends on consumers applying the macros consistently, usually with AMD register helper idioms that combine a field value with `SHIFT` and `MASK`.
- It depends on the hardware specification for semantic correctness. The generated names and bit positions are not self-validating in this file.

## Risks

- The chunk boundaries split register groups. Line 35766 starts in the middle of `DPCSSYS_CR1_RAWLANE2_DIG_FSM_FAST_FLAGS`; line 38171 stops after only the `DPCSSYS_CR1_RAWAONLANE1_DIG_ADPT_CTL_0__VAL__SHIFT` definition. A per-file reader must merge adjacent chunks to see those full register definitions.
- Macro names are long and mechanically repeated across lanes. Copy/paste or generation errors could silently map a field to the wrong lane or bit, and the compiler would not detect semantic mismatch.
- Reserved masks are exposed as normal macros. Callers that write full register values rather than field-updating can accidentally alter reserved bits unless they preserve read-modify-write behavior.
- Several fields use generic names such as `data`, `VAL`, or `reserved`, increasing reliance on the register prefix and external hardware documentation.
- IRQ status, clear, and mask macros have similar names. Misusing a clear macro where a status or mask macro is expected could acknowledge interrupts unintentionally in runtime code.
- Lane-parallel blocks are only partially visible for RAWLANE2 and RAWAONLANE1 in this chunk; local comparison cannot prove every lane variant is complete or identical.

## Unresolved Cross-Chunk References

- The beginning of `DPCSSYS_CR1_RAWLANE2_DIG_FSM_FAST_FLAGS` precedes line 35766. This chunk only shows its tail masks for `RESERVED_2`, continuous DCC/VPHUD/VREF calibration bits, `RESERVED_1`, and `TX_SKIP_SUP_CAL`.
- The `DPCSSYS_CR1_RAWLANE2_DIG_*` block clearly began in an earlier chunk and likely has RAWLANE2 PCS/TX/RX definitions before this range.
- `DPCSSYS_CR1_RAWLANE3_DIG_PCS_XF_TX_OVRD_IN` begins at line 36345, but comparable RAWLANE3 definitions may start before this chunk in the full file depending on lane ordering.
- `DPCSSYS_CR1_RAWAONLANE1_DIG_ADPT_CTL_0` begins at line 38170 and is incomplete in this chunk; its mask and subsequent RAWAONLANE1 adaptation-control fields continue after line 38171.
- Register address definitions are not present in this `_sh_mask.h` chunk and must be resolved through sibling AMD ASIC register headers.


### chunk_bd4d6fcd1c1d_0017 lines 38172-40610

# Chunk Research: chunk_bd4d6fcd1c1d_0017

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`
Line range: 38172-40610

## Scope

This chunk is part of AMD DPCS 4.2.2's generated `*_sh_mask.h` register-field header. It contains C preprocessor constants only: `REGISTER__FIELD__SHIFT` bit positions and `REGISTER__FIELD_MASK` bit masks for 16-bit DPCS fields. There are no functions, structs, variables, runtime branches, loops, or direct register reads/writes in this range.

The practical API surface is a macro namespace consumed by AMDGPU display/PHY code and register helper macros. The range starts in the tail of `DPCSSYS_CR1_RAWAONLANE1_DIG_ADPT_CTL_0`, covers the remaining RAWAON lane 1 digital lane masks, full RAWAON lane 2 and lane 3 digital masks, generic `RAWAONLANEX` lane masks, and then moves into `DPCSSYS_CR1_SUPX` supervisor/MPLL/prescaler/RTUNE masks. It ends inside `DPCSSYS_CR1_SUPX_ANA_RTUNE_CTRL`.

## APIs And Register Macro Surface

The RAWAON lane macro surface exposes per-lane digital PHY fields for lane-specific receivers, transmitters, calibration, and adaptation:

- Lane 1 tail, lines 38172-38481: adaptation control words `DIG_ADPT_CTL_1` through `7`, MPLL disable bits, fast continuous calibration flags, common calibration status, TX/RX disable overrides, RX loss-of-signal masking, signal-detect filter controls, RX statistics, RX PMA override outputs, signal-detect calibration/code fields, VREF and current calibration codes, RX/TX DCC controls, firmware configuration words, lane transceiver-mode override/input fields, RX signal-detect configuration, and TX DCC configuration.
- Lane 2, lines 38482-39007: a full repeated lane block including AFE/CTLE/DAC/DFE offset and reference-level fields, IQ/phase adjustment, MPLLA/MPLLB coarse tune, power-up status, RX adaptation ATT/VGA/CTLE/DFE tap values, adaptation-done status, fast startup/adaptation/calibration flags, slicer controls, common MPLL and RCAL status, raw adaptation control words, MPLL disable bits, PMA signal-detect/squelch/termination overrides, DCC calibration, firmware controls, and lane mode controls.
- Lane 3, lines 39008-39533: the same register-field families as lane 2, but prefixed `DPCSSYS_CR1_RAWAONLANE3_*`.
- Generic lane X, lines 39534-40059: a lane-index-independent version of the same RAWAON digital field families, prefixed `DPCSSYS_CR1_RAWAONLANEX_*`, likely used by code-generation tables or helpers that map multiple physical lanes through a common field layout.

The supervisor block begins at line 40060 and exposes shared clock/PLL/control fields:

- `SUPX_DIG_IDCODE_LO` and `_HI` expose 16-bit ID-code payload fields.
- `SUPX_DIG_REFCLK_OVRD_IN` covers reference clock enable/use-pad/range overrides, bandgap enable, HDMI-mode enable, and pre-high-power override bits.
- MPLLA/MPLLB divided-clock and HDMI-clock override inputs expose enable, multiplier/divider, and override-enable fields.
- `SUPX_DIG_MPLLA_OVRD_IN_0` through `_5` and the equivalent MPLLB registers expose PLL enable, div5 clock, TX clock divider, V2I, standby, VCO frequency, calibration force, fractional-N enable/update, SSC enable/up-spread, PMIX, word-div2, multiplier, SSC peak/stepsize split fields, and fractional-N quotient/remainder/denominator fields.
- `SUPX_DIG_MPLLA_CP_OVRD_IN`, `MPLLA_CP_GS_OVRD_IN`, and equivalent MPLLB charge-pump fields expose proportional/integral current values and override-enable bits.
- `SUPX_DIG_SUP_OVRD_IN`, `PRESCALER_OVRD_IN`, `SUP_OVRD_OUT`, and `LVL_OVRD_IN` expose RTUNE request/acknowledge, TX calibration code, alternate low-power reference clock selection, DCO range/fine-tune, MPLL reference dividers, clock-detect result/enable, MPLL state override bits, RX VREF, TX VBOOST, and RX VCO VREF selection.
- `SUPX_DIG_DEBUG` and `SUPX_DIG_*_ASIC_IN` blocks mirror non-override ASIC input state for MPLLA/MPLLB, divided/HDMI clock paths, top-level PHY/reset/refclk/test/RTUNE state, level controls, bandgap, and charge-pump settings.
- `SUPX_ANA_PRESCALER_CTRL` and the visible part of `SUPX_ANA_RTUNE_CTRL` expose analog prescaler ATB/measurement/fast-start/vreg/hysteresis fields and RTUNE ATB/DAC/chop/frcon/vreg-feedback fields.

## Control Flow

There is no executable control flow in this chunk. The only "flow" implied by the data is the hardware sequencing performed by external driver code that uses these masks and shifts:

- Lane bring-up code can use power-up, MPLL, VCO, adaptation, DFE, AFE, CTLE, DCC, RCAL, signal-detect, squelch, and TX/RX override fields to configure or poll each lane.
- Fast-path or simulation/debug code can use `DIG_FAST_FLAGS` and `DIG_FAST_FLAGS_2` fields to skip or accelerate startup, adaptation, AFE/DFE/bypass/reference/IQ/VCO/DCC/signal-detect calibration paths.
- Firmware-assisted calibration code can use `DIG_FW_MM_CONFIG`, `DIG_FW_ADPT_CONFIG`, and `DIG_FW_CALIB_CONFIG` to load opaque configuration words.
- Shared supervisor code can use the `SUPX` override fields to force reference clocks, HDMI/divided clock paths, MPLL A/B parameters, SSC/fractional-N values, charge-pump settings, prescaler/RTUNE behavior, and level controls.

Actual ordering, delays, polling loops, locking, and error recovery are not encoded here; they live in AMDGPU display/PHY implementation files that include this generated header.

## State

The chunk defines compile-time descriptions of hardware register state:

- Adaptation and equalization state: ATT, VGA, CTLE boost/pole, DFE tap1-5, DFE summer/phase/data/bypass/error offsets, reference levels, IQ/phase adjustment, slicer controls, adaptation done, and adaptation control words.
- Calibration state: startup/adaptation/AFE/DFE/bypass/reference/IQ/VCO/DCC/signal-detect fast flags, CMNCAL RCAL/MPLL init/done status, DCC calibration code fields, VREF/current calibration codes, coarse MPLL tune fields, and initial power-up done bits.
- Lane override and status state: TX/RX disable overrides, squelch and VREF/termination/signal-detect PMA override outputs, LOS mask count, signal-detect filters and thresholds, signal-detect output override/input bits, lane transceiver mode override/input, RX statistics, and MPLL disable bits.
- Shared PLL/reference state: reference clock source/range, bandgap, HDMI mode, MPLLA/MPLLB enable/divider/multiplier/VCO/calibration/fractional-N/SSC/charge-pump controls, divided/HDMI clock inputs, prescaler DCO and reference divider fields, and top-level ASIC input status such as reset, test, RTUNE, and MPLL state.
- Analog support state: prescaler analog test/measurement/fast-start/vreg/hysteresis bits and visible RTUNE analog test/DAC/chop/frcon/vreg feedback fields.

Most fields are 16-bit masks, commonly with reserved high-bit ranges such as `RESERVED_15_8`, `RESERVED_15_12`, or `RESERVED_15_14`. Consumers must preserve reserved bits according to the register access rules outside this header.

## Dependencies

This chunk depends only on the C preprocessor and the surrounding include guard from the full header, but the constants are meaningful only with matching generated DPCS 4.2.2 register address definitions and AMD register access helpers.

Key external dependencies include:

- The corresponding DPCS 4.2.2 offset/address header that defines the register addresses matching these mask/shift macro names.
- AMDGPU/DC register helper macros that combine a register address, field mask, and field shift to compose writes or extract reads.
- PHY/link training, DisplayPort/HDMI, firmware calibration, and DCN resource code that selects physical lanes and supervisor PLL instances.
- Hardware register specifications or generated register database inputs for access type, reset values, write-one-to-clear behavior, signedness of tuning fields, and lane-to-connector mapping.

The repeated `RAWAONLANE2`, `RAWAONLANE3`, and `RAWAONLANEX` families indicate a shared generated layout across lanes. Code that abstracts over lanes must pair these masks with the correct per-lane register offsets from another chunk/header.

## Risks

- This is generated register metadata. A wrong shift or mask compiles cleanly but can program the wrong PHY bit, corrupt a neighboring field, or make calibration/status polling silently fail.
- The chunk starts mid-register: line 38172 is only the `DPCSSYS_CR1_RAWAONLANE1_DIG_ADPT_CTL_0__VAL_MASK`; the matching comment and shift are before this range.
- The chunk ends mid-register: `DPCSSYS_CR1_SUPX_ANA_RTUNE_CTRL__RESERVED_15_8__SHIFT` is visible, but the matching reserved mask is not present in this chunk.
- Many tuning fields are named generically `data`; the mask width is visible, but signedness, encoding, units, legal values, and reset defaults are not.
- Status-like fields such as `*_DONE`, `*_INIT`, `*_ACK`, `*_RESULT`, and `*_STATE` are indistinguishable from writable controls at the preprocessor level. Consumers need the external register spec for read/write and clear semantics.
- The generic `RAWAONLANEX` namespace can be confused with concrete lane namespaces. Mixing generic masks with the wrong concrete register offset would preserve bit layout but target the wrong hardware lane.
- Repeated MPLLA/MPLLB fields make copy/paste or table-index errors plausible. A/B PLL controls share layout but affect different clock sources.
- Reserved fields are explicitly exposed as masks. External write paths should avoid treating reserved masks as writable features unless the hardware spec requires a full-register write pattern.

## Unresolved Cross-Chunk References

- Lines before 38172 contain the start of `DPCSSYS_CR1_RAWAONLANE1_DIG_ADPT_CTL_0` and earlier lane 1 register definitions; this chunk only sees the tail of that register group.
- Lines after 40610 contain the rest of `DPCSSYS_CR1_SUPX_ANA_RTUNE_CTRL`, including at least the reserved-field mask corresponding to `RESERVED_15_8__SHIFT`, and any subsequent SUPX/DPCS field groups.
- Register offsets, access permissions, reset values, timing requirements, and read/write/clear behavior are outside this `*_sh_mask.h` chunk.
- Runtime consumers are not visible here; sequencing for lane calibration, PLL programming, signal-detect handling, firmware configuration, and RTUNE/prescaler control must be resolved from AMDGPU display/PHY source and the matching generated address header.


### chunk_1a83d3200446_0018 lines 40611-42974

# Chunk Research: chunk_1a83d3200446_0018

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`
Line range: 40611-42974

## Scope

This chunk is a generated AMD DPCS 4.2.2 register shift/mask header segment. It contains only C preprocessor register-field constants and register-name comments. There are no functions, structs, variables, executable statements, loops, or branches.

The range starts at the final mask of `DPCSSYS_CR1_SUPX_ANA_RTUNE_CTRL`, after that register's comment and shifts appeared in the previous chunk. It then covers the CR1 supervisor analog/digital blocks, including bandgap/reference controls, MPLLA/MPLLB analog and digital power/control/status/timer/calibration fields, clock/reset timing, RTUNE controls/status, and analog override output/status fields. The second large section covers CR1 `LANEX` digital/analog lane-interface definitions: ASIC override/input/output handoff, TX/RX power controls, TX DCC controls, RX VCO calibration, CDR/DPLL/adaptation/statistics controls, MPHY controls, and analog TX/RX override outputs. The chunk ends at the first shift definition for `DPCSSYS_CR1_LANEX_DIG_ANA_RX_DAC_CTRL`; the rest of that register is in the next chunk.

Within the requested line range there are 2,136 `#define` lines: 1,079 `__SHIFT` macros and 1,057 `_MASK` macros. There are 228 visible register comment blocks, split between 78 `DPCSSYS_CR1_SUPX_*` blocks and 150 `DPCSSYS_CR1_LANEX_*` blocks.

## API Surface

The exported API is the generated macro namespace consumed by AMDGPU register access helpers:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

These constants define bit positions and masks for packed DPCS CR1 hardware registers. Most masks are 16-bit-shaped values within `0x0000FFFFL`, with reserved high-byte ranges such as `RESERVED_15_8_MASK` and occasional wider-looking formatting from the generated header.

The `DPCSSYS_CR1_SUPX_ANA_*` section exposes analog supervisor controls:

- Bandgap/reference selection and measurement routing: `ANA_BG1`, `ANA_BG2`, `ANA_BG3`, and `ANA_SWITCH_PWR_MEAS`.
- MPLLA/MPLLB analog controls: `MISC1`, `MISC2`, `OVRD`, `ATB1-3`, `CTR1-5`, and `RESERVED1-2` for each MPLL.
- Fields cover PLL enable/reset/calibration override pairs, feedback-clock enable, RC/filter controls, voltage reference controls, charge-pump and SPO controls, PMIX/bypass controls, ATB measurement selectors, and reserved or NC bit ranges.

The `DPCSSYS_CR1_SUPX_DIG_*` section exposes digital supervisor controls:

- MPLLA/MPLLB power-control override, status, DAC max-range, timer, pclk-stable timer, calibration, analog-DAC output, and SSC spread-type field layouts.
- Clock/reset power-up timing for bandgap and reference/VPHUD paths.
- RTUNE debug/config/status/set/stat/count fields for RX, TXDN, and TXUP calibration or measurement values.
- Digital-to-analog override output fields for MPLLA/MPLLB, RTUNE, bandgap, PMIX, and analog status readback.

The `DPCSSYS_CR1_LANEX_DIG_ASIC_*` section exposes lane handoff and override fields:

- Lane-level ASIC override input, TX override inputs/outputs, RX override inputs/outputs, equalization override inputs, CDR/VCO ASIC inputs, and ASIC input/output status.
- Fields cover reset/request, pstate, low-power detect, width/rate, MPLL selection/enable, master MPLL A/B state and override enable, detect-RX request, data-valid/data-enable, loopback and beacon controls, RX adaptation controls, FOM/equalization handoff, calibration/VCO signals, and reserved ranges.

The `DPCSSYS_CR1_LANEX_DIG_TX_*` and `DPCSSYS_CR1_LANEX_DIG_RX_*` sections expose lane power, calibration, CDR, adaptation, and statistic controls:

- TX power states `P0`, `P0S`, `P1`, and `P2`, TX power-up timers, DCC bank/address/data/DAC controls and acknowledgements, TX clock alignment, and TX LBERT controls.
- RX power states `P0`, `P0S`, `P1`, and `P2`, RX power-up timers, VCO calibration controls/timers/status, RX alignment mask, RX LBERT controls/error status, CDR controls/status, DPLL frequency/bounds, adaptation configuration/status, DFE tap status and offsets, slicer controls, adaptation reset, DAC selector controls, CR bank access, and RX statistic match/control/count registers.
- MPHY RX PWM, RX termination low-speed control, and PWM clock-stable count fields.

The final `DPCSSYS_CR1_LANEX_DIG_ANA_*` section exposes analog override output field layouts:

- TX analog control override output, TX termination-code override and clocking, TX EQ override outputs 0-5, RX control/power/VCO override outputs, and RX calibration controls.
- The chunk only begins `RX_DAC_CTRL`; only `RX_ANA_CAL_DAC_CTRL__SHIFT` is visible before the boundary.

## Control Flow

There is no software control flow in this chunk. Runtime control flow comes from driver code that includes this header and uses these constants in register read, write, and read-modify-write sequences.

The implied usage pattern is:

1. Select the matching DPCS 4.2.2 register address from the companion offset/address header.
2. Use this chunk's `__SHIFT` macro to position a field value and `_MASK` macro to isolate or preserve that field.
3. Combine the constants with AMDGPU register helpers, typically field-set or field-get helpers.
4. Apply the correct CR1 supervisor, MPLL A/B, or lane-interface register name while programming PHY/link bring-up, power transitions, calibration, diagnostics, or test/override paths.

The visible hardware flow is data- and register-order oriented rather than algorithmic: supervisor analog defaults and PLL controls precede digital MPLL power/status/timers, RTUNE and analog override outputs follow, and then the lane interface progresses through ASIC handoff, TX/RX power and calibration, RX adaptation/statistics, MPHY, and final analog override outputs.

## State And Side Effects

The macros themselves create no runtime state and have no side effects. They only populate the C preprocessor namespace with numeric constants.

When consumed by driver code, the fields represent mutable or observable hardware state, including:

- Supervisor analog state: bandgap/reference routing, RTUNE reference selection, ATB measurement switches, MPLL calibration/enable/reset overrides, feedback-clock enables, PLL filter/charge-pump/SPO controls, PMIX/bypass controls, and analog status/override outputs.
- Supervisor digital state: MPLL power-control override and status bits, lock/calibration status, DAC max-range and output codes, timer thresholds, pclk-stable timing, SSC spread-type settings, clock/reset power-up timing, RTUNE debug/config/count/set/status values, and TX calibration codes.
- Lane ASIC handoff state: TX/RX pstate, reset/request, rate/width, MPLL selection and enable, master MPLL state, detect-RX request, data-valid/data-enable, loopback, beacon, low-power detect, RX adaptation and equalization signals, CDR/VCO controls, and override-enable/value pairs.
- TX/RX lane control state: TX power-state settings and timers, DCC DAC programming/acknowledgement, TX clock alignment/LBERT state, RX power-state settings and timers, VCO calibration controls/status, CDR/DPLL settings, adaptation algorithm configuration, DFE tap status, slicer offsets, statistic match/control/count registers, and MPHY PWM/termination controls.
- Analog override state: TX analog enable/reset/clock/rate/termination/EQ override outputs and RX analog control, power, VCO, and calibration override outputs.

Most registers are packed bitfields. Consumers must preserve unrelated bits during read-modify-write unless a hardware-specific sequence explicitly permits a full-register write. Reserved and NC masks document occupied ranges but do not make those bits safe to program.

## Dependencies

This header segment depends on the rest of `dpcs_4_2_2_sh_mask.h` for include guards, generated-file context, and register groups outside this line window. It also depends on companion offset/address headers, especially `dpcs_4_2_2_offset.h`, to map these shift/mask constants to actual MMIO register addresses.

Runtime consumers are AMDGPU DPCS/display PHY code and register helper macros that compose values from `_MASK` and `__SHIFT`. Meaningful call sites are expected around DisplayPort/PHY PLL setup, supervisor power-up, bandgap/reference control, RTUNE calibration, TX/RX lane power sequencing, CDR/VCO calibration, adaptation/equalization control, link diagnostics, LBERT/statistics, MPHY behavior, and ATE or debug override paths.

The chunk is generated data. It does not encode reset values, access permissions, legal enumerations, polling requirements, write-one-to-clear behavior, timing delays, power-domain constraints, or reserved-bit write rules. Those semantics must come from the hardware register database/specification and surrounding AMDGPU driver code.

## Risks And Invariants

- Boundary incompleteness is real: line 40611 is only the final `RESERVED_15_8_MASK` for `DPCSSYS_CR1_SUPX_ANA_RTUNE_CTRL`, while line 42974 is only the first shift macro for `DPCSSYS_CR1_LANEX_DIG_ANA_RX_DAC_CTRL`.
- Shift/mask pairing is mandatory. A field's `__SHIFT` and `_MASK` must come from the same register, supervisor block, MPLL A/B instance, or `LANEX` group.
- Similar names differ by layer and direction, such as ASIC vs ANA, TX vs RX, `OVRD_IN` vs `OVRD_OUT`, control vs status, and MPLLA vs MPLLB. Mixing them can compile cleanly while targeting the wrong hardware bit.
- Many fields are override-enable/value pairs. Setting an override enable with a stale override value, or writing a value without enabling the override path, can produce misleading or ineffective hardware behavior.
- Status, ack, clear, and control fields are not distinguished by type in this header. The mask name alone does not define read-only, write-one-to-clear, self-clearing, or sticky semantics.
- Reserved, NC, and full-range masks should not be inferred as writable. They are register-layout metadata, not permission declarations.
- Masks use `L` suffix constants and high-bit ranges within 16-bit register layouts. Callers should preserve unsigned 16/32-bit register semantics when shifting, complementing, or combining masks.
- Generated-header mistakes are high impact because wrong masks or shifts would generally still compile and could alter PHY PLL, calibration, link power, CDR/adaptation, or diagnostics behavior at runtime.

## Unresolved Cross-Chunk References

- Previous chunk is needed for the start of `DPCSSYS_CR1_SUPX_ANA_RTUNE_CTRL`, including its comment, shift macros, and preceding masks before the final reserved mask at line 40611.
- Earlier chunks are needed for file-level include guards, licensing/generated metadata, and any CR1 supervisor register groups preceding RTUNE.
- Next chunk is needed for the rest of `DPCSSYS_CR1_LANEX_DIG_ANA_RX_DAC_CTRL`, including its reserved shift and mask definitions.
- Later chunks are needed for the following RX DAC override/selector, RX AFE, CTLE, scope, and any remaining CR1 lane analog/digital register groups.
- Companion offset/address headers are required to map these field definitions to actual DPCS 4.2.2 registers.
- Driver call sites outside this header are required to identify actively programmed fields, diagnostic-only fields, reserved-bit preservation rules, interrupt/statistic semantics, self-clearing clocks, and required PLL/RTUNE/CDR/adaptation sequencing.


### chunk_9d2f3349da5d_0019 lines 42975-45359

# Chunk Research: chunk_9d2f3349da5d_0019

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`
Line range: 42975-45359

## Scope

This chunk is a generated AMD DPCS 4.2.2 register bitfield header segment. It contains C preprocessor constants only: register field `__SHIFT` values and matching `_MASK` values for DPCS CR1 lane registers and the start of DPCS CR2 supervisor registers. There are no functions, types, storage definitions, or executable statements in this line range.

The range covers 2,128 `#define` entries: 1,066 shift constants and 1,062 mask constants. It starts inside the `DPCSSYS_CR1_LANEX_DIG_ANA_RX_DAC_CTRL` block and ends inside the `DPCSSYS_CR2_SUP_ANA_MPLLA_CTR1` block, so both boundary register definitions are incomplete within this chunk.

## APIs and Interfaces

The public interface is the macro namespace exported by this header. Consumers use these macros with corresponding register offset macros from sibling ASIC register headers to construct field values and extract field values from MMIO register reads.

The naming convention is consistent across the chunk:

- `DPCSSYS_CR1_LANEX_*__FIELD__SHIFT` gives the bit offset for a field in a CR1 lane register.
- `DPCSSYS_CR1_LANEX_*__FIELD_MASK` gives the already-shifted mask for that field.
- `DPCSSYS_CR1_RAWLANEX_*` exposes raw lane digital PCS, FSM, IRQ, PMA, TX control, RX control, and ATE-facing fields.
- `DPCSSYS_CR2_SUP_*` exposes CR2 supervisor digital and analog fields, including reference clocks, MPLLA/MPLLB, spread-spectrum, charge pump, prescaler, level, bandgap, and analog test/control fields.

The macros are data constants, not helper APIs. Typical downstream use is expected to be of the form `(value << FIELD__SHIFT) & FIELD_MASK`, `REG_SET_FIELD`, or `REG_GET_FIELD` style helpers in AMDGPU/DC code. The chunk itself does not define those helpers.

## Register Groups Covered

CR1 digital analog receive/transmit field groups include:

- `DPCSSYS_CR1_LANEX_DIG_ANA_RX_DAC_CTRL*`, `RX_AFE_ATT_VGA`, `RX_AFE_CTLE`, `RX_SCOPE`, `RX_SLICER_CTRL`, IQ phase/sense controls, calibration update enables, analog status, RX termination override, MPHY override, signal-detect override, TX DCC DAC override, and TX override output fields.
- `DPCSSYS_CR1_LANEX_ANA_TX_*` analog TX fields for override measurement, power override, alternate bus, analog test bus controls, DCC DAC/control, termination code/control, override clock, and miscellaneous/reserved TX registers.
- `DPCSSYS_CR1_LANEX_ANA_RX_*` analog RX fields for clocks, CDR/deserializer, slicer control, power control, signal detect, calibration, analog test bus measurement/reference controls, and reserved RX registers.

CR1 raw lane digital field groups include:

- Raw memory placeholders for ROM/RAM common block fields.
- PCS transfer interface fields for TX/RX override inputs and outputs, PCS input/output state, RX adaptation acknowledgement/FOM, directed TX pre/main/post cursor requests, lane number, ATE override input, RX equalization overrides, termination control, and RX phase-2 calibration.
- FSM fields for override control, memory/status monitors, fast-path RX calibration/adaptation stages, MPLL/RCAL status, fast flags, CR lock, TX DCC flags/status, OCLA, TX EQ update, and RX IQ phase offset.
- IRQ fields for reset/request/rate/pstate/adaptation/phase-calibration/lane loopback/DCC/TX events, matching clear registers, and interrupt masks.
- PMA transfer interface fields for lane and supervisor overrides, TX/RX PMA override/status, MPHY override, RX adaptation override output, and lane rtune control.
- TX/RX control fields for FSM control, clock control, DCC continuous status, OCLA/UPCS OCLA, LOS mask, data-enable override, off-cancellation status, and adaptation status.
- Additional ATE-specific PCS override fields and master MPLL loop controls near the end of CR1.

CR2 supervisor field groups begin after `addressBlock: dpcssys_cr2_rdpcstxcrind`:

- Identification fields: `IDCODE_LO` and `IDCODE_HI`.
- Reference-clock override input fields and MPLLA/MPLLB divided/HDMI clock override inputs.
- MPLLA/MPLLB override input registers, spread-spectrum peak/step-size registers, and charge-pump override fields, including gear-shift variants.
- Supervisor override input/output, prescaler override, level override, debug, and ASIC input mirror fields.
- MPLLA/MPLLB ASIC input mirrors and clock ASIC input fields.
- Supervisor ASIC, level ASIC, bandgap ASIC, and MPLLA/MPLLB charge-pump ASIC input fields.
- Analog supervisor fields for prescaler, rtune, bandgap controls, switch power measurement, MPLLA miscellaneous control, MPLLA override, and MPLLA analog test bus.

## Control Flow

There is no runtime control flow in this chunk. The only ordering requirement is preprocessor inclusion order: the macros become available after this header is included.

The apparent flow in the file is register-map order. Each register comment is followed by one or more `__SHIFT` definitions and corresponding `_MASK` definitions. Consumers must pair the field shift and mask from the same register field; the header does not enforce this pairing.

## State and Data

No mutable C state is declared or changed. The chunk contributes compile-time numeric constants.

Most masks are 16-bit register field masks, commonly ending in `L` and using values such as `0x00000001L`, `0x000000FFL`, or `0x0000FF00L`. Some fields span multi-bit ranges, while many override/status/clear fields are single-bit. Reserved fields are also defined with shifts and masks, which lets generated code preserve full register layout but creates a risk if handwritten code writes reserved bits.

The state represented by these constants is hardware state external to this file:

- Analog RX/TX calibration and override state.
- Signal detect, termination, DCC, PLL, spread-spectrum, clock, prescaler, bandgap, and rtune state.
- Raw PCS/PMA/FSM/IRQ status and control state.
- ATE and debug/test bus selection state.

## Dependencies

This chunk depends on the rest of `dpcs_4_2_2_sh_mask.h` for adjacent register field definitions and include guards. It also depends conceptually on sibling generated headers in the AMD ASIC register tree that provide register addresses/offsets for the same `DPCSSYS_*` register names.

Downstream dependencies are expected to include AMDGPU/DC register helper macros that know how to apply these masks and shifts to register values. This chunk does not include those helper definitions and does not identify access semantics such as read-only, write-one-to-clear, self-clearing, or reserved-bit write policy beyond field names.

The register names imply coupling to DPCS 4.2.2 hardware blocks:

- CR1 lane analog/digital interfaces.
- CR1 raw lane PCS/PMA/FSM/IRQ/TX/RX/ATE interfaces.
- CR2 supervisor digital/analog and MPLLA/MPLLB interfaces.

## Risks and Notes

The largest practical risk is misuse of generated bit constants. Since all macros are plain preprocessor symbols, the compiler cannot prevent mixing a shift from one register with a mask from another register, using a CR1 macro with a CR2 register offset, or writing reserved fields.

Several fields are named as override enables, IRQ clear bits, self-clear disable bits, status bits, and ASIC input mirrors. Those names imply different read/write semantics, but the header only exposes bit positions. Correct behavior depends on hardware documentation or higher-level driver code preserving these semantics.

Boundary risk exists because the chunk starts after the first shift in `DPCSSYS_CR1_LANEX_DIG_ANA_RX_DAC_CTRL`; line 42974 defines `RX_ANA_CAL_DAC_CTRL__SHIFT` outside this chunk, while lines 42975-42977 provide the reserved shift and masks. Any merged documentation should include the preceding line to describe the full register block.

The chunk also ends before `DPCSSYS_CR2_SUP_ANA_MPLLA_CTR1` is complete. Lines 45358-45359 define only `ctr_icp_int__SHIFT` and `ctr_vref_en__SHIFT`; the remaining shifts and masks continue after the requested range. Any consumer relying on the chunk report alone should treat `MPLLA_CTR1` as incomplete here.

Generated naming includes hardware-specific spellings such as `TRESH` and `tunning`. These should not be normalized in code references because downstream source must match the generated macro names exactly.

## Unresolved Cross-Chunk References

- Previous chunk: completes the preceding `DPCSSYS_CR1_LANEX_DIG_ANA_RX_CAL` register and contains the missing `DPCSSYS_CR1_LANEX_DIG_ANA_RX_DAC_CTRL__RX_ANA_CAL_DAC_CTRL__SHIFT` line before this range.
- Next chunk: completes `DPCSSYS_CR2_SUP_ANA_MPLLA_CTR1` with the remaining shifts and all masks, then likely continues through further MPLLA analog supervisor controls.
- Sibling generated address headers are required to map these field masks to concrete register offsets.
- Driver code using `REG_SET_FIELD`, `REG_GET_FIELD`, or equivalent AMD helpers is outside this chunk and is needed to determine live control-flow usage and access semantics.


### chunk_bd7264729f8a_0020 lines 45360-47711

# Chunk Research: chunk_bd7264729f8a_0020

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`
Line range: 45360-47711

## Scope

This chunk is a middle slice of the generated DPCS 4.2.2 shift/mask header for AMD display PHY control/status registers. It contains C preprocessor constants only: field-position `__SHIFT` macros and field-bit `MASK` macros for `DPCSSYS_CR2` supervisor and lane registers.

The range starts inside the `DPCSSYS_CR2_SUP_ANA_MPLLA_CTR1` register definition, after its first two shift fields were defined in the previous chunk. It then covers the rest of MPLLA control, most analogous MPLLB analog/digital PLL control, supervisor clock/reset and resistor-tuning fields, CR2 Lane0 digital/analog TX/RX support fields, and CR2 Lane1 digital ASIC/TX/RX fields through `DPCSSYS_CR2_LANE1_DIG_RX_PWRCTL_RX_PSTATE_P0S`. The range ends before the next visible register, `DPCSSYS_CR2_LANE1_DIG_RX_PWRCTL_RX_PSTATE_P1`, completes in the following chunk.

This slice has 2,147 `#define` lines: 1,076 `__SHIFT` definitions and 1,071 `MASK` definitions. The five-definition difference is explained by the chunk starting mid-register.

## APIs And Data Defined

- The public API is generated macro data named `DPCSSYS_CR2_*__<FIELD>__SHIFT` and `DPCSSYS_CR2_*__<FIELD>_MASK`.
- Shift macros encode the low bit position of a field, usually as a small hexadecimal integer such as `0x0`, `0x7`, or `0xf`.
- Mask macros encode the raw field mask within the register, consistently using 32-bit-looking hexadecimal literals with an `L` suffix, for example `0x00000001L`, `0x0000FF00L`, or `0x0000F800L`.
- Most visible registers are 16-bit field maps: many definitions include explicit `RESERVED_15_*` masks, and full-width data/address fields use `0x0000FFFFL`.
- The source is not self-contained for addressing. The matching offset names live in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h`, where the same register names are exposed with an `ix` prefix.

Major visible register families include:

- CR2 supervisor analog MPLLA and MPLLB PLL fields: `MISC`, `OVRD`, `ATB`, `CTR`, and `RESERVED` registers for PLL current/voltage/reference controls, charge-pump and loop-filter fields, calibration/lock controls, bypasses, and analog test-bus measurement selectors.
- CR2 supervisor digital MPLLA and MPLLB power-control fields: `MPLL_PWR_CTL_MPLL_OVRD`, `STAT`, `MPLL_DAC_MAXRANGE`, `MPLL_TIMERS*`, `MPLL_CAL`, `MPLL_ANA_DAC_OUT`, and `SSC_GEN_SPREAD_TYPE`.
- Supervisor clock/reset and tuning fields: bandgap/reference power-up timers, `REF_VPHUD`, resistor-tuning debug/config/status, RX/TX set values, RX/TX status values, count configuration, and TX calibration code.
- Supervisor digital-to-analog override/status fields: `ANA_MPLLA_OVRD_OUT_*`, `ANA_MPLLB_OVRD_OUT_*`, `ANA_RTUNE_OVRD_OUT`, `ANA_STAT`, `ANA_BG_OVRD_OUT`, and MPLL PMIX override outputs.
- CR2 Lane0 digital ASIC interface fields: lane override inputs, TX override input/output registers, RX override output, ASIC input/output registers, and TX override output extension fields.
- CR2 Lane0 TX power/control and diagnostics: TX power-state programming for `P0`, `P0S`, `P1`, and `P2`; TX power-up timing registers; DCC CR-bank and DAC control/status/address fields; clock-alignment control; LBERT transmit pattern control; and RX-stat match/counter/control registers.
- CR2 Lane0 analog TX fields: TX override output controls, term-code overrides, EQ overrides, status bits, DCC DAC overrides, measurement overrides, TX power overrides, alternate bus, ATB controls, DCC DAC/control, term-code control, clock overrides, and miscellaneous/reserved TX analog controls.
- CR2 Lane1 digital ASIC interface fields: lane override, TX override input/output, RX override input/output, RX equalizer override input, TX/RX ASIC input/output, CDR/VCO ASIC inputs, OCLA, and TX override extension fields.
- CR2 Lane1 TX power/control fields: the same TX power-state, timing, DCC CR-bank/DAC, clock-alignment, and LBERT control shape visible for Lane0.
- CR2 Lane1 RX power-control fields: complete `RX_PSTATE_P0` and complete `RX_PSTATE_P0S` field maps are visible at the end of the chunk.

## Control Flow

There is no runtime control flow in this chunk. The file contributes compile-time constants used by register access macros and tables.

The normal consuming flow is:

1. DCN 3.1.5 resource code includes `dpcs_4_2_2_offset.h` and `dpcs_4_2_2_sh_mask.h`.
2. Register-table macros paste a register or field token into the generated `ix...`, `...__SHIFT`, and `..._MASK` names.
3. MMIO helpers use the offset header to locate a register and the shift/mask header to pack, unpack, or update individual fields.
4. The resulting writes drive display PHY PLL setup, power sequencing, calibration, lane override state, TX/RX power state, DCC DAC configuration, test/debug counters, and analog status collection.

Because these are macros, a wrong field value changes control flow only indirectly: consumers may branch on a decoded status bit, poll the wrong ready/lock bit, or write a malformed register value during link/lane initialization.

## State And Data Effects

- The chunk has no mutable software state and performs no reads or writes by itself.
- Its constants define the bit-level software contract for CR2 DPCS register state.
- Consumer writes can affect MPLLA/MPLLB enable/reset/calibration/lock state, spread-spectrum control, power-up timing, reference/bandgap power sequencing, resistor tuning, TX lane power states, RX lane power states, DCC calibration DACs, and debug/test-bus selection.
- Consumer reads can decode PLL status, RTUNE status, analog status, TX/RX ASIC status, RX statistic counters, DCC DAC acknowledgements, and lane status fields.
- Lane0 and Lane1 repeat many field shapes. This repetition is part of the hardware API: code or generated tables may rely on exact instance-specific prefixes even when bit positions match.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn315/dcn315_resource.c` directly includes this header together with `dpcs_4_2_2_offset.h`.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h` is the paired offset header. It supplies register offsets such as `ixDPCSSYS_CR2_SUP_DIG_MPLLA_MPLL_PWR_CTL_MPLL_OVRD` and `ixDPCSSYS_CR2_LANE1_DIG_TX_PWRCTL_TX_PSTATE_P0`.
- DPCS base segment values are supplied by the including resource code, for example the `DPCS_BASE__INST0_SEG*` definitions visible in `dcn315_resource.c`.
- Downstream register-list and access helpers in AMD display code depend on the exact token names and suffix conventions. The visible chunk does not define those helpers.
- Nearby ASIC variants, including `dpcs_3_1_4_sh_mask.h`, `dpcs_4_2_0_sh_mask.h`, and other DPCS 4.2.x headers, have closely related register shapes but are separate hardware contracts.

## Risks And Invariants

- The key invariant is generated-register-map fidelity. A changed shift or mask can silently pack a field into the wrong bits or decode the wrong hardware status.
- Shift and mask macros must remain paired by field name. This chunk begins with masks for `DPCSSYS_CR2_SUP_ANA_MPLLA_CTR1__ctr_icp_int` and `ctr_vref_en` whose shifts are outside the requested range.
- Reserved masks are still part of the register contract. Treating `RESERVED_*` fields as disposable can break read/modify/write masking logic or reserved-bit preservation in consumers.
- Many analog and PLL fields are calibration, bypass, reset, or override controls. Incorrect use can plausibly prevent link training, PLL lock, lane power-up, RX detection, or DCC calibration.
- The Lane0/Lane1 naming pattern is repetitive and easy to miscopy. A token with the correct field name but wrong lane prefix would compile when referenced deliberately, yet point consumers at a different lane's bit layout.
- Status and control fields share similar names across `OVRD_IN`, `OVRD_OUT`, `ASIC_IN`, and `ASIC_OUT` registers. Automated grouping must not merge these directions.
- Width assumptions should be derived from masks, not from names alone. Some fields are one bit, while timing, counter, DAC, address, pattern, and reserved fields can span multiple bits.
- The chunk is not a complete header unit. It depends on the file-level include guard and earlier/later definitions outside the line range.

## Unresolved Cross-Chunk References

- Lines immediately before 45360 contain the start of `DPCSSYS_CR2_SUP_ANA_MPLLA_CTR1`, including at least the `ctr_icp_int` and `ctr_vref_en` shift definitions. This chunk only sees the later shifts and all masks for that register.
- Lines after 47711 continue CR2 Lane1 RX power-control definitions, starting with `DPCSSYS_CR2_LANE1_DIG_RX_PWRCTL_RX_PSTATE_P1`; later RX power states and additional Lane1/LaneX/CR2 blocks are outside this chunk.
- The corresponding offset macros, address ranges, and base-index mechanics are outside this file and must be resolved through `dpcs_4_2_2_offset.h` and DCN 3.1.5 resource setup.
- The C code that uses these fields to sequence PHY, PLL, lane, RTUNE, DCC, and LBERT operations is outside the chunk. Field semantics visible here are inferred from generated names, not from behavioral code in this slice.
- The hardware register generator or authoritative register database is not present in this chunk, so reserved-field meanings, reset defaults, legal values, and side effects cannot be verified locally.


### chunk_75964d23129e_0021 lines 47712-50069

# Chunk Research: chunk_75964d23129e_0021

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`
Line range: 47712-50069

## Scope

This chunk is a generated AMD DPCS 4.2.2 register shift/mask header slice. It contains preprocessor constants only: `#define` symbols for register-field bit shifts and masks, plus generated comments naming register groups. There are no C functions, structs, enums, storage objects, branches, loops, or direct MMIO accesses in this range.

The requested range contains 2,140 visible `#define` lines: 1,071 `__SHIFT` macros and 1,069 `_MASK` macros. It starts in the middle of `DPCSSYS_CR2_LANE1_DIG_RX_PWRCTL_RX_PSTATE_P0S`, after most of that register's definitions have already appeared, and ends in the middle of `DPCSSYS_CR2_LANE2_DIG_RX_LBERT_CTL`, after the first three shift definitions and before the matching masks.

## APIs And Register Blocks

The API surface is the generated macro namespace consumed by AMDGPU display/DPCS register helpers. Each complete field normally appears as a pair:

- `<REGISTER>__<FIELD>__SHIFT`, the bit offset of the field within a 16-bit or 32-bit hardware register word.
- `<REGISTER>__<FIELD>_MASK`, the bit mask for that same field.

Major visible register families are:

- Tail of lane 1 RX power/VCO/link-test definitions. The chunk begins with the final `LANE1_DIG_RX_PWRCTL_RX_PSTATE_P0S` mask, then defines `PSTATE_P1/P2`, RX power-up timing, RX VCO calibration controls/timers/status, XAUI comma mask, LBERT control/error, CDR controls/status, DPLL frequency/bounds, adaptive equalization controls/status, RX statistic/match/counter controls, and MPHY RX controls.
- Lane 1 digital-to-analog override and status outputs. These include TX override, TX termination code, TX equalization, RX control/power/VCO override, RX calibration, DAC control, AFE attenuation/VGA/CTLE, scope/slicer controls, analog IQ/phase/sense/change-enable bits, status registers, SIGDET overrides, and TX DCC DAC override fields.
- Lane 1 analog TX and RX controls. The visible analog blocks include TX override measurement, TX power override, alternate bus, ATB controls, DCC DAC/control, termination code and clock override controls, TX miscellaneous/reserved registers, RX clock/CDR/DES/slicer/power/squelch/calibration/ATB measurement and force registers, and RX reserved storage.
- Beginning of lane 2 digital ASIC interface and override blocks. The lane 2 section starts at `DPCSSYS_CR2_LANE2_DIG_ASIC_LANE_OVRD_IN` and covers TX/RX override input and output buses, lane/TX/RX ASIC input and output buses, RX equalization and CDR/VCO ASIC input fields, OCLA, and additional TX/RX override groups.
- Lane 2 TX power and DCC controls. These include TX P-states `P0/P0S/P1/P2`, TX power-up timing registers, DCC CR bank address/data, DCC DAC control/range/select/ack/address, TX clock alignment, and TX LBERT control.
- Lane 2 RX power/VCO beginning. The chunk defines RX P-states `P0/P0S/P1/P2`, RX power-up timing, RX VCO calibration controls/timers/status, and XAUI comma mask. It ends while defining `DPCSSYS_CR2_LANE2_DIG_RX_LBERT_CTL`, so that register is incomplete in this chunk.

## Control Flow

There is no executable control flow in this chunk. Runtime behavior is created elsewhere by source files that include this generated header together with the matching DPCS 4.2.2 offset header and use register helpers to read, update, or write hardware registers.

The hardware flows implied by the field names include:

- RX power sequencing: selecting P-state-specific analog AFE, clock regulator, analog clock, deserializer, CDR, VCO reset/calibration/continuous calibration, and digital clock enable bits.
- RX timing and VCO calibration: programming AFE/VREG/clock/CDR/DESER/VCO wait times, calibration counters, frequency tune starts and steps, skip controls, status polling, and final VCO counter/correct/up indicators.
- Link bring-up and diagnostics: configuring CDR phase detector behavior, DPLL frequency/bounds, LBERT generation/error reporting, XAUI comma alignment masks, MPHY low-speed PWM/termination, statistic match/count controls, and debug/OCLA paths.
- Adaptive equalization: configuring adaptation modes, reset behavior, DAC control selects, ATT/VGA/CTLE/DFE tap status, slicer offsets, and error slicer level fields.
- Analog override and measurement paths: overriding or observing TX/RX power, termination, EQ, VCO, DAC, DCC, SIGDET, ATB, clock, calibration, and miscellaneous analog fields for lane 1 and lane 2.

Ordering constraints, polling loops, write-one-to-clear semantics, legal value ranges, and side effects are not encoded by these macros; they must be supplied by the consuming driver logic and hardware register specification.

## State

This chunk defines immutable compile-time constants. The runtime state represented by those constants is hardware state in DPCSSYS CR2 lane 1 and lane 2 registers:

- Configuration state: RX/TX P-state enables, power-up timing, VCO calibration knobs, CDR/DPLL tuning, adaptive equalization settings, TX/RX analog overrides, DCC DAC selection, clock alignment, low-speed MPHY control, and LBERT modes.
- Live status state: VCO FSM/done/correct/up fields, CDR status, adaptive ATT/VGA/CTLE/DFE tap status, statistic counters, analog status bits, DCC DAC acknowledgement, ASIC output buses, and LBERT error counts.
- Reset/request/control state: P-state VCO resets, adaptation resets, TX/RX power override enables, calibration resets/skips, DCC DAC controls, clock/test/reset controls, and interface override selection bits.
- Data windows and buses: CR bank address/data, generic ASIC TX/RX input/output buses, ATB measurement/control values, DAC/VDAC offsets, termination codes, DPLL frequency values, statistic match masks, and reserved/spare fields.

The macros are untyped integer constants. Consumers must apply the corresponding mask and shift to the correct register instance and preserve the expected unsigned register width.

## Dependencies

- Depends on `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h` for the matching MMIO/register addresses. This file only defines bit positions and masks.
- Depends on AMDGPU display/DPCS register access conventions that token-paste register and field names into `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` macro names.
- Depends on driver code outside this header for sequencing, polling, power management, reset handling, link training, diagnostic enablement, and legal values for enumerated-looking fields.
- Depends on the generated ASIC register database for DPCS 4.2.2. The lane 1 and lane 2 blocks are highly regular generated structures and should be regenerated from the authoritative source rather than manually edited.
- Related DPCS revision headers in the same directory can expose homologous field names, but they are separate ASIC contracts and are not interchangeable without checking masks, shifts, and register offsets.

## Risks And Invariants

- Numeric fidelity is the key invariant. A one-bit shift or mask error can silently program adjacent analog, power, calibration, or diagnostic fields.
- Boundary incompleteness is material. The first line is only the final `LANE1_DIG_RX_PWRCTL_RX_PSTATE_P0S__RESERVED_15_11_MASK`; the matching shifts and other masks are in the preceding chunk. The final visible register, `LANE2_DIG_RX_LBERT_CTL`, has only its shift definitions in this chunk; its masks follow in the next chunk.
- Lane instance prefixes are part of the API contract. Many lane 1 and lane 2 blocks are structurally similar, so an incorrect `LANE1`/`LANE2` prefix can compile while targeting the wrong physical lane.
- Several field names include `MASK` or reserved ranges in the hardware name, producing generated symbols such as `XAUI_COMM_MASK_MASK` and many `RESERVED_*_MASK` entries. Scripts and consumers must distinguish the hardware field name from the generated suffix.
- High-bit masks such as `0x00008000L` and wider 32-bit bus masks elsewhere in this generated file require unsigned bit handling. Signed intermediate arithmetic or truncated storage can corrupt field extraction/update.
- Reset, override, calibration, DCC, and power-control fields likely have hardware side effects invisible in this header. Incorrect write ordering can cause link training failures, stuck calibration, unstable clocks, or analog lane misconfiguration.
- Reserved fields are explicitly named and masked but should not be repurposed by consumers unless the ASIC specification says they are writable.

## Unresolved Cross-Chunk References

- The preceding chunk contains the beginning of `DPCSSYS_CR2_LANE1_DIG_RX_PWRCTL_RX_PSTATE_P0S` and earlier lane 1 RX power-state definitions, including `PSTATE_P0`.
- The following chunk contains the masks for `DPCSSYS_CR2_LANE2_DIG_RX_LBERT_CTL`, `LANE2_DIG_RX_LBERT_ERR`, later lane 2 CDR/DPLL/adaptation/statistic/analog definitions, and subsequent DPCS register groups.
- The matching offset header is needed to map these field macros to concrete register addresses and lane instances.
- The generated source database or hardware specification is needed for reset values, legal enumerations, side-effect semantics, and timing requirements.
- External AMDGPU display/DPCS implementation files decide when these fields are read or written, how lane 1 and lane 2 state transitions are ordered, and which diagnostics/overrides are valid for a given ASIC mode.


### chunk_f6e29fd82153_0022 lines 50070-52438

# Chunk Research: chunk_f6e29fd82153_0022

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`  
Line range: 50070-52438

## Scope

This chunk is a generated-style C preprocessor register field map for AMD DPCS 4.2.2 hardware. It contains only `#define` constants for field shifts and masks; it declares no functions, structs, enums, storage, or executable statements. The API surface is the macro namespace used by AMDGPU display/link code and register helper macros to pack, clear, and extract MMIO bitfields.

The requested range starts mid-register at `DPCSSYS_CR2_LANE2_DIG_RX_LBERT_CTL`: only the mask macros are visible here, while the corresponding shift macros are immediately before the chunk. The range also ends mid-register at `DPCSSYS_CR2_RAWCMN_DIG_CMN_CTL_1`: several trailing mask macros for TX PWM clock enable and reserved bits are immediately after this chunk.

## APIs And Register Families

- Lane 2 digital RX fields:
  - `DPCSSYS_CR2_LANE2_DIG_RX_LBERT_CTL` and `LBERT_ERR` expose lane BERT mode/sync and error count/overflow fields.
  - `DPCSSYS_CR2_LANE2_DIG_RX_CDR_CDR_CTL_[0-4]`, `CDR_STAT`, `DPLL_FREQ`, and `DPLL_FREQ_BOUND_[0-1]` define clock-data-recovery, spread-spectrum count/gain, DPLL frequency, and frequency bound fields.
  - `DPCSSYS_CR2_LANE2_DIG_RX_ADPTCTL_*` defines adaptation controller configuration, thresholds, mu values, reset, attenuator/VGA/CTLE/DFE tap status, slicer offsets, DAC control selection, and CR bank address/data fields.
  - `DPCSSYS_CR2_LANE2_DIG_RX_STAT_*` defines status matching, sampling, counter, comparator clock, stop, and mask/control fields.
  - `DPCSSYS_CR2_LANE2_DIG_MPHY_RX_*` defines MPHY RX PWM, termination, and analog PWM clock stable count fields.
- Lane 2 digital-to-analog override/status fields:
  - `DPCSSYS_CR2_LANE2_DIG_ANA_TX_*` provides TX analog override outputs for power, termination code, EQ, DCC DAC, clock, and miscellaneous TX control.
  - `DPCSSYS_CR2_LANE2_DIG_ANA_RX_*` provides RX analog override/control fields for power, VCO, calibration, DAC control, AFE attenuator/VGA/CTLE, scope, slicer, IQ phase/sense, signal-change enables, phase-adjust clock, status, termination code, MPHY, and signal-detect overrides.
- Lane 2 analog TX/RX fields:
  - `DPCSSYS_CR2_LANE2_ANA_TX_*` defines measurement override, power override, alternate bus, ATB routing, DCC DAC/control, termination code/control, override clock, miscellaneous TX controls, and reserved analog TX bytes.
  - `DPCSSYS_CR2_LANE2_ANA_RX_*` defines RX clock, CDR/deserializer, slicer control, power control, signal quality, calibration, ATB/reference/measurement/force, and reserved analog RX fields.
- Lane 3 digital ASIC/TX/RX fields:
  - `DPCSSYS_CR2_LANE3_DIG_ASIC_*` defines lane, TX, and RX override inputs/outputs plus ASIC input/output state fields.
  - `DPCSSYS_CR2_LANE3_DIG_TX_PWRCTL_*` defines TX power-state registers for P0/P0S/P1/P2, power-up timing registers, DCC CR bank access, DAC control/range/selection/ack/address, and clock alignment.
  - `DPCSSYS_CR2_LANE3_DIG_TX_LBERT_CTL` exposes lane 3 TX BERT control fields.
  - `DPCSSYS_CR2_LANE3_DIG_RX_STAT_*` repeats RX status matching, sampling, counter, comparator clock, and stop fields for lane 3.
- Lane 3 digital/analog TX fields:
  - `DPCSSYS_CR2_LANE3_DIG_ANA_TX_*` provides TX analog override/status fields analogous to lane 2, but the visible lane 3 digital analog section is TX-focused and does not include the lane 2 RX override families in this chunk.
  - `DPCSSYS_CR2_LANE3_ANA_TX_*` defines lane 3 analog TX measurement, power, alternate bus, ATB, DCC, termination, clock, miscellaneous, and reserved fields.
- Common raw digital fields:
  - `DPCSSYS_CR2_RAWCMN_DIG_CMN_CTL` defines common PHY function reset.
  - `DPCSSYS_CR2_RAWCMN_DIG_MPLLA_*` and `MPLLB_*` define MPLL A/B override controls for word div2, TX clock divider, div10/div8 clocks, bandwidth, SSC range/clock/enables, and fractional-N override values.
  - `DPCSSYS_CR2_RAWCMN_DIG_LANE_FSM_OP_XTND` defines a single lane FSM extension data bit.
  - `DPCSSYS_CR2_RAWCMN_DIG_CMN_CTL_1` defines common override pairs for MPLL init-cal disable, RTUNE request, HDMI mode enable, and TX PWM clock selection. The final TX PWM enable masks are outside this range.

The chunk contains 2,138 `#define` entries: 1,069 `__SHIFT` constants and 1,069 `_MASK` constants across 232 visible register comment groups.

## Control Flow

There is no runtime control flow in this chunk. The only operational model is compile-time macro substitution. Driver code includes this header, selects a `REGISTER__FIELD_MASK` and matching `REGISTER__FIELD__SHIFT`, and uses those constants with lower-level register read/modify/write helpers. The file ordering is register-table ordering by lane and block, not algorithmic ordering.

## State Model

The chunk does not own software state. It names bit ranges for external hardware state in the DPCS CR2 lane and raw-common register space:

- Lane 2 RX link training and receiver state: BERT counters, CDR/DPLL control, adaptation controller settings, DFE/CTLE/VGA/attenuator state, slicer levels, and RX statistics.
- Lane 2 TX/RX analog override state: power, equalization, termination, calibration, VCO, signal detect, DAC selection, and analog test bus routing.
- Lane 3 lane/ASIC/TX state: override enable/value pairs, ASIC-facing TX/RX signals, TX power states, TX startup timing, DCC calibration access, lane statistics, and TX analog controls.
- Common PHY state: function reset, MPLL A/B clocking and spread-spectrum overrides, fractional-N controls, lane FSM extension data, RTUNE, HDMI mode, and TX PWM clock controls.

Most registers are 16-bit field layouts with explicit `RESERVED_*` masks. Several fields are named as override-value/override-enable pairs, which implies consumers must set both the value bitfield and the corresponding enable bit to take effect. Status, counter, and reserved fields are represented with the same macro style as writable controls, so access direction and side effects are not encoded here.

## Dependencies

- This header depends on the companion DPCS 4.2.2 register address/offset header for actual MMIO addresses. This chunk only defines bit positions.
- Consumers depend on AMDGPU/DC register helper conventions that pair `*_MASK` and `*__SHIFT` macros by exact generated names.
- Lane 2 and lane 3 blocks depend on external lane instance selection and base-address mapping; the repeated lane prefixes here do not define how software chooses a lane.
- Hardware sequencing is external. For example, CDR/DPLL, adaptation reset, power-state, MPLL override, and calibration fields likely require ordering, polling, or delays in code outside this header.
- Access semantics are external. The chunk cannot distinguish read-only status/counter fields from writeable control fields or sticky/write-clear status fields.

## Risks

- A wrong shift or mask would compile cleanly but corrupt hardware programming. Risk is highest in dense control registers such as RX adaptation, lane override, TX power-state, DCC DAC, and MPLL override fields.
- The line range splits complete register definitions. Tools or reviewers that process only this chunk can miss the `LBERT_CTL` shifts before line 50070 and the trailing `CMN_CTL_1` masks after line 52438.
- Repeated lane families are visually similar. Copy-generation mistakes between lane 2 and lane 3 fields, or between MPLLA and MPLLB common fields, would be hard to detect by compilation alone.
- Several fields have generic names such as `data`, `VAL`, `NC7_0`, reserved fields, and override enable/value pairs. String-based consumers need full register-qualified macro names to avoid collisions or false grouping.
- Reserved masks are exposed as public macros. Accidental writes using full mask sets could touch reserved bits unless consumers deliberately preserve or clear them according to hardware documentation.
- Status and counter macros do not encode volatility, clear behavior, saturation, overflow, or polling requirements. Driver logic must derive those semantics from register documentation or existing sequence code.

## Unresolved Cross-Chunk References

- The preceding chunk contains the start of `DPCSSYS_CR2_LANE2_DIG_RX_LBERT_CTL`, including `MODE__SHIFT`, `SYNC__SHIFT`, and `RESERVED_15_5__SHIFT`; this chunk only has its masks.
- Earlier lane 2 RX groups before `LBERT_CTL`, including VCO calibration and XAUI comma mask context, are outside this chunk and should be reconciled in the file-level report.
- Lane 3 appears in this chunk beginning at `DPCSSYS_CR2_LANE3_DIG_ASIC_LANE_OVRD_IN`, so any lane 3 RX setup, CDR, DPLL, adaptation, or analog RX definitions before that point are in previous chunks.
- The chunk ends before `DPCSSYS_CR2_RAWCMN_DIG_CMN_CTL_1__TX_PWM_CLK_EN_OVRD_VAL_MASK`, `TX_PWM_CLK_EN_OVRD_EN_MASK`, and `RESERVED_15_13_MASK`; the next chunk is needed for the complete common control register.
- The next chunk likely continues with `DPCSSYS_CR2_RAWCMN_DIG_MPLL_STATE_CTL` and other raw-common DPCS controls, needed to understand MPLL state sequencing beyond the override fields visible here.


### chunk_ca42f3a78536_0023 lines 52439-54829

# Chunk Research: chunk_ca42f3a78536_0023

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`  
Line range: 52439-54829

## Scope

This chunk is a generated AMD DPCS 4.2.2 register shift/mask header slice. It contains C preprocessor constants only: no functions, types, storage, include directives, or runtime statements. The visible API is the set of `#define` names that encode a register, field, and whether the value is a field shift or an already-positioned bit mask.

The range contains 2,106 `#define` lines: 1,054 `__SHIFT` constants and 1,052 `_MASK` constants. The imbalance is expected from the chunk boundaries. The first three visible lines are masks for `DPCSSYS_CR2_RAWCMN_DIG_CMN_CTL_1`, whose corresponding shifts are in the previous chunk, and the final visible register `DPCSSYS_CR2_RAWLANE1_DIG_PCS_XF_ATE_TX_OVRD_IN_1` continues with additional masks after line 54829.

At a high level, the chunk covers the tail of CR2 common digital controls, a complete CR2 `RAWLANE0` digital lane block, and most of the corresponding CR2 `RAWLANE1` digital lane block through the middle of its ATE TX override register.

## APIs And Macro Surface

The public interface is a token-pasting-friendly bitfield contract:

- `REGISTER__FIELD__SHIFT` gives the field low-bit position.
- `REGISTER__FIELD_MASK` gives the field mask in its final register position.

Visible common-register groups include:

- `DPCSSYS_CR2_RAWCMN_DIG_MPLL_STATE_CTL`, with MPLL off/force-on timing, MPLLA/MPLLB state, bank select, and override-output-enable fields.
- Common calibration, SRAM, OCLA, support analog override, PCS/FW ID, RTUNE readback, SRAM boot-loader, power-gating, supply, VREF, resistance, reference-range, and miscellaneous configuration fields.
- Per-lane RTUNE arrays for RX, TXDN, and TXUP values indexed 0 through 7.

The `RAWLANE0` and `RAWLANE1` groups expose repeated lane-local APIs. Both lanes include:

- PCS crossbar TX/RX override input, PCS input/output, ATE override, equalization override, termination control, phase-2 calibration, lane number, reserved, and loopback-related fields.
- FSM controls and monitors for fast RX startup/adapt/AFE/DFE/reflvl/IQ/VCO/calibration states, common calibration status, flags, lock, TX DCC, OCLA, TX EQ update, and RX IQ phase offset.
- IRQ status, clear, and mask registers for RX/TX reset and request, RX rate/P-state/adaptation, phase-2 calibration, lane transceiver mode, loopback, and DCC-on-demand events.
- PMA crossbar lane/supply/TX/RX/MPHY override and status fields, including TX EQ coefficients, clock/data enables, termination controls, VBOOST/IBOOST, beacon, async, PWM, and adaptation map overrides.
- TX/RX control registers for FSM enable, clock selection, wait timing, LOS/data-enable override delays, continuous DCC/offcan/adapt status, and UPCS OCLA visibility.
- ATE RX/TX override registers that force rate, width, P-state, low-power detect, MPLL selection/state, async enables/data, detect-RX request, VBOOST, IBOOST, beacon, and serial/parallel loopback controls.

`RAWLANE0` is complete within this line range through `DPCSSYS_CR2_RAWLANE0_DIG_PCS_XF_TX_OVRD_IN_2`. `RAWLANE1` is visible from `DPCSSYS_CR2_RAWLANE1_DIG_PCS_XF_TX_OVRD_IN` through the first masks of `DPCSSYS_CR2_RAWLANE1_DIG_PCS_XF_ATE_TX_OVRD_IN_1`.

## Control Flow

There is no local runtime control flow. This header contributes compile-time constants used by AMDGPU display/DPCS register access code.

The implied external flow is:

1. Driver code selects a DPCS CR2 common or lane register by name using companion address/offset metadata.
2. Register helper macros expand field tokens into the `__SHIFT` and `_MASK` constants from this file.
3. The helper packs, extracts, or read-modify-writes a hardware register value.
4. Hardware state changes in the MPLL, PCS, PMA, FSM, IRQ, TX control, RX control, or ATE path represented by the chosen field.

The source ordering is structural rather than procedural: common CR2 definitions first, then `RAWLANE0` PCS/FSM/IRQ/PMA/TX/RX/ATE definitions, then the same sequence for `RAWLANE1` until the chunk ends.

## State Model

The chunk describes hardware register state and does not allocate or mutate software state.

Important state families represented by these fields include:

- Common MPLL and analog state: MPLLA/MPLLB state and bank select, force/off timing, RTUNE request and values, SRAM initialization/boot-loader state, power-gating overrides, supply power-good/iso/clock/reset overrides, VREF stats, resistance tuning, and reference clock range.
- Lane PCS state: TX/RX resets, requests, data enable, low-power detect, P-state, rate, width, loopback enable, EQ requests, TX coefficient direction, RX adaptation acknowledgement/FOM, and lane numbering.
- Lane FSM state: override control, memory address monitor, status monitor, fast-calibration state outputs, continuous calibration/adaptation flags, common calibration status, CR lock, TX DCC flags/status, and TX EQ update state.
- IRQ state: sticky or event-like status bits, corresponding clear bits, and mask bits for RX/TX events, adaptation events, PH2 calibration events, loopback, transceiver mode, and DCC on-demand.
- PMA state: TX/RX analog and digital override values/enables, termination, PWM, async, VBOOST/IBOOST, beacon, TX EQ pre/main/post coefficients, detect-RX, calibration state, and adaptation map override.
- TX/RX controller state: lane FSM enable, clock enable/source, wait timers, LOS mask counts, RX data-enable override timing, continuous offcan/adapt/DCC enable status, and OCLA probe enable state.
- ATE/test state: forced rate/width/P-state/LPD, master MPLL state override, TX/RX async override, detect-RX, VBOOST/IBOOST, beacon, and lane serial/parallel loopback overrides.

Most field widths are 16-bit-register style masks with `L`-suffixed literals. Consumers must treat masks as already shifted. A paired shift/mask mismatch would corrupt adjacent bits even though the C compiler would still accept the macro definitions.

## Dependencies And Integration

This chunk depends on the rest of `dpcs_4_2_2_sh_mask.h` for the include guard, license/header context, and adjacent incomplete register definitions. It also depends on companion generated DPCS 4.2.2 address/offset headers for the actual register addresses; this shift/mask file alone cannot identify MMIO or indirect register locations.

Expected consumers are AMDGPU display/DPCS register helpers that paste register and field tokens into names matching this header. Typical helper families in AMD display code use field `SHIFT` and `MASK` constants to implement set/get/update operations. This chunk therefore must stay synchronized with:

- DPCS 4.2.2 offset/address headers for the same register names.
- Any register-list tables that enumerate CR2 common, `RAWLANE0`, and `RAWLANE1` DPCS registers.
- Hardware register specifications or generator input that define access permissions, reset values, side effects, and reserved fields.
- Neighboring lane chunks, because lane 0 and lane 1 are repeated patterns and later chunks likely continue lane 1 and subsequent lane/register blocks.

## Risks

- Incorrect masks or shifts silently misprogram hardware. This file has no assertions that masks match shifts or that fields do not overlap.
- The range starts and ends inside register definitions, so chunk-local review cannot validate completeness for `DPCSSYS_CR2_RAWCMN_DIG_CMN_CTL_1` or `DPCSSYS_CR2_RAWLANE1_DIG_PCS_XF_ATE_TX_OVRD_IN_1`.
- Generated repeated lane blocks are vulnerable to instance-specific generation errors: a bad `RAWLANE1` macro could affect only lane 1 while analogous `RAWLANE0` definitions remain correct.
- Reserved fields are explicitly masked. Consumers should preserve or write documented reset values for reserved bits; this header does not encode which reserved fields are safe to write.
- Clear/status fields such as IRQ clear registers, adaptation flags, lock/status fields, DCC flags, and calibration status may be sticky, write-one-to-clear, read-only, or self-clearing in hardware. Those access semantics are not represented by shift/mask constants.
- Override-enable and override-value fields must be programmed coherently. Enabling overrides without the intended paired value can affect reset, P-state, rate/width, MPLL, PMA analog controls, TX/RX data paths, or loopback state.
- Power, reset, calibration, and clock fields likely require ordering and delays in consumer code. This header exposes independent bitfields but does not describe safe sequencing.

## Unresolved Cross-Chunk References

- The previous chunk is needed for the `DPCSSYS_CR2_RAWCMN_DIG_CMN_CTL_1` group comment and earlier fields. This range only includes `TX_PWM_CLK_EN_OVRD_VAL_MASK`, `TX_PWM_CLK_EN_OVRD_EN_MASK`, and `RESERVED_15_13_MASK` from that register.
- The next chunk is needed for the remaining `DPCSSYS_CR2_RAWLANE1_DIG_PCS_XF_ATE_TX_OVRD_IN_1` masks: lane TX-to-RX serial loopback override value/enable, TX async data override value/enable, and the reserved high-bit mask.
- The next chunk is also needed for subsequent `RAWLANE1` groups beginning with `DPCSSYS_CR2_RAWLANE1_DIG_PCS_XF_MASTER_MPLL_LOOP` and the rest of lane 1 ATE RX/TX auxiliary definitions.
- Register addresses, reset values, access permissions, and write-one-to-clear semantics are outside this chunk and must be resolved from companion generated offset headers or the hardware register source used to generate this file.
- Runtime users and sequencing constraints are not visible here. The chunk cannot prove how AMDGPU display code orders MPLL state changes, lane power/reset transitions, IRQ clearing, adaptation, calibration, or loopback programming.


### chunk_b1a17b46ff7c_0024 lines 54830-57219

# Chunk Research: chunk_b1a17b46ff7c_0024

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`
Line range: 54830-57219

## Scope

This chunk is a generated AMD DPCS 4.2.2 register shift/mask header segment. It contains C preprocessor constants and register-name comment banners only; there are no functions, types, global variables, branches, loops, or executable statements in this range.

The range starts in the middle of `DPCSSYS_CR2_RAWLANE1_DIG_PCS_XF_ATE_TX_OVRD_IN_1`, after that register's comment and shift definitions, and then covers the tail of RAWLANE1 PCS override masks. It then contains full RAWLANE2 and RAWLANE3 CR2 raw-lane digital definitions for PCS, FSM, IRQ, PMA, TX control, and RX control blocks. The range ends at the first two shift definitions for `DPCSSYS_CR2_RAWAONLANE0_DIG_FAST_FLAGS`, before the rest of that register and its masks.

Within the requested 2,390 lines, there are 2,105 `#define` constants under 285 visible register comment banners.

## APIs And Data Defined

The exported interface is a macro namespace for bitfield access:

- `<REGISTER>__<FIELD>__SHIFT` gives the field's starting bit position.
- `<REGISTER>__<FIELD>_MASK` gives the field mask value, usually in a 16-bit `0x....L` form for these DPCS registers.

Major register families visible in this chunk are:

- RAWLANE1 PCS tail: final masks for `ATE_TX_OVRD_IN_1`, then master MPLL loop enables, ATE RX override inputs, RX override output, and TX override input 2.
- RAWLANE2 PCS transfer interface: TX/RX override inputs, PCS input/output mirrors, adapt acknowledgements/FOM, TX pre/main/post cursor direction, lane number, reserved registers, ATE overrides, RX EQ override/delta IQ fields, termination controls, and phase-2 calibration request/disable controls.
- RAWLANE2 FSM/status block: override control, memory/status monitors, fast RX startup/adaptation/calibration flags, continuous calibration/adaptation flags, CR lock, TX DCC flags/status, OCLA, TX EQ update flag, common calibration status, and RX IQ phase offset.
- RAWLANE2 IRQ block: interrupt status and clear fields for RX reset/request/rate/pstate/adapt, lane transceiver mode, RX phase-2 calibration, loopback, DCC on-demand, and TX reset/request; includes IRQ mask registers.
- RAWLANE2 PMA transfer block: lane/supervisor/TX/RX override and PMA mirror fields, RTUNE control, MPHY override input/output, and RX adaptation override output.
- RAWLANE2 TX/RX control block: TX FSM and clock controls, TX DCC continuous status, OCLA/UPCS OCLA fields, RX FSM control, LOS mask control, RX data-enable override, OFFCAN/adapt continuous status, and RX UPCS OCLA fields.
- RAWLANE2 ATE PCS tail: ATE RX/TX override groups, master MPLL loop, ATE RX VCO/ref load overrides, RX override output 2, and TX override input 2.
- RAWLANE3 counterpart blocks: the same PCS, FSM, IRQ, PMA, TX control, RX control, and ATE PCS register families are repeated for lane 3 with `RAWLANE3` names.
- RAWAONLANE0 beginning: AFE/CTLE IDAC offsets, RX adaptation IQ/FOM/ATT/VGA/CTLE/DFE values, DFE VDAC/ref-level offsets, phase-adjust values, MPLLA/MPLLB coarse tune values, initial power-up done status, RX adaptation done, and the beginning of fast flag fields.

Common field patterns include value plus override-enable pairs, mirror/status fields named `*_IN`/`*_OUT`, request/acknowledge pairs, interrupt status plus clear registers, masks for reserved bits, and repeated 8-bit or wider `data` fields for adaptation, offsets, and monitor values.

## Control Flow

There is no software control flow in this chunk. The generated order is consistently:

1. A `//DPCSSYS_...` register-name comment.
2. One or more `__SHIFT` macros for fields in that register.
3. Matching `_MASK` macros for those fields.

The implied external flow is in driver code that includes this header: select a register address from the companion offset header, use these shift and mask constants with AMDGPU/DC register helpers, then perform reads, writes, read-modify-writes, polls, or interrupt clears. Any ordering requirements for reset, lane power, MPLL selection, RX adaptation, DCC, phase-2 calibration, or IRQ handling are external to this file.

## State And Side Effects

The macros themselves create no runtime state and have no side effects beyond preprocessor symbol definitions.

When consumed by register access code, these constants describe mutable hardware state for DPCS CR2 lane logic:

- TX/RX PCS state: reset, request, acknowledge, pstate, rate, width, low-power detect, data enable, async data, beacon, loopback, RX valid, LOS LFPS, and termination-related controls.
- PLL and clock state: MPLLA/MPLLB selection, enable/state mirrors, master MPLL loop controls, TX DCC status, TX clock control, and coarse tune values.
- RX adaptation/calibration state: AFE/DFE adapt controls, continuous adaptation/calibration flags, VCO/ref load override fields, IQ/ATT/VGA/CTLE/DFE adaptation values, phase-2 calibration request/disable, and adaptation done/FOM status.
- FSM/monitoring state: fast startup/calibration/adaptation bits, memory/status monitor fields, CR lock, common calibration status, RX IQ phase offset, OCLA/UPCS OCLA observation fields, and initial power-up done status.
- IRQ state: latched interrupt bits, corresponding clear bits, and mask bits for RX/TX control events and lane-specific conditions.
- PMA/MPHY transfer state: supervisor/lane/TX/RX PMA input/output mirrors, PMA override enables/values, RTUNE controls, and RX adaptation override outputs.

The header does not encode whether fields are read-only, write-only, write-one-to-clear, self-clearing, sticky, or require polling delays. Those properties must come from hardware documentation or the driver code using these symbols.

## Dependencies

This `_sh_mask` header depends on matching register offset/address definitions, expected to come from the DPCS 4.2.2 generated offset header in the same ASIC register family, especially `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h`.

Runtime users also depend on AMDGPU display register helper macros/functions that combine register offsets with these masks and shifts. Semantic interpretation depends on the generated DPCS 4.2.2 hardware register database or specification; this chunk only gives bit positions and masks.

Neighboring chunks are required for complete register-boundary context because the requested range starts and ends inside register definitions.

## Risks And Invariants

- The chunk begins with masks for `DPCSSYS_CR2_RAWLANE1_DIG_PCS_XF_ATE_TX_OVRD_IN_1`; the register comment and shift definitions are in the previous chunk, so a comment-only inventory would miss the first visible register.
- The chunk ends after two `DPCSSYS_CR2_RAWAONLANE0_DIG_FAST_FLAGS` shift macros and before the remaining fields and masks, so that register is incomplete here.
- These generated constants are precision-sensitive. A wrong lane number, register prefix, field spelling, shift, or mask may compile successfully while targeting the wrong hardware bit.
- RAWLANE2 and RAWLANE3 blocks are intentionally repetitive. The repetition should preserve lane identity; deduplicating names or treating lane 2 and lane 3 symbols as interchangeable would be unsafe.
- `RESERVED_*` masks appear throughout. Callers performing read-modify-write operations should preserve reserved bits unless the hardware specification explicitly says otherwise.
- Value/override-enable field pairs recur across PCS, PMA, ATE, MPHY, and adaptation controls. Setting an override value without managing its paired enable bit can leave hardware under normal control, while accidentally leaving an enable bit set can force lane behavior.
- IRQ clear registers likely have edge-sensitive or write-one-to-clear semantics, but this header only exposes bit locations. Code must not infer clearing behavior from the existence of `_CLR` masks alone.
- Status-looking fields such as `ACK`, `DONE`, `RESULT`, `STATUS`, `LOCK`, `FOM`, `OUT`, and monitor fields should not be assumed writable merely because masks are defined.
- PLL, reset, RX detection, DCC, RTUNE, adaptation, and phase-2 calibration fields likely have sequencing/timing constraints outside this header.

## Unresolved Cross-Chunk References

- The previous chunk is needed for the start of `DPCSSYS_CR2_RAWLANE1_DIG_PCS_XF_ATE_TX_OVRD_IN_1`, including its register comment and shift definitions.
- The next chunk is needed for the remainder of `DPCSSYS_CR2_RAWAONLANE0_DIG_FAST_FLAGS`, including later shift fields and all masks.
- Earlier and later chunks likely contain the corresponding RAWLANE0/RAWLANE1 and subsequent RAWAONLANE0/RAWAONLANE* definitions needed to compare lane symmetry and always-on lane coverage.
- The companion DPCS 4.2.2 offset header is required to map these field masks to concrete register addresses.
- Driver source outside this header is required to determine which fields are actively programmed, which are read as status, which IRQ clear bits use write-one-to-clear behavior, and which calibration/PLL/reset operations require ordered delays or polling.
- Hardware documentation or the original generated register database is required to verify reset values, legal enum encodings, access permissions, and safe programming order for PCS/FSM/IRQ/PMA/TX/RX/RAWAONLANE0 fields.


### chunk_8d96dd2c8efb_0025 lines 57220-59666

# Chunk Research: chunk_8d96dd2c8efb_0025

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`
Line range: 57220-59666

## Scope

This chunk is a generated AMDGPU DPCS ASIC register field header fragment. It contains C preprocessor `#define` constants for bit shifts and bit masks, not executable functions, structs, or runtime state. The visible register fields describe `DPCSSYS_CR2_RAWAONLANE*` digital/raw always-on lane registers for lane0 tail fields, complete lane1 through lane3 field maps, and the beginning of laneX aggregate field maps.

## APIs and Exports

The public surface in this chunk is macro-only. Each register block is introduced by a `//DPCSSYS_CR2_RAWAONLANE...` comment and then exports field macros using the pattern:

- `<REGISTER>__<FIELD>__SHIFT` for the field bit offset.
- `<REGISTER>__<FIELD>_MASK` for the field bit mask.

The chunk exposes register field definitions for these major categories:

- Lane0 continuation from `DPCSSYS_CR2_RAWAONLANE0_DIG_FAST_FLAGS` through `DPCSSYS_CR2_RAWAONLANE0_DIG_TX_DCC_CONFIG`.
- Full lane1 and lane2 maps from `AFE_ATT_IDAC_OFST` through `TX_DCC_CONFIG`.
- Full lane3 map from `AFE_ATT_IDAC_OFST` through `TX_DCC_CONFIG`.
- LaneX aggregate/alias map from `AFE_ATT_IDAC_OFST` through the start of `SIGDET_OUT_IN`.

The exported fields cover RX adaptation and calibration values (`RX_ADPT_*`, `RX_ADAPT_DONE`, `RX_ADAPT_FOM`), DFE and slicer controls, fast calibration flags, TX/RX override controls, loss-of-signal and signal-detect filtering, PLL status and disable controls, firmware configuration words, transceiver mode inputs, DCC calibration codes, TX DCC bank access, and MPLL background control.

## Control Flow

There is no runtime control flow in this chunk. Inclusion by C sources makes these constants available to register access helpers elsewhere in the AMDGPU driver. Runtime behavior is controlled by the consumers that combine these masks and shifts with MMIO register addresses from companion ASIC register headers.

The generation pattern is sequential and regular:

1. Define field offsets for one register.
2. Define the matching masks for the same register.
3. Move to the next register comment block.
4. Repeat the same field schema for lane-specific prefixes `RAWAONLANE1`, `RAWAONLANE2`, `RAWAONLANE3`, and the aggregate `RAWAONLANEX`.

Lane0 is not complete in this chunk: the line range begins in the middle of `DPCSSYS_CR2_RAWAONLANE0_DIG_FAST_FLAGS`, with the first visible lines continuing shift definitions from an earlier chunk. LaneX is also not complete here: the line range ends before the reserved mask for `DPCSSYS_CR2_RAWAONLANEX_DIG_SIGDET_OUT_IN` and before the laneX firmware/mode/config tail blocks that are expected by comparison with lanes 0-3.

## State and Data Semantics

The macros model 16-bit hardware register fields. Most masks are within `0x0000FFFFL`, and reserved fields cover unused high bits in each 16-bit register. Common field widths visible in this chunk include:

- 1-bit flags for enable/done/status/override selectors, such as `PH2_PWRUP_DONE`, `RX_ADAPT_DONE`, `FAST_*`, `*_OVRD_EN`, and `MPLL_STATE_DLY_EN`.
- 2-bit or 3-bit mode/response/threshold fields, such as lane transceiver mode and signal detect thresholds.
- 5-bit to 13-bit calibration/adaptation values, such as phase adjustment, CTLE/DFE taps, DCC calibration codes, and VGA/CTLE values.
- Full 16-bit opaque firmware/config/data fields, such as `DIG_FW_MM_CONFIG`, `DIG_FW_CALIB_CONFIG`, `DIG_TX_DCC_CONFIG`, `DIG_TX_DCC_BANK_ADDR`, and `DIG_TX_DCC_BANK_DATA`.

The state represented is hardware state, not software-owned memory. Correct use depends on matching each mask/shift pair with the corresponding register address and respecting reserved bits when composing writes.

## Dependencies

This header fragment depends on the broader generated AMD ASIC register include set:

- Register address macros for the same DPCS 4.2.2 block are expected in sibling headers, while this file supplies only shift/mask definitions.
- Consumers likely use AMDGPU register macros/helpers that apply `FIELD_PREP`-style operations or manual `(value << SHIFT) & MASK` composition.
- The field names imply hardware/firmware dependencies on DPCS lane initialization, RX adaptation, DFE calibration, signal detect, DCC calibration, MPLL control, and lane transceiver mode programming.

There are no local includes, function calls, type references, or compile-time conditionals visible in this chunk.

## Risks and Invariants

- The header is generated-looking and highly repetitive; manual edits risk creating subtle mismatches between lane0/lane1/lane2/lane3/laneX definitions.
- Consumers must not infer register width beyond the masks here. The constants describe 16-bit field layouts even though C integer literals are used.
- Reserved masks are exported like normal fields. Write paths should preserve or explicitly handle reserved bits according to hardware programming rules.
- LaneX appears to mirror per-lane fields as a generic or broadcast alias. Confusing laneX with a physical lane-specific prefix could route writes to the wrong address if paired with the wrong register-address macro.
- Some field names use generic `data`, `ADDR`, or `DATA`, so semantic meaning is only recoverable from the register block name and external hardware documentation.
- The chunk starts and ends inside register groups, so validation of field completeness requires adjacent chunks.

## Unresolved Cross-Chunk References

- Lines before 57220 contain the beginning of `DPCSSYS_CR2_RAWAONLANE0_DIG_FAST_FLAGS`; this chunk only sees the tail of its shift macros and all visible masks.
- Earlier lane0 register blocks before `DIG_FAST_FLAGS` are outside this chunk, including the start of lane0 adaptation and calibration definitions that lanes 1-3 show completely here.
- Lines after 59666 should contain the remaining `DPCSSYS_CR2_RAWAONLANEX_DIG_SIGDET_OUT_IN` reserved mask and likely the laneX firmware, transceiver mode, RX signal-detect config, and TX DCC config fields, based on the complete lane0-lane3 pattern.
- The matching register address definitions and all runtime users are outside this chunk; this report cannot confirm which fields are read-only, write-only, sticky, or firmware-owned.


### chunk_b36c12aac14d_0026 lines 59667-62032

# Chunk Research: chunk_b36c12aac14d_0026

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`
Line range: 59667-62032

## Scope

This chunk is a generated-style slice of the DPCS 4.2.2 shift/mask header. It defines preprocessor constants for bitfield positions and masks in DPCSSYS CR2 RAWAONLANEX, SUPX, and LANEX registers. There are no functions, structs, enums, storage objects, includes, conditionals, or executable statements in this range.

The exact range contains 2,140 `#define` lines and 226 visible register comment headers. Most definitions come in `__SHIFT` and `_MASK` pairs for a named field under a `//DPCSSYS_CR2_*` register comment. The range has 1,075 shift definitions and 1,065 mask definitions because it begins inside the final mask of `DPCSSYS_CR2_RAWAONLANEX_DIG_SIGDET_OUT_IN` and ends after two shifts, but before the two masks, for `DPCSSYS_CR2_LANEX_DIG_RX_DPLL_FREQ_BOUND_1`.

## APIs And Data Defined

This header exports C preprocessor constants consumed by AMDGPU display/DPCS register programming code. The API pattern is:

- `DPCSSYS_CR2_<BLOCK>_<REGISTER>__<FIELD>__SHIFT`: bit offset of a field in a 16-bit register view.
- `DPCSSYS_CR2_<BLOCK>_<REGISTER>__<FIELD>_MASK`: mask for extracting or writing the field.

Major register families visible in this chunk:

- RAWAONLANEX digital lane support: firmware MM/adaptation/calibration config, lane transceiver mode input/override, RX signal detect filter config, and TX DCC config. The first line is only the final reserved mask for the previous `SIGDET_OUT_IN` register.
- SUPX digital reference and MPLL override controls: reference clock source/range, bandgap, HDMI mode, MPLLA/MPLLB divider clocks, HDMI clocks, enable/standby/VCO/fractional-N/SSC/programming fields, SSC peak and step-size split registers, fractional quotient/remainder/denominator, charge-pump proportional/integral controls, and gain-scheduled charge-pump overrides.
- SUPX digital supervisor and ASIC input mirrors: supervisor override/status, prescaler, level override, debug bus selection, MPLLA/MPLLB ASIC input mirrors, divider and HDMI clock ASIC inputs, shared ASIC input, bandgap input, level input, and charge-pump ASIC input mirrors.
- SUPX analog controls: prescaler, RTUNE, bandgap BG1/BG2/BG3, switch power measurement, MPLLA/MPLLB analog misc/override/ATB/control/reserved registers.
- SUPX MPLL power-control and calibration blocks for both MPLLA and MPLLB: override bits, lock/calibration status, DAC max range/output, timers, PCLK stable timers, calibration control, and SSC spread type.
- SUPX clock/reset and RTUNE blocks: bandgap/reference power-up timers, reference VPHUD, RTUNE debug/config/status, RX/TXDN/TXUP set and status values, RTUNE counters, TX calibration code, analog override output mirrors, analog status, bandgap override output, and PMIX override outputs.
- LANEX ASIC lane/TX/RX control and mirror registers: lane loopback overrides, TX override inputs/outputs, RX override inputs/outputs, equalizer override fields, ASIC input mirrors for TX/RX/lane/equalizer/CDR-VCO, OCLA enables, and additional late TX/RX override registers.
- LANEX TX power/control: TX P-state definitions for P0/P0S/P1/P2, TX power-up timing registers, DCC CR bank address/data, DCC DAC control/range/selection/ack/address, TX clock alignment, and TX LBERT control.
- LANEX RX power/control and calibration: RX P-state definitions for P0/P0S/P1/P2, RX power-up timings, RX VCO calibration control/time/status, XAUI comma mask, RX LBERT control/error count, RX CDR control/status, DPLL frequency, and upper/lower frequency-bound fields.

The chunk is mostly 16-bit field metadata. Common fields include explicit override enable bits (`*_OVRD_EN`, `*_OVR_EN`, `EN`), status/ack bits (`ACK`, `DONE`, `STATE`, `STAT`), analog tuning values (`VCO`, `CP`, `RTUNE`, `SSC`, `DCC`, `VREF`, `VBOOST`), P-state power-control bits, and many `RESERVED_*` masks that preserve unused bit ranges.

## Control Flow

There is no runtime control flow. The preprocessor also has no conditional flow within this line range. The only ordering is the generated hardware-register order:

1. Complete the tail of RAWAONLANEX signal-detect and define RAWAONLANEX firmware, lane mode, RX signal-detect, and TX DCC fields.
2. Define SUPX reference clock, MPLLA/MPLLB override, supervisor, ASIC input, analog, MPLL power-control, clock/reset, RTUNE, and analog output/status field layouts.
3. Define LANEX ASIC override/input/output fields for lane, TX, RX, equalization, and CDR/VCO interfaces.
4. Define LANEX TX power, DCC, clock-align, and LBERT field layouts.
5. Define LANEX RX power, VCO calibration, LBERT, CDR, DPLL frequency, and the start of lower frequency-bound field layouts.

Runtime sequencing, polling, locking, and error handling are all outside this header. Consumers decide when to apply these masks and shifts to hardware register reads or writes.

## State And Data Effects

This chunk has no direct state effects. It does not allocate memory, mutate driver objects, read MMIO, write MMIO, take locks, or call helpers.

The constants indirectly affect hardware state when included by DPCS/DCE/DCN code that constructs register values. Fields in this chunk control or report:

- Display PHY reference clock, bandgap, prescaler, level, RTUNE, and MPLL configuration.
- MPLLA/MPLLB enable, standby, VCO, dividers, HDMI clock division, fractional-N, spread-spectrum, charge-pump, DAC, timer, and calibration state.
- Per-lane TX/RX enable, reset, rate, width, P-state, low-power, inversion, termination, equalization, CDR, VCO, DCC, clock alignment, loopback, async, beacon, and LBERT test behavior.
- RX/TX power-up timing, calibration timing, done/status values, error counters, and DPLL frequency bounds.

Because this file is only field metadata, every data effect depends on a consumer combining these macros with the matching register offset/address macros and then issuing the actual register access.

## Dependencies

Visible and inferred dependencies:

- Matching DPCS 4.2.2 register offset/address headers provide the register addresses for these field layouts. This chunk supplies only shifts and masks, not MMIO offsets.
- AMDGPU display/DPCS register helpers rely on the naming convention and on pairs of offset macros plus `__SHIFT`/`_MASK` macros to pack, update, and extract register fields.
- Consumer code must use the correct ASIC-family header set. These `DPCSSYS_CR2_*` fields are specific to DPCS 4.2.2 naming/layout and should remain synchronized with generated register metadata for that hardware generation.
- Hardware documentation or the upstream register database is the authority for field semantics. This source slice exposes names, bit positions, and masks but not reset values, access types, write-one-to-clear behavior, timing requirements, or legal enumerations.
- The surrounding include guard, license text, earlier/later register groups, and any file-level generation metadata are outside this requested range.

## Risks And Invariants

- Boundary risk: line 59667 is only `DPCSSYS_CR2_RAWAONLANEX_DIG_SIGDET_OUT_IN__RESERVED_15_2_MASK`; the corresponding comment and non-reserved field shifts/masks are immediately before this chunk.
- Boundary risk: lines 62030-62032 start `DPCSSYS_CR2_LANEX_DIG_RX_DPLL_FREQ_BOUND_1`, but its `LOWER_FREQ_BOUND_MASK` and `RESERVED_15_10_MASK` are immediately after this chunk.
- Each non-boundary field should have exactly one `__SHIFT` and one `_MASK` definition. Missing, duplicated, or mismatched pairs would break register packing/extraction macros.
- The visible masks are predominantly 16-bit values ending in `L`. Consumers should not infer 32-bit field width from the C literal type suffix; the masks describe low 16-bit register fields in this generated map.
- Reserved masks are part of the contract. Code that performs read-modify-write operations must preserve reserved bits unless hardware documentation says otherwise.
- A/B duplication is extensive for MPLLA/MPLLB, and P-state duplication is extensive for TX/RX P0/P0S/P1/P2. Small generation or copy errors can be hard to see because names and masks differ only by instance letter or P-state.
- Override-enable fields are common. Writing an override value without the corresponding enable bit, or setting an enable bit with stale override value bits, can produce ineffective or unintended PHY programming.
- These definitions cover analog PLL, clock, power, calibration, and DCC surfaces. Wrong field layout can cause display link bring-up failures, unstable clocks, failed CDR/VCO calibration, broken link training, excessive power use, or writes that disturb neighboring reserved fields.
- Status and control names are adjacent in several blocks (`*_OVRD_OUT`, `*_ASIC_IN`, `*_STAT`, `*_CAL`). Consumers must respect access direction; this header alone does not identify read-only versus writable fields.

## Unresolved Cross-Chunk References

- The full `DPCSSYS_CR2_RAWAONLANEX_DIG_SIGDET_OUT_IN` definition starts before line 59667, including its register comment, two signal-detect output fields, and their shifts/masks.
- `DPCSSYS_CR2_LANEX_DIG_RX_DPLL_FREQ_BOUND_1` continues after line 62032 with the masks for `LOWER_FREQ_BOUND` and `RESERVED_15_10`.
- The next register family after this chunk begins at `DPCSSYS_CR2_LANEX_DIG_RX_ADPTCTL_ADPT_CFG_0`, so RX adaptation-control field layouts are outside this report.
- Earlier chunks are needed to understand the preceding RAWAONLANEX signal-detect override/input group and any CR2 register families before this range.
- Later chunks are needed for the rest of RX DPLL/adaptation, additional lane receive controls, and the file-level closeout.
- Register offsets, reset values, legal field values, access permissions, and programming sequences are not present in this shift/mask slice and must be resolved from the matching offset headers, consumers, generated register database, or hardware documentation.


### chunk_dde6fd8f20f1_0027 lines 62033-64416

# Chunk Research: chunk_dde6fd8f20f1_0027

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`
Line range: 62033-64416

## Scope

This chunk is a generated AMD DPCS 4.2.2 register shift/mask header slice. It is data-only C preprocessor content: there are no functions, structs, enums, inline helpers, statements, or runtime branches.

The range contains 2,121 visible `#define` lines and 260 visible `//DPCSSYS...` register comments. It starts inside `DPCSSYS_CR2_LANEX_DIG_RX_DPLL_FREQ_BOUND_1`, after that register's `LOWER_FREQ_BOUND` and `RESERVED_15_10` shift macros, and begins with the matching mask macros. It then covers a large part of the `DPCSSYS_CR2_*` lane/register field map and crosses at line 64329 into `// addressBlock: dpcssys_cr3_rdpcstxcrind`. The chunk ends inside `DPCSSYS_CR3_SUP_DIG_MPLLA_OVRD_IN_0`, after the `MPLLA_FREQ_VCO_MASK` macro; the remaining masks for that register continue in the next chunk.

## APIs And Data Defined

- The public API surface is a generated set of field constants named like `DPCSSYS_<REGISTER>__<FIELD>__SHIFT` and `DPCSSYS_<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` macros define bit positions in 16-bit DPCS/PHY control and status registers. Values are written in hex, usually from `0x0` through `0xf`.
- `_MASK` macros define the corresponding bit masks, commonly with 16-bit values formatted as 32-bit hex with an `L` suffix, for example `0x000003FFL`, `0x00008000L`, or `0x0000FFFEL`.
- The first complete register group in this chunk is `DPCSSYS_CR2_LANEX_DIG_RX_ADPTCTL_ADPT_CFG_0`, whose fields configure adaptation timing and start control: `N_TOP_ASM1`, `N_TGG_ASM1`, `START_ASM1`, and `ADPT_CLK_DIV4_EN`.
- The last partially visible group is `DPCSSYS_CR3_SUP_DIG_MPLLA_OVRD_IN_0`, which exposes supervisor/MPLLA override fields such as `MPLLA_EN`, `MPLLA_DIV5_CLK_EN`, `MPLLA_TX_CLK_DIV`, `OVRD_EN`, `MPLLA_V2I`, `MPLLA_STANDBY`, and `MPLLA_FREQ_VCO`.

Major visible register families include:

- CR2 RX adaptation control: `ADPT_CFG_0` through `ADPT_CFG_9`, reset controls, ATT/VGA/CTLE/DFE tap status registers, even/odd DFE data/error VDAC offsets, slicer controls, error slicer levels, DAC control selectors, and CR-bank address/data fields.
- CR2 RX statistic and scope logic: load values, data masks, match controls, statistic controls, sample counters, statistic counters 0-6, calibration compare clock control, match controls 2-5, statistic stop, and related valid/loss controls.
- CR2 MPHY and digital analog override/status fields: MPHY RX PWM and termination controls, TX/RX analog override outputs, TX equalization override fields, RX AFE/CTLE/scope/slicer/IQ/calibration controls, analog status, sigdet overrides, TX DCC DAC controls, and fast-start/loopback/JTAG-related override bits.
- CR2 lane analog TX/RX fields: TX override measurement, TX power, alternate bus, ATB, DCC, termination code/control/clock, TX misc/reserved registers, RX clocks, CDR/deserializer, slicer, power, squelch, calibration, ATB measurement/force, and RX reserved fields.
- CR2 raw memory and lane PCS/PMA/FSM/IRQ/TX/RX control fields: raw ROM/RAM common registers, PCS TX/RX override/input/output/status registers, adaptation acknowledge/FOM, TX pre/main/post direction fields, lane number, ATE override fields, RX equalization overrides, phase-2 calibration, FSM override/status/fast-mode flags, IRQ status/clear/mask bits, PMA lane/supervisor/TX/RX override and input fields, TX/RX FSM and OCLA controls.
- CR3 supervisor fields beginning at `dpcssys_cr3_rdpcstxcrind`: IDCODE low/high, reference clock override input, MPLLA/MPLLB divider and HDMI clock override inputs, and the start of MPLLA override input 0.

## Control Flow

This chunk has no direct control flow. It influences control flow indirectly through callers that include the DPCS 4.2.2 offset and shift/mask headers, then pass these constants to register read/modify/write helpers.

The typical consuming flow is:

1. A DPCS-aware display implementation includes `dpcs_4_2_2_offset.h` and `dpcs_4_2_2_sh_mask.h`.
2. Code selects a register offset such as `ixDPCSSYS_CR2_LANEX_DIG_RX_ADPTCTL_ADPT_CFG_0` from the matching offset header.
3. It combines that register with field masks and shifts from this header to set, clear, extract, or poll individual hardware fields.
4. Hardware side effects then occur in DPCS PHY/lane state machines, adaptation logic, analog controls, PCS/PMA interfaces, IRQ reporting, or supervisor MPLL/reference-clock control.

Because this file is a macro API, the "call graph" is token-pasting and compile-time expansion rather than C symbol references. A bad mask or shift can make otherwise correct consumer code program the wrong bitfield.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe hardware state layout for DPCS CR2 lane and CR3 supervisor registers.
- Consumer-visible state includes RX adaptation state (`ASM1_DONE`, tap status, CTLE/VGA/ATT/DFE settings), RX statistic counters and match controls, analog TX/RX power/calibration/equalization/termination state, PCS/PMA override state, FSM command/status state, IRQ pending/clear/mask state, and MPLLA/MPLLB/refclk supervisor state.
- Several fields have explicit override enable/value pairs, for example `*_OVRD_VAL` plus `*_OVRD_EN`, or analog controls plus corresponding self-clear-disable bits. Consumers must preserve those pairings when constructing register updates.
- Many registers expose reserved-bit masks. These are part of the generated hardware contract: read/modify/write users should avoid accidentally setting reserved fields unless the hardware spec says otherwise.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn315/dcn315_resource.c` includes both `dpcs/dpcs_4_2_2_offset.h` and this `dpcs/dpcs_4_2_2_sh_mask.h`, making this header part of the DCN 3.1.5 display resource build.
- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h`; it supplies the `ixDPCSSYS_*` register indices that pair with these masks and shifts.
- Neighbor DPCS variants such as `dpcs_4_2_0_sh_mask.h`, `dpcs_4_2_3_sh_mask.h`, and `dpcs_3_1_4_sh_mask.h` contain closely related generated field maps, but their formatting and sometimes mask width differ. This chunk should be treated as the DPCS 4.2.2-specific contract.
- Runtime consumers depend on AMD display register helper macros/functions that compose register offsets with masks and shifts for MMIO access. Those helpers are outside this header.
- Hardware behavior depends on the DPCS register specification/generator. The semantic meaning of field values beyond their names, bit positions, and masks is external to this chunk.

## Risks And Invariants

- Exact macro names are ABI-like within the driver source. Token-pasting register helpers and table initializers can fail to compile if a field name, register prefix, or suffix changes.
- Each `__SHIFT` value must match its `_MASK` bit range. Silent corruption here can redirect writes to neighboring fields, including reserved fields or override-enable bits.
- The visible registers are mostly 16-bit fields; masks are encoded as `L` constants but still describe low 16-bit layouts. Consumers should not infer 32-bit field width from the literal formatting.
- Reserved masks are numerous and intentional. Automated analysis should not treat them as unused API without checking generated-header consumers and read/modify/write preservation rules.
- Several control groups use paired value/enable bits (`OVRD_VAL`/`OVRD_EN`, clock pulse/self-clear-disable, IRQ/IRQ_CLR). Setting only one side can leave hardware in a forced, stale, or uncleared state.
- The chunk boundary is not register-aligned at either end. Local completeness checks will falsely report missing shifts for `DPCSSYS_CR2_LANEX_DIG_RX_DPLL_FREQ_BOUND_1` and missing masks for `DPCSSYS_CR3_SUP_DIG_MPLLA_OVRD_IN_0` unless they account for adjacent chunks.
- CR2 and CR3 address blocks have different register index spaces in the matching offset header. Cross-block reuse of a field macro with the wrong `ixDPCSSYS_*` register would compile but target the wrong hardware register.
- Generated formatting differs across DPCS revisions: some sibling headers use shorter mask literals such as `0x03FFL`, while this file often uses `0x000003FFL`. Mechanical comparisons must normalize numeric values before flagging differences.

## Unresolved Cross-Chunk References

- Lines before 62033 contain the complete shift definitions and register comment for `DPCSSYS_CR2_LANEX_DIG_RX_DPLL_FREQ_BOUND_1`; this chunk only includes its two masks.
- Lines after 64416 contain the remaining `DPCSSYS_CR3_SUP_DIG_MPLLA_OVRD_IN_0` masks, starting with `MPLLA_CAL_FORCE_MASK`, plus subsequent CR3 MPLLA/MPLLB supervisor registers.
- The matching `dpcs_4_2_2_offset.h` register indices are outside this requested chunk. Field masks here cannot be mapped to actual register addresses without that file.
- Actual read/write call sites are outside this generated header. The visible names show likely consumers for RX adaptation, analog PHY control, PCS/PMA, FSM, IRQ, and supervisor clock code, but this chunk alone does not identify every runtime path.
- The generated source database or hardware spec that explains field value encodings, reset values, access permissions, and reserved-bit policy is not present in this chunk.


### chunk_26576d0de69f_0028 lines 64417-66785

# Chunk Research: chunk_26576d0de69f_0028

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`  
Line range: 64417-66785

## Scope

This chunk is a generated AMD DPCS 4.2.2 shift/mask header slice for `DPCSSYS_CR3` supervisor and lane register fields. It contains only C preprocessor constants and register-block comments. There are no functions, structs, enums, includes, conditionals, storage definitions, or executable statements.

The range starts in the middle of `DPCSSYS_CR3_SUP_DIG_MPLLA_OVRD_IN_0`, with only the final masks for that register visible, then covers a large supervisor digital/analog PLL and tuning span, all visible lane 0 ASIC/TX/status/analog-TX blocks, and the beginning of lane 1 ASIC override blocks. It ends in the middle of `DPCSSYS_CR3_LANE1_DIG_ASIC_RX_OVRD_IN_0`. The visible slice has 2,143 `#define` lines across 227 register blocks: 1,076 visible `__SHIFT` definitions and 1,067 visible `_MASK` definitions. The shift/mask imbalance is from partial register blocks at both boundaries.

## APIs And Data Defined

The public API surface is generated macro metadata in the forms:

- `DPCSSYS_CR3_<BLOCK>__<FIELD>__SHIFT`
- `DPCSSYS_CR3_<BLOCK>__<FIELD>_MASK`

`__SHIFT` constants define bit positions for fields in 16-bit DPCS register words. `_MASK` constants define the corresponding field masks, generally as `0x....L` long integer literals. The chunk does not define register addresses; it must be paired with `dpcs_4_2_2_offset.h` and the AMD display register-access helpers.

Major visible register families are:

- `SUP_DIG_MPLLA` and `SUP_DIG_MPLLB` override, spread-spectrum, fractional-N, charge-pump, ASIC-input, divider-clock, HDMI-clock, MPLL power-control, timer, calibration, DAC, and spread-type fields.
- Supervisor override/status fields including `SUP_OVRD_IN`, `PRESCALER_OVRD_IN`, `SUP_OVRD_OUT`, `LVL_OVRD_IN`, `DEBUG`, `ASIC_IN`, `LVL_ASIC_IN`, `BANDGAP_ASIC_IN`, and analog override output/status blocks.
- `SUP_ANA` prescaler, RTUNE, bandgap, switch power-measurement, MPLLA/MPLLB miscellaneous, override, ATB, control, and reserved fields.
- Clock/reset and RTUNE programming/status fields, including background/reference power-up timing, VPHUD, RTUNE configuration, counters, set values, status values, and TX calibration code.
- `LANE0_DIG_ASIC` lane/TX/RX override and ASIC mirror fields for request/data enable, pstate, rate, width, PLL selection, reset, HDMI mode, detect-RX, invert, low-power detect, DC coupling, extended FIFO, MPHY mode, boost, DCC bypass, ACK, DETRX result, and related status.
- `LANE0_DIG_TX_PWRCTL` fields for TX P0/P0S/P1/P2 power-state programming, power-up timing, DCC bank access, DCC DAC control/range/selection/ack/address, TX clock alignment, and LBERT control.
- `LANE0_DIG_RX_STAT` fields for RX statistic load values, pattern masks/matches, statistic controls, sample count, seven counters, calibration comparator clock control, match controls, and stop controls.
- `LANE0_DIG_ANA` digital-to-analog TX override outputs, TX termination-code override, TX EQ override, analog status, TX DCC DAC override outputs, and a second TX override output block.
- `LANE0_ANA_TX` direct analog TX controls for override measurement, power override, alternate bus/ATB, DCC DAC, DCC control, term-code control, override clocking, miscellaneous TX drive/vreg/inversion fields, and reserved/non-connected fields.
- Initial `LANE1_DIG_ASIC` blocks mirroring the lane 0 ASIC lane/TX override input and TX override output layout, ending partway through RX override input 0.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is the generated declaration order: each register comment is followed by its field shifts and masks.

At compile time, consumers include this header with the matching offset header and use token-pasted register names or explicit macro names to manipulate MMIO values. The implied consuming flow is:

1. Select a register address/index from `dpcs_4_2_2_offset.h`, such as `ixDPCSSYS_CR3_SUP_DIG_MPLLA_OVRD_IN_0`, `ixDPCSSYS_CR3_LANE0_DIG_TX_PWRCTL_TX_PSTATE_P0`, or `ixDPCSSYS_CR3_LANE1_DIG_ASIC_RX_OVRD_IN_0`.
2. Read or prepare a 16-bit register value through AMD display/DC register helpers.
3. Encode a field by shifting by `__SHIFT` and applying `_MASK`, or decode by masking and shifting back.
4. Write the composed value back through the external register accessor.

The macro groups imply hardware protocol sequences, but do not implement them: MPLL override/programming, SSC/fractional-N updates, PLL power-state/timer programming, RTUNE handshakes, DCC DAC request/ack paths, TX power-state transitions, RX statistics sampling, and lane override enable/value pairing.

## State And Data Effects

This header slice has no mutable software state and performs no I/O by itself. It describes hardware register state that external driver code may read or write.

Important state patterns visible in the fields include:

- Override-gate/value pairs, usually named `*_OVRD_EN`, `OVRD_EN`, or `EN`, where a value bit or packed field affects hardware only when the associated override/enable bit is asserted.
- MPLLA/MPLLB control fields for enable, standby, VCO frequency, TX clock divider, calibration force, clock sync override, fractional-N numerator/denominator pieces, SSC peak/step values, charge-pump proportional/integral settings, and power-control status.
- Analog supervisor state for bandgap, RTUNE, MPLL ATB/control, power measurement, reserved bits, and analog override output readbacks.
- Timing/counter state for MPLL lock/stable timers, background/reference power-up timing, RTUNE counters, TX power-up timings, RX statistics sample count, and statistic counters.
- Lane 0 TX state for pstate-specific analog reference generation, clocks, reset, serial enable, data enable, VCM hold, RX detect, VBOOST, and DCC compensation calibration.
- Lane 0 diagnostic/statistical state for RX pattern matching, statistic collection, stop/start-style controls, comparator clocking, and counter readout.
- Analog TX drive/equalization state for term-code, EQ cursor/leg controls, DCC DAC, VREG, slew, inversion, peaking, and power/measurement overrides.

Reserved, `NC*`, and `RESERVED_*` fields are represented as masks just like active fields. Consumers should preserve them during read-modify-write unless the hardware specification explicitly allows overwriting them.

## Dependencies

- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h`. It provides the register indices/addresses for the fields in this slice, including `ixDPCSSYS_CR3_SUP_DIG_MPLLA_OVRD_IN_0` at line 7652, `ixDPCSSYS_CR3_LANE0_DIG_TX_PWRCTL_TX_PSTATE_P0` at line 7800, and `ixDPCSSYS_CR3_LANE1_DIG_ASIC_RX_OVRD_IN_0` at line 7876.
- One non-generated include site was visible in this repository snapshot: `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn315/dcn315_resource.c` includes both `dpcs/dpcs_4_2_2_offset.h` and `dpcs/dpcs_4_2_2_sh_mask.h`.
- Correct use depends on AMD display register helper layers that combine register offsets with generated shift/mask constants, often through token-pasted register and field names.
- The semantic contracts for MPLL programming, RTUNE, DCC DAC handshakes, TX power-state transitions, RX statistics, and analog TX tuning are not encoded here. They come from hardware documentation and consuming display/PHY code.
- Neighboring DPCS versions, such as `dpcs_4_2_0` and `dpcs_4_2_3`, define analogous CR3 register indices and likely share much of this layout, but this chunk itself is specific to `dpcs_4_2_2`.

## Risks And Invariants

- Numeric fidelity is the key invariant. A one-bit mask or shift error can corrupt PLL setup, clock selection, RTUNE, TX power sequencing, DCC calibration, RX statistics, or analog TX drive/equalization.
- Field names are API. Generated register helpers and token-pasting code require exact spelling, including lane number, `MPLLA` versus `MPLLB`, `OVRD`, `ASIC_IN`, `PWR_CTL`, and reserved/NC field names.
- The first and last visible register blocks are incomplete. Automated validation must not assume every register in this range has complete shift and mask sets.
- Many fields are packed multi-bit values, not booleans: multipliers, TX clock divisors, fractional-N values, SSC peak/step fields, charge-pump settings, pstate/rate/width fields, timing values, DCC DAC selectors, statistic counters, and analog tuning codes.
- Boolean control bits often sit adjacent to multi-bit value fields. Incorrect masking can accidentally enable an override, assert reset, force calibration, suppress a clock, or change a power-state value.
- MPLLA and MPLLB blocks are highly parallel. Copying an `MPLLA` macro into an `MPLLB` access path, or vice versa, may compile in handwritten code but program the wrong PLL field.
- Lane 0 and lane 1 ASIC override blocks are also parallel. Cross-lane mistakes can target the wrong lane's bitfield or combine a lane 0 mask with a lane 1 offset.
- Handshake-like fields such as RTUNE request/ack, DCC DAC request/ack, TX/RX ASIC ACK/result fields, statistic start/stop/done controls, and calibration/status bits require external sequencing. This header provides no ordering, polling, timeout, or locking guarantees.
- The mask literals use an `L` suffix. Consumers should continue using the existing AMD register types/helpers so sign-extension or type-width assumptions do not leak into field extraction.

## Unresolved Cross-Chunk References

- Lines before 64417 contain the comment and earlier shift/mask definitions for `DPCSSYS_CR3_SUP_DIG_MPLLA_OVRD_IN_0`; this chunk only includes its final masks from `MPLLA_CAL_FORCE_MASK` through `RESERVED_15_15_MASK`.
- Lines after 66785 contain the remaining masks for `DPCSSYS_CR3_LANE1_DIG_ASIC_RX_OVRD_IN_0`, including at least `RATE`, `RATE_OVRD_EN`, `WIDTH`, `WIDTH_OVRD_EN`, and `RESERVED_15_13` masks shown immediately after the requested range.
- Later lane 1 RX override, ASIC input, TX/RX power-control, statistics, digital-to-analog, and analog TX/RX blocks are outside this chunk.
- Earlier CR3 register definitions, the file license/include guard, and any CR0-CR2 or pre-CR3 DPCS definitions are outside this range.
- The actual MMIO address values and base-instance mapping are in `dpcs_4_2_2_offset.h` and resource code, not in this shift/mask chunk.
- Any driver logic that sequences MPLL, RTUNE, DCC, TX power, RX statistics, or analog TX programming is outside this generated macro slice.


### chunk_22f3ca9f4403_0029 lines 66786-69143

# Chunk Research: chunk_22f3ca9f4403_0029

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`
Line range: 66786-69143

## Scope

This chunk is a middle slice of the generated DPCS 4.2.2 shift/mask header for the AMD display PHY/control subsystem. The visible range is data-only C preprocessor content: register-field `__SHIFT` and `_MASK` constants, grouped by register comments such as `//DPCSSYS_CR3_LANE1_DIG_ASIC_RX_OVRD_IN_1`.

The range is entirely within the `dpcssys_dpcssys_cr3_dispdec` address block introduced earlier in the file. It starts in the middle of `DPCSSYS_CR3_LANE1_DIG_ASIC_RX_OVRD_IN_0`, after that register's shifts and early masks, and ends in the middle of `DPCSSYS_CR3_LANE2_DIG_ASIC_RX_ASIC_IN_0`, before the rest of that register's shifts and all of its masks.

Visible content covers the end of CR3 lane 1 digital ASIC RX override definitions, a broad set of CR3 lane 1 digital/analog TX and RX control/status fields, and the beginning of CR3 lane 2 digital ASIC override and in/out fields.

## APIs And Data Defined

- The public API surface is generated preprocessor constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- The constants describe bit positions and bit masks for 16-bit and wider DPCS indexed-register fields. Values are hexadecimal integer literals, with masks conventionally suffixed by `L`.
- This chunk contains 2,141 visible `#define` lines: 1,073 shift constants and 1,068 mask constants. The shift/mask count differs because the requested line range cuts through register definitions at both ends.
- There are 217 visible register comment headings. These headings are not C declarations, but they define the grouping expected by generated consumers and by humans reading the register map.

Major visible register families include:

- Lane 1 digital ASIC RX override and status fields: `DIG_ASIC_RX_OVRD_IN_0..6`, `RX_OVRD_EQ_IN_0..1`, `RX_OVRD_OUT_0`, `RX_ASIC_IN_0..1`, `RX_EQ_ASIC_IN_0..1`, `RX_CDR_VCO_ASIC_IN_0..1`, and `RX_ASIC_OUT_0`.
- Lane 1 digital ASIC TX fields: `TX_ASIC_IN_0..2`, `TX_ASIC_OUT`, `TX_OVRD_IN_5`, and `TX_OVRD_OUT_1`.
- Lane 1 TX power-control and calibration fields: `TX_PWRCTL_TX_PSTATE_P0/P0S/P1/P2`, TX power-up timing registers, DCC bank/data/DAC controls, TX clock alignment, and TX LBERT control.
- Lane 1 RX power-control, VCO calibration, CDR, DPLL, adaptation, statistics, MPHY, and LBERT fields.
- Lane 1 digital-to-analog override/status fields for TX output, TX termination, TX equalization, RX control/power/VCO/calibration/DAC/slicer/signal-detect, MPHY, and TX DCC DAC override outputs.
- Lane 1 analog TX/RX fields: TX override measurement/power/alternate bus/ATB/DCC/termination/misc/reserved registers and RX clock/CDR/slicer/power/squelch/calibration/ATB/reserved registers.
- Lane 2 digital ASIC fields beginning at `DIG_ASIC_LANE_OVRD_IN`, then TX override/in/out registers, RX override/in/out registers, lane loopback fields, TX ASIC input/output fields, and the beginning of `RX_ASIC_IN_0`.

Representative field semantics visible in the names include request/ack handshakes, override-enable bits, reset/data-enable/invert/low-power/disable controls, power states and rates, lane width, PLL and VCO calibration values, CDR tracking/SSC/alignment, equalization taps and CTLE/VGA/AFE settings, termination controls, LBERT test controls, statistics match/counter controls, analog test-bus selection, and reserved bit ranges.

## Control Flow

There is no runtime control flow in this chunk. It contains no functions, inline helpers, conditionals, loops, structs, or enums.

Runtime behavior is affected indirectly when consuming code includes `dpcs_4_2_2_sh_mask.h` together with the matching offset header and uses token-pasted register-field macros to build read/modify/write operations. A typical consuming flow is:

1. DCN 3.1.5 resource code includes `dpcs/dpcs_4_2_2_offset.h` and `dpcs/dpcs_4_2_2_sh_mask.h`.
2. Register tables or helper macros identify a DPCS indexed register such as `ixDPCSSYS_CR3_LANE1_DIG_RX_ADPTCTL_ADPT_CFG_0`.
3. Field helpers use this header's `__SHIFT` and `_MASK` constants to isolate, insert, or update named bitfields.
4. The resulting value is read from or written to hardware through AMD display MMIO/indexed-register access helpers outside this file.

Because this is field metadata, the control-flow risk is indirect: an incorrect shift or mask can make later code program the wrong field while all C control flow still appears normal.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants are compile-time data used by C code that accesses DPCS CR3 lane registers.
- Hardware state affected by consumers includes PHY lane reset and enable sequencing, TX/RX power states, data path enables, PLL/MPLL and VCO calibration, CDR behavior, RX adaptation/equalization, analog termination, signal-detect behavior, loopback/test modes, LBERT test state, statistics counters, and analog test bus routing.
- Override registers have paired value and enable fields, for example `*_OVRD_EN` patterns. Consumers generally must set both the override value and its enable bit for a forced value to take effect.
- Many fields are reserved ranges. Consumers should preserve reserved bits through masked updates unless the hardware programming guide explicitly says otherwise.

## Dependencies

- The matching offset API is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h`, which defines `ixDPCSSYS_CR3_*` register indexes for the field groups in this chunk.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn315/dcn315_resource.c` includes both the offset and shift/mask headers and defines DPCS base segment constants for DCN 3.1.5.
- This header depends on exact generated naming conventions. Consumers commonly paste register and field tokens into names ending in `__SHIFT` or `_MASK`.
- Related generated variants such as `dpcs_4_2_0_sh_mask.h` and `dpcs_4_2_3_sh_mask.h` contain closely similar DPCS field maps, but this file is the specific DPCS 4.2.2 contract.
- The actual read/write helpers, register-table macros, and hardware sequencing logic are outside this header, primarily in AMD display resource, link/PHY, clock, and hardware-sequencing code.

## Risks And Invariants

- Exact bitfield fidelity is the main invariant. A one-bit error in a shift or mask can silently corrupt adjacent control fields in PHY programming.
- The requested range is not a syntactically or semantically complete standalone header slice. It begins after the `DPCSSYS_CR3_LANE1_DIG_ASIC_RX_OVRD_IN_0` shift definitions and ends before the complete `DPCSSYS_CR3_LANE2_DIG_ASIC_RX_ASIC_IN_0` mask set.
- Shift and mask definitions are expected to pair by identical `<REGISTER>__<FIELD>` prefixes. Cross-chunk splits mean local pair-count validation will report false mismatches at both boundaries.
- Register names encode lane number, digital/analog side, direction, and block. Copying lane 1 definitions to lane 2, or mixing `DIG_ASIC_*` and `ANA_*` groups, can compile while programming the wrong hardware register.
- Reserved masks such as `RESERVED_15_10_MASK` are intentional field definitions. Tools must not delete them merely because they represent reserved space.
- Many override-control groups use value/enable pairs. Setting only the value mask or only the enable mask is usually insufficient and may leave hardware under normal sequencer control.
- Lowercase field names appear in analog blocks, for example `ovrd_clk_shift` and `meas_atb_cal_mux`. Case normalization would break token-pasting consumers.
- Because this is generated code, manual edits are high risk unless regenerated from the authoritative register database and compared against neighboring ASIC variants.

## Unresolved Cross-Chunk References

- Lines before 66786 contain the start of `DPCSSYS_CR3_LANE1_DIG_ASIC_RX_OVRD_IN_0`, including its comment heading, all shift definitions, and the early masks for `REQ`, `DATA_EN`, and `PSTATE`.
- Lines after 69143 contain the remainder of `DPCSSYS_CR3_LANE2_DIG_ASIC_RX_ASIC_IN_0`, including additional shifts and all masks, then later lane 2 RX ASIC/equalization/CDR/output definitions.
- The file-level include guard, license, earlier address-block comments, and final `#endif` are outside this chunk.
- The numeric register indexes corresponding to these field groups live in `dpcs_4_2_2_offset.h`, not in this shift/mask chunk.
- The code paths that decide when to program these TX/RX/analog fields are outside the requested range, so field-level intent can be inferred from names but not fully validated from this chunk alone.


### chunk_9aaf83a93853_0030 lines 69144-71503

# Chunk Research: chunk_9aaf83a93853_0030

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`
Line range: 69144-71503

## Scope

This chunk is part of AMD's generated DPCS 4.2.2 register shift/mask header. It contains C preprocessor constants only: register-field `__SHIFT` values and matching bit `MASK` values. There are no functions, types, runtime branches, or direct register accesses in this range.

The covered region starts in the middle of the `DPCSSYS_CR3_LANE2_DIG_ASIC_RX_ASIC_IN_0` field list and proceeds through a large part of CR3 lane 2 digital/analog PHY definitions, then begins CR3 lane 3 definitions and ends inside `DPCSSYS_CR3_LANE3_DIG_RX_STAT_STAT_CTL1`.

## API Surface

The public API exposed by this chunk is macro names consumed by AMD display/PHY code together with offset headers such as `dpcs_4_2_2_offset.h`. Each logical register has one macro per field shift and one macro per field mask, using the pattern:

- `DPCSSYS_CR3_LANEx_<block>_<register>__<field>__SHIFT`
- `DPCSSYS_CR3_LANEx_<block>_<register>__<field>_MASK`

Major macro groups in this chunk:

- Lane 2 ASIC digital RX/TX interface fields: `DIG_ASIC_RX_ASIC_IN_0`, `RX_ASIC_IN_1`, RX EQ, RX CDR/VCO ASIC inputs, RX ASIC output, RX override input, TX override input/output, and OCLA.
- Lane 2 TX power and calibration fields: TX pstate P0/P0S/P1/P2 controls, TX power-up timing, DCC CR bank address/data, DCC DAC control/range/select/ack/address, TX clock alignment, and TX LBERT controls.
- Lane 2 RX power, calibration, and status fields: RX pstate P0/P0S/P1/P2 controls, RX power-up timing, VCO calibration controls/timing/status, XAUI common mask, RX LBERT, CDR controls/status, DPLL frequency and bounds, adaptation configuration/status/reset, slicer/DAC controls, and RX statistics/match/counter controls.
- Lane 2 digital analog override/status fields: TX/RX override outputs, termination-code overrides, TX EQ overrides, RX control/power/VCO/calibration/DAC/AFE/CTLE/scope/slicer controls, analog status, MPHY, signal-detect, and TX DCC DAC override outputs.
- Lane 2 analog PHY fields: TX override measurement/power/alt-bus/ATB/DCC/termination/misc/reserved registers, plus RX clock/CDR/slicer/power/squelch/calibration/ATB/force/reserved registers.
- Lane 3 opening subset: ASIC lane override/input/output, TX ASIC inputs/outputs, RX ASIC output, TX override input/output, TX pstate and timing controls, TX DCC controls, TX clock alignment, TX LBERT, and the start of RX statistics controls.

## Control Flow

There is no executable control flow. Compile-time consumers use these constants to construct or decode register values, typically by shifting values by `__SHIFT` and masking with the matching `_MASK`. Runtime sequencing is therefore external to this file and must be inferred from driver code that includes the header and from the sibling offset header that maps register names to addresses.

Implicit hardware sequencing visible from names includes:

- TX/RX pstate control fields split per power state, including reset, reference generation, clock enable, serial/data enable, RX detect, DCC compensation, and voltage boost allowances.
- Request/acknowledge handshakes for ASIC and DAC paths, such as `REQ`, `ACK`, `CTRL_UPD`, `RANGE_UPD`, and `BIN_HOT`.
- RX adaptation/statistics flows, with configuration registers, status readbacks, sample counters, match controls, and stop/pause/valid-loss controls.
- Override-enable patterns, where a value field is paired with an override-enable field, indicating hardware can either use normal control logic or forced debug/bring-up values.

## State

State represented by these macros is hardware register state, not software-owned memory. The fields are mostly 16-bit masks encoded as `0x0000....L` constants. Notable state domains:

- Link-lane electrical and protocol state: lane master selection, power states, link rates, data width, inversion, low-power detect, beacon/async TX, CDR tracking, RX termination, and RX detect.
- Power sequencing state: analog reference, VCM hold, clock enables, reset, serial/data enables, RX detect timing, voltage-boost timing, and skip-wait flags.
- Calibration and tuning state: TX/RX DCC DAC controls, VCO calibration, CDR loop controls, DPLL frequency bounds, AFE/VGA/CTLE/DFE taps, slicer levels, DAC selector controls, IQ/phase adjustment, and analog test-bus selections.
- Monitoring/debug state: LBERT mode/error fields, RX statistics counters and match patterns, OCLA enable bits, analog status, signal detect, ATB measurement controls, and reserved/debug fields.

## Dependencies

The macros depend on the include guard and generated naming conventions established earlier in the same header. They are intended to be paired with offset/address macros from sibling DPCS offset headers, especially `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h`.

External dependencies are consumers that include this header and use the constants with register access helpers. This chunk itself includes no headers and defines no helper functions. Correct behavior depends on:

- Register names matching the offset header exactly, aside from the `ix` prefix used by offset macros.
- Field masks matching their shift positions and field widths.
- Lane 2 and lane 3 replicated register layouts remaining consistent with the hardware specification.
- Reserved fields being preserved by read-modify-write users unless hardware documentation says otherwise.

## Risks

- The chunk is generated data with many repetitive names; small transcription or generator errors in one mask/shift can silently misprogram hardware.
- Cross-version headers with similar names exist nearby. Consumers must use the matching `dpcs_4_2_2_*` offset and mask headers rather than mixing 4.2.0, 4.2.3, or DCN variants.
- Several fields expose analog PHY override controls. Incorrect writes by downstream code can force resets, clocks, terminations, DACs, signal detect, or calibration paths and destabilize a lane.
- Reserved masks are exposed like normal fields. Generic write helpers that overwrite full registers risk changing reserved bits if they do not preserve previous values.
- The duplicated lane layout invites copy/paste assumptions. Lane 2 in this chunk includes far more analog and RX adaptation coverage than the lane 3 subset visible before the range ends, so consumers should not assume this chunk contains complete lane 3 coverage.

## Unresolved Cross-Chunk References

- The start boundary cuts into `DPCSSYS_CR3_LANE2_DIG_ASIC_RX_ASIC_IN_0`. Lines before 69144 contain the register comment and earlier field shifts for `RESET`, `INVERT`, `DATA_EN`, `REQ`, `LPD`, `PSTATE`, `RATE`, `WIDTH`, `RESERVED`, and `ADAPT_AFE_EN`.
- The end boundary cuts into `DPCSSYS_CR3_LANE3_DIG_RX_STAT_STAT_CTL1`. Lines after 71503 contain additional shifts and the masks for `STAT_CNT_0_EN` through `VLD_CTL`.
- Lane 3 RX power, VCO calibration, CDR, adaptation, analog override, and analog PHY definitions are only partially or not yet visible in this chunk and likely continue in later chunks.
- Runtime users of these macros are outside this range; determining exact programming sequences requires the corresponding driver source and offset definitions.


### chunk_fa78ced2415f_0031 lines 71504-73886

# Chunk Research: chunk_fa78ced2415f_0031

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`  
Line range: 71504-73886

## Scope And Role

This chunk is a generated AMDGPU DPCS 4.2.2 register field header section. It defines preprocessor constants for bit shifts and masks, not executable functions. The visible API is the macro namespace consumed by AMD display/link code when composing or decoding 16-bit DPCS register values.

The range starts in the middle of `DPCSSYS_CR3_LANE3_DIG_RX_STAT_STAT_CTL1`, covers the end of CR3 lane 3 RX statistic and TX analog fields, then a large CR3 raw common block, then most of CR3 raw lane 0 PCS/FSM/IRQ/PMA/TX/RX control masks, and finally the beginning of the equivalent CR3 raw lane 1 PCS/FSM definitions through `FAST_RX_DFE_ADAPT`.

## APIs And Visible Entry Points

The exported API surface consists of `#define` pairs named as:

- `DPCSSYS_CR3_*__FIELD__SHIFT`, the bit offset used before shifting field values into a register word.
- `DPCSSYS_CR3_*__FIELD_MASK`, the mask used to isolate or clear the field in a register word.
- Comment markers such as `//DPCSSYS_CR3_RAWLANE0_DIG_PCS_XF_TX_OVRD_IN`, which identify the hardware register whose fields follow.

Important register groups visible in this range include:

- CR3 lane 3 RX statistic controls and counters: `DIG_RX_STAT_STAT_CTL1`, `SMPL_CNT1`, `STAT_CNT_0` through `STAT_CNT_6`, `CAL_COMP_CLK_CTL`, `MATCH_CTL2` through `MATCH_CTL5`, `STAT_CTL2`, and `STAT_STOP`.
- CR3 lane 3 TX analog override/status registers: `DIG_ANA_TX_OVRD_OUT`, term-code override and clock override registers, TX EQ override registers, analog status, TX DCC DAC override controls, power/loopback/ATB measurement controls, DCC controls, miscellaneous TX controls, and reserved TX words.
- CR3 raw common registers: common control, MPLLA/MPLLB override inputs, bandwidth and SSC controls, lane FSM extension, MPLL state, TX calibration code, SRAM init, OCLA, supervisor analog override, PCS/FW ID codes, AON RTUNE values for lanes 0 through 7, AON SRAM/PG/supervisor/resistance/vref/reference-range/misc controls.
- CR3 raw lane 0 register families: PCS transmit and receive override/PCS input/output registers, adaptation and equalization controls, lane-number/reserved fields, ATE overrides, FSM override/status/fast-state flags, IRQ status/clear/mask registers, PMA transfer interface fields, TX and RX control fields, and additional ATE/master MPLL loop controls.
- CR3 raw lane 1 PCS/FSM subset: TX/RX override and PCS fields, ATE overrides, termination/equalization/phase-calibration fields, FSM override/status fields, and fast RX state bits through `DPCSSYS_CR3_RAWLANE1_DIG_FSM_FAST_RX_DFE_ADAPT`.

## Control Flow

There is no runtime control flow in this chunk. The file is a declarative hardware field map. Control flow appears only in downstream C code that includes this header and combines these constants with register access helpers.

The structural progression is sequential:

1. Complete the tail of lane 3 RX statistic control fields.
2. Define lane 3 analog TX override, status, calibration, measurement, and reserved fields.
3. Define CR3 raw common PLL, supervisor, identification, calibration, AON tuning, and power/reference fields.
4. Define the full raw lane 0 PCS/FSM/IRQ/PMA/TX/RX register-field surface.
5. Start the raw lane 1 mirror of the PCS/FSM surface and stop before later RAWLANE1 FSM, IRQ, PMA, TX, and RX control families.

## State And Data

All state represented here is hardware state encoded as bitfields. Most masks are 16-bit values with `L` suffixes, matching a register-field convention where each DPCS register is treated as a 16-bit word even though C constants are wider integer literals.

Notable state categories:

- Statistic state: sample counters, `STAT_CNT_*` enables, sample-done bits, match patterns and masks, counter stop, sample count disable, data-delay selection, and valid-loss/valid-control bits.
- TX analog state: TX clock/data/refgen/VCM/serial/reset enables, data-rate fields, RX detect control, termination code, driver source, EQ pull enable/direction, pre/post/EQ mux fields, loopback, ATB measurement muxes, DCC calibration range/control/selection/clock compensation, and miscellaneous resistor/current/reference selection controls.
- Common PLL and always-on state: MPLLA/MPLLB request/reset/power state, divide clock enable, calibration enables, SSC step/peak/downspread controls, MPLL state, TX calibration code, SRAM initialization, OCLA, supervisor overrides, ID/FW codes, per-lane RTUNE RX/TX up/down values, AON power gating, supervisor status, VREF stats, resistance override/ASIC values, and reference range.
- PCS transfer state for raw lanes: TX/RX request/reset/rate/width/PSTATE/LPD, override enable bits, handshake ACKs, PCS input/output mirrors, loopback enables, RX adaptation enables/requests, VCO/ref load values, TX coefficients, termination controls, lane number, ATE override value/enable pairs, and equalization values.
- FSM and IRQ state for raw lane 0 and initial raw lane 1: FSM jump/command/override/break controls, memory address/status monitors, fast state bits, lock/status flags, phase offset, RX/TX IRQ status and clear bits, interrupt masks, lane transceiver and loopback IRQs, DCC on-demand IRQ, and TX reset/request IRQs.

The raw lane 0 and raw lane 1 definitions intentionally duplicate many field layouts with only the lane number in the macro prefix changing. Consumers may use lane-specific register offsets from companion headers and these lane-specific mask names together.

## Dependencies

This chunk depends on the rest of the generated AMDGPU ASIC register header set:

- Companion address/offset headers provide the register addresses; this file only provides field shifts and masks.
- Earlier and later sections of `dpcs_4_2_2_sh_mask.h` provide adjacent register definitions for the same CR3 lane/common blocks and other DPCS instances.
- Downstream AMD display and link code must include this header directly or through generated ASIC register include aggregators, then use these macros with register read/modify/write helpers.

The generation convention is also a dependency: each register marker is followed by `_SHIFT` definitions and corresponding `_MASK` definitions. Tooling or code review should preserve that pairing and the exact generated names because callers commonly reference these macros by full register/field names.

## Risks And Edge Cases

- The chunk starts at line 71504 after the first six `DPCSSYS_CR3_LANE3_DIG_RX_STAT_STAT_CTL1__STAT_CNT_*_EN__SHIFT` definitions. A reader using only this chunk sees the masks for counters 0 through 6 but only the shift values for counter 6 onward.
- The chunk ends exactly after `DPCSSYS_CR3_RAWLANE1_DIG_FSM_FAST_RX_DFE_ADAPT`; the following RAWLANE1 fast-state, IRQ, PMA, TX, and RX control masks are outside this range.
- The macros are hardware contracts. Any manual edit to a shift or mask can silently corrupt register programming at runtime even though the header still compiles.
- Reserved fields are explicitly named and masked. Callers should avoid setting reserved bits unless hardware documentation or generated tables require preserving read values during read/modify/write.
- Many fields use paired `*_OVRD_VAL` and `*_OVRD_EN` bits. Setting a value bit without its corresponding enable may have no effect; setting an enable bit with stale value bits can force unintended hardware state.
- Several lane 0 and lane 1 families are mirror images. Copy/paste errors between lane prefixes are easy to miss because field names and masks are otherwise identical.
- Lowercase field fragments appear in analog lane 3 groups, for example `ovrd_clk_shift` and `dcc_dac_reg`, while most digital groups use uppercase field names. Case-sensitive references must match the generated macro exactly.
- The `L` suffix on masks relies on C integer literal rules. Code that stores masks in narrower signed types can truncate or sign-convert unexpectedly, although the visible masks are within 16 bits.

## Unresolved Cross-Chunk References

- The complete `DPCSSYS_CR3_LANE3_DIG_RX_STAT_STAT_CTL1` definition begins before line 71504 and is needed for the missing counter enable shift fields and its register marker.
- Earlier lane 3 RX statistic registers, including `MATCH_CTL1` and `STAT_CTL0`, are immediately before this chunk and provide context for the visible statistic counter and match-control fields.
- Register address macros for all names in this chunk are not present here; they should be found in the matching DPCS 4.2.2 offset/header files.
- Later chunks are needed for the remainder of `DPCSSYS_CR3_RAWLANE1_DIG_FSM_*`, RAWLANE1 IRQ controls, RAWLANE1 PMA transfer fields, and RAWLANE1 TX/RX control masks.
- The generated source data or scripts that produced `dpcs_4_2_2_sh_mask.h` are not visible in this chunk. If behavior must change, the generator or register database should be checked rather than editing only this header.


### chunk_7222fd921158_0032 lines 73887-76276

# Chunk Research: chunk_7222fd921158_0032

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`
Line range: 73887-76276

## Scope

This chunk is a generated AMD DPCS 4.2.2 shift/mask header slice for `DPCSSYS_CR3_RAWLANE*` digital lane register fields. It contains preprocessor macro definitions and register-heading comments only. There are no functions, structs, enums, executable statements, or local storage declarations.

The macro API uses the standard generated field pattern:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

All visible fields are 16-bit register layouts represented as `0x...L` masks and small integer shift constants. Most registers include `RESERVED_*` fields to cover unused high bits.

The chunk starts at the beginning of `DPCSSYS_CR3_RAWLANE1_DIG_FSM_FAST_SUP`, after earlier rawlane1 PCS/FSM definitions, and ends in the middle of `DPCSSYS_CR3_RAWLANE3_DIG_IRQ_CTL_IRQ_MASK`. It therefore contains complete and partial logical sections rather than a full file-level unit.

## APIs And Data Defined

This slice defines compile-time register field constants for three raw lane instances:

- `RAWLANE1`: tail of the FSM/IRQ/PMA/TX/RX-control/ATE PCS section.
- `RAWLANE2`: a broad section from PCS TX/RX transfer fields through FSM, IRQ, PMA, TX/RX control, and ATE PCS fields.
- `RAWLANE3`: start of the same PCS/FSM/IRQ pattern, ending partway through the IRQ mask register.

Major API groups visible in the chunk are:

- FSM fast-path and calibration controls: single-bit fast/skip fields for supervisor support, TX common mode, TX RXDET, RX power-up, VCO wait/calibration, RX startup/adaptation/AFE/DFE/bypass/ref-level/IQ calibration, continuous calibration/adaptation/data/phase/AFE paths, TX/RX DCC fast flags, VPHUD/VREF/SIGDET flags, TX skip-supervisor calibration, CR register/memory lock bits, TX DCC flag/status bits, OCLA enables, TX EQ update flags, common MPLL/RCAL init/done status, RX IQ phase offset, and FSM override/status/memory monitor fields for rawlanes 2 and 3.
- IRQ control fields: reset-return request bits, RX reset/request/rate/pstate/adapt-request/adapt-disable status bits, matching clear bits, lane transceiver mode IRQs, RX phase-2 calibration request/disable IRQs, RX-to-TX serial loopback IRQs, DCC on-demand IRQs, TX reset/request IRQs, matching clear registers, and IRQ mask registers. `IRQ_MASK` exposes bit positions for RX request, RX rate, RX pstate, RX adaptation request/disable, RX reset, lane transceiver mode, RX phase-2 calibration request/disable, lane RX-to-TX serial loopback enable, and DCC on-demand masking; `IRQ_MASK_2` carries TX reset/request mask bits.
- PMA transfer and override fields: lane MPLLA/MPLLB enable in/out bits, lane override enable, supervisor MPLLA/MPLLB state override and PMA input state, TX/RX request/reset/beacon/async/data-enable override value and enable pairs, TX/RX PMA acknowledgement bits, lane RTUNE request/ack, MPHY override inputs/outputs for RX PMA PWM clocks/data/term control/async enable, and RX adaptation IQ phase adjust map override.
- TX/RX control fields: TX FSM wait time and RXDET allowance across P2/P1/P0s/P0, TX clock enable/select and async beacon wait time, TX DCC continuous status, TX/RX OCLA/UPCS OCLA enables, RX FSM enable and rate-change-in-P1, RX LOS mask counter, RX data-enable override and internal reference tracking counters, and RX off-cancel/adaptation continuous status.
- PCS/ATE transfer and override fields: TX/RX PCS override/input/output fields for pstate, low-power detect, width, rate, MPLL selection/enable, master MPLL state, async control, detect-RX request, boost, beacon, TX-to-RX/RX-to-TX loopback, data enable, RX loss-of-signal/LFPS/threshold controls, adaptation request/continuous/off-cancel, VCO/ref load overrides, RX valid override, RX equalization delta/IQ overrides, TX/RX termination control override/input, adaptation acknowledge/FOM, TX pre/main/post direction feedback, lane number, and reserved placeholders.

The rawlane2 and rawlane3 sections mirror many rawlane1 names with only the lane index changed. Consumers rely on exact macro spelling to combine these field constants with the matching register offsets from the companion generated offset header.

## Control Flow

There is no C control flow in this chunk. Runtime flow is only implied by the hardware field names:

- Override registers use `*_OVRD_VAL` plus `*_OVRD_EN` pairs, implying that driver code must first choose the intended forced value and separately enable the override.
- IRQ handling is split across status, clear, mask, and secondary mask registers. The header names bits but does not define the sequence for enabling, polling, acknowledging, or clearing events.
- Request/acknowledge pairs such as TX/RX PMA request/reset, lane RTUNE request/ack, calibration init/done, and RX adaptation request/ack imply hardware handshakes that must be sequenced elsewhere.
- FSM fields expose direct control and observation points: override enable, jump, step, branch, break, memory address monitor, status state, command-ready, ALU flags, wait-counter state, and mask-disable flags. These are debug/control hooks, not self-contained algorithms.
- Calibration fast/skip flags influence PHY training and state-machine paths. The legal combinations and timing requirements are not encoded by the macros.

## State And Data Effects

The macros themselves have no side effects. When used in register read/modify/write helpers, they address low-level DPCS CR3 raw-lane hardware state:

- Link training and PHY bring-up state: RX startup, AFE/DFE/ref-level/IQ/VCO/continuous calibration, adaptation phases, TX common mode, TX RX detection, TX DCC, and supervisor calibration.
- Power and rate state: pstate, low-power detect, RX/TX data enable, TX/RX width, rate selection, MPLLA/MPLLB enable/state, TX clock enable/select, wait timing, and async beacon timing.
- PMA and PCS boundary state: request/reset paths, acknowledgement bits, lane override input/output selection, TX/RX PMA data enable, PWM/async PMA control, termination control, boost, signal detect/loss-of-signal thresholds, and RX valid.
- Interrupt state: RX/TX request/reset, rate and pstate changes, adaptation request/disable, lane transceiver mode, phase-2 calibration request/disable, loopback, and DCC on-demand events.
- Debug and observation state: OCLA enables, FSM register/memory locks, FSM state/status monitors, memory address monitor, TX EQ update flag, TX DCC status, continuous status flags, adaptation FOM, lane number, and direction feedback fields.

All actual validation, read/write ordering, reserved-bit preservation, serialization, and error handling must be provided by the code that consumes these constants.

## Dependencies

- File-level include guards and generator metadata are outside this line range.
- Register address macros are not defined here. Consumers must pair these field constants with the corresponding DPCS 4.2.2 offset/header definitions, expected nearby under `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/`.
- Higher-level AMDGPU/DCN/DPCS code supplies register access helpers, read-modify-write behavior, IRQ sequencing, lane selection, and hardware initialization policy.
- Numeric correctness depends on the hardware register database that generated this header. The chunk itself provides only field names, shifts, and masks, with no semantic documentation beyond names.
- The repeated rawlane pattern depends on lane-specific offsets matching the same rawlane number in these macro names. Accidentally combining a rawlane2 field macro with a rawlane1/rawlane3 offset would compile but address the wrong lane bits.

## Risks And Invariants

- The chunk is not a self-contained logical register family. It starts after earlier rawlane1 FSM fields and ends before the rest of rawlane3 IRQ masks and later rawlane3 sections.
- Most fields are dense 16-bit bitfields. A wrong shift/mask pair or stale generated value can silently corrupt unrelated hardware control bits.
- Reserved masks are layout documentation, not feature controls. Register writes should preserve reserved bits unless the hardware specification explicitly requires otherwise.
- Override enable bits are as important as override values. Enabling an override with an old value can force resets, requests, data-enable, clock, loopback, or calibration behavior unexpectedly; writing values without enables may have no intended effect.
- IRQ status, mask, and clear names are very similar. Confusing them can either drop interrupts, leave sticky status uncleared, or mask required lane events.
- FSM override, CR lock, calibration fast/skip, TX/RX reset/request, MPLL state, and PMA override fields are low-level PHY controls. Misuse can break link bring-up, training, hotplug recovery, or power-state transitions.
- Repeated lane sections make copy/paste errors easy: rawlane1, rawlane2, and rawlane3 macros often differ only by one digit.
- Several fields are multi-bit encoded values rather than booleans, including rate, width, pstate, wait counters, LOS thresholds, VCO/ref load values, boost/termination controls, IQ phase maps, and FSM state. The macros expose width but do not validate semantic ranges.

## Unresolved Cross-Chunk References

- The rawlane1 section before line 73887 contains earlier PCS/FSM definitions needed to understand the full rawlane1 register set. This chunk begins at `DPCSSYS_CR3_RAWLANE1_DIG_FSM_FAST_SUP`.
- The rawlane3 IRQ mask register continues after line 76276 with the remaining mask definitions, including at least the later bits of `DPCSSYS_CR3_RAWLANE3_DIG_IRQ_CTL_IRQ_MASK`.
- Later rawlane3 IRQ mask 2, lane-mode IRQ, phase-2 calibration IRQ, loopback IRQ, DCC IRQ, TX IRQ, PMA, TX/RX control, and ATE PCS sections are outside this chunk.
- Rawlane0 and earlier rawlane1 definitions outside the chunk are needed to confirm whether all rawlane instances are intentionally symmetric.
- The companion offset header and any register table macros are needed to identify the exact addresses paired with these fields.
- Hardware documentation or generator source is needed to classify fields as read-only, write-one-to-clear, sticky, firmware-owned, or driver-writable; that access policy is not visible in this header slice.


### chunk_f44ad1de8b84_0033 lines 76277-78710

# Chunk Research: chunk_f44ad1de8b84_0033

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`
Line range: 76277-78710

## Scope

This chunk is a generated AMD DPCS 4.2.2 ASIC register shift/mask header slice. It contains only C preprocessor constants and register-heading comments; there are no functions, structs, enums, executable statements, or local storage.

The requested range contains 2,079 visible `#define` directives under 355 visible register headings. It starts inside the `DPCSSYS_CR3_RAWLANE3_DIG_IRQ_CTL_IRQ_MASK` register block, after the heading and earlier fields have already appeared before line 76277. It then covers:

- The remaining `DPCSSYS_CR3_RAWLANE3` interrupt, PMA/PCS transfer, MPHY, TX control, RX control, and ATE override field macros.
- Complete visible `DPCSSYS_CR3_RAWAONLANE0`, `RAWAONLANE1`, and `RAWAONLANE2` always-on lane digital register macro blocks from `DIG_AFE_ATT_IDAC_OFST` through `DIG_TX_DCC_CONFIG`.
- The beginning of the `DPCSSYS_CR3_RAWAONLANE3` always-on lane block, from `DIG_AFE_ATT_IDAC_OFST` through only the first `RX_DCC_CAL_ICM_CODE_0__RX_DCC_CAL_ICM_CODE__SHIFT` line.

The chunk is therefore a field-layout declaration slice, not a semantic unit. Both the first and last register groups are split across chunk boundaries.

## APIs And Data Defined

The public API is the generated macro naming contract for DPCS register bitfields:

- `DPCSSYS_CR3_<REGISTER>__<FIELD>__SHIFT` gives the bit offset for a field.
- `DPCSSYS_CR3_<REGISTER>__<FIELD>_MASK` gives the already-positioned mask for the same field.
- `//DPCSSYS_CR3_<REGISTER>` comments group related macros but are not C symbols.

Most masks are 16-bit hardware field masks represented with an `L` suffix, commonly `0x0000FFFFL` for full-register fields, byte masks such as `0x000000FFL` and `0x0000FF00L`, low-bit enable masks, or explicit `RESERVED_15_*` masks. Consumers must combine these field macros with register offset symbols from `dpcs_4_2_2_offset.h`, such as `ixDPCSSYS_CR3_RAWLANE3_DIG_PMA_XF_TX_OVRD_OUT` and `ixDPCSSYS_CR3_RAWAONLANE0_DIG_FAST_FLAGS`.

Visible `RAWLANE3` API families include:

- IRQ mask, status, and clear fields for lane transceiver mode, RX phase-2 calibration request/disable, RX-to-TX serial loopback, DCC on-demand, TX reset, and TX request events.
- PMA transfer/interface overrides for MPLLA/MPLLB enable, supervisor state, TX request/reset/beacon/async/data enable, RX request/reset/loopback/data enable, PMA ACK, RTUNE request/ACK, MPHY PWM/termination, and RX IQ phase-adjust map override.
- TX/RX control fields for TX FSM timing, RX-detect allow bits by P-state, TX clock selection, async beacon timing, DCC continuous status, OCLA/UPCS gates, RX FSM enable, rate-change behavior, LOS masking, RX data-enable override timing, and continuous offcan/adaptation status.
- PCS/ATE override fields for RX and TX rate, width, P-state, low-power disable, MPLL state/selection, async enable/data, RX/TX loopback, detect-RX request, voltage/current boost, LOS threshold, adaptation request/continuous controls, VCO/ref load override, RX valid, and TX data-enable override.

Visible `RAWAONLANE0..2` blocks repeat the same always-on lane API shape, and `RAWAONLANE3` begins the same shape. These blocks include:

- Analog/adaptation readback fields: AFE attenuation/CTLE IDAC offsets, RX adaptation IQ/FOM, DFE summer/phase/data/bypass/error offsets, even/odd reference levels, phase-adjust linear/map values, RX adaptation ATT/VGA/CTLE/DFE taps, adapt-done, slicer controls, and common calibration status.
- Calibration and fast-path control fields: `FAST_FLAGS`, `FAST_FLAGS_2`, MPLLA/MPLLB coarse tune and disable, MPLL/RCAL init/done status, adaptation control words `ADPT_CTL_0..7`, TX/RX disable override, LOS mask count, signal-detect filter controls, and RX statistics.
- RX PMA override/calibration fields: squelch threshold/response/weakkeep/invert/enable overrides, VREF generator, RX SQ output, termination AC/DC and enable overrides, LF/HF signal-detect overrides, signal-detect calibration thresholds, LF/HF calibration code registers, and VREF/IOFF/ICONST/VREFGEN calibration code fields.
- DCC and firmware/configuration fields: RX DCC calibration code banks, TX DCC bank address/data/continuous enable, MPLL bandgap control, signal-detect output override/input, firmware MM/adaptation/calibration config, lane transceiver mode override/input, RX signal-detect filter timing config, and TX DCC config.

## Control Flow

There is no runtime control flow in this chunk. The declaration order mirrors the generated hardware register layout:

1. Finish the previous `RAWLANE3` IRQ mask group.
2. Emit `RAWLANE3` interrupt, PMA/PCS interface, TX/RX control, and ATE override field constants.
3. Emit repeated `RAWAONLANE0`, `RAWAONLANE1`, and `RAWAONLANE2` always-on lane constants.
4. Begin the corresponding `RAWAONLANE3` block and stop inside an RX DCC calibration register.

Runtime behavior happens only in code that includes this header and performs MMIO reads or writes. Typical consumers use AMD display register macros or token-pasting helpers to join a register offset, a `__SHIFT`, and a `_MASK` value, then isolate or update fields in a read/modify/write operation.

## State And Invariants

The state described here is hardware state layout, not software-owned mutable state. Important invariants visible in the chunk:

- Every complete non-reserved field should have a coherent shift/mask pair. A one-bit field shifted by `0xa`, for example, should use a `0x00000400L`-style mask; full 16-bit payload fields use `0x0000FFFFL`.
- Reserved fields are explicitly named and masked. They document unavailable bits and should normally be preserved by register update code.
- Repeated `RAWAONLANE0`, `RAWAONLANE1`, and `RAWAONLANE2` register groups should stay structurally aligned. The partial `RAWAONLANE3` block appears to follow the same layout until the requested range ends.
- Override registers commonly pair a value field with a matching enable field, such as `*_OVRD_VAL` plus `*_OVRD_EN`. Software must treat those pairs as a combined hardware contract.
- Status and done fields such as `INIT_PWRUP_DONE`, `RX_ADAPT_DONE`, `LANE_CMNCAL_*_DONE`, `RX_PMA_SQ_OUT`, PMA ACK, and IRQ status bits represent hardware-observed state, not arbitrary writable flags.
- Calibration/configuration values for DFE, CTLE, DCC, VREF, signal detect, MPLL, and lane mode are compact hardware encodings. Their legal value meanings are not defined by this header.

## Dependencies

- The matching register offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h`; this chunk alone does not define MMIO addresses.
- The header is included by `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn315/dcn315_resource.c`, which is the visible direct in-tree consumer of this generated DPCS 4.2.2 mask header.
- Register access depends on AMDGPU/DC display register helper macros outside this chunk. Those helpers decide whether a field is read-only, writeable, write-one-to-clear, or part of a read/modify/write sequence.
- Closely related generated headers, including `dpcs_4_2_0_sh_mask.h`, `dpcs_4_2_3_sh_mask.h`, and `dcn_4_1_0_sh_mask.h`, contain matching `DPCSSYS_CR3_RAWLANE3` and `RAWAONLANE*` field families. They are useful consistency references, but the DPCS 4.2.2 generated database is the authoritative source for this file.

## Risks

- The chunk starts mid-register. Lines before 76277 contain the `DPCSSYS_CR3_RAWLANE3_DIG_IRQ_CTL_IRQ_MASK` heading and earlier IRQ mask fields, so a parser that treats line 76277 as a register start will lose context.
- The chunk ends mid-register at `DPCSSYS_CR3_RAWAONLANE3_DIG_RX_DCC_CAL_ICM_CODE_0`, with only one shift macro visible and the remaining shift/mask macros outside the range.
- A wrong shift or mask can compile cleanly while corrupting adjacent hardware bits, including reserved bits, IRQ masks, calibration controls, or override enables.
- The repeated lane structure makes copy/paste or generator drift subtle. A macro with the wrong lane prefix or field width can look plausible but target the wrong register block.
- Value/enable override pairs are easy to misuse. Enabling an override with a stale value, or writing a value without enabling it, can produce confusing PHY state during link training or diagnostics.
- Names such as `RX_PMA_SQ_CTRL_TRESH_OVRD_VAL` reflect generated spelling and should be treated as fixed API tokens. Manual spelling correction would break consumers unless all generated headers and call sites changed together.
- These are untyped preprocessor constants. The compiler cannot prevent mixing a `RAWAONLANE1` mask with a `RAWAONLANE2` shift or applying a `RAWLANE3` PMA field to an always-on lane register.
- Because this file is generated, manual edits risk being overwritten and may diverge from sibling generated DPCS/DCN headers.

## Unresolved Cross-Chunk References

- The beginning of `DPCSSYS_CR3_RAWLANE3_DIG_IRQ_CTL_IRQ_MASK` is before line 76277, including its comment heading, shift fields, and earlier mask fields.
- Earlier `DPCSSYS_CR3_RAWLANE3` raw-lane definitions before the IRQ tail are outside this chunk.
- The `DPCSSYS_CR3_RAWAONLANE3` always-on lane block continues after line 78710, beginning with the rest of `DIG_RX_DCC_CAL_ICM_CODE_0` and then the remaining DCC, TX DCC, firmware/configuration, lane mode, and signal-detect fields that are visible for lanes 0-2 in this chunk.
- The address-level register definitions for all visible fields are in `dpcs_4_2_2_offset.h`, not in this shift/mask slice.
- The semantic meaning of calibration values, adaptation codes, P-states, lane modes, signal-detect thresholds, DCC banks, and MPHY PWM controls comes from AMD hardware documentation and driver call sites outside this generated header.


### chunk_6a144c3dc4bf_0034 lines 78711-81104

# Chunk Research: chunk_6a144c3dc4bf_0034

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`
Line range: 78711-81104

## Scope

This chunk is a middle slice of the generated DPCS 4.2.2 shift/mask header. It contains C preprocessor bitfield definitions for CR3 DPCS registers, spanning the tail of `DPCSSYS_CR3_RAWAONLANE3`, the corresponding `DPCSSYS_CR3_RAWAONLANEX` generic-lane block, a large `DPCSSYS_CR3_SUPX` supervisor/PLL/analog block, and the beginning of `DPCSSYS_CR3_LANEX` ASIC lane interface definitions.

The content is data-only. It defines 2,125 `#define` entries in this requested range: 1,070 `__SHIFT` constants and 1,055 `_MASK` constants, grouped by 272 visible register comment headers. There are no functions, structs, typedefs, enums, includes, conditionals, loops, or executable statements in this range.

The range starts inside the `DPCSSYS_CR3_RAWAONLANE3_DIG_RX_DCC_CAL_ICM_CODE_0` register block: the comment and first `RX_DCC_CAL_ICM_CODE__SHIFT` macro are immediately before line 78711. The range ends inside `DPCSSYS_CR3_LANEX_DIG_ASIC_RX_OVRD_IN_6`: this chunk contains only its shift macros, while its masks continue after line 81104.

## APIs And Data Defined

The API surface is a generated macro contract for register bitfields. Consumers include this header with the matching DPCS 4.2.2 offset header and use the names to encode fields for MMIO writes or decode fields from MMIO reads.

The visible macro naming convention is:

- `DPCSSYS_CR3_*__<FIELD>__SHIFT` gives the field's least significant bit position.
- `DPCSSYS_CR3_*__<FIELD>_MASK` gives the already shifted bit mask.
- Most fields describe 16-bit register shapes. Masks commonly use `0x0000FFFFL` for full-register values, `0x000000FFL` plus `0x0000FF00L` for low-byte data with upper-byte reserved bits, and single-bit or packed multi-bit masks for control/status registers.
- Reserved fields are explicitly named, such as `RESERVED_15_10`, `RESERVED_15_8`, `RESERVED_15_4`, and `RESERVED_15_2`, so consumers can see the full bit layout even when the reserved bits should not be programmed.

Major register groups in this chunk are:

- `DPCSSYS_CR3_RAWAONLANE3_DIG_*` tail definitions for lane 3 always-on digital RX/TX calibration and control. This includes RX DCC calibration code readbacks for ICM/IDF/QCM/QDF banks 0 and 1, TX DCC bank address/data/control, MPLL bandgap control, signal-detect override/input, firmware MM/adaptation/calibration config, lane transceiver-mode override/input, RX signal-detect filter config, and TX DCC config.
- `DPCSSYS_CR3_RAWAONLANEX_DIG_*` generic lane definitions mirroring many lane 3 concepts. This group covers AFE ATT/CTLE IDAC offsets, RX adaptation IQ/FOM, DFE summer/phase/data/bypass/error offsets, DFE reference levels, RX phase adjust, MPLLA/MPLLB coarse tune, init power-up done status, adaptation ATT/VGA/CTLE/DFE tap fields, adaptation done flags, fast flags and fast flags 2, MPLL/common-cal status, `ADPT_CTL_0` through `ADPT_CTL_7`, MPLL disable, TX/RX override input, RX loss-of-signal mask, signal-detect filter control, stats, RX override output groups, signal-detect calibration/code fields, VREF/calibration codes, DCC calibration code fields, TX DCC control, firmware config, and lane mode/signal-detect config.
- `DPCSSYS_CR3_SUPX_DIG_*` supervisor digital definitions. These include ID code halves, reference-clock override inputs, MPLLA/MPLLB divided and HDMI clock overrides, MPLLA/MPLLB override inputs, spread-spectrum peak and step-size fields, charge-pump override inputs, supervisor override input/output, prescaler override, level override, debug, ASIC input mirrors, bandgap/charge-pump ASIC inputs, MPLL power-control override/status/timer/calibration/DAC fields for both MPLLA and MPLLB, SSC spread type, clock/reset power-up timing, RTUNE debug/config/status/set/stat/cal-code fields, analog override outputs, analog status, bandgap override output, and PMIX override outputs.
- `DPCSSYS_CR3_SUPX_ANA_*` analog supervisor definitions. These cover prescaler control, RTUNE control, bandgap registers, switch power measurement, MPLLA/MPLLB misc/override/ATB/control/reserved registers, and analog PLL control fields.
- `DPCSSYS_CR3_LANEX_DIG_ASIC_*` beginning definitions for the generic ASIC lane bridge. This includes lane override input, TX override input groups 0-4, TX override output, RX override input groups 0-6, RX equalization override inputs, RX override output, lane ASIC inputs, TX ASIC inputs/output, RX ASIC inputs, RX equalization ASIC inputs, RX CDR/VCO ASIC inputs, and RX ASIC output.

Representative field layouts visible here include:

- Low-byte `data` plus high-byte reserved registers for many analog offsets and code fields.
- Full 16-bit data registers for ID code, firmware MM/config/calibration data, DCC bank address/data, and PLL timer or DAC values.
- Value plus override-enable pairs, for example reference clock, PLL, lane, TX, RX, signal-detect, RTUNE, analog, and ASIC bridge override fields.
- Packed status fields such as adaptation done, calibration status, MPLL/RCAL status, supervisor override outputs, TX/RX acknowledgements, valid flags, and RX adaptation state.
- Multi-bit hardware controls such as `PSTATE`, `RATE`, `WIDTH`, `LANE_XCVR_MODE`, EQ ATT/VGA/CTLE/DFE taps, TX pre/main/post cursor values, PLL feedback/frac settings, SSC peak/stepsize, RTUNE thresholds, RX CDR/VCO load values, and termination/PWM controls.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is the generated register-map order.

The implied consuming flow is:

1. DCN 3.1.5 resource code includes `dpcs/dpcs_4_2_2_offset.h` and `dpcs/dpcs_4_2_2_sh_mask.h`.
2. Display/DPCS register helper code chooses a register offset from the matching offset header.
3. Token-pasting or field-update helpers use the `__SHIFT` and `_MASK` macros from this file to compose, update, or extract individual bitfields.
4. The resulting MMIO access programs or observes DPCS CR3 lane RX/TX calibration, PLL/supervisor controls, analog RTUNE/bandgap state, and ASIC lane interface state.

Any runtime behavior change from this chunk is therefore indirect. If a shift or mask is wrong, code elsewhere can compile successfully but write the wrong field, preserve the wrong reserved bits, or decode hardware status incorrectly.

## State And Data Effects

This chunk owns no mutable software state and performs no reads or writes. Its constants describe hardware register state.

State represented by the macros includes:

- RX calibration and adaptation state: AFE/DFE offsets, adaptation IQ/FOM/ATT/VGA/CTLE/DFE tap values, adaptation done flags, signal-detect calibration and filter controls, DCC calibration codes, VREF/calibration codes, CDR/VCO controls, and RX override/status outputs.
- TX calibration and interface state: TX DCC bank address/data/control, TX DCC config, TX override input groups, TX ASIC input groups, TX pre/main/post cursors, TX async controls, TX power/disable/request/rate/width fields, and TX acknowledgement/status fields.
- PLL and supervisor state: MPLLA/MPLLB coarse tune, clock overrides, divided/HDMI clocks, PLL override inputs, SSC peak/stepsize/spread type, charge-pump fields, MPLL power-control override/status/timers/calibration/DAC output fields, clock/reset power-up timing, bandgap and analog status, and supervisor override input/output.
- Analog and tuning state: prescaler control, RTUNE control/config/status/set values, TX calibration code, bandgap controls, analog PLL misc/override/ATB/control/reserved fields, and PMIX override outputs.
- ASIC bridge state: lane loopback/transceiver controls, TX/RX request/reset/invert/data-enable/low-power/PSTATE/rate/width controls, RX termination/PWM controls, equalizer settings, CDR/SSC/alignment controls, and ACK/VALID/adaptation status outputs.

The repeated suffixes show a generated map of related hardware instances rather than independent software logic. `RAWAONLANE3` is lane-specific, `RAWAONLANEX` and `LANEX` are generic or indexed lane forms, and `SUPX` is a supervisor/PLL form. The macros do not define reset values, access permissions, legal enum values, or sequencing requirements.

## Dependencies

- The file has an outer include guard earlier in `dpcs_4_2_2_sh_mask.h`; this chunk itself has no local includes or preprocessor conditionals.
- The primary companion is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h`, which supplies register addresses. This chunk supplies only field positions and masks.
- The visible include site is `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn315/dcn315_resource.c`, which includes this header with `dcn_3_1_5_*` and `dpcs_4_2_2_*` generated headers for the DCN 3.1.5 resource stack.
- Consumers depend on AMDGPU/DC register access helpers and macro-token conventions outside this chunk. Those helpers are responsible for combining offsets, masks, and shifts into actual register reads/writes.
- The numeric values depend on the external ASIC register database or generator that produced this header. The generator metadata is not present in this slice.
- Neighboring DPCS revision headers such as `dpcs_4_2_0_sh_mask.h` and `dpcs_4_2_3_sh_mask.h` contain similar-looking CR3/DPCS register families, but they are separate ASIC contracts and should not be substituted without verification.

## Risks And Invariants

- Macro names are part of a compile-time API. Token-pasting users can fail to build if a register or field suffix changes, even when the numeric layout stays equivalent.
- Shift/mask pairs must remain coherent. For complete fields in this chunk, each mask should match the width implied by the field and its shift; the header provides no runtime validation.
- The start and end boundaries are incomplete register blocks. Chunk-local audits must not treat the missing first shift for `DPCSSYS_CR3_RAWAONLANE3_DIG_RX_DCC_CAL_ICM_CODE_0` or the missing masks for `DPCSSYS_CR3_LANEX_DIG_ASIC_RX_OVRD_IN_6` as standalone generation errors without checking adjacent chunks.
- Reserved masks are semantically important. Register write helpers should preserve or avoid reserved fields according to the hardware programming guide; the presence of reserved macros does not make those bits safe to write arbitrarily.
- Value/override-enable pairs are dense and easy to confuse. For example many `*_OVRD_IN` and `*_OVRD_OUT` registers interleave value fields with enable bits, so an off-by-one shift can turn an override on or off instead of changing the intended value.
- Repeated MPLLA/MPLLB and lane-specific/generic lane layouts are visually similar. Copying definitions across PLLs, lanes, or ASIC revisions can silently target the wrong hardware path.
- Most registers are 16-bit-shaped despite using C integer macros with `L` suffixes. Wider arithmetic in consumers is fine, but consumers must not infer that the hardware field width is wider than the mask.
- This generated header does not encode field access type. Status-looking fields such as ACK, VALID, CALIB_STS, MPLL lock/status, and adaptation done may be read-only, latched, or write-sensitive according to external hardware docs.

## Unresolved Cross-Chunk References

- Lines before 78711 contain the comment and first shift macro for `DPCSSYS_CR3_RAWAONLANE3_DIG_RX_DCC_CAL_ICM_CODE_0`; this chunk starts with the reserved shift and masks for that same register.
- Earlier chunks are needed to see the full `DPCSSYS_CR3_RAWAONLANE3` RX adaptation/calibration sequence leading into the DCC code fields shown here.
- Lines after 81104 contain the masks for `DPCSSYS_CR3_LANEX_DIG_ASIC_RX_OVRD_IN_6`, including `RX_PWM_CLK_SEL_MASK`, termination masks, `RX_TERM_CTL_MASK`, `RX_PWM_EN_MASK`, and reserved masks.
- Later chunks are needed for the remainder of the `DPCSSYS_CR3_LANEX` ASIC RX override and any subsequent CR3 lane/supervisor register families.
- Absolute register addresses, base-index data, and instance mappings are outside this file slice and require the matching DPCS 4.2.2 offset/header context.
- Hardware reset values, read/write permissions, valid enum values, and required programming order for PLL, RTUNE, signal-detect, DCC, and ASIC bridge fields remain unresolved without the generated metadata or hardware programming guide.


### chunk_62b37df7f624_0035 lines 81105-83478

# Chunk Research: chunk_62b37df7f624_0035

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`
Line range: 81105-83478

## Scope

This chunk is a generated AMD DPCS 4.2.2 register-field mask/shift header segment. It contains only preprocessor symbols, grouped by comment headers naming hardware registers. The visible symbols expose 16-bit register bit layouts for the CR3 lane (`DPCSSYS_CR3_LANEX_*`) and raw lane (`DPCSSYS_CR3_RAWLANEX_*`) portions of DPCS. There are no functions, structs, includes, or executable statements in this range.

The range starts in the middle of `DPCSSYS_CR3_LANEX_DIG_ASIC_RX_OVRD_IN_6` mask definitions and ends in the middle of the IRQ-control register family after `DPCSSYS_CR3_RAWLANEX_DIG_IRQ_CTL_RX_ADAPT_DIS_IRQ`.

## APIs And Exported Surface

The exported API is a set of `#define` constants. Each register field generally has two related symbols:

- `<register>__<field>__SHIFT`: the bit offset used when packing or unpacking a field.
- `<register>__<field>_MASK`: the bit mask used to isolate or update the field in a 16-bit register value.

The main visible register families are:

- `DPCSSYS_CR3_LANEX_DIG_ASIC_*`: ASIC-facing TX/RX override input/output and OCLA controls for lane-3 digital logic.
- `DPCSSYS_CR3_LANEX_DIG_TX_PWRCTL_*`: TX power-state definitions for `P0`, `P0S`, `P1`, `P2`, TX power-up timing, DCC CR-bank access, DCC DAC control, TX clock alignment, and TX LBERT.
- `DPCSSYS_CR3_LANEX_DIG_RX_PWRCTL_*`: RX power-state definitions for `P0`, `P0S`, `P1`, `P2` plus RX power-up timing.
- `DPCSSYS_CR3_LANEX_DIG_RX_VCOCAL_*`: RX VCO calibration controls, timing, and status fields.
- `DPCSSYS_CR3_LANEX_DIG_RX_CDR_*` and `DPCSSYS_CR3_LANEX_DIG_RX_DPLL_*`: CDR and DPLL control/status/bounds fields.
- `DPCSSYS_CR3_LANEX_DIG_RX_ADPTCTL_*`: RX adaptation configuration, resets, status, DAC selections, slicer/DFE offsets, CR-bank address/data, and related thresholds.
- `DPCSSYS_CR3_LANEX_DIG_RX_STAT_*`: pattern matching, statistic control, sample counts, statistic counters, and stop/control fields.
- `DPCSSYS_CR3_LANEX_DIG_MPHY_*`: MPHY RX PWM, low-speed termination, and PWM clock-stability controls.
- `DPCSSYS_CR3_LANEX_DIG_ANA_*` and `DPCSSYS_CR3_LANEX_ANA_*`: digital-to-analog override/status definitions for TX/RX power, term codes, equalization, VCO, calibration, AFE, scope, slicer, signal-detect, ATB measurement, and reserved analog fields.
- `DPCSSYS_CR3_RAWMEM_*`: raw ROM/RAM data masks for common bank 0 row 0.
- `DPCSSYS_CR3_RAWLANEX_DIG_PCS_XF_*`: raw lane PCS transfer interface definitions for TX/RX override inputs, PCS inputs/outputs, adaptation acknowledgements/FOM, TX pre/main/post direction values, ATE overrides, termination controls, and RX equalization overrides.
- `DPCSSYS_CR3_RAWLANEX_DIG_FSM_*`: raw lane FSM override/status, fast-mode calibration/adaptation bypass flags, common calibration status, lock bits, DCC status, OCLA enables, TX EQ update flag, and RX IQ phase offset.
- `DPCSSYS_CR3_RAWLANEX_DIG_IRQ_CTL_*`: IRQ request/status bits for reset return, RX reset, RX request, RX rate, RX pstate, RX adaptation request, and RX adaptation disable.

## Control Flow

There is no runtime control flow in this chunk. Any control flow is indirect and occurs in code that includes this header and uses these constants to perform register read/modify/write operations.

The visible field layout still implies hardware sequencing domains:

- TX path control moves through override input/output fields, power-state bits, power-up timing, DCC DAC programming, clock alignment, equalization overrides, and analog TX status.
- RX path control moves through power-state bits, VCO calibration, CDR/DPLL tuning, adaptation configuration/status, statistic collection, analog RX overrides, and PCS/FSM/IRQ state.
- Raw PCS/FSM fields expose lower-level handshake surfaces such as request, acknowledgement, reset, pstate, rate, width, adaptation request/acknowledge, fast-calibration flags, common-calibration done bits, and interrupt latches.

## State And Data Model

All state represented here is external hardware register state. The header does not allocate or own memory. The constants describe:

- Bit positions from `0x0` through `0xf`, matching 16-bit DPCS register words.
- Single-bit enable/status flags such as override enables, reset bits, done flags, ACK bits, fast-mode selectors, lock bits, and IRQ bits.
- Multi-bit packed fields such as rate, width, pstate, timing counters, DPLL/VCO frequency values, CTLE/VGA/DFE adaptation values, ATB measurement selectors, term codes, EQ settings, and statistic counters.
- Reserved or `NC` fields that drivers should preserve unless hardware documentation says otherwise.

The chunk uses `L`-suffixed hexadecimal masks such as `0x0000FFFFL`, so consumers can combine these macros in integer expressions without depending on implicit small integer width.

## Dependencies And Integration

This chunk depends on the generated naming contract shared with the companion DPCS register address header and with AMDGPU/DC register access helpers. The symbols are not useful alone: callers need register addresses from adjacent generated headers and helper macros or functions that shift, mask, and write fields.

Likely consumers are AMD DRM display/PHY bring-up, link training, diagnostics, and low-level register programming code under the AMDGPU driver. The raw-lane and lane-analog definitions are especially tied to hardware firmware/BIOS programming guides or generated register databases rather than handwritten driver logic.

No local includes are visible in this chunk, and no external C symbols are referenced directly.

## Risks And Edge Cases

- The line range begins and ends inside larger register groups. A per-file merge must reconcile the preceding `RX_OVRD_IN_6` definition start and the following IRQ clear/status definitions.
- Because this is generated ABI-like data, a wrong shift or mask silently changes hardware programming. Manual edits are high risk even though the file has no executable logic.
- Many writable-looking fields are paired with `_OVRD_EN`, `_SELF_CLEAR_DISABLE`, reset, or clock pulse fields. Incorrect read/modify/write handling in consumers can unintentionally trigger hardware pulses or leave overrides enabled.
- Reserved and `NC` masks are defined explicitly. Consumer code should avoid writing arbitrary values through these fields unless the hardware contract requires it.
- Naming contains generator artifacts and possible misspellings such as `ORVD`, `TRESH`, `DON`, and lowercase analog field names. Consumers must use exact macro names; cleanup-style renaming would break includes.
- The macros assume 16-bit register layouts, but C expressions may be evaluated in wider integer types. Callers still need to mask values before shifting into fields.
- Several fields span split registers, such as TX VCM hold time, VBOOST disable time, TX EQ leg pull enable/direction, RX pattern match high/low pieces, and VCO/reference load values. Callers must coordinate writes across the companion registers.

## Unresolved Cross-Chunk References

- The source immediately before line 81105 contains the `DPCSSYS_CR3_LANEX_DIG_ASIC_RX_OVRD_IN_6` comment and shift definitions corresponding to the masks that open this chunk.
- The source immediately after line 83478 continues the IRQ-control family with clear/status definitions, beginning with `DPCSSYS_CR3_RAWLANEX_DIG_IRQ_CTL_RX_RESET_IRQ_CLR`.
- Register address definitions for all named registers are outside this chunk, probably in a companion `*_dpcs_4_2_2_offset.h` or address header.
- Whole-file context is needed to confirm whether CR0/CR1/CR2/CR3 lane macro blocks are mechanically repeated and whether any aliases or duplicate field names exist elsewhere in the file.


### chunk_12bd46210b16_0036 lines 83479-85853

# Chunk Research: chunk_12bd46210b16_0036

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`
Line range: 83479-85853

## Scope

This chunk is a generated-style slice of the AMD DPCS 4.2.2 shift/mask register header. It contains only C preprocessor register-field constants: no functions, structs, enums, storage objects, conditionals, or executable code are present in the requested range.

The range contains 2,136 visible `#define` lines grouped under 237 visible register/comment headers. The content starts at the final reserved mask for `DPCSSYS_CR3_RAWLANEX_DIG_IRQ_CTL_RX_ADAPT_DIS_IRQ`, then covers CR3 raw-lane interrupt, PMA/PCS bridge, TX/RX control, and ATE/override fields. It then crosses the `addressBlock: dpcssys_cr4_rdpcstxcrind` boundary and covers CR4 supervisor/common PLL, analog, RTUNE, lane0 ASIC, TX power, TX test, and RX statistic fields. The chunk ends inside the mask list for `DPCSSYS_CR4_LANE0_DIG_RX_STAT_STAT_CTL1`; several masks for that register are outside the requested range.

## APIs And Data Defined

The exported API is the generated macro convention:

- `DPCSSYS_CR3_*__<FIELD>__SHIFT` and `DPCSSYS_CR4_*__<FIELD>__SHIFT` define field bit positions.
- `DPCSSYS_CR3_*__<FIELD>_MASK` and `DPCSSYS_CR4_*__<FIELD>_MASK` define field masks.
- Values are numeric constants, mostly 16-bit register layouts expressed as `0x...L` masks with reserved fields explicitly represented.

Major visible register families:

- CR3 raw-lane interrupt control: RX reset/request/rate/P-state/adaptation interrupt clear bits, TX reset/request interrupt state and clear bits, lane transceiver-mode, RX PH2 calibration, RX-to-TX serial loopback, DCC on-demand interrupt, and aggregate interrupt masks in `IRQ_MASK` and `IRQ_MASK_2`.
- CR3 raw-lane PMA bridge fields: lane and supervisor MPLLA/MPLLB override inputs/outputs, TX/RX request/reset/data-enable override outputs, TX/RX PMA ACK readbacks, lane RTUNE request/ack, MPHY PWM/termination/async overrides, and RX adaptation IQ phase-map override.
- CR3 raw-lane digital TX/RX controls: TX FSM and clock controls, TX DCC continuous status, OCLA/upstream OCLA selectors, RX FSM control, RX loss-of-signal mask, RX data-enable override, OFFCAN/adaptation continuous status, and RX upstream OCLA.
- CR3 raw-lane PCS/ATE fields: ATE RX/TX override input banks, master MPLL loop controls, ATE RX extension banks, RX override output, and TX override input bits for test, loopback, data path, PCS TX/RX controls, EQ update, RXDET, and ACJTAG-facing signals.
- CR4 supervisor digital common fields: IDCODE low/high, reference-clock and MPLLA/MPLLB div/HDMI clock overrides, MPLLA/MPLLB digital override banks, SSC peak/step-size and fractional-N fields, charge-pump override fields, supervisor override inputs/outputs, prescaler controls, debug fields, and ASIC input mirrors.
- CR4 supervisor analog fields: prescaler and RTUNE analog controls, bandgap controls, MPLLA/MPLLB analog miscellaneous, override, ATB, control, and reserved registers.
- CR4 MPLL power/control and clock/reset fields: MPLLA/MPLLB MPLL power override/status, DAC max range, lock and gearshift timers, PCLK stable timers, calibration override, analog DAC output, SSC spread type, bandgap/reference power-up timers, and reference VPHUD controls.
- CR4 RTUNE and digital-to-analog supervisor outputs: RTUNE debug/config/status/set/stat/counter fields, TX calibration code, MPLLA/MPLLB digital-to-analog override outputs, RTUNE override output, analog status, bandgap override output, and PMIX override outputs.
- CR4 lane0 digital ASIC fields: lane, TX, and RX override inputs/outputs; TX/RX ASIC input/output mirrors; TX P-state/rate/width/request/reset/equalization/data-enable paths; RX termination/retimer output fields; and later TX override extension banks.
- CR4 lane0 TX power/test fields: TX P-state programming for P0, P0S, P1, and P2; TX power-up timing registers; DCC CR bank address/data; DCC DAC control/range/select/ack/address; TX clock alignment; and TX LBERT mode/pattern/error trigger controls.
- CR4 lane0 RX statistic fields: statistic load value, data mask, pattern-match controls, statistic control registers, sample/counter enables, clocking, pause, data delay, and validity-loss controls visible through the partial `STAT_CTL1` register.

## Control Flow

There is no runtime control flow in this header slice. The only ordering is generated register-map order:

1. Finish a CR3 raw-lane interrupt status register that began before this chunk.
2. Define CR3 raw-lane interrupt, PMA bridge, TX/RX control, and ATE/PCS override fields.
3. Enter the CR4 indexed address block and define supervisor/common digital, analog, PLL, RTUNE, and digital-to-analog bridge fields.
4. Define the beginning of CR4 lane0 digital ASIC, TX power/test, and RX statistic field layouts.

Runtime sequencing is implemented by external AMD display code. Typical consumers include the matching offset macro, combine an `ixDPCSSYS_*` register index with these `_SHIFT`/`_MASK` field constants, then use register helpers to encode, update, poll, or decode hardware state.

## State And Data Effects

This chunk has no direct side effects. It does not read or write MMIO, allocate memory, mutate driver state, or synchronize with hardware.

The constants indirectly define how later display driver code interprets DPCS register state. When paired with matching offsets, fields in this chunk can affect or report:

- CR3 raw-lane interrupt masking and write-one-to-clear style interrupt servicing for RX/TX reset/request/rate/P-state/adaptation, lane mode, PH2 calibration, loopback, and DCC events.
- PMA/PCS handshake state such as request/reset/data-enable overrides, ACK bits, MPLLA/MPLLB state selection, lane RTUNE request/ack, MPHY PWM/termination controls, and RX adaptation phase-map forcing.
- Common CR4 PLL behavior, including MPLLA/MPLLB enable, dividers, VCO/fractional-N/SSC controls, charge-pump values, MPLL power state, lock status, calibration, timers, and spread type.
- CR4 analog supervisor state, including bandgap, prescaler, RTUNE, MPLLA/MPLLB analog controls, ATB routing, PMIX, and digital-to-analog override outputs.
- CR4 lane0 link/PHY state, including TX/RX request/reset, power-state programming, TX data enable, equalization coefficients, rate/width fields, DCC DAC access, LBERT test mode, and RX statistic collection.

Many fields occur as value/enable pairs, for example `*_OVRD_VAL` with `*_OVRD_EN`, or data fields with an explicit update/enable bit. Consumers must generally program both the value and enable/update fields to force hardware behavior.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h` provides matching `ixDPCSSYS_*` indexed-register offsets. This chunk supplies field layouts only. For example, the matching offset header defines `ixDPCSSYS_CR3_RAWLANEX_DIG_IRQ_CTL_RX_RESET_IRQ_CLR`, `ixDPCSSYS_CR4_SUP_DIG_IDCODE_LO`, and `ixDPCSSYS_CR4_LANE0_DIG_RX_STAT_STAT_CTL1`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn315/dcn315_resource.c` directly includes both `dpcs/dpcs_4_2_2_offset.h` and `dpcs/dpcs_4_2_2_sh_mask.h`, making DCN 3.1.5 resource setup a direct in-tree consumer of this generated register API.
- AMD display register helper macros and tables depend on exact `_SHIFT` and `_MASK` spelling for token-pasted field access.
- The hardware register database or generator is an external dependency. The chunk's repeated register families and lane/CR patterns indicate generated metadata; this slice alone cannot prove reset defaults, legal field values, timing requirements, or write semantics.
- Neighbor DPCS headers for other revisions, such as `dpcs_4_2_0_sh_mask.h` and `dpcs_4_2_3_sh_mask.h`, are useful for comparison but are not interchangeable contracts.

## Risks And Invariants

- Boundary risk: line 83479 is only the final reserved mask for `DPCSSYS_CR3_RAWLANEX_DIG_IRQ_CTL_RX_ADAPT_DIS_IRQ`; that register's comment, shifts, and active mask start before this chunk.
- Boundary risk: line 85853 stops in `DPCSSYS_CR4_LANE0_DIG_RX_STAT_STAT_CTL1`. Masks for `STAT_CLK_EN`, `DATA_DLY_SEL`, `VLD_LOSS_CLR`, and `VLD_CTL` continue after the requested range.
- Shift/mask pairs must stay aligned by register and field name. A one-bit mismatch can make consumers corrupt adjacent fields during read-modify-write operations.
- Reserved masks are part of the hardware contract. Removing or ignoring `RESERVED_*` fields can cause code to overwrite undefined or silicon-owned bits.
- Interrupt and clear fields require hardware-specific write semantics. The names suggest status and clear registers, but the header does not encode whether a field is read-only, write-one-to-clear, self-clearing, or level-sensitive.
- Override value/enable pairs are easy to misuse: enabling an override with a stale value can force an unintended PHY state, while setting only the value may have no effect.
- PLL, bandgap, RTUNE, DCC, TX power-state, and RX statistic fields are hardware-critical. Incorrect masks can affect link training, clock generation, calibration, signal detect, test mode, loopback, and status polling.
- The macro namespace is global after inclusion. Mixing incompatible DPCS revision headers in one translation unit could create duplicate names or use the wrong field layout for a register offset.
- Repeated CR/lane families make copy or generation drift hard to audit manually because many names differ only by `CR3`, `CR4`, `LANE0`, `RAWLANEX`, or MPLLA/MPLLB.

## Unresolved Cross-Chunk References

- The file header, include guard, earlier CR3 raw-lane register groups, and the start of `DPCSSYS_CR3_RAWLANEX_DIG_IRQ_CTL_RX_ADAPT_DIS_IRQ` are before this chunk.
- The CR3 raw-lane block continues from prior chunks; semantics for earlier RX reset/request/rate/P-state/adaptation interrupt status registers are only partially visible here.
- The CR4 address block begins inside this chunk, but earlier global context explaining how CR blocks map to ports/instances is outside the range.
- `DPCSSYS_CR4_LANE0_DIG_RX_STAT_STAT_CTL1` continues after line 85853 with additional masks and is not complete in this chunk.
- The following CR4 lane0 RX statistic counters and later lane0/other-lane digital/analog fields are outside the range.
- Matching `ixDPCSSYS_*` offsets are outside this source file in `dpcs_4_2_2_offset.h`; absolute indexed-register addressing cannot be validated from this chunk alone.
- Legal values, reset defaults, polling sequences, delay requirements, and read/write permissions for the visible fields require consumer code or hardware documentation outside this chunk.


### chunk_460238683934_0037 lines 85854-88216

# Chunk Research: chunk_460238683934_0037

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`
Line range: 85854-88216

## Scope

This chunk is a generated-style slice of the AMD DPCS 4.2.2 shift/mask header. It defines C preprocessor constants for hardware register bit fields. The range is data-only: there are no functions, structs, enums, includes, conditionals, loops, or executable statements.

The chunk starts in the middle of `DPCSSYS_CR4_LANE0_DIG_RX_STAT_STAT_CTL1`, where only the final `_MASK` macros for that register are visible, and ends in the middle of `DPCSSYS_CR4_LANE1_ANA_TX_MISC1`, where only the first five `__SHIFT` macros are visible. Within the requested range there are 2,137 `#define` entries: 1,069 `__SHIFT` macros and 1,068 `_MASK` macros. The mismatch is caused by the split chunk boundaries, not by an internally visible pattern break.

## APIs And Data Defined

The public API is a set of compile-time macro constants following the generated AMD register naming contract:

- `<REGISTER>__<FIELD>__SHIFT` gives a field bit position.
- `<REGISTER>__<FIELD>_MASK` gives the bit mask for that field.

All visible values are integer literals. Masks are mostly 16-bit register masks with an `L` suffix, such as `0x0000FFFFL`, `0x00007FFFL`, `0x00008000L`, or narrower bit-range masks. Shift values are hexadecimal bit offsets such as `0x0`, `0x5`, `0xa`, and `0xf`.

Major visible register groups are:

- Tail of `DPCSSYS_CR4_LANE0_DIG_RX_STAT_*`: lane 0 receiver statistics sample count, statistic counters 0-6, comparator clock control, match pattern/mask controls, secondary statistic control, and statistic stop fields.
- `DPCSSYS_CR4_LANE0_DIG_ANA_TX_*` and `DPCSSYS_CR4_LANE0_DIG_ANA_STATUS_0`: lane 0 digital-to-analog TX override, termination, equalization, DCC DAC override, fast-start/loopback/JTAG override, and analog status fields.
- `DPCSSYS_CR4_LANE0_ANA_TX_*`: lane 0 analog TX measurement, power override, alternate bus, ATB measurement, DCC DAC, termination code, clock override, misc, and reserved registers.
- `DPCSSYS_CR4_LANE1_DIG_ASIC_*`: lane 1 ASIC-facing lane/TX/RX override input, ASIC input/output, RX EQ, RX CDR/VCO, OCLA, and additional override registers.
- `DPCSSYS_CR4_LANE1_DIG_TX_PWRCTL_*`: lane 1 TX power-state definitions for P0/P0S/P1/P2, power-up timing fields, DCC CR bank address/data, DCC DAC control/range/select/ack/address, clock alignment, and TX LBERT control.
- `DPCSSYS_CR4_LANE1_DIG_RX_PWRCTL_*`, `RX_VCOCAL_*`, `RX_CDR_*`, `RX_DPLL_*`, `RX_ADPTCTL_*`, and `RX_STAT_*`: lane 1 RX power-state, VCO calibration, CDR, DPLL frequency/bounds, receiver adaptation configuration/status, DFE/slicer offsets, CR bank fields, statistic masks/matches, counters, and stop controls.
- `DPCSSYS_CR4_LANE1_DIG_MPHY_RX_*`: MPHY receive PWM, low-speed termination, and analog PWM clock stable count fields.
- `DPCSSYS_CR4_LANE1_DIG_ANA_*`: lane 1 digital-to-analog TX/RX override/status fields covering TX equalization and termination, RX control/power/VCO/calibration/DAC/AFE/scope/slicer/IQ controls, analog signal-change enables, MPHY override, SIGDET override, DCC DAC override, and status registers.
- `DPCSSYS_CR4_LANE1_ANA_TX_*`: start of lane 1 analog TX measurement, power override, alternate bus, ATB, DCC DAC, termination code, clock override, and the beginning of misc control.

Representative fields include enable bits, override-enable bits, reset controls, power state selectors, power-up timing counters, calibration request/ack/status fields, DCC DAC range/select/code fields, termination codes, TX equalization pre/post/leg-pull controls, loopback controls, JTAG/ATB measurement selectors, VCO calibration counters, CDR/DPLL controls, receiver adaptation coefficients, DFE tap status, slicer offsets, statistic pattern/mask/counter controls, and explicit reserved bit ranges.

## Control Flow

There is no runtime control flow in this chunk. The definitions are consumed by C preprocessor expansion.

Typical downstream flow is:

1. AMD display or DPCS driver code includes this `*_sh_mask.h` header together with the matching register offset header.
2. Register helper macros or direct call sites reference symbolic field names and expand them to the `__SHIFT` and `_MASK` constants defined here.
3. Driver code uses the constants to compose MMIO register writes or to extract bit fields from MMIO register reads.

Any sequencing semantics for power-state transitions, calibration, reset assertion/deassertion, statistic collection, signal detect, or status polling are outside this header. This chunk only provides bit layout metadata.

## State And Side Effects

The macros describe hardware register state but do not mutate it. Visible state domains include:

- Lane 0 RX statistic collection and analog TX override/status state.
- Lane 1 ASIC override/observation state for TX, RX, EQ, and CDR/VCO paths.
- Lane 1 TX and RX power-control state, including per-P-state fields and power-up timing.
- Lane 1 RX VCO calibration, CDR, DPLL, receiver adaptation, DFE/slicer, and statistic counter state.
- Lane 1 digital/analog TX and RX override state, including termination, equalization, calibration DACs, ATB measurement, SIGDET, MPHY, and DCC DAC controls.
- Reserved fields that should normally be preserved by read-modify-write consumers unless hardware documentation explicitly says otherwise.

Side effects occur only when other code writes registers using these definitions. Fields with higher side-effect potential include reset fields, power-state selectors, override-enable bits, calibration controls, DCC DAC controls, RX/TX termination overrides, SIGDET/MPHY controls, statistic clear/stop/pause fields, and analog measurement or loopback controls.

## Dependencies

This chunk depends on generated-header conventions rather than local code:

- Matching address/offset macros are expected in the corresponding DPCS 4.2.2 offset header, likely `dpcs_4_2_2_offset.h`.
- Consumers assume exact token spelling for register helper macro expansion. A field reference such as `DPCSSYS_CR4_LANE1_DIG_RX_STAT_STAT_CTL1__STAT_CLK_EN_MASK` must match this header exactly.
- Most complete registers expose paired `__SHIFT` and `_MASK` macros for every field. The unpaired entries in this line range are boundary artifacts: the lane 0 `STAT_CTL1` shifts and earlier masks are before line 85854, while the lane 1 `ANA_TX_MISC1` masks and remaining shifts continue after line 88216.
- The true meaning, access permissions, reset values, and write constraints of these registers come from AMD hardware register specifications or the generator input, not from this header itself.

## Risks

- Any incorrect mask or shift value can corrupt MMIO field programming. This file appears generated and should be regenerated or validated against hardware source data rather than hand-edited.
- The chunk contains many mechanically similar names across `LANE0` and `LANE1`, `TX` and `RX`, override and ASIC input/output, and even/odd or tap-numbered fields. Copy/paste mistakes in consumers are a realistic risk.
- Several visible fields control sensitive hardware behavior: resets, power states, calibration, CDR/DPLL behavior, DCC DACs, signal detect, term codes, and analog overrides. Misuse can cause display link bring-up, training, signal integrity, or suspend/resume failures.
- Reserved masks are explicit. Consumers that write whole register values without preserving reserved bits can alter undocumented hardware state.
- The requested range splits logical registers and lane families. A report based only on this chunk cannot prove completeness for lane 0 statistics or lane 1 analog TX misc definitions.

## Unresolved Cross-Chunk References

- The preceding chunk contains the beginning of `DPCSSYS_CR4_LANE0_DIG_RX_STAT_STAT_CTL1`, including visible `__SHIFT` definitions and earlier `_MASK` definitions not included here.
- The following chunk contains the rest of `DPCSSYS_CR4_LANE1_ANA_TX_MISC1`, including remaining shifts and masks, and likely later lane 1 analog TX/RX register families.
- Runtime users of these macros are outside this header. Control-flow details for lane power sequencing, VCO/CDR/DPLL programming, adaptation, statistic gathering, and analog override use must be resolved in AMD GPU display/DPCS driver source files that include this generated mask header.
- Matching register offset definitions are outside this chunk and must be cross-checked against the DPCS 4.2.2 offset header to map these field macros to actual MMIO addresses.


### chunk_43e08a3f96eb_0038 lines 88217-90576

# Chunk Research: chunk_43e08a3f96eb_0038

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`
Line range: 88217-90576

## Scope

This chunk is a generated DPCS 4.2.2 shift/mask header slice for `DPCSSYS_CR4` PHY lane registers. It contains only C preprocessor constants: register comment groups followed by generated `__SHIFT` and `_MASK` macros. There are no functions, structs, enums, storage objects, executable statements, include directives, or conditional compilation directives in this range.

The range starts inside `DPCSSYS_CR4_LANE1_ANA_TX_MISC1`, after the first shift fields for that register were defined in the previous chunk. It ends inside `DPCSSYS_CR4_LANE2_ANA_RX_ATB_REGREF`, after the first mask for that register; the remaining masks and later lane 2 analog RX ATB measurement fields continue after this chunk.

Visible content covers 218 register comment groups plus one opening split register, with 2,142 `#define` directives: 1,072 shift definitions and 1,070 mask definitions.

## APIs And Data Defined

- The public API surface is the generated macro namespace `DPCSSYS_CR4_*__<FIELD>__SHIFT` and `DPCSSYS_CR4_*__<FIELD>_MASK`.
- Each macro pair describes a field position and pre-shifted mask for an indexed DPCS register. The masks are written as hexadecimal constants with an `L` suffix and mostly describe 16-bit register layouts embedded in 32-bit C constants.
- These shift/mask macros are intended to be paired with generated address/index constants from `dpcs_4_2_2_offset.h`, such as `ixDPCSSYS_CR4_LANE2_DIG_ASIC_LANE_OVRD_IN` or `ixDPCSSYS_CR4_LANE2_DIG_RX_ADPTCTL_ADPT_CFG_0`.
- Reserved and not-connected fields are represented explicitly with generated names such as `RESERVED_15_8`, `RESERVED_15_4`, `NC7`, and `NC7_0`. They document bit layout, not feature controls.

Major visible register families:

- Lane 1 analog tail: the end of `ANA_TX_MISC1`, complete `ANA_TX_MISC2`, `ANA_TX_MISC3`, TX reserved registers, RX clock/CDR/deserializer/slicer/power/squelch/calibration, RX ATB/regref/meas/force, and RX reserved fields.
- Lane 2 digital ASIC interface: lane override input, TX override input/output groups, RX override and EQ override groups, ASIC lane/TX/RX/EQ/CDR/VCO input/output observation groups, OCLA, and handshake/status fields such as `ACK`, `TX_ACK`, `DETRX_RESULT`, `ADAPT_STS`, and async data fields.
- Lane 2 TX power, DCC, and test controls: TX P-state groups for `P0`, `P0S`, `P1`, and `P2`; TX power-up timers; DCC CR-bank address/data; DCC DAC control/range/select/ack/address; TX clock alignment; and TX LBERT control.
- Lane 2 RX power, VCO, CDR, DPLL, adaptation, and statistics: RX P-states and timers, VCO calibration controls/timers/status, RX alignment and LBERT, CDR controls/status, DPLL frequency/bounds, adaptation configuration/status/reset/DAC controls, statistic load/mask/match/control/sample/counter/stop registers, and calibration comparator clock controls.
- Lane 2 digital-to-analog bridge: MPHY RX PWM/termination/stable-count controls, analog TX override and equalization outputs, TX/RX term-code overrides, RX control/power/VCO/calibration/DAC/AFE/CTLE/scope/slicer/IQ/phase/signal-change/status fields, signal detect overrides, and TX DCC/DAC override outputs.
- Lane 2 analog register views: TX measurement, power override, alternate bus, ATB, DCC DAC/control, termination, override clock, misc/reserved fields, and RX clock/CDR/deserializer/slicer/power/squelch/calibration fields through the beginning of `ANA_RX_ATB_REGREF`.

## Control Flow

There is no runtime control flow in this chunk. It is a flat compile-time table of symbolic constants.

The effective consuming flow is external:

1. AMD display code includes the matching DPCS offset header and this shift/mask header for the DPCS 4.2.2 register set.
2. Register helper macros select an indexed register address, usually via an `ixDPCSSYS_CR4_*` constant.
3. Field helpers combine the address with a generated `__SHIFT` and `_MASK` pair to pack values, extract read fields, or perform read-modify-write updates.
4. The resulting indexed-register or MMIO operation programs or observes PHY lane state.

Incorrect values here affect control flow only indirectly. A wrong shift moves a value into the wrong field, a wrong mask can preserve or overwrite unrelated bits, and a wrong generated prefix can make token-pasted consumers fail to compile or silently access the wrong CR instance, lane, or block.

## State And Data Effects

- The header does not mutate software state and performs no I/O by itself.
- The constants describe mutable CR4 lane hardware state for TX/RX power sequencing, resets, clocking, PLL/CDR/VCO behavior, RX adaptation, equalization, termination, DCC/DAC calibration, signal detect, loopback, LBERT, statistics, analog test-bus routing, and diagnostic observation.
- Many register groups follow value-plus-override-enable patterns, especially fields named `*_OVRD`, `*_OVRD_EN`, `ovrd_*`, `override_*`, `force_*`, or paired override input/output groups. The macros do not enforce the required order for writing the value and enabling the override.
- P-state groups encode power-domain state for analog reference generation, clock/data enablement, resets, serializer/deserializer enablement, RX detect, DCC compensation calibration, loopback, and PHY sub-block power-down behavior.
- Status and counter groups such as `*_STAT_*`, `*_CNT_*`, `*_ACK`, `*_DONE`, `*_ERR`, `*_ASIC_IN`, `*_ASIC_OUT`, and `*_OVRD_OUT` are likely observe/read paths, while override, reset, calibration, DAC/DCC, timing, and P-state groups are likely write/update paths. Access permissions and sticky/self-clearing behavior are not encoded in this generated header.

## Dependencies

- The direct include site found in this tree is `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn315/dcn315_resource.c`, which includes both `dpcs/dpcs_4_2_2_offset.h` and `dpcs/dpcs_4_2_2_sh_mask.h`.
- The paired address/index definitions are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h`.
- Runtime use depends on AMD display register helper infrastructure that token-pastes register and field names, applies masks/shifts, and performs indexed-register access.
- Semantic validation depends on the hardware register database or generator that produced this file. This chunk provides names, shifts, and masks only; it does not include reset values, access type, legal value ranges, timing requirements, or programming recipes.

## Risks And Invariants

- Numeric fidelity is the main invariant. These generated constants are hardware ABI data, so a one-bit error can silently misprogram PHY state.
- Most fields should appear as a matched `__SHIFT` and `_MASK` pair with identical register and field prefixes. The apparent pair imbalance in this chunk is due to split boundary registers.
- Topology prefixes are part of the contract. Confusing `LANE1` with `LANE2`, `DIG` with `ANA`, TX with RX, or CR4 with another CR instance can compile if a similarly named symbol exists but affect the wrong hardware block.
- Reserved and `NC*` masks should be preserved by consumers unless external hardware documentation explicitly allows writing them. Several reserved fields cover high bits or gaps adjacent to live controls.
- Override, reset, power, calibration, DPLL/CDR/VCO, adaptation, DAC/DCC, signal-detect, and analog test-bus fields are risk-sensitive because they can affect link bring-up, signal integrity, training, and power sequencing.
- Status/counter fields and write-control fields use the same macro style. Callers must know external register semantics before deciding whether a field is read-only, sticky, write-one, self-clearing, or ordinary read/write.
- The file is generated and very large. Manual edits risk divergence from the paired offset header, sibling DPCS revisions, and the silicon register source.

## Unresolved Cross-Chunk References

- Lines before 88217 contain the comment and early shift definitions for `DPCSSYS_CR4_LANE1_ANA_TX_MISC1`, including fields such as `meas_atb_cal_clk_align`, `ovrd_dcc_dac_ctrl_range`, `dcc_dac_ctrl_range_reg`, `ovrd_vref_sel`, and `vref_sel_reg`.
- Lines after 90576 contain the remaining masks for `DPCSSYS_CR4_LANE2_ANA_RX_ATB_REGREF` and the following lane 2 analog RX ATB measurement groups.
- Register address definitions are outside this chunk in the matching DPCS offset header.
- Runtime programming sequences for lane power states, TX/RX resets, DCC/DAC calibration, RX VCO/CDR/DPLL setup, adaptation, statistics collection, analog overrides, signal detect, loopback, and ATB measurement are implemented outside this generated header.
- Access permissions, reset values, valid encodings for multi-bit fields, reserved-bit policy, and cross-lane duplication rules are not visible in this chunk.


### chunk_523bef826931_0039 lines 90577-92957

# Chunk Research: chunk_523bef826931_0039

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`  
Line range: 90577-92957

## Scope

This chunk is part of an AMD GPU DPCS ASIC register shift/mask header. It contains only preprocessor constants: each hardware register block is introduced by a `//DPCSSYS_...` comment and followed by paired `__SHIFT` and `_MASK` macros for individual bitfields. There are no C functions, structs, enums, runtime branches, or storage definitions in this range.

The visible register coverage spans:

- Tail of `DPCSSYS_CR4_LANE2_ANA_RX_ATB_REGREF`, then lane 2 analog RX ATB measurement and reserved registers.
- A large lane 3 register group covering DIG/ASIC TX/RX override and status paths, TX power-control/pstate timing, RX statistic/match counters, digital-to-analog TX override fields, and lane 3 analog TX fields.
- `RAWCMN` common digital controls for PHY reset, MPLLA/MPLLB override, SSC, MPLL state, SRAM init, supervisor/always-on common power and resistance handshake, VREF stats, reference range, and common RTUNE values.
- `RAWLANE0` PCS/PMA/FSM/IRQ/TX/RX control fields, beginning around line 92019 and continuing through an incomplete `DPCSSYS_CR4_RAWLANE0_DIG_RX_CTL_UPCS_OCLA` block at the chunk end.

## APIs And Data Surface

The exported API surface is the macro namespace itself. Consumers include this header and combine the constants with register read/modify/write helpers elsewhere in the AMD DRM tree. The naming contract is consistent:

- `DPCSSYS_CR4_<unit>_<register>__<field>__SHIFT` gives the starting bit index.
- `DPCSSYS_CR4_<unit>_<register>__<field>_MASK` gives the bit mask after shifting.
- Most registers in this range use only the lower 16 bits and reserve the rest through `RESERVED_15_*` masks.
- Multi-bit fields are represented by contiguous masks, for example lane rate, width, pstate, cursor values, MPLL divider controls, SSC controls, RTUNE values, IRQ masks, and counters.

Notable macro families visible in this chunk:

- Lane 2 analog RX ATB: `DPCSSYS_CR4_LANE2_ANA_RX_ATB_MEAS1` through `MEAS4`, `FRC`, and `RESERVED1`; these expose ATB measurement enables, RX/CDR/VCO measurement muxes, forced calibration VREF, and reserved/NC fields.
- Lane 3 ASIC-facing override/input/output: `LANE_OVRD_IN`, `TX_OVRD_IN_0` through `_5`, `TX_OVRD_OUT`, `TX_OVRD_OUT_1`, `RX_OVRD_OUT_0`, `LANE_ASIC_IN`, `TX_ASIC_IN_*`, `TX_ASIC_OUT`, and `RX_ASIC_OUT_0`. These macros describe request/ack, reset, pstate, rate, width, data enable, loopback, detect-RX, polarity invert, LPD, MPLLB selection, async/beacon controls, TX equalization cursors, HDMI/MPHY mode, and repeater/master-lane coordination fields.
- Lane 3 TX power and calibration: `TX_PWRCTL_TX_PSTATE_P0`, `P0S`, `P1`, `P2`, power-up timing registers, DCC bank/DAC controls, TX clock alignment, and LBERT controls. These fields model analog reference generation, driver/termination power state, DCC/reset behavior, and timing windows.
- Lane 3 RX statistic collection: `RX_STAT_*` blocks provide data masks, match controls, statistic control, sample count, statistic counters, calibration compare clock control, match control extensions, and a statistic stop bit.
- Lane 3 digital-to-analog TX controls and analog TX: `DIG_ANA_TX_OVRD_OUT`, term-code overrides, EQ override outputs, analog status, DCC DAC overrides, `ANA_TX_OVRD_MEAS`, power overrides, alternate bus, ATB, DCC, term-code control, override clock, and misc/reserved TX fields.
- RAW common digital controls: `RAWCMN_DIG_*` blocks expose reset, MPLLA/MPLLB clock/divider/bandwidth/SSC/FRACN override controls, MPLL state/off/force timing, SRAM init status, OCLA, supervisor analog override, firmware/PCS ID fields, RTUNE values for RX/TXDN/TXUP indexes 0-7, SRAM bitline config, common power-gating override, supervisor override, VREF status, resistance handshake, reference range override, and MPLL powerdown timing.
- RAW lane 0 PCS/PMA/FSM/IRQ/TX/RX controls: PCS transfer override/input/output blocks for TX/RX, RX adaptation fields, EQ/termination/phase calibration fields, FSM fast-path calibration/adaptation controls and status, IRQ status/clear/mask fields, PMA transfer fields, MPHY overrides, TX control, and partial RX control blocks.

## Control Flow

There is no executable control flow in this chunk. The implied hardware control flow is encoded as register-level protocol fields:

- Override pairs typically use a value bit or multi-bit value plus an enable bit, such as `*_OVRD_VAL` with `*_OVRD_EN`, or signal-specific variants like `REQ`/`REQ_OVRD_EN`, `RESET`/`RESET_OVRD_EN`, `PSTATE`/`PSTATE_OVRD_EN`, and `RATE`/`RATE_OVRD_EN`.
- Handshake paths are represented by request/acknowledge fields. Examples include TX/RX `REQ` and `ACK`, DCC DAC request/ack/address/data, RTUNE request/ack, reset request/ack fields, and IRQ clear fields.
- Power and clock sequencing are represented through pstate bitfields, MPLL state bits, power-up/power-down counters, clock enable/select fields, and `*_ALLOW_RXDET` gating bits.
- Measurement, calibration, and debug flows are represented by ATB measurement selects, VREF calibration done/status bits, RX statistics collection controls, OCLA data/clock enable bits, FSM fast calibration controls, and TX/RX continuous calibration status bits.
- Interrupt flow is modeled as separate status, clear, and mask registers. IRQ status bits for RX reset/request/rate/pstate/adapt, lane mode, phase-2 calibration, loopback, DCC on-demand, TX reset, and TX request each have corresponding clear or mask macros where visible.

## State Represented

The macros describe hardware state rather than software state. Visible state categories include:

- Lane operating state: pstate, rate, width, MPLL selection, lane number, TX/RX request and acknowledge, reset, data enable, clock ready, loopback enable, lane master/repeater behavior, and cross-lane shift/ack controls.
- Analog and PHY state: TX/RX termination, TX main/pre/post cursors, DCC DAC fields, VREG bypass/override fields, CDR/VCO/ATB measurement selections, VREF calibration, RTUNE RX/TX up/down values, and common analog power/isolation status.
- Power/clock state: MPLLA/MPLLB enable/state, divider/SSC/bandwidth/FRACN controls, PHY function reset, SRAM initialization, SRAM bitline test/configuration, PMA/PCS power stable/enables, TX clock selection/enables, PWM clock selection, and MPLL on/off timing.
- Calibration/FSM state: fast RX startup/adapt/AFE/DFE/bypass/reflvl/IQ/continuous calibration controls, common calibration MPLL/RCAL status, TX DCC status/flags, and RX IQ phase offset.
- Debug/statistics state: RX statistic match masks and counters, ATB/FRC measurement fields, OCLA controls, PCS/firmware ID code fields, and reserved/NC bit coverage.

## Dependencies

This header chunk depends on adjacent generated register-definition material for full usability:

- Address/register offset macros for these field names are not present in this chunk. Code using these masks must pair them with register address definitions from sibling AMD ASIC register headers.
- Earlier chunks likely contain the start of `DPCSSYS_CR4_LANE2_ANA_RX_ATB_REGREF`; this chunk begins with only mask macros for that register and lacks its comment and shift macros.
- Later chunks must complete `DPCSSYS_CR4_RAWLANE0_DIG_RX_CTL_UPCS_OCLA`; this chunk ends after the `DATA_EN`, `CLK_EN`, and `RESERVED_15_4` shift macros and before the matching masks.
- Consumer code is expected to rely on common AMD register helper macros or inline routines that use `_MASK` and `__SHIFT` pairs to pack and extract fields; those helpers are outside this chunk.
- Hardware meaning, legal values, and sequencing constraints for fields like pstate/rate/width, MPLL state, SSC range, RTUNE values, and calibration controls are not defined here; they must come from the ASIC programming guide or driver code that writes these registers.

## Risks And Edge Cases

- Because this is generated bitfield data, a single incorrect shift or mask silently corrupts hardware programming. The highest-risk fields are multi-bit fields such as pstate/rate/width, TX cursor values, DCC DAC controls, SSC/FRACN controls, RTUNE arrays, statistic counters, and IRQ masks.
- Many override registers pair a control value with an enable bit. Driver code must not write only the value bit and forget the corresponding enable, or enable an override while leaving stale value bits in place.
- Reserved and `NC` fields are explicitly masked. Read/modify/write callers should preserve or zero reserved bits according to the hardware contract; this header alone does not state which policy is required.
- The lane numbering mix is easy to misuse. This range transitions from lane 2 analog RX tail to lane 3 lane-specific definitions, then to raw common and raw lane 0 definitions. Mechanical search/replace or copy/paste across lane families can select the wrong namespace while still compiling.
- Register names include similar `IN`, `OUT`, `OVRD_IN`, `OVRD_OUT`, `ASIC_IN`, `ASIC_OUT`, `PCS_IN`, `PCS_OUT`, and `PMA_IN` suffixes. These are direction-sensitive hardware interfaces; using the wrong family could invert intended control/status direction.
- IRQ clear registers expose one-bit clear fields separate from status and mask fields. Treating clear fields as persistent state would be wrong; write-one-to-clear behavior is likely but not specified in this header.
- The chunk boundary cuts through logical register groups at both ends, so validation of pair completeness requires adjacent chunks.

## Unresolved Cross-Chunk References

- `DPCSSYS_CR4_LANE2_ANA_RX_ATB_REGREF` starts before line 90577. Its shift macros, register marker, and full field list must be read from the previous chunk to verify the visible masks.
- `DPCSSYS_CR4_RAWLANE0_DIG_RX_CTL_UPCS_OCLA` continues after line 92957. The mask macros and any following RX control blocks must be read from the next chunk.
- Lane 3 appears to be one instance of a repeated lane template. Neighboring chunks likely contain lane 0-2 or later lane/common variants; cross-lane comparison is needed to detect generator drift or lane-specific exceptions.
- The address-level header for `dpcs_4_2_2` and any generated default/reset-value header are outside this chunk. They are needed to map these field macros to actual MMIO register offsets and reset behavior.
- Runtime users in the DRM driver are outside this oversized header. This chunk cannot establish which fields are actively programmed, which are debug-only, and which are unused generated definitions.


### chunk_861388501669_0040 lines 92958-95334

# Chunk Research: chunk_861388501669_0040

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`
Line range: 92958-95334

## Scope

This chunk is a middle slice of the generated AMD DPCS 4.2.2 shift/mask header. It defines C preprocessor constants for bitfield shifts and masks in DPCS system clock-recovery raw-lane registers, mostly under `DPCSSYS_CR4_RAWLANE*`.

The range is data-only header content. It has no functions, structs, enums, executable statements, or local include directives. The visible API is a set of `#define` constants named as:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

The chunk contains 2,115 `#define` lines: 1,060 shift constants and 1,055 mask constants. It includes 262 visible register comment anchors. The slight shift/mask imbalance is caused by chunk boundaries: the range starts after the shift definitions for `RAWLANE0_DIG_RX_CTL_UPCS_OCLA`, and ends before the mask definitions for `RAWLANE3_DIG_PCS_XF_TX_PCS_IN`.

## APIs And Data Defined

The public API surface is compile-time register bitfield metadata for AMD display/PHY code that token-pastes or explicitly references these generated names. Major visible groups are:

- `DPCSSYS_CR4_RAWLANE0`: final masks for `DIG_RX_CTL_UPCS_OCLA`, then PCS ATE RX/TX override, master MPLL loop, RX override output, and TX override input 2 fields.
- `DPCSSYS_CR4_RAWLANE1`: a nearly complete raw-lane block covering PCS TX/RX inputs and outputs, adaptation acknowledgements/FOM and TX pre/main/post direction controls, lane numbering, ATE overrides, RX equalization overrides, TX/RX termination controls, RX phase-2 calibration, FSM controls/status/fast-state flags, IRQ status/clear/mask registers, PMA lane/supervisor/TX/RX/MPHY overrides, TX control, RX control, and trailing PCS ATE override registers.
- `DPCSSYS_CR4_RAWLANE2`: another nearly complete raw-lane block with the same register families and field shapes as lane 1.
- `DPCSSYS_CR4_RAWLANE3`: beginning of the next lane's PCS TX block: `DIG_PCS_XF_TX_OVRD_IN`, `DIG_PCS_XF_TX_OVRD_IN_1`, and the first eight shift constants for `DIG_PCS_XF_TX_PCS_IN`.

Representative fields describe lane operating state and test/override controls:

- Link/PCS state: `RESET`, `REQ`, `PSTATE`, `LPD`, `WIDTH`, `RATE`, `MPLLB_SEL`, `MPLL_EN`, `MSTR_MPLLA_STATE`, `MSTR_MPLLB_STATE`, and `DETRX_REQ`.
- Override enable/value pairs: `*_OVRD_VAL`, `*_OVRD_EN`, `*_OVR_VAL`, and `*_OVR_EN` for rate, width, P-state, low-power detect, reset/request, VBOOST, IBOOST, beacon, async data, loopback, LOS/LFPS, VCO load, reference load, equalization, MPHY, and PMA signals.
- Calibration/adaptation visibility: RX adaptation request/disable/ack/FOM, phase-2 calibration, DFE/AFE/IQ/reference-level calibration, VCO wait/calibration, continuous adaptation/data/phase/AFE controls, and CMNCAL MPLL/RCAL status.
- Interrupt state: per-lane reset/request/rate/P-state/adaptation/phase-calibration/loopback/TX IRQ bits, matching clear bits, and `IRQ_MASK`/`IRQ_MASK_2` mask fields.
- Debug/observability: OCLA and UPCS OCLA enable fields, FSM memory/status monitors, lock flags, DCC status/flags, and TX EQ update flags.

All visible masks are 16-bit-style constants with `L` suffixes, for example `0x00000001L`, `0x000000F0L`, or `0x0000FFF0L`. Reserved fields are explicitly named and masked, which lets consumers preserve or ignore reserved bit ranges consistently.

## Control Flow

There is no runtime control flow in this chunk. These macros affect control flow indirectly when display or PHY code performs register updates:

1. DCN 3.1.5 resource code includes `dpcs/dpcs_4_2_2_offset.h` and this matching `dpcs/dpcs_4_2_2_sh_mask.h`.
2. Register-access macros combine an `ixDPCSSYS_CR4_RAWLANE*...` offset from the offset header with `__SHIFT` and `_MASK` constants from this file.
3. MMIO or indexed-register helpers use the shift/mask constants to extract fields from a raw register value or to compose masked writes.
4. The resulting hardware programming controls per-lane PCS/PMA state, overrides, calibration, interrupt clearing/masking, and debug monitor visibility.

Because the file is generated macro data, ordering is not executable, but neighboring lines often form required logical pairs: every field normally has one shift constant and one mask constant.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants describe how external code may read or modify hardware state in DPCS raw-lane registers.

The visible field groups map to state for:

- Per-lane TX/RX PCS handshaking and power/link state.
- MPLL selection, enablement, loopback, and master override state.
- ATE/test overrides that can force values independent of normal hardware state machines.
- RX adaptation, equalization, calibration, LOS/LFPS, and phase calibration state.
- PMA lane, supervisor, TX, RX, MPHY, and adaptation override paths.
- Interrupt pending, clear, and mask state for RX/TX lane events.
- Debug and monitor readouts such as FSM status, OCLA/UPCS OCLA, DCC flags/status, and calibration status.

The lane-1 and lane-2 blocks are structurally mirrored. That symmetry is an important generated-header invariant: consumers may expect the same fields to exist across lane instances, while the matching offset header assigns each lane's register addresses.

## Dependencies

- The matching offset definitions live in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h`; this chunk only defines field positions and masks, not register addresses.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn315/dcn315_resource.c` includes both `dpcs_4_2_2_offset.h` and `dpcs_4_2_2_sh_mask.h`, making this header part of the DCN 3.1.5 display resource register contract.
- Consumers depend on AMD display register helper macros and MMIO/indexed-register accessors outside this chunk to apply the `SHIFT` and `MASK` constants.
- The include guard and license are outside this line range; the chunk is not a standalone header fragment.
- The authoritative hardware meaning of register blocks comes from the ASIC register database/generator and the paired DPCS offset file, not from executable code in this chunk.

## Risks And Invariants

- Exact macro names are API. Token-pasting users can break at compile time if any prefix, lane number, register name, field name, or suffix changes.
- Numeric shift/mask fidelity is critical. A wrong mask or shift can silently write the wrong hardware bits, which is high risk for link bring-up, calibration, interrupt handling, and PHY test modes.
- Shift/mask pairs must stay consistent. For example, a multi-bit field such as `RATE`, `WIDTH`, `IBOOST_LVL`, or calibration offsets requires the mask width to match the shift and documented bit range.
- Reserved-field masks are intentional generated data. Removing or renaming them may break consumers that preserve reserved bits or use generated field lists.
- Lane symmetry should be preserved unless the ASIC database intentionally differs. Lane 1 and lane 2 are largely mirrored in this chunk; lane 0 and lane 3 are partial only because of chunk boundaries.
- Override enable/value fields are sensitive: setting an enable bit with the wrong value bit can force test-mode behavior instead of normal hardware-controlled operation.
- IRQ clear and IRQ mask fields have different side effects in consumers. Confusing status, clear, and mask field constants can leave interrupts stuck, masked, or spuriously cleared.
- This chunk is from a generated file; manual edits risk divergence from the corresponding offset header and from adjacent generated DPCS variants.

## Unresolved Cross-Chunk References

- Lines before 92958 contain the opening of the file, address-block comments, earlier raw-lane definitions, and the missing shift constants for `DPCSSYS_CR4_RAWLANE0_DIG_RX_CTL_UPCS_OCLA`; this chunk starts with only that register's mask constants.
- Lines after 95334 contain the remaining `DPCSSYS_CR4_RAWLANE3_DIG_PCS_XF_TX_PCS_IN` shift constants and all of that register's mask constants, followed by the rest of raw-lane 3 and later generated register fields.
- The paired `dpcs_4_2_2_offset.h` address constants are outside this chunk; absolute register locations and lane strides cannot be verified from this slice alone.
- Actual read/write/update call sites are outside this header. The chunk shows which bitfields exist, but not which fields are programmed during DCN 3.1.5 initialization, link training, power management, debug collection, or interrupt handling.
- The generator input or ASIC register specification is not visible, so intentional lane-specific differences versus copy-generation defects must be validated against adjacent chunks or the upstream register source.


### chunk_86d784a973c9_0041 lines 95335-97758

# Chunk Research: chunk_86d784a973c9_0041

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`
Line range: 95335-97758

## Scope

This chunk is a generated AMD DPCS 4.2.2 shift/mask header slice. It contains C preprocessor constants only: no functions, structs, enums, executable statements, or include directives are introduced in this range. The visible range has 2,085 `#define` lines grouped under 339 register-comment blocks.

The chunk begins in the middle of `DPCSSYS_CR4_RAWLANE3_DIG_PCS_XF_TX_PCS_IN`, after the earlier `RESET`, `REQ`, `PSTATE`, `LPD`, `WIDTH`, `RATE`, `MPLLB_SEL`, and `MPLL_EN` shift definitions that are in the previous chunk. It continues through the rest of RAWLANE3 PCS, FSM, IRQ, PMA, TX, and RX control/status field definitions. It then enters repeated always-on lane register blocks for `RAWAONLANE0`, `RAWAONLANE1`, and the beginning of `RAWAONLANE2`. The chunk ends mid-register in `DPCSSYS_CR4_RAWAONLANE2_DIG_RX_OVRD_OUT_2`, after the first five shift definitions.

## APIs And Data Defined

The public API surface is a set of token-pasteable bitfield constants named:

- `DPCSSYS_CR4_<REGISTER>__<FIELD>__SHIFT`
- `DPCSSYS_CR4_<REGISTER>__<FIELD>_MASK`

These macros provide field bit positions and masks for 16-bit DPCS PHY control/status registers. Consumers pair them with the corresponding offset macros from DPCS offset headers and AMD register access helpers that shift, mask, read, write, or update hardware MMIO fields.

Major visible register families are:

- `RAWLANE3_DIG_PCS_XF_*`: PCS transmit/receive overrides, PCS input/output handshakes, RX adaptation acknowledgements/FOM, lane-number and reserved registers, ATE override controls, RX equalization overrides, termination controls, loopback controls, master MPLL loop controls, and extra TX/RX override fields.
- `RAWLANE3_DIG_FSM_*`: firmware/finite-state-machine override, memory/status monitors, fast calibration/adaptation flags, common calibration status, lock bits, TX DCC flags/status, OCLA capture controls, TX EQ update flag, and RX IQ phase offset.
- `RAWLANE3_DIG_IRQ_CTL_*`: one-bit interrupt status and clear fields for reset/req/rate/pstate/adaptation/phase2-calibration/loopback/DCC/TX events, plus aggregate interrupt mask registers.
- `RAWLANE3_DIG_PMA_XF_*`: PMA lane/supervisor/TX/RX/MPHY override and PMA input/output fields, including TX boost/tuning, RX enable/status, MPLL state, RTUNE control, SUP controls, and RX adaptation outputs.
- `RAWLANE3_DIG_TX_CTL_*` and `RAWLANE3_DIG_RX_CTL_*`: TX/RX FSM enable/status fields, TX clock control, DCC continuous status, RX LOS mask/data enable override, continuous adaptation/offcan status, and OCLA/UPCS OCLA controls.
- `RAWAONLANE0_DIG_*` and `RAWAONLANE1_DIG_*`: repeated always-on lane analog/adaptation/calibration definitions, including AFE IDAC offsets, DFE offsets/reference levels, phase adjust maps, coarse MPLL tuning, power-up done bits, adaptation outputs, fast flags, DFE tap values, slicer controls, common calibration status, generic adaptation control registers, MPLL disable, TX/RX overrides, signal-detect filtering/calibration/output override, DCC calibration code banks, firmware config, lane transceiver mode, and TX DCC config.
- `RAWAONLANE2_DIG_*`: the same repeated pattern starts for lane 2, covering AFE/DFE/phase/MPLL/adaptation/fast-flag/slicer/common-calibration/override/status fields through the beginning of `RX_OVRD_OUT_2`.

Most register groups define a symmetric pair of constants per field: one `__SHIFT` macro and one `_MASK` macro. Multi-bit fields are represented by a low-bit shift and a contiguous hex mask, for example rate, width, PSTATE, boost levels, DFE tap values, calibration codes, and aggregate fast-flag or IRQ-mask registers. Single-bit fields use one-bit masks.

## Control Flow

There is no direct runtime control flow in this chunk. Its data influences control flow indirectly through generated register programming tables and MMIO helper calls in AMDGPU display/PHY code:

1. Driver code selects a DPCS register offset for CR4/lane-specific hardware.
2. The field macro names from this header are used to build shifted/masked values.
3. MMIO helpers read, write, or update register fields.
4. The hardware reacts by changing PHY PCS/PMA/FSM/IRQ/calibration behavior.

Visible control/state-machine concepts in the field names include request/ack handshakes (`REQ`, `ACK`), reset control, rate/width/PSTATE programming, MPLL A/B selection and enable/state, RX/TX detect requests and results, continuous/offcan adaptation state, fast calibration/adaptation bypass flags, IRQ set/clear/mask flows, and OCLA capture control. Those are hardware state-machine controls, not C branches.

## State And Data Effects

This chunk has no mutable C state. The macros describe bit-level access to hardware state maintained by the DPCS block.

Hardware state represented here includes:

- PCS TX/RX mode state: reset, request, low-power detect, link rate, width, PSTATE, TX/RX data enable overrides, async/beacon controls, and TX/RX loopback controls.
- PLL and clocking state: MPLL A/B selection, enable, master loop status, coarse tuning, MPLL disable bits, TX DCC controls, VCO/ref load override fields, and TX clock enable/status fields.
- RX adaptation and equalization state: AFE/DFE enable, adaptation request/continuous controls, adaptation done/ack/FOM, CTLE/VGA/attenuation values, DFE tap/reference/offset values, slicer controls, phase adjust maps, and IQ phase offset.
- Calibration state: fast-startup, RX power-up, VCO wait/calibration, AFE/DFE/bypass/reference/IQ/DCC/VPHUD/VREF/signal-detect calibration flags, common MPLL/RCAL status, and generic `ADPT_CTL_0` through `ADPT_CTL_7` values.
- Interrupt state: raw status bits, clear bits, and masks for RX/TX reset/request/rate/pstate/adaptation/phase2/DCC/loopback events.
- Signal-detect and termination state: LOS mask count, PMA SQ thresholds/responses/weakkeep/polarity/enable overrides, VREFGEN/termination overrides, LF/HF signal-detect filter and calibration fields.

Because these constants are compile-time field definitions, any data effect happens only when another translation unit uses them in register access code.

## Dependencies

- The enclosing header is guarded by `_dpcs_4_2_2_SH_MASK_HEADER`; the guard opens near the top of the file and closes far after this chunk.
- Offset/address selection is external. Matching register address macros for DPCS versions live in generated `*_offset.h` files, while this chunk only supplies masks and shifts.
- Consumers depend on AMDGPU register-helper macros/functions that combine offset, mask, and shift constants. Those helpers are outside this chunk.
- The naming convention is shared with neighboring generated DPCS headers such as `dpcs_4_2_0_sh_mask.h`; many fields have near-identical layouts across CR instances and ASIC revisions, but this file is the DPCS 4.2.2 contract.
- The CR4 and lane indices embedded in names are semantic. `RAWLANE3`, `RAWAONLANE0`, `RAWAONLANE1`, and `RAWAONLANE2` are distinct hardware instances even when field layouts repeat.

## Risks And Invariants

- Exact macro spelling is part of the API. Token-pasting users and generated register tables can fail to compile if a register, field, `__SHIFT`, or `_MASK` suffix is renamed.
- Shift/mask pairs must stay consistent. A wrong shift with a plausible mask, or vice versa, can silently program the wrong hardware bits.
- Repeated lane blocks invite copy/paste mistakes. `RAWAONLANE0`, `RAWAONLANE1`, and `RAWAONLANE2` have similar field layouts but must keep their lane-numbered prefixes intact.
- Reserved fields are explicitly named and masked. Consumers should generally avoid writing nonzero values into reserved masks unless the hardware contract requires it.
- Chunk-local completeness checks need boundary awareness. The first visible register group is missing its opening shift definitions, and the final `RAWAONLANE2_DIG_RX_OVRD_OUT_2` group is missing the remaining shifts and all masks in this range.
- Numeric width conventions matter. These fields are mostly 16-bit register masks with `L` suffixes; normalizing them to shorter or wider forms could confuse generated comparisons or downstream scripts.
- Manual edits to generated headers are high risk because the authoritative source is likely an ASIC register database outside this repository slice.

## Unresolved Cross-Chunk References

- Previous chunk `chunk_861388501669_0040` contains the beginning of `DPCSSYS_CR4_RAWLANE3_DIG_PCS_XF_TX_PCS_IN`, including the first eight shift definitions for fields whose masks are visible here.
- Next chunk `chunk_31bf1e8c2341_0042` contains the remainder of `DPCSSYS_CR4_RAWAONLANE2_DIG_RX_OVRD_OUT_2`, including additional shift definitions and the masks for that register, and likely continues the rest of `RAWAONLANE2` plus later lane/register blocks.
- Register offsets for the macros in this chunk are not visible here; they must be resolved from the corresponding DPCS offset header/chunks.
- The runtime code paths that program DPCS CR4, RAWLANE3, and RAWAONLANE registers are outside this chunk, so actual sequencing constraints between reset, request, MPLL, adaptation, IRQ clear, and calibration fields remain unresolved.
- The generator/source database for DPCS 4.2.2 is not present in this chunk, so the reason for reserved bits, duplicated layouts, and ASIC-specific differences must be verified against generated-source provenance or adjacent accepted chunks.


### chunk_31bf1e8c2341_0042 lines 97759-100179

# Chunk Research: chunk_31bf1e8c2341_0042

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`
Line range: 97759-100179

## Scope

This chunk is a generated AMD DPCS 4.2.2 ASIC register shift/mask header slice. It contains C preprocessor constants only: register field `__SHIFT` values and matching `_MASK` values for 16-bit hardware registers. There are no C functions, structs, inline helpers, branches, loops, or data objects in this line range.

The range starts in the middle of `DPCSSYS_CR4_RAWAONLANE2_DIG_RX_OVRD_OUT_2` and then covers the tail of RAWAON lane 2, the full visible RAWAON lane 3 group, a generic `RAWAONLANEX` group, shared SUPX digital and analog controls, MPLLA/MPLLB configuration and status fields, clock/reset timing fields, and the first RTUNE timing counter register.

## APIs And Constants

The public API surface is the macro namespace exported to other AMDGPU display code:

- `DPCSSYS_CR4_*__<FIELD>__SHIFT` gives the bit offset for a field.
- `DPCSSYS_CR4_*__<FIELD>_MASK` gives the field mask for extracting or composing register values.
- `DPCSSYS_CR4_RAWAONLANE2_*`, `DPCSSYS_CR4_RAWAONLANE3_*`, and `DPCSSYS_CR4_RAWAONLANEX_*` encode per-lane analog-on control/status fields.
- `DPCSSYS_CR4_SUPX_DIG_*` and `DPCSSYS_CR4_SUPX_ANA_*` encode shared supervisor, PLL, bandgap, clock/reset, and RTUNE controls.

The lane-oriented constants cover these register families:

- The opening partial `RAWAONLANE2_DIG_RX_OVRD_OUT_2` fields expose RX PMA termination override enables/values, VREFGEN enable override masks, SQ output override masks, and reserved bits.
- The remaining `RAWAONLANE2` tail covers RX signal-detect override/calibration fields, signal-detect HF/LF code registers, VREFGEN enable, IOFF/ICONST/VREFGEN calibration code registers, RX DCC calibration code banks for I/Q common/data paths, TX DCC bank address/data/control, MPLL bandgap control, signal-detect output override/input, firmware MM/adaptation/calibration config, lane transceiver mode override/input, RX signal-detect filter config, and TX DCC config.
- The `RAWAONLANE3` group mirrors the per-lane calibration and adaptation controls for lane 3: AFE/CTLE IDAC offsets, RX IQ/FOM/adaptation outputs, DFE summer/phase/data/bypass/error offsets, even/odd reference levels, phase-adjust tables, MPLLA/MPLLB coarse tune, init power-up done, ATT/VGA/CTLE/DFE tap adaptation values, fast startup/adaptation/calibration flags, slicer controls, common-calibration status, adaptation control words, MPLL disable bits, TX/RX override inputs, LOS mask and signal-detect filter controls, stats, RX override outputs, RX signal-detect calibration/code, VREFGEN, DCC calibration, TX DCC, firmware config, lane mode, and signal-detect config.
- The `RAWAONLANEX` group repeats the same generic lane-X form of the lane 3 register set, likely for table-driven or instance-agnostic consumers that select a lane by offset elsewhere.

The SUPX digital constants cover:

- ID code low/high full-word fields.
- Reference clock override input fields for reference clock enable/source/range, bandgap enable, HDMI mode, and pre-high-power override.
- Symmetric MPLLA/MPLLB div-clock and HDMI-clock override inputs.
- Symmetric MPLLA/MPLLB override input groups for enable, dividers, VCO/fractional-N/SSC/PMIX/word-div2 controls, multiplier, fractional quotient/remainder/denominator, charge-pump proportional/integral controls, and gearshift charge-pump overrides.
- Supervisor override fields for prescaler override, RTUNE request/override, TX calibration code, alternate low-power reference clock selection, supervisor output/status, level overrides, debug, ASIC input, level ASIC input, and bandgap ASIC input.

The SUPX analog constants cover:

- Prescaler analog test bus, measurement, fast-start, boost, and hysteresis control.
- RTUNE analog test bus and DAC/chop/mode/reference controls.
- Bandgap and reference selection registers for VBG/VPHUD/VPLL/RTUNE references, bypass/chop/temp-measurement/ATB selection, TX swing reference, power measurement switching, and RX VCO/calibration reference selection.
- Symmetric analog MPLLA/MPLLB groups for miscellaneous overrides, analog override of enable/calibration/feedback clock/reset, ATB measurement selections, PLL charge-pump/VREF/filter/control tuning, standby/lock/SPO controls, and reserved/DLL/divider bypass fields that still have named masks.

The later MPLL power-control constants cover symmetric MPLLA/MPLLB runtime control/status:

- `*_MPLL_PWR_CTL_MPLL_OVRD` fields for override select, FBDIG clock, PCLK, fast power-up/lock, DTB selection, and div10 enable.
- `*_MPLL_PWR_CTL_STAT` fields for FSM state, right/left lane ownership, PCLK/output/FBCLK enable, calibration, reset, analog enable, and lock status.
- DAC max-range and DAC input, lock/stable timers, gearshift/preset timers, PCLK enable/disable/powerdown timers, calibration override, analog DAC output, and SSC spread-type override.

The trailing clock/reset and RTUNE constants cover:

- Bandgap supervisor/lane/kick-start power-up timing and state-update enable.
- Reference regulator fast-start timing and VPHUD reference enable/select inputs.
- RTUNE debug controls, RX/TX calibration enable, fast RTUNE, analog termination control, aggregate status/DTB fields, RX/TX up/down set values, RX/TX up/down status, and `RTUNE_CONFIG_CNT0` timing nibbles for result, evaluation, reset, and acknowledge phases.

## Control Flow

There is no runtime control flow in this chunk. Hardware behavior is represented declaratively through field locations:

- External MMIO helper code will compose values by shifting field values by `__SHIFT`, masking them with `_MASK`, and writing the paired register address from an offset header.
- Override-enable fields such as `*_OVRD_EN`, `*_OVR_EN`, `*_OVRD_SEL`, `*_OVRD_ENABLE`, `*_CLK_SYNC_OVRD_EN`, `*_MPLL_CAL_OVRD_EN`, and `*_CP_*_OVR_EN` imply hardware muxing between automatic sequencer values and software-provided values.
- Status fields such as `*_DONE`, `*_STAT`, `*_LOCK`, `*_FSM_STATE`, `*_PWRUP_DONE`, `*_INIT`, and signal-detect inputs are intended for external polling or diagnostics.
- Timing fields define hardware sequencer intervals but do not implement sequencing in this header.

## State

The chunk names several categories of hardware state:

- RX analog/adaptation state: AFE and CTLE offsets, VGA/ATT/CTLE/DFE tap adaptation results, DFE data/phase/error/bypass offsets, slicer controls, IQ phase adjustment, FOM, adaptation done, and generic adaptation control words.
- RX signal-detect state: LF/HF signal-detect enable and output overrides, thresholds, calibration enable, HF/LF calibration tune codes, filter counters, LF hold, LOS masks, and filtered/unfiltered signal-detect status.
- DCC/calibration state: RX DCC ICM/IDF/QCM/QDF calibration codes for banks 0 and 1, TX DCC bank address/data/control/config, IOFF/ICONST/VREFGEN calibration code registers, and VREFGEN enable.
- Lane power and mode state: init power-up done, phase-2 power-up done, fast startup/adaptation/calibration shortcuts, common-calibration MPLL/RCAL init/done status, per-lane MPLLA/MPLLB disable, TX/RX override inputs, and lane transceiver mode override/input.
- Shared clock/reference state: reference clock source/range/enable, bandgap enable, HDMI mode, prescaler override and analog controls, VPHUD/reference regulator controls, and bandgap/reference analog selections.
- MPLL A/B state: enable, standby, output/div/HDMI clocks, VCO frequency, multiplier, fractional-N quotient/remainder/denominator, SSC peak/stepsize/spread type, PMIX, charge-pump and gearshift charge-pump settings, clock sync override, calibration force/override, lock state, FSM state, lane ownership, analog enable/reset/feedback clock state, DAC range/output, and power-control timers.
- RTUNE state: manual/debug tune fields, RX/TX calibration enables, fast tune, analog termination control, status, set values, TX up/down and RX status, and counter timing for RTUNE result/eval/reset/ack phases.
- Reserved and `NC` fields are explicitly represented as masks. They are part of the register layout even when software should normally preserve them.

## Dependencies

This header range depends only on the C preprocessor. Practical use depends on code and generated headers outside this chunk:

- Register address/offset macros must come from the paired DPCS 4.2.2 offset header or adjacent ASIC register headers; this file only provides bit positions.
- AMDGPU/DC display MMIO accessors elsewhere must combine these macros with register addresses and instance/lane selection.
- Hardware semantics, valid enumerations, reset values, and timing units are not present in this chunk and must come from the DPCS 4.2.2 register specification or driver tables.
- The `RAWAONLANEX` generic lane macros require external instance mapping. This chunk does not say how `LANEX` relates to physical lanes, lane 2, or lane 3.
- The MPLLA/MPLLB and SUPX analog sections rely on external sequencing code to decide when overrides, calibration requests, lock polling, and clock/reset timers can be safely changed.

## Risks

- This is generated low-level register ABI. Renaming, deleting, or hand-adjusting a macro can break consumers across the AMD display stack even though there is no compile-time type relationship.
- Many controls are value plus override-enable pairs. Writing only the value may do nothing; writing the override-enable bit at the wrong time may bypass hardware firmware sequencing.
- PLL, reference-clock, bandgap, VPHUD, RTUNE, DCC, AFE, CTLE, DFE, and signal-detect fields are signal-integrity critical. Incorrect values can cause link training failures, unstable clock lock, incorrect detection, or display bring-up regressions.
- Reserved and `NC` bits occupy explicit masks. Full-register writes must preserve unknown or reserved bits unless the caller is using a known-good hardware initialization value.
- MPLLA and MPLLB are largely symmetric but separate. Copying an A-side macro into a B-side path, or mixing analog and digital A/B controls, can silently program the wrong PLL path.
- `RAWAONLANE3` and `RAWAONLANEX` are also largely mirrored. Consumers must use the correct concrete-lane or generic-lane namespace with the matching address offsets.
- Multi-register values are split across numbered registers, such as SSC peak/stepsize, fractional-N quotient/remainder/denominator, RTUNE counter groups, and DCC bank address/data. Partial updates can leave hardware in an inconsistent state.
- Fast flags and manual debug/tune fields can shortcut normal calibration paths. They are useful for bring-up or debug but risky in production sequencing without matching hardware requirements.

## Unresolved Cross-Chunk References

- `DPCSSYS_CR4_RAWAONLANE2_DIG_RX_OVRD_OUT_2` begins before line 97759. This chunk includes the later shifts and all masks visible from line 97763 onward, but the register header and earlier shift definitions for VREFGEN, SQ output, and term ACDC value start outside this range.
- The lane 2 group itself began in earlier chunks. This range contains only its tail after RX override output 2.
- `DPCSSYS_CR4_SUPX_DIG_RTUNE_CONFIG_CNT1` and `DPCSSYS_CR4_SUPX_DIG_RTUNE_TX_CAL_CODE` begin immediately after line 100179, so this chunk only captures `RTUNE_CONFIG_CNT0` from the RTUNE timing/config sequence.
- Register address macros, reset defaults, legal values, and enum meanings are outside this chunk.
- Driver usage sites, polling loops, link-training sequences, and table-driven initialization flows that consume these masks are outside this chunk and cannot be verified here.


### chunk_283b8f12cd34_0043 lines 100180-102539

# Chunk Research: chunk_283b8f12cd34_0043

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`  
Line range: 100180-102539

## Scope

This chunk is a generated AMDGPU DPCS 4.2.2 shift/mask header slice for `DPCSSYS_CR4_*` registers. It contains 2360 physical lines, 2141 preprocessor `#define`s, and 219 register-comment blocks. The definitions are not callable C APIs; they are compile-time constants used by register access helpers to pack and unpack bitfields.

The slice begins at `DPCSSYS_CR4_SUPX_DIG_RTUNE_CONFIG_CNT1` and ends inside the first raw lane PCS transmit override block, `DPCSSYS_CR4_RAWLANEX_DIG_PCS_XF_TX_OVRD_IN`. The next register block, `DPCSSYS_CR4_RAWLANEX_DIG_PCS_XF_TX_OVRD_IN_1`, starts immediately after this chunk.

## API Surface

Every visible register field follows the generated naming pattern:

- `<register>__<field>__SHIFT` gives the least-significant bit index.
- `<register>__<field>_MASK` gives the already-positioned field mask, mostly as `0x...L` 16-bit values.

The chunk covers these major register families:

- CR4 supervisor/PHY-common fields: RTUNE timing and TX calibration code, MPLLA/MPLLB override outputs, RTUNE analog override/status, bandgap/ref-vreg override, and PMIX selection overrides.
- CR4 per-lane digital ASIC interface fields: lane loopback and ACJTAG controls; TX/RX override inputs and outputs; TX/RX live ASIC inputs and outputs; RX equalizer and CDR/VCO inputs; lane-master/other-lane clock/shift coordination; OCLA trigger/filter controls.
- TX power and calibration fields: TX P0/P0S/P1/P2 pstate power enables, timing counters, DCC CR-bank address/data, DCC DAC control/range/select/ack/address, TX clock alignment, and TX LBERT controls.
- RX power, VCO, CDR, adaptation, and statistics fields: RX P0/P0S/P1/P2 pstates, RX power-up timings, VCO calibration controls/timings/status, XAUI comma mask, RX LBERT error/control, CDR controls/status, DPLL frequency/bounds, adaptation configuration/status, DAC control selectors, pattern match controls, sample/stat counters, and statistic stop controls.
- MPHY/analog override and status fields: MPHY RX PWM/termination/stable-count controls; digital-to-analog TX/RX override outputs for power, data rate, CDR/VCO, EQ, term code, calibration, DAC, AFE, slicer, scope, signal-change enables, status, MPHY, sigdet, and TX DCC DAC.
- Analog lane register fields: direct `DPCSSYS_CR4_LANEX_ANA_*` TX measurement/power/ATB/DCC/term/misc/reserved fields and RX clock/CDR/slicer/power/SQ/calibration/ATB fields.
- Raw memory and raw lane fields: 16-bit `DATA` fields for `RAWMEM_DIG_ROM_CMN0_B0_R0` and `RAWMEM_DIG_RAM_CMN0_B0_R0`, followed by the beginning of raw lane PCS TX override fields for pstate, low-power detect, width, rate, MPLL selection/enable, override enable, master MPLL state override, and TX async enable override.

## Control Flow

There is no runtime control flow in this chunk. The implied consumer flow is:

1. Include the DPCS 4.2.2 offset header and this shift/mask header.
2. Use the offset macro for a register address.
3. Use this chunk's `__SHIFT` and `_MASK` macros to construct masked writes or decode reads.
4. Rely on driver-side register access helpers for ordering, polling, and read-modify-write behavior.

The visible in-tree include site for the DPCS 4.2.2 offset/mask pair is `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn315/dcn315_resource.c`, which includes both `dpcs/dpcs_4_2_2_offset.h` and `dpcs/dpcs_4_2_2_sh_mask.h`.

## State and Data Model

The state described here is hardware state, not C storage. Most blocks expose 16-bit register layouts, often with full 0-15 bit coverage via functional fields plus `RESERVED`, `RSVD`, or `NC` placeholders.

Important state categories visible in this chunk include:

- Override state: many fields use paired value/enable semantics such as `*_OVRD_EN`, `*_OVRD_OUT`, `*_OVRD_IN`, `*_OVRD_VAL`, and direct `OVRD_SEL`. Consumers must generally set both a desired value field and its override-enable field to force hardware behavior.
- Power sequencing state: TX and RX pstate registers encode analog enable, clock enable, reset, serial/deserializer enable, CDR/VCO enable, calibration enable, data enable, and related timing fields for P0, P0S, P1, and P2.
- Calibration state: RTUNE, TX DCC, RX VCO, CDR, adaptation, DAC, slicer, term-code, ATB, and signal-detect fields expose calibration controls, clocks, counters, result/status bits, and force/skip/fast-start controls.
- Status and counter state: ACK/VALID/adaptation status, VCO FSM/result flags, CDR gain values, LBERT error count, sample count, statistic counters, pattern match settings, and analog status bits are laid out for polling or diagnostic reads.
- Raw memory/register-bank state: `RAWMEM` `DATA` fields and CR-bank `ADDR`/`DATA` pairs expose indirect or raw access windows where semantic interpretation depends on the addressed sub-block.

## Dependencies

This chunk depends on the rest of `dpcs_4_2_2_sh_mask.h` for the include guard and neighboring CR4 field definitions. It also depends on `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h` for the matching register address/offset macros. Without the offset header, these constants describe bit positions but not where to read or write them.

The macros are designed for AMDGPU/DCN register helper conventions used elsewhere in the driver tree. The header itself has no `#include`s, no types, and no inline functions.

Related generated DPCS headers for other revisions, such as `dpcs_4_2_0_sh_mask.h` and `dpcs_4_2_3_sh_mask.h`, contain homologous register families. They are useful for comparison but are not interchangeable contracts; bit positions, field presence, and suffix naming can drift by IP version.

## Risks

- Hardware-facing override fields can directly affect PLLs, clocks, resets, link training, TX/RX power sequencing, equalization, calibration, and loopback. Incorrect values can break display link bring-up or leave a lane in a forced diagnostic state.
- Many fields are paired enable/value controls. Setting only one side of a pair can produce no effect or force an unintended value.
- Reserved, `RSVD`, and `NC` fields are explicitly present as masks. Consumers should preserve these bits during read-modify-write unless hardware documentation says otherwise.
- Some logical values are split across registers, such as TX VCM hold timing, TX VBOOST timing, TX EQ leg pull fields, RX CDR/VCO load values, and RX pattern/mask fields. Treating only one fragment as the full value would truncate state.
- Several blocks expose self-clearing or clocked update behavior by name, for example term-code clocks, CDR frequency tune clocks, DCC DAC select/update/ack, sample counters, and statistic stop. The required write order and polling semantics are not defined in this header.
- The chunk contains raw memory and raw lane PCS access fields near the end. Those names imply lower-level or test-oriented access paths where normal driver abstractions may not validate values.

## Unresolved Cross-Chunk References

- The previous chunk contains earlier `DPCSSYS_CR4_SUPX_DIG_RTUNE_*` definitions, including `RTUNE_CONFIG_CNT0` and RTUNE status blocks that this chunk continues with `RTUNE_CONFIG_CNT1` and `RTUNE_TX_CAL_CODE`.
- This chunk ends after the mask for `DPCSSYS_CR4_RAWLANEX_DIG_PCS_XF_TX_OVRD_IN__TX_ASYNC_EN_OVR_VAL`. The `TX_ASYNC_EN_OVR_EN_MASK` line and subsequent `DPCSSYS_CR4_RAWLANEX_DIG_PCS_XF_TX_OVRD_IN_1` fields are in the next chunk.
- Address offsets, base instance mapping, access widths, reset values, legal enumerations, and required sequencing are outside this chunk. They require the paired offset header, consuming DCN/DPCS code, or hardware documentation.
- The generated lane pattern likely repeats for other CR instances and DPCS revisions. Cross-chunk and cross-file comparison is needed before assuming CR4 fields match CR0-CR3 or DPCS 4.2.0/4.2.3 layouts exactly.


### chunk_4bf177adb457_0044 lines 102540-103633

# Chunk Research: chunk_4bf177adb457_0044

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`
Line range: 102540-103633

## Scope

This chunk is the final slice of the generated DPCS 4.2.2 shift/mask header. It defines C preprocessor constants for DPCSSYS CR4 raw-lane digital PCS, FSM, IRQ, PMA, TX/RX control, ATE override, master MPLL loop, and two RDPCSPIPE PHY control bitfields.

The range is data-only header content. It contains no functions, structs, enums, executable statements, branches, loops, or storage definitions. The visible content consists of 961 `#define` lines: 475 `__SHIFT` constants and 486 `_MASK` constants. The mismatch is caused by the chunk starting inside `DPCSSYS_CR4_RAWLANEX_DIG_PCS_XF_TX_OVRD_IN`, where earlier shift macros are outside the requested range. The chunk ends at the file-level `#endif`.

## APIs And Data Defined

- The public API surface is generated macro names shaped as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. Consumers combine these with matching register-offset macros to build MMIO field reads and writes.
- The first visible register is partial: `DPCSSYS_CR4_RAWLANEX_DIG_PCS_XF_TX_OVRD_IN` exposes the final `TX_ASYNC_EN_OVR_EN__SHIFT` plus masks for `PSTATE`, `LPD`, `WIDTH`, `RATE`, `MPLLB_SEL`, `MPLL_EN`, `OVRD_EN`, master MPLL state override controls, and TX async enable override controls.
- PCS transfer/override groups cover TX and RX request/reset handshakes, power state, low-power detect, width/rate, MPLL selection/enables, DETRX, VBOOST, IBOOST, beacon enable, RX adaptation request/continuous/off-cancellation controls, CDR VCO/ref load overrides, adaptation acknowledgement/FOM, RX TXPRE/TXMAIN/TXPOST direction fields, lane number, RX valid, and loopback/data/async override fields.
- ATE-facing PCS override groups mirror many normal PCS fields with ATE-specific names: RX/TX rate, width, pstate, LPD, reset/request, LOS/LFPS threshold controls, adaptation controls, TX beacon, IBOOST, TX2RX/RX2TX loopback, async data, and VCO/ref load override fields.
- FSM groups define override control, memory address/status monitors, fast-path RX/TX calibration control bits, continuous adaptation/calibration controls, master/common calibration status, lock bits, TX DCC flags/status, OCLA probe selection, TX EQ update flag, RCAL status, and RX IQ phase offset.
- IRQ groups define per-event IRQ status and clear bits for RX reset/request/rate/pstate/adapt request/adapt disable, lane transceiver mode, RX phase-2 calibration request/disable, lane RX2TX serial loopback, DCC on-demand, TX reset, and TX request. `IRQ_MASK` and `IRQ_MASK_2` define the corresponding mask bits.
- PMA transfer/override groups define lane and supervisor override handshakes, TX/RX PMA request/reset/ack/status, beacon and async drive controls, data enable overrides, serial loopback, clock sync, RX adaptation start/done, RTUNE control, MPHY enable/reset/APB request/ack, and RX LOS/lane enable signals.
- TX/RX control groups define FSM control, clock-ready/clock-enable controls, TX DCC continuous status, RX LOS mask, RX data-enable override counters, off-cancellation/adaptation continuous status, and OCLA/UPCS OCLA probe fields.
- The final RDPCSPIPE block defines `RDPCSPIPE0_RDPCSPIPE_PHY_CNTL6` and `RDPCSPIPE1_RDPCSPIPE_PHY_CNTL6` fields for `RDPCS_PHY_DPALT_DP4`, `RDPCS_PHY_DPALT_DISABLE`, and `RDPCS_PHY_DPALT_DISABLE_ACK`. A visible comment marks this as a hack because RDPCSPIPE has only two instances and includes a TODO to verify whether it still applies to DCN315.

## Control Flow

There is no runtime control flow in this chunk. The constants participate in compile-time construction of register operations elsewhere in the AMDGPU display stack.

The typical consuming flow is:

1. DPCS 4.2.2 code includes this shift/mask header together with `dpcs_4_2_2_offset.h`.
2. Register helper macros token-paste a register name and field name into the generated `__SHIFT` and `_MASK` symbols.
3. Read-modify-write helpers use the mask to clear or isolate a field and the shift to position the value.
4. Hardware behavior changes only when external driver code writes the corresponding MMIO register; this chunk supplies the bit layout.

Incorrect constants here can redirect later driver control flow indirectly. For example, an incorrect IRQ clear mask could fail to clear a PHY event, and an incorrect override-enable mask could make software drive or release a lane signal unexpectedly.

## State And Data Effects

- This chunk declares no mutable C state and performs no reads or writes.
- The macros describe hardware state layout for CR4 raw-lane PCS/FSM/IRQ/PMA/TX/RX control and RDPCSPIPE PHY control registers.
- PCS and PMA fields can affect lane reset/request handshakes, width/rate and power-state programming, PLL/MPLL state, data enable, beacon/async drive paths, loopback, RX adaptation, CDR load values, LOS/LFPS thresholds, and RX-valid reporting when consumed by register writers.
- FSM and fast-calibration fields can affect PHY bring-up and calibration/adaptation sequencing. The visible names cover startup calibration, RX adaptation, AFE/DFE/IQ/reference-level/VCO calibration, continuous calibration/adaptation, TX common mode/RX detect, and TX/RX DCC status.
- IRQ fields represent status, clear, and mask state. Consumers must distinguish `*_IRQ`, `*_IRQ_CLR`, and `*_IRQ_MSK` register families because identical event names have different semantics depending on the register.
- Reserved fields are explicitly exposed as masks. Generic register writers should preserve them unless a hardware sequence intentionally writes a full register value.

## Dependencies

- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h`; it provides the register addresses or indices that pair with these field masks.
- Consumers depend on AMDGPU/DC register helper macros such as `REG_GET`, `REG_SET`, and token-pasting field-list macros that are outside this chunk.
- RDPCSPIPE DP Alt Mode fields are used by link encoder code through generated field lists. Search results show related consumers in DCN link encoder paths such as `sources/linux/drivers/gpu/drm/amd/display/dc/dio/dcn31/dcn31_dio_link_encoder.c` and HPO link encoder code, where `RDPCS_PHY_DPALT_DISABLE`, `RDPCS_PHY_DPALT_DISABLE_ACK`, and `RDPCS_PHY_DPALT_DP4` are read.
- Related generated DPCS revisions in the same directory, including `dpcs_4_2_3_sh_mask.h`, expose homologous register families. They are useful for comparison but are separate ASIC/IP contracts and should not be substituted without checking the matching offset and mask headers.

## Risks And Invariants

- The main invariant is fidelity to the ASIC register database. Any hand edit to a shift or mask can silently corrupt MMIO field access while still compiling.
- Field masks must match their shifts and widths. Common visible patterns are single-bit masks, 2-bit rate/width/pstate fields, 3-bit LOS thresholds, 4-bit IBOOST values, 7-bit REF load values, 13-bit VCO load values, and 16-bit reserved/data/status fields.
- Most field families have both `__SHIFT` and `_MASK` macros. This cannot be fully validated inside this chunk for `DPCSSYS_CR4_RAWLANEX_DIG_PCS_XF_TX_OVRD_IN` because the range starts mid-register.
- Override registers pair value fields with enable fields. Setting only one side can make software state look valid while the hardware still follows the normal path, or force a stale value when the enable bit is asserted.
- IRQ status/clear/mask register names differ only by suffix. Copying the wrong macro into a field table can invert interrupt behavior or prevent event acknowledgement.
- Fast calibration and skip/status bits are high risk because they can alter PHY startup, continuous adaptation, and calibration sequencing.
- The RDPCSPIPE section has an explicit generator-local warning: only two RDPCSPIPE instances are present, and the comment says to verify applicability to DCN315. That note is part of the visible contract and should be preserved until validated against the relevant hardware register database.
- Since this is generated content, naming regularity is significant. Token-pasting consumers may rely on exact prefixes such as `DPCSSYS_CR4_RAWLANEX_DIG_PCS_XF_`, `DPCSSYS_CR4_RAWLANEX_DIG_IRQ_CTL_`, and `RDPCSPIPE0_RDPCSPIPE_PHY_CNTL6`.

## Unresolved Cross-Chunk References

- Lines before 102540 contain the beginning of `DPCSSYS_CR4_RAWLANEX_DIG_PCS_XF_TX_OVRD_IN`, including its comment and most `__SHIFT` definitions. This chunk starts at `TX_ASYNC_EN_OVR_EN__SHIFT`, so the full field list for that register is cross-chunk.
- The include guard, license, and all earlier DPCS 4.2.2 register families are outside this range.
- Absolute MMIO addresses and instance layout are outside this chunk in `dpcs_4_2_2_offset.h`.
- The generated register helper tables and all call sites that actually program these fields are outside this chunk.
- The hardware register database or generator that produced the file is not present here, so reserved ranges, the DCN315 TODO, and RAWLANEX/RDPCSPIPE instance assumptions cannot be independently verified from this chunk alone.

