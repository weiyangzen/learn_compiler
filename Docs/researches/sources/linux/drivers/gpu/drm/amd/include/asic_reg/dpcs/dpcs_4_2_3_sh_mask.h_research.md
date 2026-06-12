# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_6dac80108f46_0001: lines 1-2387
- chunk_0d23b8c39b3d_0002: lines 2388-4748
- chunk_770e4e5b3cb1_0003: lines 4749-7280
- chunk_d30261a7ba43_0004: lines 7281-9693
- chunk_bc709a34117e_0005: lines 9694-12102
- chunk_1766d319056b_0006: lines 12103-14535
- chunk_cd1f61e15ba2_0007: lines 14536-16961
- chunk_0ed2d18417bd_0008: lines 16962-19459
- chunk_0e978dbfbae7_0009: lines 19460-21880
- chunk_3aa9a5a2ae65_0010: lines 21881-24321
- chunk_e7bd283b5c02_0011: lines 24322-26734
- chunk_c929038a9674_0012: lines 26735-29145
- chunk_2b4f89985083_0013: lines 29146-31574
- chunk_9c11fcd1efc3_0014: lines 31575-33995
- chunk_3beed08d9b67_0015: lines 33996-36448
- chunk_e514c20877ff_0016: lines 36449-38938
- chunk_21d8de968914_0017: lines 38939-41350
- chunk_424e3b5b185c_0018: lines 41351-43797
- chunk_ccdfdca97ed8_0019: lines 43798-46200
- chunk_8cfdea72aeeb_0020: lines 46201-48613
- chunk_09e6103c7014_0021: lines 48614-51046
- chunk_3cfc939d6ee8_0022: lines 51047-53461
- chunk_13f117804db1_0023: lines 53462-55937
- chunk_58bb51caf809_0024: lines 55938-58401
- chunk_cb88684eb1c0_0025: lines 58402-60825
- chunk_3ef03d91160c_0026: lines 60826-63253
- chunk_557b746a7f81_0027: lines 63254-65664
- chunk_64ca48833b85_0028: lines 65665-68077
- chunk_3dbc4bf1a72c_0029: lines 68078-70511
- chunk_c5de9dbcbb4e_0030: lines 70512-72935
- chunk_ba3761663566_0031: lines 72936-75430
- chunk_02c5f29948e7_0032: lines 75431-77854
- chunk_c397a8eedefe_0033: lines 77855-80295
- chunk_f19b6692feda_0034: lines 80296-82707
- chunk_332ec23af6ee_0035: lines 82708-85117
- chunk_878f6abaf9f5_0036: lines 85118-87543
- chunk_696112237305_0037: lines 87544-89971
- chunk_1b15ffad3d1d_0038: lines 89972-92425
- chunk_2a9ab2cd4807_0039: lines 92426-94917
- chunk_0f78fe2d060c_0040: lines 94918-97326
- chunk_b8bfc8581e37_0041: lines 97327-99845
- chunk_e99334758097_0042: lines 99846-102397
- chunk_df619ecf8ea0_0043: lines 102398-104951
- chunk_fe72ebe09be2_0044: lines 104952-107542
- chunk_c259ecdbabaa_0045: lines 107543-110214
- chunk_59745c34594e_0046: lines 110215-112945
- chunk_b4476f2a0cf3_0047: lines 112946-115540
- chunk_3c12892284f4_0048: lines 115541-118213
- chunk_14778caa12fa_0049: lines 118214-120790
- chunk_ff2a64f4ba83_0050: lines 120791-123343
- chunk_4e68dc77b3c6_0051: lines 123344-125899
- chunk_69ace32a2d03_0052: lines 125900-128564
- chunk_bda051c29425_0053: lines 128565-131296
- chunk_1d88f8b01bd3_0054: lines 131297-133927
- chunk_17b5d7fe1c19_0055: lines 133928-136141

## Synthesized Findings

### chunk_6dac80108f46_0001 lines 1-2387

# Chunk Research: chunk_6dac80108f46_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 1-2387

## Scope

This chunk is the opening slice of the generated AMD DPCS 4.2.3 shift/mask header. It starts with the AMD MIT-style license and opens the `_dpcs_4_2_3_SH_MASK_HEADER` include guard, then defines C preprocessor constants for register bitfield shifts and masks.

The range is data-only preprocessor content. It contains no functions, structs, enums, inline helpers, or executable statements. The visible address blocks cover DPCSSYS CR access windows 0-4, PWRSEQ instances 0-1, complete RDPCSTX instances 0-2, and the beginning of RDPCSTX3. The chunk ends inside `RDPCSTX3_RDPCSTX_CLOCK_CNTL` after two visible `__SHIFT` definitions, so that register and the RDPCSTX3 instance continue in a later chunk.

## APIs And Data Defined

- The public API surface is a set of `#define` constants named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Within this range there are 2,161 `#define` lines: 1,081 `__SHIFT` field-position macros, 1,079 `_MASK` field-mask macros, and the include-guard macro.
- DPCSSYS CR blocks define simple 16-bit CR address/data windows for instances `CR0` through `CR4`: `RDPCS_TX_CR_ADDR` and `RDPCS_TX_CR_DATA`, both at shift `0x0` with mask `0x0000FFFFL`.
- PWRSEQ0 and PWRSEQ1 define identical panel/backlight power sequencing field layouts. Visible registers include GPIO enable/control/mask/A-Y state, panel power sequence control/state/delays, reference dividers, PWM control and period fields, group lock fields, and spare fields.
- RDPCSTX0, RDPCSTX1, and RDPCSTX2 each define the same transmitter bitfield families with instance-specific prefixes. Major register groups include `RDPCSTX_CNTL`, `RDPCSTX_CLOCK_CNTL`, `RDPCSTX_INTERRUPT_CONTROL`, PLL update data/address overrides, CR address/data, SRAM control, scratch/spare, DPALT block control, debug configuration, PHY control registers 0-17, PHY fuse registers, RX load values, DMCU DPALT PHY control, DPALT access control, OCLA debug selection, lane byte-order control, and PLL update override registers.
- The beginning of RDPCSTX3 defines `RDPCSTX3_RDPCSTX_CNTL` completely and starts `RDPCSTX3_RDPCSTX_CLOCK_CNTL` with `RDPCS_EXT_REFCLK_EN` and `RDPCS_TX0_CLK_EN` shift constants only.

## Control Flow

There is no runtime control flow in this chunk. These macros are compile-time constants consumed by AMD display driver code through token-pasting register-field helper macros.

The typical consuming flow is:

1. A DCN 3.1.6 implementation includes `dpcs_4_2_3_offset.h` for register offsets and this file for field shifts/masks.
2. Register-table macros paste a register token and field token into names shaped like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
3. Helper macros such as `SE_SF(...)`, `REG_SET`, `REG_UPDATE`, or related display register access helpers use the shift/mask pair to pack, clear, update, or decode fields in MMIO register values.
4. The resulting values drive panel power sequencing, backlight PWM, DPCS transmitter reset/clocking/FIFO behavior, DPALT state, PHY lane configuration, interrupt clear/mask behavior, and debug/status reads.

This chunk therefore influences runtime behavior indirectly. A wrong shift or mask can make otherwise valid driver code modify the wrong hardware bitfield.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe hardware register fields and are paired with offsets from `dpcs_4_2_3_offset.h`.
- Consumer-visible hardware state includes panel DIGON/BLON/SYNCEN sequencing, backlight PWM period/duty configuration, GPIO power-sequence control, RDPCS soft resets, SRAM and TX clock gating, FIFO lane enable/start bits, interrupt status/clear/mask bits, CR access windows, PLL update handshakes, DPALT disable/access status, PHY per-lane control/status, fuse-derived PHY data, generic bus debug fields, and lane byte order.
- RDPCSTX0-2 share a repeated register shape. Instance identity comes from the register prefix and matching offset header, not from any local runtime object in this file.
- Several registers contain full-width masks such as scratch/spare and PLL update override data fields. Consumers should treat those as raw register payloads rather than named subfields.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c` includes both `dpcs/dpcs_4_2_3_offset.h` and this header, and defines the `DPCS_BASE__INST0_SEG*` segment constants used with the generated offsets.
- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h`; it supplies `reg...` addresses and `reg..._BASE_IDX` values for the registers whose fields are described here.
- Display register helper infrastructure such as `reg_helper.h` and field-list macros consume the shift/mask names. For example, `sources/linux/drivers/gpu/drm/amd/display/dc/hpo/dcn31/dcn31_hpo_dp_link_encoder.h` references `RDPCSTX0_RDPCSTX_PHY_CNTL6` and `RDPCS_PHY_DPALT_DISABLE` through `SE_SF(...)`.
- Related generated DPCS headers for adjacent ASIC/IP versions, such as `dpcs_4_2_0_sh_mask.h`, `dpcs_4_2_2_sh_mask.h`, and earlier DPCS versions, provide similar but not necessarily identical field layouts. They are useful comparisons but not substitutes for this ASIC contract.

## Risks And Invariants

- The core invariant is exact generated-register-map fidelity. Any numeric change to a shift or mask can silently redirect a register update to the wrong bitfield.
- Shift and mask names must remain token-paste compatible. Renaming a register prefix, field token, `__SHIFT` suffix, or `_MASK` suffix can break consumers at compile time even if the numeric value is unchanged.
- Shift/mask pairs are expected for most fields, but this chunk ends before the masks for `RDPCSTX3_RDPCSTX_CLOCK_CNTL`, so a chunk-local pair checker must account for the boundary.
- Repeated RDPCSTX instance blocks must stay instance-aligned. Copying a field from `RDPCSTX0` into `RDPCSTX1`, `RDPCSTX2`, or `RDPCSTX3` with the wrong prefix would compile only when the consumer also uses that wrong token, and would then target the wrong hardware instance when paired with offsets.
- PWRSEQ0 and PWRSEQ1 are structurally duplicated. The duplicate field layout appears intentional; duplicate-value or duplicate-name analyses should compare within the same register instance, not across separate PWRSEQ instances.
- Several fields describe resets, clock enables, interrupt clears, and PHY/PLL controls. Incorrect masks in these areas can cause display link bring-up failures, stuck reset/clock states, unhandled interrupts, or unsafe PHY programming.
- The include guard opens here but closes far later in the file. This requested line range is not a standalone compilable header.

## Unresolved Cross-Chunk References

- The remainder of `RDPCSTX3_RDPCSTX_CLOCK_CNTL`, the rest of the RDPCSTX3 register set, later RDPCSTX instances/blocks, C10/C20 PHY blocks, and the final `#endif` are outside this chunk.
- The chunk does not include the matching offset definitions beyond what was inspected separately in `dpcs_4_2_3_offset.h`; absolute MMIO addresses still require offset/base-index pairing and the `DPCS_BASE__INST0_SEG*` values from consuming code.
- Field semantics beyond names, shifts, and masks are not documented here. Meaningful value ranges, write-one-to-clear behavior, reset defaults, and sequencing requirements must be inferred from hardware documentation or from consumers in display code.
- Consumers for many visible fields are outside this chunk. Especially unresolved are the exact call paths that program panel PWRSEQ fields, per-lane PHY fields, PLL update overrides, and RDPCS interrupt clear/mask fields.


### chunk_0d23b8c39b3d_0002 lines 2388-4748

# Chunk Research: chunk_0d23b8c39b3d_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 2388-4748

## Scope

This chunk is a generated AMD GPU register shift/mask header slice for DPCS 4.2.3. It contains C preprocessor constants only: `#define` symbols for register field bit shifts and masks. There are no functions, structs, enums, inline helpers, includes, or executable statements in the requested range.

The slice starts in the middle of the `RDPCSTX3_RDPCSTX_CLOCK_CNTL` register group, covers the remainder of the `RDPCSTX3` transmitter field definitions, a complete mirrored `RDPCSTX4` transmitter field block, small `RDPCSPIPE0` and `RDPCSPIPE1` DPALT field blocks, broad `DCIO` and `DC_GPIO` field definitions, and ends in the `DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED*` reserved macro block. The final visible register is `DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED8`; `RESERVED9` and later entries continue in the next chunk.

## APIs And Data Defined

- The API surface is a collection of compile-time macros named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- `*_SHIFT` macros define the bit position of a field inside its 32-bit register value.
- `*_MASK` macros define the field mask, usually matching the shift and width. Most masks are single-bit flags, but multi-bit fields appear for lane rates, widths, PLL parameters, GPIO receive states, drive strengths, and reserved 32-bit fields.
- The `RDPCSTX3` and `RDPCSTX4` blocks expose the same register shape for two transmitter instances. Visible fields cover clock control, interrupt status/masking/clear bits, CR address/data access, SRAM power control, scratch/spare registers, PHY reset/power/loopback/lane controls, DP/HDMI PLL controls, fuse calibration values, DPALT access controls, debug/OCLA selection, byte-order controls, and PLL update override registers.
- `RDPCSPIPE0_RDPCSPIPE_PHY_CNTL6` and `RDPCSPIPE1_RDPCSPIPE_PHY_CNTL6` expose only DPALT state fields: `RDPCS_PHY_DPALT_DP4`, `RDPCS_PHY_DPALT_DISABLE`, and `RDPCS_PHY_DPALT_DISABLE_ACK`.
- The `DCIO` block defines generic clock and routing fields: generic A/B clock mux controls, DCIO clock gating/test-clock selection, reference clock output selection, UNIPHY A-E channel invert and crossbar source fields, write-command delay, pin straps, intercept state, backlight PWM frame-start display selection, GSL/genlock/swaplock pad routing, and soft resets for UNIPHY, DSYNC, and PWRSEQ blocks.
- The `DC_GPIO` and AUX/I2C-related blocks define field masks for generic GPIO pads, DDC1-DDC5, DDCVGA, genlock/swaplock, HPD1-HPD6, power sequencer output selection, pad strengths, AUX pad wake/RX selection, TX12 enable, AUX/HPD slew/spike/comparator/bias/resistance controls, receive enable, pull-up enable, AUX termination/swap/hysteresis controls, AUX control nibbles, voltage-output-drive tuning, DDC I2C mode/pad control, and AUX/I2C pad power-good status.
- The final `DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED0` through `RESERVED8` macros expose full-register reserved fields with shift `0x0` and mask `0xFFFFFFFFL`.

## Control Flow

This chunk has no runtime control flow. Its macros are consumed by driver code and register-table macros that construct read/modify/write operations against memory-mapped hardware registers.

The typical consumer flow is:

1. Include this `*_sh_mask.h` header together with the matching DPCS offset header.
2. Use token-pasted register/field names to retrieve the field mask and shift.
3. Prepare register values by shifting field values by `*_SHIFT` and applying `*_MASK`.
4. Pass the resulting masks and values to AMD display register helpers for MMIO reads, writes, or masked updates.

Wrong constants in this chunk alter downstream control flow indirectly by making later hardware programming hit the wrong bits. The affected paths would include PHY bring-up/reset, DPALT handoff, PLL programming, lane enable/disable handshakes, GPIO/DDC/AUX pad setup, HPD detection, and display clock/reset routing.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- It describes hardware state fields for DPCS transmitter instances 3 and 4, two DPCS pipe DPALT status registers, DCIO routing/reset controls, and DC GPIO/AUX/I2C pad controls.
- `RDPCSTX*_RDPCSTX_CNTL`, `CLOCK_CNTL`, `PHY_CNTL*`, and `DPALT_CONTROL_REG` fields affect transmitter reset, clocking, FIFO behavior, lane state, PLL/divider programming, and DPALT ownership when used by consumers.
- Interrupt fields split status bits, clear bits, and mask bits in one register family. Consumers must treat fields such as `*_ERROR_CLR` and `*_ERROR_MASK` as semantically different even when names are mechanically similar.
- GPIO/DDC/HPD fields model pad muxing, direction/output-enable, input sampling, pull and drive controls, voltage/I2C mode, and AUX polarity/swap settings. These constants are used to configure physical display connector side-band behavior.
- Reserved UNIPHY macro fields intentionally expose all 32 bits as opaque state; consumers should avoid inferring subfield semantics from this header.

## Dependencies

- This header depends on the generated register naming contract used throughout AMDGPU display code: exact register names, field names, `__SHIFT` suffixes, and `_MASK` suffixes are part of the macro API.
- The matching offset/address definitions for these registers live outside this chunk, in the corresponding DPCS 4.2.3 offset header. This chunk only defines bit positions inside register values.
- Runtime use depends on AMDGPU/DC register access helpers that combine register offsets with these masks and shifts for masked MMIO updates.
- The `RDPCSTX3` block began before this chunk; line 2388 starts after several `RDPCSTX3_RDPCSTX_CLOCK_CNTL` shift macros already appeared in the previous chunk.
- The `DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED*` block continues after this chunk, so the complete reserved-register sequence is cross-chunk.
- The register-map source/generator is not visible here; field names and bit positions should be treated as generated ASIC contract data rather than hand-maintained logic.

## Risks And Invariants

- Numeric fidelity is the key invariant. A one-bit shift or mask error can silently corrupt PHY, clock, GPIO, or AUX/DDC programming.
- `RDPCSTX3` and `RDPCSTX4` are mirrored blocks. Their field layouts should stay identical except for the instance prefix. Accidental cross-instance renaming would compile only if no token-paste consumer references the missing name, but would break per-instance register tables.
- Several fields have mechanically awkward names such as `*_MASK_MASK` because the hardware field itself is named `*_MASK`. These are not duplicate suffix mistakes; they encode mask bits for interrupt-mask fields.
- Multi-bit fields must be updated with mask-and-shift helpers, not boolean writes. Examples include PLL fraction/divider/multiplier fields, lane rate/width fields, GPIO receive fields, drive strengths, AUX controls, and reserved full-register fields.
- Some control/status pairs share similar names, such as request/acknowledge, enable/stable, disable/disable_ack, clear/status, and input/output GPIO variants. Treating them as symmetric writable bits is risky without the programming sequence from consuming code.
- The chunk boundary is not semantically aligned at the start: the `RDPCSTX3_RDPCSTX_CLOCK_CNTL` comment and first two visible shift fields are in the previous chunk.
- The chunk boundary is not semantically aligned at the end: `DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED9` and later reserved macros are in the next chunk.
- Reserved full-register macros should not be decomposed into invented fields. They represent opaque generated register coverage.

## Unresolved Cross-Chunk References

- Previous chunk: the beginning of the `RDPCSTX3_RDPCSTX_CLOCK_CNTL` group, including its register comment and early shift definitions such as `RDPCS_EXT_REFCLK_EN` and `RDPCS_TX0_CLK_EN`.
- Previous chunk: earlier `RDPCSTX3_RDPCSTX_CNTL` definitions that establish the first control register for the same transmitter instance.
- Next chunk: `DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED9` and the remaining `DCIO_UNIPHY1` reserved macro sequence.
- Offset/address definitions for all visible registers are outside this chunk and are required to resolve actual MMIO addresses.
- Driver call sites that consume these masks and shifts are outside this chunk, so access direction, sequencing, reset timing, and read-only versus write-only behavior cannot be proven from this slice alone.
- Hardware documentation or the generator database is required to validate why some fields are reserved, why some bit ranges have gaps, and which fields require ordered handshakes.


### chunk_770e4e5b3cb1_0003 lines 4749-7280

# Chunk Research: chunk_770e4e5b3cb1_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 4749-7280

## Scope

This chunk is a middle slice of the generated DPCS 4.2.3 shift/mask header used by AMD display code. It is data-only C preprocessor content: the range defines bit-position (`__SHIFT`) and bit-mask (`_MASK`) constants for hardware registers, with no functions, structs, enums, inline helpers, runtime statements, or mutable software data.

The slice begins in the middle of `addressBlock: dpcssys_dcio_dcio_uniphy1_dispdec`, at `DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED9`, after `RESERVED0` through `RESERVED8` were defined in the previous chunk. It then covers full reserved UNIPHY mask ranges for `DCIO_UNIPHY2`, `DCIO_UNIPHY3`, and `DCIO_UNIPHY4`, and switches at line 5429 into `addressBlock: dpcssys_cr0_rdpcstxcrind`. The CR0 section defines supervisor-level PLL/reference-clock/analog/RTUNE fields and the beginning of CR0 lane 0 TX/RX/status fields. The requested range ends mid-register at `DPCSSYS_CR0_LANE0_DIG_ANA_TX_TERM_CODE_OVRD_OUT__TX_TERM_CODE_MASK`; the remaining fields for that register continue after line 7280.

Within lines 4749-7280 there are 2,098 `#define` directives: 1,128 shift constants, 970 mask constants, and no non-shift/non-mask macro definitions. These macros describe 422 visible register symbols.

## APIs And Data Defined

- The exported API surface is generated preprocessor symbols of the form `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. Consumers combine these with the matching DPCS 4.2.3 offset header symbols to build register field descriptors.
- `DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED9` through `RESERVED57` define one field, `UNIPHY_MACRO_CNTL_RESERVED`, with shift `0x0` and full 32-bit mask `0xFFFFFFFFL`. The first nine reserved registers for UNIPHY1 are outside this range.
- `DCIO_UNIPHY2_UNIPHY_MACRO_CNTL_RESERVED0` through `RESERVED57`, `DCIO_UNIPHY3_UNIPHY_MACRO_CNTL_RESERVED0` through `RESERVED57`, and `DCIO_UNIPHY4_UNIPHY_MACRO_CNTL_RESERVED0` through `RESERVED57` repeat the same full-width reserved field shape. These are opaque generated placeholders for per-UNIPHY macro control reserved registers.
- `DPCSSYS_CR0_SUP_DIG_IDCODE_LO` and `DPCSSYS_CR0_SUP_DIG_IDCODE_HI` expose a single `DATA` shift at bit 0 in this chunk. No masks are visible for those IDCODE registers in the requested range.
- CR0 supervisor digital override input fields cover reference clock, bandgap enable, HDMI mode enable, pre-HP override, MPLLA/MPLLB divided-clock and HDMI-clock override controls, MPLL multiplier/fractional-divider/state overrides, SSC peak and step-size fields, charge-pump overrides, prescaler override, supervisor control override, level override, debug, and ASIC input mirror fields.
- CR0 supervisor analog fields cover prescaler control, RTUNE control, bandgap control/status, switch power measurement, MPLLA/MPLLB miscellaneous registers, PLL override/ATB/control/reserved registers, MPLL power control override/status/timer/calibration/DAC fields, SSC generator spread type, clock/reset power-up timing, RTUNE debug/config/status/set/stat counters, and analog override outputs for MPLLA, MPLLB, RTUNE, bandgap, and PMIX.
- CR0 lane 0 digital ASIC fields cover lane loopback, lane enable, AC/JTAG RX enable, TX request/P-state/rate/width/MPLLB selection/data enable overrides, TX amplitude cursor controls, pre/post cursor controls, HDMI mode, clock-ready/detect-RX/invert/LPD/DC-coupling/extended-FIFO/MPHY/reset overrides, TX/RX acknowledgement/status override outputs, and ASIC input/output mirrors.
- CR0 lane 0 TX power/control fields cover TX P-state register layouts (`P0`, `P0S`, `P1`, `P2`), clock/data/reset/serial/refgen/VCM/word-clock/MPLL enable settings, PLL selection, data rate, RX-detect request, div4, termination source, power-down, termination and driver controls, TX power-up timing registers, DCC bank address/data, DCC DAC control/range/selection/ack/address, TX clock alignment control, and LBERT control.
- CR0 lane 0 RX/statistical monitor fields cover RX statistic load value, data masks, match pattern controls for CR1A/CR1B, statistic/correlation source selection, statistic counter enables, sample count and statistic counters, valid/loss control, calibration comparison clock control, extra high pattern bits, statistic stop, and the start of analog TX override output fields.
- The last partially visible register, `DPCSSYS_CR0_LANE0_DIG_ANA_TX_TERM_CODE_OVRD_OUT`, defines shifts for `TX_TERM_CODE`, `TX_TERM_OVRD_EN`, `TX_DRV_SRC`, `TX_DRV_SRC_OVRD_EN`, and `RESERVED_15_14`, plus only the first mask (`TX_TERM_CODE_MASK`) before the chunk boundary.

## Control Flow

There is no executable control flow in this chunk. The only "flow" is compile-time macro expansion:

1. `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c` includes `dpcs/dpcs_4_2_3_offset.h` and this `dpcs/dpcs_4_2_3_sh_mask.h` header.
2. Resource initialization builds static shift and mask tables through macros such as `DPCS_DCN31_MASK_SH_LIST(__SHIFT)` and `DPCS_DCN31_MASK_SH_LIST(_MASK)`.
3. Link encoder and HPO DP link encoder code uses those populated tables with register read/write/update helpers. The direct consumers visible in the display tree mostly target RDPCSTX field macros, while this chunk's CR0 indirect and UNIPHY reserved symbols are available to any code that names them directly or through generated field-list macros.
4. The `DPCSSYS_CR0_*` names correspond to the `dpcssys_cr0_rdpcstxcrind` indirect control-register space. Their offsets live in `dpcs_4_2_3_offset.h` as `ixDPCSSYS_CR0_*` symbols, so runtime access must go through the RDPCS/DPCS CR address/data indirect path rather than treating these masks as direct MMIO registers.

Because the header only defines bit layouts, it does not branch, loop, allocate, lock, sleep, or perform IO by itself.

## State And Data Effects

- The chunk has no direct software state effects. It does not read or write memory or hardware.
- Its constants become compile-time metadata for manipulating display PHY and DCIO register fields. A shift/mask pair defines which bits later register helpers may preserve, clear, set, or extract.
- UNIPHY reserved macros describe full 32-bit reserved control words for UNIPHY1 tail registers and complete UNIPHY2-4 ranges. If used, they expose whole-register access to opaque macro-control locations rather than named semantic fields.
- CR0 supervisor fields represent hardware state around reference-clock selection, bandgap control, HDMI mode gating, supervisor overrides, PLL A/B configuration, SSC parameters, power/calibration/timer status, analog control/status, and RTUNE calibration/status.
- CR0 lane 0 fields represent hardware state for per-lane TX/RX override handshakes, link rate/width/P-state selection, TX amplitude/cursor tuning, termination/driver controls, TX power-up timing, DCC calibration, loopback/test behavior, clock alignment, LBERT, and RX statistic collection.
- Several registers use paired value and override-enable fields, for example `*_OVRD_EN`, `*_OVRD_OUT`, `*_ASIC_IN`, and `*_ASIC_OUT`. The state model implied by the fields is that software may force values while separately enabling the override path; wrong combinations can leave hardware using either the forced path or the ASIC-provided path unexpectedly.
- Many fields are 16-bit CR-register layouts, while UNIPHY reserved fields are 32-bit. Consumers must not assume a uniform register width across this chunk.

## Dependencies

- Matching offset/index definitions are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h`. For the CR0 symbols visible here, the offset header uses `ixDPCSSYS_CR0_*` indirect indexes; for the UNIPHY reserved symbols, it uses direct `regDCIO_UNIPHY*_UNIPHY_MACRO_CNTL_RESERVED*` offsets with `*_BASE_IDX` selectors.
- Direct platform include site: `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c` includes `dpcs_4_2_3_offset.h` and `dpcs_4_2_3_sh_mask.h`.
- `dcn316_resource.c` builds `le_shift` and `le_mask` tables with `DPCS_DCN31_MASK_SH_LIST(__SHIFT)` and `DPCS_DCN31_MASK_SH_LIST(_MASK)`, defined in `sources/linux/drivers/gpu/drm/amd/display/dc/dio/dcn31/dcn31_dio_link_encoder.h`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/hpo/dcn31/dcn31_hpo_dp_link_encoder.h` defines `DCN3_1_HPO_DP_LINK_ENC_RDPCSTX_MASK_SH_LIST`, another DPCS-related mask/shift consumer path for HPO DP link encoder fields.
- This chunk depends structurally on the wider generated header. It does not open or close the include guard, and it begins and ends in the middle of larger generated register groups.
- The field names and bit layouts are generated hardware contracts. Their deeper semantic meaning depends on AMD's register database and the display PHY programming sequences elsewhere in the driver.

## Risks And Invariants

- Numeric fidelity is the main invariant. These generated shifts and masks can compile even if wrong, but later register writes would target incorrect bits in PHY, PLL, UNIPHY, or lane-control hardware.
- Every shift and mask pair must stay aligned by exact register and field spelling. Token-pasting consumers expect suffixes like `__SHIFT` and `_MASK` to match the field names exactly.
- The chunk is not self-contained. It starts after `DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED0-8` and ends before the remaining masks for `DPCSSYS_CR0_LANE0_DIG_ANA_TX_TERM_CODE_OVRD_OUT`.
- Full-width `0xFFFFFFFFL` masks for reserved UNIPHY fields are intentional generated data, but they are risky to use casually because they represent opaque reserved registers with no bit-level semantics visible in this chunk.
- CR0 indirect masks must be paired with CR0 indirect indexes from the offset header. Treating `DPCSSYS_CR0_*` as direct MMIO names, or combining them with the wrong CR instance's index/address-data window, can program the wrong PHY control space.
- Instance and lane prefixes are semantically significant. `UNIPHY1` tail fields are not interchangeable with complete `UNIPHY2-4` ranges, and `CR0_LANE0` fields should not be assumed to cover other CR instances or lanes without checking later chunks.
- Several fields expose override-enable bits next to override values. Updating value bits without the enable bit, or leaving enable bits set across mode changes, can produce confusing hardware state even though the macro usage is syntactically correct.
- Reserved fields such as `RESERVED_15_10`, `RESERVED_15_14`, `RESERVED_15_4`, and `RESERVED` are named and masked here because the generator emitted them. Driver code should normally preserve reserved bits unless the hardware programming guide says otherwise.

## Unresolved Cross-Chunk References

- Earlier lines define `DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED0` through `RESERVED8`; this chunk only contains `RESERVED9` through `RESERVED57`.
- Lines after 7280 finish `DPCSSYS_CR0_LANE0_DIG_ANA_TX_TERM_CODE_OVRD_OUT` by defining the remaining masks, then continue with additional lane 0 analog TX/RX, PCS/PMA, IRQ, calibration, and subsequent CR/lane/register groups.
- Other CR0 lane numbers and CR1-CR4 equivalents are not visible in this chunk, so lane/instance symmetry cannot be proven from this slice alone.
- The actual indirect access mechanism for `dpcssys_cr0_rdpcstxcrind` is outside this header. The visible names imply use with RDPCS/DPCS CR address/data registers, but the helper functions and sequencing are in driver code outside the requested range.
- Legal field values, reset values, side effects, read/write permissions, and required ordering for PLL, RTUNE, DCC, RX statistics, and TX override programming are not encoded in the shift/mask macros.
- The final merged per-file report must reconcile this chunk with neighboring chunks to avoid double-counting partial UNIPHY1 and partial `ANA_TX_TERM_CODE_OVRD_OUT` coverage.


### chunk_d30261a7ba43_0004 lines 7281-9693

# Chunk Research: chunk_d30261a7ba43_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`  
Line range: 7281-9693

## Scope

This chunk is a slice of a generated AMD DPCS 4.2.3 register shift/mask header. It contains preprocessor constants only: no functions, structs, enums, storage, or executable C control flow. The visible API is a large set of `#define` symbols that describe bit positions (`__SHIFT`) and already-shifted masks (`_MASK`) for DPCS CR0 lane register fields.

The range contains 2,175 visible `#define` entries across 238 visible register-comment groups. It starts inside the `DPCSSYS_CR0_LANE0_DIG_ANA_TX_TERM_CODE_OVRD_OUT` register group and ends inside the `DPCSSYS_CR0_LANE2_DIG_ASIC_RX_OVRD_IN_0` group, so both chunk boundaries split register definitions.

## API Surface

The exported API is macro-only. Consumers are expected to pair these field macros with the matching DPCS 4.2.3 register-address/offset definitions, especially the sibling `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h`.

The naming convention is consistent:

- `REGISTER__FIELD__SHIFT` gives the low-bit position for `FIELD`.
- `REGISTER__FIELD_MASK` gives the already-shifted field mask.
- Register names are grouped by comment lines such as `//DPCSSYS_CR0_LANE1_DIG_RX_ADPTCTL_ADPT_CFG_0`.
- Most fields in this slice are 16-bit CR-lane fields using masks within `0x0000FFFFL`; reserved fields are also exposed as masks.

Visible register families:

- Tail of CR0 lane0 analog TX output state: TX termination code override, termination update clocking, TX equalization override, TX analog status, DCC DAC override, and analog TX measurement/power/ATB/misc/reserved controls.
- CR0 lane1 ASIC-facing lane/TX/RX override and ASIC input/output views.
- CR0 lane1 TX power-control, DCC DAC, TX clock-align, and TX LBERT controls.
- CR0 lane1 RX power-control, VCO calibration, CDR/DPLL, adaptation-control, statistic, LBERT, MPHY, digital-to-analog override, analog RX/TX control/status, signal-detect, and raw analog RX/TX register fields.
- Start of CR0 lane2 ASIC-facing lane/TX/RX override fields.

## Control Flow

There is no runtime control flow in this chunk. The only structure is generator order:

1. Emit a register-name comment.
2. Emit that register's `__SHIFT` macros.
3. Emit corresponding `_MASK` macros.
4. Continue to the next register group.

Runtime behavior is external. Driver code uses these constants with register read/modify/write helpers and with address macros from offset headers. This chunk does not say whether a field is read-only status, write-only override, self-clearing, latch-on-read, or timing-sensitive.

## State And Register Groups

Lines 7281-7523 finish lane0 analog TX definitions. The chunk begins after `TX_TERM_CODE__SHIFT` for `DPCSSYS_CR0_LANE0_DIG_ANA_TX_TERM_CODE_OVRD_OUT`, then continues through lane0 TX termination clock, equalization override words, analog status, DCC DAC override, TX secondary override, and analog TX measurement/power/alternate-bus/ATB/DCC/term/misc/reserved fields.

Lines 7524-7995 define lane1 ASIC override and observed-state fields. These include lane loopback/enable inputs, TX override inputs for request, pstate, rate, width, MPLLB selection, data enable, cursor/equalization settings, clock ready, detect RX request, invert, LPD, DC coupling, FIFO, MPHY mode, reset, TX acknowledgements, RX request/data/pstate/rate/width, CDR/alignment/disable controls, RX equalization override, ASIC input views, CDR/VCO ASIC values, RX/TX override extensions, and OCLA selection.

Lines 7996-8182 define lane1 TX power and test controls. Per-state TX power-control registers `P0`, `P0S`, `P1`, and `P2` expose main/pre/post cursor, enable, rate, width, MPLLB, VREG bypass, MPHY mode, DC coupling, TX term, and reserved fields. The following TX power-up timing registers expose timing counters, stable intervals, DCC DAC CR-bank access, DAC control/range/select/ack/address, TX clock alignment, and LBERT controls.

Lines 8183-8417 define lane1 RX power, calibration, and LBERT/status fields. RX power states `P0`, `P0S`, `P1`, and `P2` include RX request, data enable, pstate, rate, width, RX reference load, VCO load, CDR tracking, SSC, alignment, clock shift, disable, and reserved fields. VCO calibration registers expose calibration enable/reset/range/mode, update, VCO/reference load values, tracking, timing, and status. The range also includes XAUI comma mask and RX LBERT control/error fields.

Lines 8423-8896 define lane1 RX CDR, DPLL, adaptation, and statistic controls. These cover CDR SSC/rate/track controls, frequency values and bounds, adaptation configuration registers, reset sequencing, ATT/VGA/CTLE/DFE status, slicer and VDAC offsets, DAC selector fields, CR-bank access, statistic match controls, sample/counter registers, calibration compare clock, and statistic stop.

Lines 8897-9427 define lane1 MPHY and digital analog bridge fields. This includes MPHY RX PWM/termination/stable counters, digital analog TX override/status/equalization/DCC fields, analog RX control/power/VCO/calibration/DAC/AFE/scope/slicer/IQ/status/termination/MPHY/signal-detect controls, and analog TX measurement/power/ATB/DCC/term/misc/reserved fields.

Lines 9428-9555 define lane1 raw analog RX fields. These include RX clock, CDR/deserializer, slicer, power, squelch, calibration, ATB/regref/measurement/force, and reserved fields.

Lines 9556-9693 begin lane2 ASIC override definitions. Complete groups are present for lane override and TX override registers through `DPCSSYS_CR0_LANE2_DIG_ASIC_TX_OVRD_OUT`. The final visible group, `DPCSSYS_CR0_LANE2_DIG_ASIC_RX_OVRD_IN_0`, is incomplete because its remaining masks continue after this range.

## Dependencies

- The sibling DPCS 4.2.3 offset header is needed to map these field macros to concrete register addresses.
- AMD DRM register access helpers elsewhere in the driver are needed to apply masks and shifts safely to hardware registers.
- The enclosing file prologue, include guard, address-block comments, and later `#endif` are outside this chunk.
- Field semantics depend on AMD's DPCS 4.2.3 hardware specification. Names expose useful hints such as `REQ`, `PSTATE`, `RATE`, `WIDTH`, `MPLL`, `CDR`, `DPLL`, `VCO`, `DFE`, `CTLE`, `LBERT`, `ATB`, and `DCC`, but valid values, units, sequencing rules, and side effects are not defined here.
- Related generated headers for other DPCS revisions, such as `dpcs_4_2_0_sh_mask.h` and `dpcs_4_2_2_sh_mask.h`, contain similar symbols but are separate ASIC/IP contracts and should not be treated as interchangeable.

## Risks And Edge Cases

- Boundary risk: line 7281 starts after `DPCSSYS_CR0_LANE0_DIG_ANA_TX_TERM_CODE_OVRD_OUT__TX_TERM_CODE__SHIFT` on line 7280. A chunk-only parser will see that first register group as incomplete.
- Boundary risk: line 9693 stops at `DPCSSYS_CR0_LANE2_DIG_ASIC_RX_OVRD_IN_0__PSTATE_MASK`; the remaining masks for pstate override, rate, width, and reserved bits continue after this chunk.
- Generated-header drift risk: masks and shifts compile as constants even if wrong. Any mismatch with the offset header, generated register database, or hardware spec can cause silent hardware misprogramming.
- Reserved-bit risk: many `RESERVED_*` fields are exposed. Callers should generally preserve or avoid reserved bits unless a hardware sequence explicitly requires writing them.
- Lane-copy risk: lane0, lane1, and lane2 field names are highly repetitive. Downstream copy/paste errors can select the right field shape for the wrong lane.
- Override/state risk: many pairs follow a value plus `*_OVRD_EN` pattern. Setting a value without the corresponding override enable, or leaving override enables asserted after calibration, can change hardware behavior in ways not visible from this header.
- Width/sign risk: masks use `L` integer suffixes and are mostly 16-bit in this chunk. Consumers should still use the driver's established register types and helpers rather than assuming plain signed `int` behavior.

## Unresolved Cross-Chunk References

- Previous chunk context is needed for the full `DPCSSYS_CR0_LANE0_DIG_ANA_TX_TERM_CODE_OVRD_OUT` group, including the missing `TX_TERM_CODE__SHIFT` line and the preceding lane0 analog TX override output definitions.
- Next chunk context is needed to complete `DPCSSYS_CR0_LANE2_DIG_ASIC_RX_OVRD_IN_0` and to describe the rest of lane2 RX override, ASIC, power, analog, and status fields.
- Whole-file context is needed to confirm the file-level address-block sequence, include guard, and final header closure.
- Integration context is outside this chunk: actual read/write users, field access macros, and hardware sequencing live elsewhere in AMD DRM driver code and cannot be inferred from these definitions alone.


### chunk_bc709a34117e_0005 lines 9694-12102

# Chunk Research: chunk_bc709a34117e_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 9694-12102

## Scope

This chunk is part of AMDGPU's generated DPCS 4.2.3 shift/mask header. It contains preprocessor constants for register bit positions and bit masks, not executable C. The visible range starts in the middle of the `DPCSSYS_CR0_LANE2_DIG_ASIC_RX_OVRD_IN_0` register definition and ends in the middle of `DPCSSYS_CR0_LANE3_DIG_RX_STAT_STAT_CTL1`.

Within the requested line range there are 2,173 visible `#define` entries: 1,161 `__SHIFT` constants and 1,012 `_MASK` constants. They cover 237 visible register groups, mostly `DPCSSYS_CR0_LANE2_*` definitions, followed by the beginning of `DPCSSYS_CR0_LANE3_*`.

## APIs And Data Defined

The chunk exports C preprocessor macros consumed by AMDGPU register access code. There are no functions, structs, enums, or runtime objects in this range.

The macro naming pattern is:

- `DPCSSYS_CR0_LANE{2,3}_<REGISTER>__<FIELD>__SHIFT` for the low bit position of a field.
- `DPCSSYS_CR0_LANE{2,3}_<REGISTER>__<FIELD>_MASK` for the corresponding field mask.

Major visible register families include:

- Lane 2 ASIC digital override and interface fields: `DIG_ASIC_RX_OVRD_*`, `DIG_ASIC_TX_OVRD_*`, `DIG_ASIC_LANE_ASIC_IN`, `DIG_ASIC_TX_ASIC_IN_*`, `DIG_ASIC_RX_ASIC_IN_*`, and status/output definitions.
- Lane 2 TX power/control fields: `DIG_TX_PWRCTL_TX_PSTATE_P0`, `P0S`, `P1`, `P2`, TX power-up timing registers, DCC CR bank and DAC control registers, TX clock alignment, and TX LBERT control.
- Lane 2 RX power/control and calibration fields: RX pstate registers, RX power-up timing, VCO calibration control/status, CDR control/status, DPLL frequency bounds, and RX LBERT fields.
- Lane 2 RX adaptation/statistics fields: `DIG_RX_ADPTCTL_ADPT_CFG_0..9`, reset/adaptation status registers, slicer and DFE DAC fields, CR bank address/data, RX statistic load/match/control/count registers, and statistic stop/calibration clock controls.
- Lane 2 analog-facing override and analog register fields: TX/RX override outputs, term-code overrides, TX/RX DAC selection, AFE/CTLE/scope/slicer/phase-adjust controls, analog status, MPHY and signal-detect overrides, TX DCC DAC outputs, and `ANA_TX_*` / `ANA_RX_*` controls.
- Start of lane 3 definitions: lane override input, TX override input/output, RX override output, ASIC lane/TX/RX interface fields, TX pstate and timing controls, DCC controls, TX clock align/LBERT, and initial RX statistic registers.

All constants in this range are literal integer masks or shifts, typically using `0x...L` mask literals and small hexadecimal shift values.

## Control Flow

There is no control flow in this chunk. Runtime behavior appears only when other driver code includes this header and combines these macros with register read/modify/write helpers.

The implicit usage pattern is:

1. A caller selects a DPCS register address from the matching offset header, such as `dpcs_4_2_3_offset.h`.
2. The caller uses the `__SHIFT` and `_MASK` macros from this header to encode a field value before writing, or to extract a field after reading.
3. For override registers, paired value and `*_OVRD_EN` bits decide whether hardware uses software-forced values.
4. For status/statistic registers, the masks identify hardware-reported state such as ACK bits, adaptation status, calibration state, counters, match patterns, and valid/loss flags.

Because this chunk defines only bit metadata, all actual sequencing, polling, side effects, locking, MMIO access, and error handling are outside the requested range.

## State And Data Effects

The chunk does not allocate storage or mutate state. Its constants describe fields that other code can use to affect hardware state.

Important state surfaces represented by the visible fields include:

- Lane power state and data path controls: reset, request/ack, data enable, low-power disable, rate, width, pstate, MPLL selection, detect-RX request, disable, inversion, loopback, and async data bits.
- TX analog/power state controls: reference generator, VCM hold, clocks, word clock, reset, serializer, data enable, RX-detect allowance, voltage boost allowance, DCC compensation calibration, power-up timing, and DCC DAC request/update/ack fields.
- RX analog/power/calibration controls: RX pstate controls, VCO load/status, calibration request/timing/status, CDR tracking/SSC/alignment controls, DPLL frequency and bounds, and adaptation enable/reset/status fields.
- Equalization/adaptation state: AFE gain, CTLE boost, ATT/VGA/DFE tap statuses and overrides, slicer controls, DFE data/error offsets, CTLE/AFE/scope controls, IQ phase controls, and analog signal-change enables.
- Diagnostics/statistics state: LBERT mode/error controls, RX statistic sample/match/control/count fields, statistic counter enables, pause/clock/valid controls, and pattern mask/match fields.

The macros themselves are compile-time state only, but an incorrect value directly changes how runtime code interprets or modifies hardware register bits.

## Dependencies

- This header is protected by `_dpcs_4_2_3_SH_MASK_HEADER` and is part of `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/`.
- It depends structurally on the paired address/offset header for the same IP version, especially `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h`, which defines `ixDPCSSYS_CR0_LANE2_*` and `ixDPCSSYS_CR0_LANE3_*` register addresses corresponding to these masks.
- It follows the AMD ASIC register header convention also visible in sibling generated headers such as `dpcs_3_1_4_sh_mask.h`, `dpcs_4_2_0_sh_mask.h`, and `dpcs_4_2_2_sh_mask.h`.
- Consumers are expected to be AMDGPU display/link code that includes generated register headers and uses common register macros or helpers to shift, mask, set, and read bitfields.
- Field semantics depend on hardware documentation or the register generator source; this chunk alone exposes names and bit layouts, not protocol timing requirements.

## Risks And Invariants

- The chunk boundaries are not semantic boundaries. Line 9694 starts after the first half of `DPCSSYS_CR0_LANE2_DIG_ASIC_RX_OVRD_IN_0`, and line 12102 stops before the remaining masks for `DPCSSYS_CR0_LANE3_DIG_RX_STAT_STAT_CTL1`.
- Shift/mask pairs must remain consistent. For example, a field's `_MASK` must align with its `__SHIFT` and declared bit width; there is no local compile-time validation in this header.
- Register address alignment is external. A correct mask used with the wrong `ix...` register from the paired offset header can silently write unrelated hardware bits.
- Many registers expose override enable bits. Accidentally setting a value bit without its `*_OVRD_EN` companion may have no effect; setting an override enable with a wrong value can force PHY behavior and destabilize link bring-up, training, power transitions, or diagnostics.
- Reserved field masks are present throughout the range. Runtime code should avoid writing non-reset values into reserved fields unless the hardware sequence explicitly requires it.
- The lane 2 and lane 3 blocks are near-duplicate generated layouts. Manual edits can easily introduce lane skew where one lane's field definition differs from its siblings.
- Some mask literal widths in this file use compact 16-bit-looking forms such as `0xFC00L`. Sibling generated files sometimes use wider zero-padded forms. Formatting-only rewrites must not change numeric values or suffixes.

## Unresolved Cross-Chunk References

- The beginning of `DPCSSYS_CR0_LANE2_DIG_ASIC_RX_OVRD_IN_0` is before this chunk; the first visible lines are only its later masks.
- The rest of `DPCSSYS_CR0_LANE3_DIG_RX_STAT_STAT_CTL1` continues after line 12102, including masks for fields whose shifts are visible in this chunk.
- Earlier chunks define lane 0, lane 1, and earlier lane 2 register groups; later chunks continue lane 3 and likely subsequent DPCS blocks.
- The paired offset constants and any base-address mapping are outside this chunk.
- The actual driver call sites that include this header, choose registers, perform MMIO access, and enforce ordering/polling are outside this chunk.
- The generator or hardware source database that produced these shift/mask macros is not visible in this range, so semantic validation of each bit position requires cross-checking generated sources or hardware specifications.


### chunk_1766d319056b_0006 lines 12103-14535

# Chunk Research: chunk_1766d319056b_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 12103-14535

## Scope

This chunk is a generated AMD DPCS 4.2.3 shift/mask header slice. It contains preprocessor constants for 16-bit hardware register fields, not executable C. The visible API is the macro namespace for DPCS CR0 lane/common registers, where each register field is represented by a `__SHIFT` macro and usually a matching `_MASK` macro.

The range starts in the middle of `DPCSSYS_CR0_LANE3_DIG_RX_STAT_STAT_CTL1`, with only the later mask definitions visible after its shifts and first mask from the previous chunk. It ends in the first field of `DPCSSYS_CR0_RAWLANE1_DIG_IRQ_CTL_RESET_RTN_REQ`; that register's remaining field and mask macros continue after this chunk.

## APIs And Data Defined

- Defines 2,147 macros in this line range: 1,108 `__SHIFT` macros and 1,039 `_MASK` macros.
- Defines field constants for the tail of the lane3 RX statistic block: sample count, seven statistic counters, calibration/comparator clock control, pattern match controls, statistic control 2, and statistic stop.
- Defines lane3 digital/analog TX constants for override outputs, termination code override, termination clock override, equalization override slices, analog status, DCC DAC override, TX power/measurement override, alternate bus/test bus fields, DCC control, term-code control, override clock, TX misc, and reserved TX registers.
- Defines RAW common (`RAWCMN`) constants for common reset/control, MPLLA/MPLLB override inputs, PLL bandwidth and SSC controls, lane FSM extension data, common control 1, MPLL state timing, TX calibration code, SRAM init status, OCLA, supplemental analog override, raw/firmware ID fields, always-on RTUNE tables, SRAM block-load control, power-gate override in/out, supplemental override, VREF status, reset handshake override/status, reference-range override, and miscellaneous common timing.
- Defines the full visible RAWLANE0 PCS transfer interface blocks: TX/RX override inputs and outputs, PCS input/output mirrors, RX adaptation ack/FOM, TX pre/main/post direction feedback, lane number, reserved registers, ATE override inputs, RX EQ override/delta IQ controls, TX/RX termination controls, RX phase-2 calibration, and additional ATE/master-MPLL loop/extended override fields.
- Defines RAWLANE0 FSM constants for FSM jump override, memory address/status monitors, fast calibration/adaptation one-bit controls, common calibration status, continuous calibration/adaptation controls, fast flags, CR register/memory locks, TX DCC flags/status, OCLA, TX EQ update flag, common RCAL status, and RX IQ phase offset.
- Defines RAWLANE0 IRQ constants for reset/request/rate/pstate/adaptation/phase-2-calibration/lane-mode/loopback/DCC/TX events, corresponding clear registers, and IRQ mask registers.
- Defines RAWLANE0 PMA and lane TX/RX control constants for lane/supplemental/PMA override in/out fields, TX/RX PMA inputs, lane RTUNE, MPHY override in/out, RX adaptation override output, TX FSM/clock/DCC continuous status, TX and UPCS OCLA, RX FSM/loss-of-signal/data-enable/adaptation/offcan status, and RX UPCS OCLA.
- Starts a second lane instance for RAWLANE1. The RAWLANE1 PCS and FSM blocks visible here mirror RAWLANE0 through `RAWLANE1_DIG_FSM_RX_IQ_PHASE_OFFSET`, then start `RAWLANE1_DIG_IRQ_CTL_RESET_RTN_REQ`.

## Control Flow

There is no local control flow. The file contributes constants that are consumed by AMDGPU display/PHY register access code through the preprocessor.

The implicit runtime flow is hardware programming outside this chunk:

- Driver code selects the DPCS 4.2.3 register map for the ASIC and uses companion address headers to locate CR0 DPCS registers.
- Register access helpers combine these shift/mask macros with field values to read, update, or decode MMIO register bits.
- Link PHY setup and diagnostics use lane3 TX/RX statistic, analog override, equalization, DCC, and status fields to tune or inspect the PHY.
- Common PHY control paths use RAWCMN PLL, reset, SRAM, RTUNE, VREF, power-gate, reference, and supplemental override fields to initialize and manage shared CR0 resources.
- Per-lane control paths use RAWLANE0/RAWLANE1 PCS, FSM, IRQ, PMA, TX_CTL, and RX_CTL fields to sequence resets, requests, rates, p-states, adaptation/calibration, loopback/test, and interrupt handling.

## State And Data Effects

- This chunk declares no storage and directly mutates no C state.
- The macros indirectly affect hardware state wherever used for MMIO writes. Incorrect field constants would silently target wrong bits in PHY control/status registers.
- Many registers are paired value/enable override patterns, such as `*_OVRD_VAL` with `*_OVRD_EN`, or ATE override value/enable pairs. Callers must update both sides coherently.
- Several fields expose handshake/status semantics: `ACK`, `REQ`, `RESET`, `DONE`, `INIT`, `CMNCAL_*`, `VREF_CAL_DONE`, `SRAM_INIT_DONE`, `PWR_STABLE`, `RES_REQ`, and `RES_ACK`.
- IRQ registers are split into event status, clear, and mask forms. Mask constants with similar names but different suffixes are not interchangeable.
- The RAWLANE0 and RAWLANE1 PCS/FSM field layouts are structurally duplicated in this slice. Instance prefixes remain part of the API because they select different hardware lanes.
- Most masks are 16-bit values with `L` suffixes. Some `DATA` fields expose only shifts without visible masks in this chunk, likely because the generator omitted masks for single/raw data fields or because the paired mask is outside the current line range.

## Dependencies

- Depends on companion DPCS register offset/address headers that define the actual MMIO addresses for the register names shown in comments and macro prefixes.
- Depends on AMDGPU/DC register access helpers that expect generated `_MASK` and `__SHIFT` naming conventions.
- Depends on the hardware register database that generated this file; this header does not encode access type, reset values, legal enumerations, timing requirements, or side-effect behavior.
- Depends on cross-file/link-training logic for legal values of rate, width, pstate, MPLL state, EQ gain/tap settings, CTLE boost/pole, DCC DAC codes, termination controls, VCO/reference load values, RTUNE values, IRQ mask policy, and ATE/test modes.
- The lane3-specific analog and statistic blocks depend on neighboring chunks for the complete lane3 register set.

## Risks And Invariants

- This is hardware ABI data. Manual edits are risky because a typo can compile cleanly but corrupt PHY initialization, calibration, link training, interrupt handling, or diagnostic readback.
- Every complete generated field should retain a consistent shift/mask pair. The start and end boundaries of this chunk intentionally break that invariant for registers split across chunks.
- Reserved fields are explicitly masked in many registers. Consumers should avoid writing nonzero reserved bits unless the hardware specification requires a preserved read-modify-write value.
- Override value and enable fields must be programmed together. Setting an override value without its enable bit, or leaving an enable bit asserted unexpectedly, can force stale test/calibration state.
- Repeated RAWLANE0 and RAWLANE1 definitions should remain synchronized unless the source hardware database intentionally diverges them. Copy/paste fixes across lane instances are especially error-prone.
- IRQ event, clear, and mask fields have highly similar names. Using an IRQ clear mask where a status or mask bit is expected can miss events or clear them at the wrong time.
- PLL, power-gating, reset, SRAM, VREF, RTUNE, and calibration fields are sequencing-sensitive. The macros alone do not describe required delays, polling loops, or safe ordering.

## Unresolved Cross-Chunk References

- Lines before 12103 contain the beginning of `DPCSSYS_CR0_LANE3_DIG_RX_STAT_STAT_CTL1`, including its shift definitions and `STAT_CNT_0_EN_MASK`.
- Lines after 14535 contain the rest of `DPCSSYS_CR0_RAWLANE1_DIG_IRQ_CTL_RESET_RTN_REQ` and the remaining RAWLANE1 IRQ/PMA/TX/RX blocks.
- Earlier chunks likely contain lane0-lane2 equivalents and the beginning of the lane3 RX statistic block; later chunks likely continue RAWLANE1 and additional lane/common instances.
- Companion register offset headers and driver call sites are outside this chunk, so exact MMIO addresses, programming sequences, and call paths remain unresolved.
- Legal values and side effects for PHY controls such as MPLL rate/SSC, TX/RX equalization, DCC DAC, power-gating, RTUNE, ATE, loopback, interrupt clear behavior, and calibration status must be resolved from hardware documentation or higher-level AMDGPU link/PHY code.


### chunk_cd1f61e15ba2_0007 lines 14536-16961

# Chunk Research: chunk_cd1f61e15ba2_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`  
Line range: 14536-16961

## Scope

This chunk is a middle slice of the generated DPCS 4.2.3 shift/mask header for AMD GPU display/PHY register fields. It is data-only C preprocessor content: no functions, structs, enums, executable statements, or include-guard boundaries are visible in this range.

The requested range starts inside the `DPCSSYS_CR0_RAWLANE1_DIG_IRQ_CTL_RESET_RTN_REQ` register-field block: the register comment and `__SHIFT` definitions are immediately before this chunk, while the visible first lines contain only that block's mask definitions. The range then covers most of RAWLANE1's remaining digital IRQ/PMA/TX/RX/PCS transfer masks, all of the visible RAWLANE2 PCS/FSM/IRQ/PMA/TX/RX/PCS transfer masks, and the first part of RAWLANE3 PCS/FSM/IRQ/PMA transfer masks. It ends on the comment for `DPCSSYS_CR0_RAWLANE3_DIG_PMA_XF_LANE_RTUNE_CTL`; that register's actual `#define` lines are outside the requested chunk.

Within the exact line range there are 2,140 `#define` directives: 1,069 visible `__SHIFT` macros and 1,071 visible `_MASK` macros. The two-extra mask count is explained by the chunk starting after the shift lines for `RAWLANE1_DIG_IRQ_CTL_RESET_RTN_REQ`. There are 286 visible register-comment headings and 541 visible definitions for `RESERVED_*` fields.

## APIs And Data Defined

The exported API surface is a generated set of preprocessor constants named:

- `DPCSSYS_CR0_RAWLANE<n>_<block>_<register>__<field>__SHIFT`
- `DPCSSYS_CR0_RAWLANE<n>_<block>_<register>__<field>_MASK`

These constants define bit positions and masks for 16-bit DPCS register fields. Most single-bit status, IRQ, clear, acknowledge, and override-enable fields use shift values from `0x0` upward with masks such as `0x0001L`, `0x0002L`, and so on. Wider fields appear for status words, memory address monitors, FSM state monitors, training parameters, PWM/TERM controls, adaptation figure-of-merit, and reserved ranges.

Major visible register families:

- RAWLANE1 IRQ control: RX/TX reset and request IRQ state, RX rate/pstate/adaptation IRQs, clear registers, `IRQ_MASK`/`IRQ_MASK_2`, lane transceiver-mode IRQ, phase-2 calibration IRQs, serial loopback IRQ, and `DCC_ONDMD` IRQ.
- RAWLANE1 PMA transfer and override: MPLL lane/supervisor state overrides, TX/RX request and reset overrides, beacon/async/data-enable controls, PMA acknowledge inputs, retune request/acknowledge, MPHY PWM/termination overrides, and RX adaptation override.
- RAWLANE1 TX/RX control and PCS transfer tail: TX FSM/clock/DCC status and OCLA controls, RX FSM/LOS/data-enable/continuous-calibration status, ATE override inputs, master MPLL loopback, and PCS TX/RX override fragments.
- RAWLANE2 PCS transfer: TX override inputs and PCS inputs/outputs; RX override inputs, PCS inputs, PCS outputs, adaptation acknowledge/FOM, TX pre/main/post direction fields, lane number, reserved scratch fields, ATE overrides, RX equalization delta/IQ overrides, TX/RX termination control, and RX phase-2 calibration fields.
- RAWLANE2 FSM: override control, memory address/status monitors, fast-state timing/control registers for RX startup/adaptation/AFE/DFE/bypass/reference-level/IQ calibration, supervisor/TX common-mode/TX RX-detect/RX power-up/VCO wait/VCO calibration, common-calibration MPLL status, continuous calibration/adaptation/data/phase/AFE controls, fast flags, CR lock, TX DCC flags/status, OCLA, TX EQ update flag, common-calibration RCAL status, and RX IQ phase offset.
- RAWLANE2 IRQ, PMA, TX/RX control, and PCS transfer tail: same repeated functional shape as RAWLANE1, but with `RAWLANE2` prefixes.
- RAWLANE3 PCS and FSM: the same PCS transfer and FSM families visible for RAWLANE2, with `RAWLANE3` prefixes.
- RAWLANE3 IRQ and PMA prefix: IRQ control through TX/RX clear registers, lane/supervisor PMA overrides, TX/RX PMA handshakes, and the heading for PMA lane retune control.

## Control Flow

There is no runtime control flow in this chunk. Control-flow relevance is indirect through compile-time macro expansion in DPCS register access code.

The typical consuming flow is:

1. Driver code includes this `*_sh_mask.h` header together with the matching DPCS offset/address header.
2. Register helper macros paste a symbolic register and field name into these `__SHIFT` and `_MASK` constants.
3. MMIO read/modify/write helpers use the mask and shift to extract or update hardware bitfields.
4. Hardware state machines, interrupt handlers, calibration routines, or diagnostic paths observe the resulting DPCS register values.

The visible macro families imply several hardware control flows: IRQ pending bits are read, matching `_CLR` bits are written to clear latched events, `IRQ_MASK` fields gate event propagation, FSM fast-control fields alter calibration or startup timing, override-value/override-enable pairs force PMA/PCS/TX/RX handshake signals, and acknowledge/status fields are polled by higher-level driver logic.

## State And Data Effects

The chunk itself has no mutable program state and performs no reads or writes. Its constants describe mutable hardware state managed elsewhere.

State represented by visible fields includes:

- IRQ state for RX reset/request/rate/pstate/adaptation, TX reset/request, lane transceiver mode, RX phase-2 calibration, lane RX-to-TX serial loopback, and DCC on-demand events.
- IRQ clear and mask state, including a broad `IRQ_MASK` field covering RX-related and lane-status events plus `IRQ_MASK_2` for TX reset/request events.
- PMA/PCS handshake state: request, reset, acknowledge, data-enable, async, beacon, MPLL enable/state, supervisor state, retune, PWM, termination, and loopback signals.
- RX adaptation and equalization state: adaptation requests/disable events, FOM/status fields, TX pre/main/post direction fields, RX EQ delta/IQ override fields, RX IQ phase offset, and phase-2 calibration controls.
- FSM diagnostic/control state: memory address monitor, current FSM state, calibration/startup fast-path controls, continuous calibration controls, fast flags, CR lock status, TX DCC flags/status, and TX EQ update flags.
- TX/RX lane control status: TX FSM power/request/reset/data-ack state, TX clock/DCC continuous status, RX FSM power/request/reset/data-ack state, LOS mask, data-enable override, and off-cancellation/adaptation continuous status.

Reserved masks are explicitly part of the generated API. Consumers must avoid treating reserved fields as usable controls even though their bit positions and masks are published here.

## Dependencies

- This file depends on the DPCS 4.2.3 generated register database: field names, shifts, masks, and reserved regions are generated hardware contracts rather than hand-authored driver behavior.
- Consumers need the matching DPCS register offset/address header for `DPCSSYS_CR0_RAWLANE*` registers; this chunk only provides per-field bit positions and masks.
- Register access depends on AMDGPU/DRM MMIO helper macros that combine register offsets with these `__SHIFT`/`_MASK` constants for read/modify/write operations.
- Naming symmetry across RAWLANE1, RAWLANE2, and RAWLANE3 is a dependency for token-pasting register tables. A consumer can commonly parameterize only the lane number or register prefix and expect the same field suffixes to exist.
- The meaning of acronyms and signal timing, such as PMA, PCS, MPLL, OCLA, ATE, DCC, RCAL, IQ, FOM, LOS, and RX/TX calibration phases, depends on external hardware documentation or neighboring driver code.

## Risks And Invariants

- Numeric fidelity is the central invariant. A wrong shift or mask can silently read the wrong status bit, clear the wrong IRQ, or force the wrong PHY/PCS override signal.
- Shift and mask pairs must remain aligned. In this chunk, all complete visible field groups follow the normal generated pattern of first listing shifts and then masks, but the range boundaries create incomplete groups at both ends.
- Reserved masks must remain reserved. Accidentally using `RESERVED_*` fields in driver logic can program undocumented hardware bits.
- IRQ state, clear, and mask registers have similar names but different semantics. Confusing `*_IRQ`, `*_IRQ_CLR`, and `*_IRQ_MSK` fields would compile but could cause lost interrupts, stuck interrupt storms, or unhandled reset/adaptation events.
- Override registers use value/enable field pairs. Setting an override value without the matching enable, or enabling an override with stale value bits, can create misleading PHY/PCS state.
- RAWLANE blocks are highly repetitive. Copy/paste or generator errors can be hard to detect because RAWLANE1, RAWLANE2, and RAWLANE3 names differ mainly by lane number while masks are often identical.
- Many registers are 16-bit shaped with masks ending in `L`; downstream code must not assume 32-bit-wide field coverage just because C integer constants are used.

## Unresolved Cross-Chunk References

- Lines before 14536 contain the heading and shift definitions for `DPCSSYS_CR0_RAWLANE1_DIG_IRQ_CTL_RESET_RTN_REQ`; only its mask definitions are visible in this chunk.
- Lines before this chunk also contain the earlier RAWLANE1 PCS/FSM definitions that lead into the visible IRQ/PMA/TX/RX/PCS tail.
- Lines after 16961 contain the actual `DPCSSYS_CR0_RAWLANE3_DIG_PMA_XF_LANE_RTUNE_CTL` shift and mask definitions, followed by the rest of RAWLANE3 PMA/TX/RX/PCS definitions and later file content.
- The matching offset header and actual MMIO call sites are outside this chunk, so absolute register addresses and concrete call paths cannot be verified here.
- The hardware source database or generator that produced the field map is not visible, so this chunk cannot independently prove why particular fields are reserved, why masks are identical across lanes, or which consumers rely on each field.


### chunk_0ed2d18417bd_0008 lines 16962-19459

# Chunk Research: chunk_0ed2d18417bd_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`  
Line range: 16962-19459

## Scope and Shape

This chunk is a generated AMD DPCS ASIC register bitfield mask header slice. It contains only C preprocessor constants, not executable functions, types, storage, or inline helper logic. The exported API is the macro namespace itself: each visible hardware register field is represented by `__SHIFT` and, when generated for that field, `_MASK` constants.

The slice contains 2,100 `#define` lines across 399 visible register-name groups. It covers the tail of the `DPCSSYS_CR0_RAWLANE3` digital PMA/PCS lane definitions, then a large repeated `DPCSSYS_CR0_RAWAONLANE{0,1,2,3}` always-on analog lane schema, and finally the beginning of `DPCSSYS_CR0_RAWAONLANEX` generic-lane schema. Macro values are mostly 16-bit register field masks using `...L` hex constants, with bit positions encoded as small hex shift constants.

## API Surface

The core macro contract is:

- `DPCSSYS_CR0_<register>__<field>__SHIFT`: bit offset for a named field inside a 16-bit DPCS register.
- `DPCSSYS_CR0_<register>__<field>_MASK`: field mask for extracting or composing that field.
- Register group comments of the form `//DPCSSYS_CR0_<register>` act as generated anchors but are not consumed by the C preprocessor.

The first visible family, lines 16962-17227, exports `RAWLANE3` PMA/PCS/CTL field masks:

- PMA retune handshake: `DIG_PMA_XF_LANE_RTUNE_CTL__LANE_RTUNE_REQ` and `DIG_PMA_XF_SUP_PMA_IN_1__RTUNE_ACK`.
- MPHY/PMA override controls: PWM word clock/data/clock, RX termination, PWM enable, PWM clock select, async enable, and IQ phase adjust override.
- TX control fields: TX FSM wait time, per-power-state RX-detect allowance, TX clock enable/select, async beacon wait, DCC continuous status, and OCLA/UPCS debug enable fields.
- RX control fields: RX CTL FSM enable, rate change in P1, loss-of-signal mask counters, data enable override counters, off-cancel/adapt continuous status, and RX UPCS OCLA fields.
- ATE/PCS transfer override fields: RX/TX rate, width, P-state, low-power detect, loopback, master MPLL selection/state/override, detect-RX request, voltage/current boost, TX beacon, async data, VCO/reference load override values, RX valid override, and TX data/async override.

The next complete repeated schema appears for `RAWAONLANE0` at lines 17228-17724, `RAWAONLANE1` at lines 17726-18222, `RAWAONLANE2` at lines 18224-18720, and `RAWAONLANE3` at lines 18722-19218. Each lane exports the same broad register set:

- AFE, DFE, phase, reference, IQ, and adaptation observation/configuration fields such as `AFE_ATT_IDAC_OFST`, `AFE_CTLE_IDAC_OFST`, `RX_ADPT_IQ`, `RX_ADAPT_FOM`, DFE phase/data/bypass/error offsets, `RX_PHSADJ_*`, and `RX_IQ_PHASE_ADJUST`.
- MPLL and power state status/control fields such as `MPLLA_COARSE_TUNE`, `MPLLB_COARSE_TUNE`, `INIT_PWRUP_DONE`, `LANE_CMNCAL_MPLL_STATUS`, `LANE_CMNCAL_RCAL_STATUS`, `MPLL_DISABLE`, and `MPLL_BG_CTL`.
- RX adaptation values and controls including ATT, VGA, CTLE, DFE taps 1-5, adaptation done, eight full-width `ADPT_CTL_*` registers, and two fast flag registers for calibration/adaptation shortcuts.
- RX/TX disable and signal detect controls: `TXRX_OVRD_IN`, `RX_LOS_MASK_CTL`, `RX_SIGDET_FILT_CTRL`, `RX_SIGDET_CAL`, signal detect HF/LF code registers, signal detect output override/input mirrors, and signal detect configuration counters.
- RX analog override outputs: SQ threshold/response/weakkeep/invert/enable, vrefgen enable, SQ out, termination ACDC/enable, and LF/HF signal detect enables.
- Calibration code outputs: IOFF, ICONST, VREFGEN, and RX DCC calibration code families for ICM/IDF/QCM/QDF banks 0 and 1.
- TX DCC bank access and control: `TX_DCC_BANK_ADDR`, `TX_DCC_BANK_DATA`, `TX_DCC_CONT`, and `TX_DCC_CONFIG`.
- Firmware-visible config fields: `FW_MM_CONFIG`, `FW_ADPT_CONFIG`, and `FW_CALIB_CONFIG`.
- Lane mode override/status fields: `LANE_XCVR_MODE_OVRD_IN` and `LANE_XCVR_MODE_IN`.

The final visible family begins `RAWAONLANEX` at line 19220 and proceeds through the start of `DIG_FAST_FLAGS_2` at line 19459. This generic-lane or lane-X schema mirrors the beginning of the per-lane always-on register set: AFE/DFE offsets, adaptation observations, coarse MPLL tuning, power-up done, RX adaptation fields, fast flags, DFE taps, slicer controls, common calibration status, adaptation control registers, MPLL disable, and the start of fast flag register 2.

## Control Flow

There is no runtime control flow in this chunk. Consumers create control flow elsewhere by choosing a register address, reading or writing the hardware register, and applying these macros for bit extraction or bit composition. The closest visible control-flow semantics are encoded as hardware state-machine and handshake fields:

- `LANE_RTUNE_REQ` and `RTUNE_ACK` represent a request/acknowledge hardware handshake for retuning lane 3.
- TX and RX FSM enable/status fields gate hardware state machines, not C execution.
- Continuous calibration/adaptation enable/status fields describe hardware loops such as TX DCC, RX DCC, RX adaptation, off-cancel, VPHUD/VREF, signal detect, and startup calibration.
- Override-enable fields typically pair with override-value fields, implying external driver code must set the value and enable bits coherently.

## State Model

The chunk models hardware register state at bitfield level. All state is external to this header and lives in DPCS/PHY hardware registers. Important state classes visible here include:

- Lane 3 PMA/PCS state: retune request/ack, RX/TX PCS override values, TX/RX FSM control bits, debug/OCLA enables, loopback, RX valid override, MPLL master override, and VCO/reference load override values.
- Per-lane always-on analog state for lanes 0-3: analog front-end offsets, DFE offsets and tap adaptation values, slicer controls, RX phase/IQ adjustment, adaptation completion, calibration status, signal detect thresholds/codes, vref and termination enables, RX/TX disable overrides, firmware calibration/config words, and lane transceiver mode.
- Generic-lane `RAWAONLANEX` state: a template-like version of the same analog/adaptation/control fields, but this chunk stops before completing the `FAST_FLAGS_2` masks and before showing any later `RAWAONLANEX` registers.

Most fields are 1-bit enables/status flags or compact numeric fields. Common mask widths include 1-bit flags (`0x0001L`, `0x0002L`, etc.), 2-4 bit mode or control values, 5-13 bit adaptation/calibration codes, and full 16-bit data/control words (`0xFFFFL`). Many `DATA__SHIFT` fields rely on a reserved-field mask rather than a generated explicit `DATA_MASK`, so consumers must not assume every shifted field in this header has a matching data mask in the same visible block.

## Dependencies and Integration

This chunk has no local includes or direct references to C symbols. Its real dependencies are naming and generation contracts shared with adjacent AMD DPCS register headers:

- Address/offset macros for these register names are expected elsewhere, typically in the matching `*_offset.h` or address header. This `*_sh_mask.h` chunk only supplies bit positions and masks.
- Driver code must pair these masks with AMD DRM register access helpers/macros outside this file. The chunk itself does not define read/write helpers.
- The macro names are ASIC-version-specific through the `dpcs_4_2_3` path and `DPCSSYS_CR0_` namespace. Consumers should not reuse these definitions for other DPCS revisions unless the address and bitfield layout match.
- The repeated lane schemas depend on exact textual lane suffixes: `RAWAONLANE0`, `RAWAONLANE1`, `RAWAONLANE2`, `RAWAONLANE3`, and `RAWAONLANEX`. Any code that constructs names mechanically must distinguish concrete lane instances from the generic `LANEX` form.

## Risks and Edge Cases

- Chunk-boundary incompleteness: line 16962 starts inside the `DPCSSYS_CR0_RAWLANE3_DIG_PMA_XF_LANE_RTUNE_CTL` group whose comment anchor is on line 16961, outside this chunk. Line 19459 ends inside `DPCSSYS_CR0_RAWAONLANEX_DIG_FAST_FLAGS_2`; the remaining masks for that register continue after this chunk.
- Generated macro consistency risk: this file is likely machine-generated, so manual edits would risk breaking strict register-spec alignment. The repeated lane blocks should remain byte-for-byte pattern-compatible except where hardware intentionally differs.
- Field-width assumptions: some `DATA__SHIFT` fields have no visible `DATA_MASK`, especially simple data registers such as firmware/config/DCC data-style registers. Callers need to use available masks or hardware documentation rather than deriving masks casually.
- Reserved bits are heavily represented. Driver writes must preserve or correctly program reserved fields according to the hardware programming guide; using `_MASK` constants blindly for whole-register writes could set reserved bits.
- Override pairs are easy to misuse. Many fields are named `*_OVRD_VAL` and `*_OVRD_EN`; setting one without the other may have no effect or may force unintended analog/PCS behavior.
- Debug/test controls are mixed with normal controls. ATE, OCLA, loopback, fast calibration flags, and firmware calibration/config fields can affect link bring-up and signal integrity if used outside intended sequences.

## Unresolved Cross-Chunk References

- Previous chunk: the `RAWLANE3_DIG_PMA_XF_LANE_RTUNE_CTL` comment anchor at line 16961 and earlier `RAWLANE3_DIG_PMA_XF_RX_PMA_IN` fields are immediately before this chunk. Any merged report should connect this slice to the preceding RAWLANE3 PMA transfer register sequence.
- Next chunk: `RAWAONLANEX_DIG_FAST_FLAGS_2` is incomplete at line 19459. The rest of its mask definitions, plus any following `RAWAONLANEX` always-on analog registers, must be resolved from the next chunk before treating the generic-lane schema as complete.
- Whole-file context: address definitions, include guards, generator provenance, and consumers of these macros are outside this chunk. The final per-file report should cross-reference the corresponding offset/address header and AMD DRM register access sites if available elsewhere in the repository research.


### chunk_0e978dbfbae7_0009 lines 19460-21880

# Chunk Research: chunk_0e978dbfbae7_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 19460-21880

## Scope

This chunk is generated AMD DPCS 4.2.3 register shift/mask metadata. It contains preprocessor `#define` constants and register-group comments only; there are no functions, structs, enums, local variables, conditionals, or executable statements.

The requested range starts in the middle of `DPCSSYS_CR0_RAWAONLANEX_DIG_FAST_FLAGS_2`, after the corresponding field shift definitions and the first mask, and ends in the middle of `DPCSSYS_CR0_LANEX_DIG_RX_CDR_STAT`, after two shift definitions but before the reserved shift and all masks. Within the range there are 2,169 `#define` lines, covering 253 define-derived register groups and 252 visible `//<register>` group comments.

## APIs And Data Defined

The API surface is the generated C preprocessor namespace. Each complete field normally has a pair of macros named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`, with 16-bit-oriented hexadecimal values using the `L` suffix. These constants are consumed by AMDGPU register helpers and register tables outside this chunk to pack, unpack, write, and poll hardware register fields.

Major visible register families:

- `DPCSSYS_CR0_RAWAONLANEX_DIG_*`: common always-on raw lane digital controls and status. The visible groups cover the tail of fast calibration flags, common-lane RCAL status, TX/RX disable overrides, RX loss-of-signal masking, signal-detect filtering and calibration, RX override outputs, VREF generator enable, calibration code readbacks, RX/TX DCC calibration codes and bank access, MPLL disable/background control, firmware MM/adaptation/calibration config, lane transceiver mode override/input, RX signal-detect config, and TX DCC config.
- `DPCSSYS_CR0_SUPX_DIG_*`: supervisor digital PLL, reference clock, override, ASIC input, power-control, RTUNE, and analog-override output fields. These include ID code halves, refclk override input, MPLLA/MPLLB divider and HDMI clock override/input, MPLLA/MPLLB override input sets, SSC peak and step-size fields, charge-pump/gear-shift overrides, global supervisor and prescaler overrides, level overrides, debug selection, MPLLA/MPLLB ASIC input mirrors, bandgap and CP ASIC inputs, MPLL power-control override/status/timer/calibration/DAC fields, spread-spectrum generator type, clock/reset power-up timing, RTUNE configuration/status/set values, and analog override output/status fields.
- `DPCSSYS_CR0_SUPX_ANA_*`: supervisor analog field definitions for prescaler, RTUNE, bandgap, switch power measurement, MPLLA/MPLLB miscellaneous controls, override, ATB, counter/control, and reserved analog registers.
- `DPCSSYS_CR0_LANEX_DIG_*`: per-lane digital ASIC override/input/output, TX/RX power, DCC, clock-align, LBERT, VCO calibration, RX alignment, and CDR fields. The visible groups include lane/TX/RX override inputs and ASIC input mirrors, equalizer overrides, OCLA, TX power states P0/P0S/P1/P2, TX power-up timers, TX DCC DAC controls, TX clock-align control, TX/RX LBERT control/error count, RX power states P0/P0S/P1/P2, RX power-up timers, RX VCO calibration controls/timers/status, XAUI comma mask, and RX CDR controls through the first two `RX_CDR_STAT` shift fields.

## Control Flow

There is no local runtime control flow. Inclusion of this header only exposes constants to C preprocessing.

The effective external flow is driven by AMDGPU display/PHY code that selects a DPCS register address from companion generated offset headers, combines a field value with these `__SHIFT` and `_MASK` constants, then reads or writes MMIO through register helper macros. For status fields, outside code supplies polling, timeout, locking, sequencing, and error handling; this chunk only names bit positions and masks.

## State And Data Effects

This chunk allocates no storage and mutates no software or hardware state by itself. The constants model hardware register state and indirectly affect hardware behavior when used by consumer code.

The visible fields describe several kinds of hardware state:

- Calibration and tuning state for RX signal detect, DCC, VREF, RTUNE, RCAL, MPLL, and RX VCO calibration.
- Override-enable/value pairs for clocks, PLLs, TX/RX disable, TX/RX analog controls, signal detect, lane mode, power controls, and ASIC-facing pins.
- Power sequencing state and timing constants for MPLL, bandgap/reference clocks, TX power-up, and RX power-up.
- Status/readback state for MPLL lock/calibration, RTUNE, analog outputs, RX/TX ASIC outputs, RX VCO FSM/done/frequency/counter state, LBERT error counts, and CDR gain status.
- Banked or indexed hardware access points, such as TX DCC bank address/data and TX DCC power-control bank controls.

Incorrect use of these constants can alter link bring-up, PLL lock, spread-spectrum behavior, DisplayPort/HDMI PHY timing, analog calibration, signal detect/loss-of-signal reporting, lane power sequencing, or BERT/CDR diagnostics.

## Dependencies

- The chunk depends on the larger generated header context and its include guard, license, and earlier definitions outside this range.
- These macros are meaningful only with matching DPCS 4.2.3 register address/base definitions in companion generated headers. This mask header slice does not define MMIO offsets.
- Consumer code depends on the exact generated naming contract that pairs `<REGISTER>__<FIELD>__SHIFT` with `<REGISTER>__<FIELD>_MASK`. Renaming, deleting, or normalizing these macros can break textual references in generated register lists or driver code.
- The visible `CR0` naming indicates one DPCS instance/lane-controller namespace; related chunks or files likely provide other instances or surrounding block metadata.
- Hardware semantic dependencies, such as whether a field is read-only, write-one-to-clear, self-clearing, latched, or timing-sensitive, are not encoded here and must be supplied by hardware documentation or the driver sequences that consume these constants.

## Risks And Invariants

- Bitfield integrity is the primary invariant. For each complete field, the mask must match the shift and field width. A one-bit error can corrupt adjacent analog or link-training controls during read/modify/write operations.
- The chunk starts mid-register at `DPCSSYS_CR0_RAWAONLANEX_DIG_FAST_FLAGS_2`; the shift definitions and `FAST_RX_CONT_CAL_ADAPT_MASK` are before line 19460. This range alone cannot validate that full register group.
- The chunk ends mid-register at `DPCSSYS_CR0_LANEX_DIG_RX_CDR_STAT`; line 21880 has only `FRUG_VALUE__SHIFT`. The reserved shift and all masks are after the requested range.
- Many fields use paired `*_OVRD_VAL` and `*_OVRD_EN` bits. Consumer code must coordinate value and enable bits atomically enough for the hardware sequence; this header cannot enforce that.
- Repeated MPLLA/MPLLB and TX/RX power-state blocks are highly similar but not interchangeable. Manual edits risk copying a field from the wrong PLL or lane direction.
- `RESERVED_*` fields are explicitly defined with masks in many groups. Register writes must preserve or intentionally handle reserved bits according to the hardware contract; the header does not distinguish safe writable fields from reserved fields beyond names.
- Status fields such as `*_DONE`, `*_LOCK`, `*_FSM_STATE`, `*_CORRECT`, `*_UP`, `*_ACK`, and error counters may be transient or latch-on-read/write-sensitive. Polling semantics are unresolved outside this slice.

## Unresolved Cross-Chunk References

- The preceding chunk is needed for the full `DPCSSYS_CR0_RAWAONLANEX_DIG_FAST_FLAGS_2` group, including its comment, all shifts, and the first mask.
- The following chunk is needed to complete `DPCSSYS_CR0_LANEX_DIG_RX_CDR_STAT` and to continue the RX DPLL frequency/bounds and adaptation-control groups that begin after line 21880.
- The file-level include guard, generation provenance, and any address-block comments before this range are outside the chunk.
- Matching register offset macros, base-index tables, and AMDGPU/DC helper macros are outside this line range, so this report cannot identify exact MMIO addresses or runtime call sites.
- Actual hardware programming sequences for PLL setup, spread-spectrum configuration, RTUNE, TX/RX power transitions, DCC calibration, VCO calibration, LBERT, and CDR tuning are in consumer driver code or hardware docs outside the requested source range.


### chunk_3aa9a5a2ae65_0010 lines 21881-24321

# Chunk Research: chunk_3aa9a5a2ae65_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 21881-24321

## Scope

This chunk is a contiguous slice of the generated DPCS 4.2.3 register shift/mask header. It contains only preprocessor definitions and register-section comments; there are no functions, types, variables, loops, branches, or executable statements.

The requested range covers 288 distinct register-name groups, with 1150 `__SHIFT` definitions and 1018 `_MASK` definitions. The first line is already inside `DPCSSYS_CR0_LANEX_DIG_RX_CDR_STAT`, and the last line is inside `DPCSSYS_CR1_SUP_DIG_SUP_OVRD_OUT`, so both boundary register groups are incomplete in this chunk.

## APIs And Data Contract

The exported API is a set of C preprocessor constants following the generated AMD register-field naming pattern:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset for a field in a DPCS register.
- `<REGISTER>__<FIELD>_MASK`: bit mask for the same field.

These constants are consumed with matching register-address macros from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h`. The concrete DCN 3.1.6 resource file includes both headers at `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c:80` and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c:81`.

Major register families in this chunk:

- `DPCSSYS_CR0_LANEX_DIG_RX_CDR_STAT` and `DPCSSYS_CR0_LANEX_DIG_RX_DPLL_*`: receive clock-data-recovery status, DPLL frequency value, and upper/lower frequency-bound controls.
- `DPCSSYS_CR0_LANEX_DIG_RX_ADPTCTL_*`: RX adaptation configuration, reset, ATT/VGA/CTLE/DFE tap status, slicer levels, DAC control selectors, and CR bank address/data access.
- `DPCSSYS_CR0_LANEX_DIG_RX_STAT_*`: RX statistic comparator/match controls, statistic counter controls, sample counts, and counter value fields.
- `DPCSSYS_CR0_LANEX_DIG_MPHY_*`: MPHY RX PWM and termination/clock-stability fields.
- `DPCSSYS_CR0_LANEX_DIG_ANA_*` and `DPCSSYS_CR0_LANEX_ANA_*`: digital-facing analog override outputs/status plus analog TX/RX controls for power, termination, equalization, DCC, VCO, calibration, slicer, ATB, and reserved fields.
- `DPCSSYS_CR0_RAWLANEX_DIG_PCS_XF_*`: raw-lane PCS cross-interface TX/RX override, PCS input/output, ATE, equalization, lane-number, adaptation, and termination-control fields.
- `DPCSSYS_CR0_RAWLANEX_DIG_FSM_*`: lane FSM override/status, fast calibration/adaptation timing, flags, lock, OCLA, DCC status, and IQ phase offset fields.
- `DPCSSYS_CR0_RAWLANEX_DIG_IRQ_CTL_*`: lane interrupt request, clear, and mask fields for RX/TX reset/request/rate/pstate/adaptation, lane mode, phase-2 calibration, loopback, and DCC demand events.
- `DPCSSYS_CR0_RAWLANEX_DIG_PMA_XF_*`: PMA cross-interface lane/supervisor/TX/RX/MPHY override and PMA input/output fields.
- `DPCSSYS_CR0_RAWLANEX_DIG_TX_CTL_*` and `DPCSSYS_CR0_RAWLANEX_DIG_RX_CTL_*`: TX/RX FSM, clock, data-enable override, LOS mask, continuous-status, and OCLA fields.
- `DPCSSYS_CR1_SUP_DIG_*`: CR1 supervisor ID, reference-clock override, MPLLA/MPLLB divided and HDMI clock override, MPLL A/B override programming, SSC peak/stepsize, fractional-N quotient/remainder/denominator, charge pump override, supervisor override input, prescaler override, and the beginning of supervisor override output.

## Control Flow

There is no local control flow. Compile-time users include this header so the preprocessor can substitute field shifts and masks into AMD display register-access helpers.

The implied runtime flow is external to this file:

1. Driver code selects a DPCS register address from `dpcs_4_2_3_offset.h`.
2. It uses this header's `__SHIFT` and `_MASK` constants to pack, update, or decode register fields.
3. Hardware state changes through memory-mapped or indirect DPCS register reads/writes performed by display-driver code, not by this header.

## State And Semantics

This chunk describes hardware register layout, not program-owned state.

Important state surfaces visible here include RX CDR/DPLL state, RX adaptation algorithm parameters and completion/status bits, analog TX/RX override and calibration state, raw-lane PCS/PMA handoff fields, lane FSM fast-path calibration timing, IRQ latch/clear/mask state, TX/RX control status, and CR1 supervisor/MPLL clocking state.

Most groups are 16-bit-style register layouts with masks ending in `L`, including many `RESERVED_*` fields. Single-bit enables and acknowledgements are mixed with multi-bit packed fields such as DFE tap codes, CTLE/VGA/ATT control values, MPLL multipliers, SSC peak/stepsize fragments, fractional-N fields, and IRQ mask bits. Some fields are readback/status-oriented by name (`*_STATUS`, `*_OUT`, `*_ACK`, `*_DONE`, `*_STATE`, `*_CURRENT`), while others are write/control-oriented (`*_OVRD_IN`, `*_OVRD_OUT`, `*_EN`, `*_CLR`, `*_REQ`), but read/write direction and latching behavior are not encoded in the macros themselves.

## Dependencies

Visible dependencies and consumers:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h` supplies matching `ixDPCSSYS_*` register addresses, for example `ixDPCSSYS_CR0_LANEX_DIG_RX_DPLL_FREQ`, `ixDPCSSYS_CR0_RAWLANEX_DIG_IRQ_CTL_IRQ_MASK`, and `ixDPCSSYS_CR1_SUP_DIG_SUP_OVRD_OUT`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c` includes this header with the matching offset header.
- Common AMD display register access macros and generated register tables depend on the exact `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` naming convention.
- Hardware register generator input or DPCS specification is needed for legal values, reset values, side effects, and programming order.
- Adjacent chunks of this same header are needed to complete the boundary groups and the broader DPCS register map.

## Risks And Edge Cases

- This is generated hardware ABI data. A wrong shift or mask compiles normally but can silently program or decode the wrong hardware bits.
- The chunk starts at line 21881 after the `PHUG_VALUE` and `FRUG_VALUE` shifts for `DPCSSYS_CR0_LANEX_DIG_RX_CDR_STAT`; a per-register summary must merge lines 21878-21880 from the previous chunk.
- The chunk ends at line 24321 after only the first six shifts for `DPCSSYS_CR1_SUP_DIG_SUP_OVRD_OUT`; the remaining shifts and all masks are outside this range.
- Many groups include `RESERVED_*` masks. Callers should preserve reserved bits unless hardware documentation says otherwise.
- IRQ groups include separate request/status, clear, and mask registers with similar field names. Mixing `_IRQ`, `_IRQ_CLR`, and `_IRQ_MASK` constants would produce valid C but incorrect interrupt behavior.
- Override groups often use paired value and enable fields. Setting an override value without its enable, or enabling an override with stale value bits, is a plausible caller-side bug not prevented by these macros.
- Repeated MPLLA/MPLLB layouts and RAWLANE TX/RX layouts are mechanically similar. Copy/paste mistakes between A/B PLLs, TX/RX paths, or input/output override registers would be hard to catch at compile time.

## Unresolved Cross-Chunk References

- Lines before 21881 contain the comment and earlier shift fields for `DPCSSYS_CR0_LANEX_DIG_RX_CDR_STAT`.
- Lines after 24321 contain the rest of `DPCSSYS_CR1_SUP_DIG_SUP_OVRD_OUT`, including `BG_*`, `REF_CLK_ACK`, reserved shifts, and masks.
- Earlier chunks contain the preceding RX LBERT/CDR control groups that explain the setup path leading into this chunk's CDR status and DPLL fields.
- Later chunks contain the rest of the CR1 supervisor block, including level override, debug, ASIC input, status, and any remaining PLL/supervisor fields.
- Runtime programming order, legal field values, reset values, and side effects must be resolved from DPCS hardware documentation and the display driver code that uses these generated constants.


### chunk_e7bd283b5c02_0011 lines 24322-26734

# Chunk Research: chunk_e7bd283b5c02_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 24322-26734

## Scope

This chunk is a generated AMD DPCS 4.2.3 register field header segment for the CR1 DPCS system and lane blocks. It exports C preprocessor constants for register field bit shifts and masks. There are no C functions, structs, runtime branches, loops, or direct MMIO accesses in this slice; the API surface is the set of `#define` names used by AMDGPU display/link PHY register helpers.

The chunk begins inside `DPCSSYS_CR1_SUP_DIG_SUP_OVRD_OUT`, after several shift macros for that register were defined in the prior chunk. It ends at the complete `DPCSSYS_CR1_LANE1_DIG_TX_PWRCTL_TX_PWRUP_TIME_4` definition, just before `TX_PWRUP_TIME_5` begins on the following lines.

## API Surface

The exported macro naming pattern is:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Visible register groups cover 233 comment-delimited registers. Major groups are:

- `DPCSSYS_CR1_SUP_DIG_*`: supervisor digital override, debug, ASIC input, PLL, clock/reset, RTUNE, and analog status/override field definitions.
- `DPCSSYS_CR1_SUP_ANA_*`: supervisor analog prescaler, RTUNE, bandgap, MPLLA/MPLLB, ATB, control, override, and reserved field definitions.
- `DPCSSYS_CR1_LANE0_*`: full lane 0 digital ASIC lane/TX/RX interfaces, TX power-control timing and DCC controls, RX status counters/match controls, digital-to-analog TX override outputs, analog TX controls, and lane-level reserved/ATB fields.
- `DPCSSYS_CR1_LANE1_*`: beginning of lane 1 digital ASIC lane/TX/RX override and ASIC input/output definitions, RX EQ/CDR inputs, OCLA controls, and TX power-control P-state plus timing fields through `TX_PWRUP_TIME_4`.

The chunk includes symmetric MPLLA/MPLLB definitions for enable, dividers, VCO frequency, calibration force, fractional-N and spread-spectrum controls, SSC peak/stepsize fragments, divided clocks, HDMI clocks, charge-pump settings, MPLL power-control override/status/timers/calibration, and spread type. It also includes symmetric lane 0/lane 1 TX override and P-state definitions, with lane 1 continuing beyond this chunk.

These shift/mask macros pair with register offsets in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h`, where the corresponding names use `ixDPCSSYS_CR1_*` offset macros rather than `reg*` names.

## Control Flow

There is no software control flow in this chunk. The implied hardware programming flow is:

1. Compose field values using the `__SHIFT` and `_MASK` macros.
2. Address the target DPCS CR1 indexed register via the corresponding `ixDPCSSYS_CR1_*` offset macro.
3. Write or read fields through the display/link PHY register access layer.

At a hardware-sequencing level, these fields support supervisor-level setup before per-lane operation: configure or override PLLs and reference clocks, manage bandgap/RTUNE calibration, program MPLL power-up timings and status handling, then configure lane-level TX/RX override paths, TX P-state behavior, DCC controls, and diagnostic/status counters.

## State Represented

Supervisor digital state includes level overrides (`RX_VREF_CTRL`, `TX_VBOOST_LVL`, VCO reference selection), debug selectors, MPLLA/MPLLB ASIC input controls, PLL multipliers, SSC peak/stepsize split fields, HDMI/divided clock selectors, PHY reset/reference clock/test controls, RTUNE request/acknowledge/calibration state, and analog override/status mirrors.

Supervisor analog state includes prescaler DCO range/fine tune, RTUNE loop controls, bandgap current/voltage/ready/enable controls, MPLLA/MPLLB analog miscellaneous settings, override controls, ATB selectors, charge-pump gains, loop filter/resistor/capacitor controls, DAC ranges, reserved control registers, and switch power-measure fields.

MPLL power-control state includes override bits for force enable/ready/lock/clock enable/reset behavior, status bits for power-up state and lock/calibration conditions, DAC max-range controls, timer lock and timeout values, stable-clock counters, calibration settings, DAC output/status, and SSC spread type for both MPLLA and MPLLB.

Lane 0 state includes lane/TX/RX override inputs and outputs, ASIC-facing lane/TX/RX controls, TX P-state controls for P0/P0S/P1/P2, TX power-up timing windows, DCC bank/DAC select/ack/address controls, TX clock alignment, LBERT controls, RX status match/mask/sample/counter controls, digital analog override outputs, TX EQ/termination/DCC overrides, TX analog override/power/ATB/DCC/termination/misc fields, and reserved analog fields.

Lane 1 state starts the same pattern as lane 0 but within this chunk only reaches through `DPCSSYS_CR1_LANE1_DIG_TX_PWRCTL_TX_PWRUP_TIME_4`. It additionally includes lane 1 RX override and ASIC input groups not present in the visible lane 0 section of this chunk, including RX EQ and RX CDR VCO inputs.

## Dependencies

This header is a low-level generated dependency for AMDGPU DPCS/display PHY code. It depends on the matching `dpcs_4_2_3_offset.h` file for register indices and on register access helpers elsewhere in the AMD display driver for actual reads, writes, polling, and indexed CR access.

Macro consumers depend on exact field spelling, shift values, and mask widths. The file also mirrors related DPCS versions such as `dpcs_4_2_0_sh_mask.h` and `dpcs_4_2_2_sh_mask.h`, so generator or backport changes need to preserve version-specific width formatting and field presence.

## Risks

- Hardware ABI sensitivity: an incorrect shift or mask silently targets the wrong hardware bitfield and can break PLL setup, reference clock control, RTUNE calibration, lane power sequencing, TX/RX enablement, or diagnostics.
- Boundary risk: the chunk starts mid-register, so `DPCSSYS_CR1_SUP_DIG_SUP_OVRD_OUT` cannot be fully understood from this slice alone.
- Repetition risk: MPLLA/MPLLB and lane 0/lane 1 definitions are highly repetitive. Manual edits are prone to wrong instance prefixes, copied field names, or mismatched masks.
- Width and packing risk: many fields are narrow or split across registers, including PLL multipliers, SSC peak/stepsize fragments, timing fields, calibration codes, DCC controls, EQ settings, and status counters. Callers must mask and range-check source values before packing.
- Sequencing risk: enable, override-enable, request/ack, ready, lock, reset, calibration, and status fields have hardware ordering requirements that are not documented by these macros.
- Access semantic risk: names containing `STAT`, `STATUS`, `ACK`, `CAL`, `REQ`, `READY`, or `OVRD_EN` suggest read-only, write-one, latch, or handshake behavior, but this generated header does not encode access type.
- Reserved-field risk: many registers expose `RESERVED_*` masks. Callers should avoid setting reserved bits unless hardware documentation or generated initialization tables explicitly require it.

## Unresolved Cross-Chunk References

- Lines before 24322 contain the beginning of `DPCSSYS_CR1_SUP_DIG_SUP_OVRD_OUT`, including `RTUNE_ACK`, `MPLLA_STATE`, and `MPLLB_STATE` shift macros.
- Lines after 26734 continue lane 1 TX power-control with `DPCSSYS_CR1_LANE1_DIG_TX_PWRCTL_TX_PWRUP_TIME_5` and later DCC/diagnostic/analog lane 1 groups.
- Register offsets and address block context are not present in this chunk and must be resolved from `dpcs_4_2_3_offset.h`.
- Reset values, legal enum meanings, voltage/timing units, polling requirements, and read/write side effects are not visible here; they require adjacent generated headers, AMD display driver users, or hardware documentation.


### chunk_c929038a9674_0012 lines 26735-29145

# Chunk Research: chunk_c929038a9674_0012

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 26735-29145

## Scope

This chunk is a generated AMD DPCS 4.2.3 register bitfield header slice. It contains only preprocessor constants: for each register block, `__SHIFT` macros identify bit positions and `_MASK` macros identify the corresponding field masks. There are no C functions, types, executable statements, storage definitions, or runtime initialization paths in this range.

The exposed API is therefore the macro namespace consumed by AMDGPU register-access code elsewhere. The macros encode the layout of 16-bit DPCS CR1 lane registers for:

- The tail of `DPCSSYS_CR1_LANE1_DIG_TX_PWRCTL` timing and TX DCC DAC controls.
- Lane 1 digital RX power, VCO calibration, CDR/DPLL, RX adaptation, RX statistics, MPHY, digital-to-analog override, and direct analog TX/RX register fields.
- Lane 2 digital ASIC ingress/egress and override interfaces.
- Lane 2 TX power, timing, DCC DAC, clock alignment, and LBERT fields.
- Lane 2 RX power, VCO calibration, alignment, LBERT, CDR, and DPLL fields up to `DPCSSYS_CR1_LANE2_DIG_RX_DPLL_FREQ_BOUND_1`.

## APIs And Register Groups

The macros follow a stable naming contract:

- `DPCSSYS_CR1_LANE*_...__FIELD__SHIFT` gives the right shift needed to place or extract `FIELD`.
- `DPCSSYS_CR1_LANE*_...__FIELD_MASK` gives the masked bit range for `FIELD`.
- Most masks are 16-bit values with an `L` suffix, matching the CR register width represented in this generated header.
- `RESERVED`, `RESERVED_*`, `NC*`, and `RSVD_*` fields are documented as masks and shifts too, but callers should generally preserve or avoid writing those bits unless hardware documentation says otherwise.

Major lane 1 API groups in this chunk:

- `LANE1_DIG_TX_PWRCTL`: `TX_PWRUP_TIME_5` plus DCC bank/DAC address, data, control, range, selection, request/update, and acknowledgement fields.
- `LANE1_DIG_TX_CLK_ALIGN` and `LANE1_DIG_TX_LBERT`: TX FIFO/2UI shift controls and TX LBERT mode, trigger, and pattern fields.
- `LANE1_DIG_RX_PWRCTL`: RX P-state definitions for `P0`, `P0S`, `P1`, and `P2`, plus RX power-up timing fields for AFE, vreg, clock, fast-start, rate, CDR, deserializer enable, and deserializer disable.
- `LANE1_DIG_RX_VCOCAL`: VCO calibration controls, timing, status, final counter, VCO correctness, VCO up, and DPLL reset status fields.
- `LANE1_DIG_RX_CDR` and `LANE1_DIG_RX_DPLL`: CDR phase detector, SSC counts, gain overrides, CDR status, DPLL frequency, and upper/lower frequency bounds.
- `LANE1_DIG_RX_ADPTCTL`: adaptation configuration, thresholds, update modes, reset controls, ATT/VGA/CTLE/DFE status, slicer levels, DAC selection, and CR bank address/data fields.
- `LANE1_DIG_RX_STAT`: load values, data masks, match controls, statistic controls, sample counts, statistic counters, calibration comparator clock control, and statistic stop control.
- `LANE1_DIG_MPHY`: PWM polarity, low-speed termination, and PWM clock stable count fields.
- `LANE1_DIG_ANA_*` and `LANE1_ANA_*`: digital override/status views and direct analog TX/RX controls for TX clocks, data, reset, serial enable, equalization, DCC DAC, RX power, VCO, calibration, DAC, AFE, CTLE, scope, slicer, IQ phase, signal-detect, term codes, ATB measurement, and reserved analog registers.

Major lane 2 API groups in this chunk:

- `LANE2_DIG_ASIC_*`: lane loopback, TX/RX request, pstate, rate, width, data enable, low-power, reset, invert, detect-RX, disable, beacon, cursor, async, vreg bypass, HDMI mode, DC coupling, extended FIFO, MPHY mode, equalization, CDR/VCO, term, PWM, clock sync, master-lane, acknowledgement, valid, detection result, and OCLA fields.
- `LANE2_DIG_TX_PWRCTL`: TX P-state definitions for `P0`, `P0S`, `P1`, and `P2`, TX power-up timing `0` through `5`, and DCC bank/DAC controls.
- `LANE2_DIG_TX_CLK_ALIGN` and `LANE2_DIG_TX_LBERT`: same functional role as lane 1 TX clock alignment and TX LBERT fields.
- `LANE2_DIG_RX_PWRCTL`: RX P-state definitions and RX timing fields.
- `LANE2_DIG_RX_VCOCAL`: VCO calibration control, timing, and status fields.
- `LANE2_DIG_RX_RX_ALIGN`, `LANE2_DIG_RX_LBERT`, `LANE2_DIG_RX_CDR`, and `LANE2_DIG_RX_DPLL`: XAUI comma masking, RX LBERT control/error count, CDR controls/status, DPLL frequency, and DPLL frequency bounds.

## Control Flow

There is no local control flow. The effective control flow is in downstream users that combine these macros with MMIO/register helpers, usually by:

1. Reading a register value.
2. Clearing a `_MASK` bit range.
3. Shifting a field value by the paired `__SHIFT`.
4. Masking and writing the result back, or extracting a field by masking and shifting down.

This chunk indirectly participates in hardware control sequences for lane power transitions, RX/TX enablement, RX adaptation, CDR/VCO calibration, LBERT tests, DCC DAC updates, and ASIC override paths, but the sequencing rules are not encoded here.

## State

No software state is declared. The macros describe hardware state bits in DPCS CR1 lane registers:

- Power-state state: TX/RX P-state enable bits, reset bits, data/clock enables, serial enables, AFE/CDR/deserializer enables, low-power fields, and fast-start controls.
- Calibration state: VCO calibration controls/status, DCC DAC request/ack fields, RX adaptation thresholds/status, DFE tap status, calibration comparator/statistic counters, and analog calibration mux/DAC controls.
- Data-path state: TX/RX rate/width, polarity/invert, loopback, FIFO bypass/clock alignment, EQ cursor/tap settings, XAUI comma masking, CDR/DPLL phase/frequency settings, and LBERT control/error state.
- Override state: many `*_OVRD_EN`, `EN`, and direct analog override fields can force hardware-visible behavior instead of normal controller-driven behavior.

Because these are masks and shifts only, default values, reset values, access permissions, volatile behavior, write-one-to-clear semantics, and required delays are unresolved in this chunk.

## Dependencies

Local dependencies are limited to the C preprocessor. The file is expected to be included by AMDGPU display/PHY register programming code together with related generated register address headers.

External dependencies visible by naming:

- Consumers need the corresponding register address definitions for the same `DPCSSYS_CR1_LANE1` and `DPCSSYS_CR1_LANE2` register names; this chunk provides masks/shifts but not addresses.
- Register helper macros or functions elsewhere must use these constants consistently for read-modify-write operations.
- Hardware/firmware documentation is needed to interpret legal field values, reset values, access ordering, and side effects.
- Adjacent chunks provide the preceding lane 1 TX power timing fields and the following lane 2 RX adaptation/status/analog register fields.

## Risks

- The line range begins at `DPCSSYS_CR1_LANE1_DIG_TX_PWRCTL_TX_PWRUP_TIME_5`; earlier lane 1 TX P-state and power-up timing registers are outside this chunk. Any per-lane TX power sequence reconstructed from this chunk alone is incomplete.
- The line range ends after the `DPCSSYS_CR1_LANE2_DIG_RX_DPLL_FREQ_BOUND_1` masks and before `LANE2_DIG_RX_ADPTCTL_ADPT_CFG_0` fields are complete. Lane 2 RX adaptation is only visible as the next boundary and should be researched in the following chunk.
- Reserved and `NC` bit masks are exposed as ordinary macros. Downstream code could accidentally write reserved bits if it treats all defined masks as safe configuration surface.
- Several fields imply handshakes or one-shot updates, such as DCC DAC `REQ`/`ACK`, `*_SELF_CLEAR_DISABLE`, `*_UPD`, calibration start/done bits, statistic stop, and reset controls. This header does not specify ordering or polling requirements.
- Lane 1 and lane 2 have repeated but not identical coverage in this chunk. Lane 1 includes extensive RX adaptation/statistic/analog fields, while lane 2 starts at digital ASIC interfaces and only reaches early RX DPLL fields. A merged report should avoid assuming this chunk is symmetric.
- Hardware-facing names such as `FAST_*`, `SKIP_*`, `OVRD_*`, `RESET`, `DISABLE`, and calibration bypass/skip fields can materially change PHY behavior; incorrect values may cause link training, detection, or power-management failures.

## Unresolved Cross-Chunk References

- Preceding chunk: lane 1 `TX_PWRCTL_TX_PWRUP_TIME_0` through `_4` and likely earlier lane 1 TX P-state definitions are needed to complete the lane 1 TX power-control picture.
- Following chunk: lane 2 `DIG_RX_ADPTCTL_*`, RX statistic, MPHY, digital analog override, and analog TX/RX fields likely continue after line 29145.
- File-level context: include guards, generated-file provenance, register address macros, and any namespace/version comments are outside this slice.
- Runtime usage: no callers are present here; downstream AMDGPU code must be searched to identify which fields are actively programmed and which are generated-but-unused.


### chunk_2b4f89985083_0013 lines 29146-31574

# Chunk Research: chunk_2b4f89985083_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 29146-31574

## Scope

This chunk is a generated AMD DPCS 4.2.3 shift/mask header section for `DPCSSYS_CR1` register fields. It contains preprocessor constants only: every field is represented by a `__SHIFT` macro and/or a `_MASK` macro. There are no functions, structs, runtime branches, or direct register accesses in the chunk.

The slice starts inside the tail of `DPCSSYS_CR1_LANE2_DIG_RX_DPLL_FREQ_BOUND_1`, containing only its two mask definitions, then covers a large contiguous run of Lane 2 RX/TX/analog field definitions, Lane 3 ASIC/TX/RX/analog field definitions, common raw DPCS/MPLL/AON fields, and the beginning of RAWLANE0 PCS TX field definitions. It ends mid-register at `DPCSSYS_CR1_RAWLANE0_DIG_PCS_XF_TX_PCS_IN__LPD_MASK`; the remaining masks for that register continue after this chunk.

## APIs

The public interface of this chunk is a set of C preprocessor macros consumed by AMD display/DC register-access code. The naming convention is:

- `DPCSSYS_CR1_<REGISTER>__<FIELD>__SHIFT` gives the bit offset for a field.
- `DPCSSYS_CR1_<REGISTER>__<FIELD>_MASK` gives the already-positioned field mask.
- Register comment markers such as `//DPCSSYS_CR1_LANE2_DIG_RX_ADPTCTL_ADPT_CFG_0` group the following field macros by hardware register.

Main macro families visible in this range:

- Lane 2 RX adaptation control: `ADPTCTL_ADPT_CFG_0` through `_9`, `RST_ADPT_CFG`, ATT/VGA/CTLE/DFE tap status registers, DFE even/odd DAC offsets, slicer controls, error slicer level, adaptation reset, DAC select, and CR bank address/data.
- Lane 2 RX statistics: load values, data masks, match controls, stat controls, sample count, stat counters `STAT_CNT_0` through `_6`, calibration compensation clock control, and stop control.
- Lane 2 MPHY and analog digital overrides: RX PWM/termination/stable-count registers; digital analog TX override output, TX term-code, TX EQ override, RX control/power/VCO override, RX calibration/DAC/AFE/scope/slicer/IQ controls, analog status, RX term-code, MPHY, signal-detect, and TX DCC DAC overrides.
- Lane 2 analog TX/RX registers: TX measurement, power, alternate bus, ATB, DCC DAC/control, term-code, override clock, misc/reserved registers; RX clock, CDR/deserializer, slicer, power, squelch, calibration, ATB measurement, ATB force, and reserved fields.
- Lane 3 digital ASIC controls: lane override input, TX override inputs `_0` through `_5`, TX/RX override outputs, ASIC input/output views, and RX ASIC output.
- Lane 3 TX power and diagnostics: P-state controls for `P0`, `P0S`, `P1`, and `P2`; power-up timers; DCC CR bank, DAC control/range/select/ack/address; clock alignment; LBERT control; RX stat block; TX analog override and analog TX fields.
- RAW common DPCS controls: common control, MPLLA/MPLLB overrides, bandwidth and SSC override controls, lane FSM extension, common control 1, MPLL state, TX calibration code, SRAM init done, OCLA, super analog override, PCS/FW IDs, AON RTUNE RX/TXDN/TXUP values for indices 0-7, SRAM built-in logic, power-gating overrides, supply overrides, VREF status, reset handshake override/status, reference range override, and MPLL power-down timing.
- RAWLANE0 PCS TX input controls: `XF_TX_OVRD_IN`, `XF_TX_OVRD_IN_1`, and the first part of `XF_TX_PCS_IN`.

## Control Flow

There is no executable control flow in this chunk. The effective flow is compile-time substitution:

1. A C source includes `dpcs_4_2_3_sh_mask.h`, directly or through a resource-specific include path.
2. Register-access helpers combine a paired register offset macro, typically from `dpcs_4_2_3_offset.h`, with these shift/mask constants.
3. Callers read, write, or update hardware bitfields by shifting values by `__SHIFT` and masking with `_MASK`.

The order in the file mirrors the generated register map. That ordering is useful for humans and for comparing against generated offset headers, but the C preprocessor does not depend on declaration order except that duplicate macro names must not be redefined incompatibly.

## State

The chunk does not allocate state. It describes hardware state layout:

- Most masks are 16-bit field masks with `L` suffixes, reflecting DPCS CR register fields such as `0x0001L`, `0x03FFL`, `0x8000L`, and `0xFFFFL`.
- Fields named `OVRD_VAL`/`OVRD_EN` represent software override value/enable pairs for TX, RX, analog, PLL, power-gating, reset, and PCS controls.
- Fields named `STATUS`, `DONE`, `ACK`, `RESULT`, `CAL`, `CNT`, or `STAT` represent hardware-observed status or counters.
- Reserved masks are explicitly defined, preserving the complete bit layout and warning readers which bits should not be repurposed without hardware confirmation.
- Lane-numbered names are part of the ABI-like register contract. Lane 2 and Lane 3 fields in this chunk are distinct even when their field layouts are structurally similar.

## Dependencies

Visible dependencies and consumers include:

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c`, which includes both `dpcs/dpcs_4_2_3_offset.h` and `dpcs/dpcs_4_2_3_sh_mask.h`.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h`, which supplies paired `ixDPCSSYS_CR1_*` register addresses such as `ixDPCSSYS_CR1_LANE2_DIG_RX_ADPTCTL_ADPT_CFG_0`, `ixDPCSSYS_CR1_LANE3_DIG_TX_PWRCTL_TX_PSTATE_P0`, `ixDPCSSYS_CR1_RAWCMN_DIG_CMN_CTL`, and `ixDPCSSYS_CR1_RAWLANE0_DIG_PCS_XF_TX_PCS_IN`.
- Nearby generated DPCS/DCN headers, including `dpcs_4_2_0_sh_mask.h`, `dpcs_4_2_2_sh_mask.h`, and `dcn_4_1_0_sh_mask.h`, which contain related or nearly identical field layouts for other ASIC/register-map variants.
- AMD display register helper macros outside this chunk that conventionally consume `reg`, `ix`, `__SHIFT`, and `_MASK` symbols to perform bitfield updates.

No local include, typedef, enum, or helper macro is declared in this range.

## Risks

- Bitfield drift risk: because these constants encode hardware layout, a wrong shift or mask compiles cleanly but can program the wrong hardware bit.
- Cross-header mismatch risk: every field mask must match the corresponding register offset in `dpcs_4_2_3_offset.h`; changing only one header can silently break register access.
- Variant-copy risk: similar generated headers for DPCS/DCN versions have nearly identical names and layouts, sometimes with different mask widths/formatting. Manual edits can accidentally copy a field from the wrong ASIC version.
- Reserved-bit risk: reserved masks are present but do not enforce behavior. Callers must avoid writing reserved bits unless the hardware programming guide explicitly requires it.
- Partial-chunk risk: this chunk starts and ends inside register definitions. Analysis or regeneration tasks must consult neighboring chunks for complete `DPLL_FREQ_BOUND_1` and `RAWLANE0_DIG_PCS_XF_TX_PCS_IN` definitions.
- Direct-reference visibility risk: specific macros in this slice may not appear by literal name in obvious display code searches, because register access layers can assemble names through macros or include entire ASIC register packs.

## Unresolved Cross-Chunk References

- The `DPCSSYS_CR1_LANE2_DIG_RX_DPLL_FREQ_BOUND_1` register begins before line 29146. Its `LOWER_FREQ_BOUND__SHIFT` and `RESERVED_15_10__SHIFT` definitions are outside this chunk; only masks are visible here.
- `DPCSSYS_CR1_RAWLANE0_DIG_PCS_XF_TX_PCS_IN` continues after line 31574 with masks for `WIDTH`, `RATE`, `MPLLB_SEL`, `MPLL_EN`, master MPLL state bits, `DETRX_REQ`, and the reserved high bit.
- Later RAWLANE0 PCS TX output and follow-on RAWLANE/LANE common definitions are outside this chunk, so the full TX handshake view cannot be reconstructed from this slice alone.
- Earlier Lane 2 RX CDR/DPLL control definitions precede this chunk and provide context for the DPLL frequency-bound masks at the first two lines.


### chunk_9c11fcd1efc3_0014 lines 31575-33995

# Chunk Research: chunk_9c11fcd1efc3_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`  
Line range: 31575-33995

## Scope

This chunk is a generated AMD DPCS 4.2.3 register field shift/mask header slice. It contains C preprocessor constants and register-name comments only. There are no functions, structs, executable statements, branches, loops, locks, allocations, or direct MMIO operations in this range.

The exported API shape is the generated macro namespace used by AMDGPU register helpers:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

The range contains 2,146 `#define` lines grouped under 275 register comments. It starts inside the RAWLANE0 `DPCSSYS_CR1_RAWLANE0_DIG_PCS_XF_TX_PCS_IN` register, so only that register's trailing mask macros are visible. It then covers the rest of RAWLANE0 lane-local PCS/FSM/IRQ/PMA/TX/RX/ATE definitions, all of the analogous RAWLANE1 definitions, and the beginning of RAWLANE2 definitions through `DPCSSYS_CR1_RAWLANE2_DIG_PCS_XF_TXRX_TERM_CTRL_IN`.

## APIs And Macro Families

- RAWLANE0 PCS transfer and RX/TX lane controls: trailing `TX_PCS_IN` masks; `TX_OVRD_OUT`; `TX_PCS_OUT`; RX override input banks `RX_OVRD_IN`, `_1`, `_2`, `_3`; RX PCS input banks `RX_PCS_IN`, `_1`, `_2`, `_3`, `_4`; RX override/status outputs; RX adaptation ack/FOM; RX-directed TX pre/main/post controls; lane number and reserved registers; ATE override inputs; RX EQ delta IQ and RX EQ override inputs; TX/RX termination controls; and RX phase-2 calibration fields.
- RAWLANE0 FSM and monitor controls: `FSM_OVRD_CTL`, memory address/status monitor fields, fast RX startup/adaptation/calibration state encodings, fast supervisor/TX/RX detector/power/VCO state encodings, common calibration MPLL/RCAL status, continuous calibration/adaptation states, consolidated fast flags, CR lock status, TX DCC flags/status, OCLA fields, TX EQ update flag, and RX IQ phase offset.
- RAWLANE0 interrupt controls: reset-return request, RX reset/request/rate/pstate/adapt request/adapt disable IRQ status and clear fields, consolidated IRQ masks, lane transceiver mode IRQ, RX phase-2 calibration request/disable IRQs, RX-to-TX serial loopback IRQ, DCC on-demand IRQ, and TX reset/request IRQs plus their clear fields.
- RAWLANE0 PMA transfer controls: lane/supervisor override input/output, supervisor PMA input banks, TX and RX PMA override/status banks, lane RTUNE control, MPHY override input/output, and RX adaptation override output.
- RAWLANE0 local TX/RX control and ATE controls: TX FSM/clock/DCC status/OCLA/uPCS OCLA fields; RX FSM/loss-of-signal mask/data-enable override/off-can continuous/adaptation continuous/uPCS OCLA fields; ATE RX/TX override banks; master MPLL loop selection; ATE RX voltage/current/equalization override banks; secondary RX override output; and secondary TX override input.
- RAWLANE1 repeats the full lane-local pattern visible for RAWLANE0, beginning at `DPCSSYS_CR1_RAWLANE1_DIG_PCS_XF_TX_OVRD_IN` and continuing through secondary TX override input. The register names and bitfield layouts are lane-numbered copies for RAWLANE1.
- RAWLANE2 begins the same lane-local PCS sequence: TX override input banks, TX PCS input, TX override/status outputs, RX override input banks, RX PCS input banks, RX status/adaptation/FOM/TX-direction registers, lane number/reserved fields, ATE override input, RX EQ delta IQ override, and TX/RX termination controls. The chunk ends before the RAWLANE2 RX EQ override, FSM, IRQ, PMA, TX/RX control, and later ATE families.

## Control Flow And Programming Model

There is no executable control flow in this header slice. Runtime behavior is implied by the register-field names and is implemented by AMDGPU driver code that combines these constants with companion register offset/base-index headers.

The visible programming model is register bitfield packing and extraction:

- Callers write multi-bit values by shifting them by `__SHIFT` and masking with `_MASK`.
- Callers read hardware status by masking a register value and shifting it back to bit zero.
- Override registers generally pair a value bit or value field with an enable bit, for example reset/request/rate/width/pstate/data-enable/term-control/MPHY/ATE override fields.
- Status and handshake registers expose acknowledgements, IRQ status, clear bits, pending/active-style FSM flags, calibration state fields, adaptation results, and lane-local monitor values.

Several hardware sequences are implied but not implemented here:

- PCS TX/RX request, reset, data enable, power state, link rate, width, MPLL selection, and detect-RX handshakes use paired input, override, and output registers.
- RX adaptation and equalization sequencing uses AFE/DFE enable bits, adaptation request/continuous/off-can controls, adaptation acknowledgement, FOM, EQ gain/tap/CTLE fields, phase-2 calibration fields, and fast FSM state/status fields.
- Interrupt handling uses per-event status, per-event clear, and mask fields for RX/TX reset/request, rate/pstate/adaptation, loopback, phase-2 calibration, lane transceiver mode, and DCC events.
- PMA and MPHY handoff uses override input/output fields around supervisor, TX, RX, receiver-detect, termination, retention tune, and adaptation status paths.
- ATE/test paths can override RX/TX reset/request, adaptation enables, data enables, TX coefficients, TX impedance/boost/clocking, RX PLL/EQ/DCC state, voltage/current, termination, and master MPLL loop behavior.

## State Represented

The macros are compile-time constants and do not mutate software state. They describe hardware register state, including:

- Lane PCS state: TX and RX requests, acknowledgements, resets, rate/width/pstate, low-power detect, data enable, detect-RX request/result, MPLL selection/enables/states, and clock-sync override outputs.
- RX adaptation and equalization state: AFE/DFE enablement, adaptation request/continuous/off-can controls, LOS thresholds, VCO/ref load values, VCO low-frequency flags, adaptation FOM/ack, EQ attenuation/VGA/CTLE/DFE tap fields, EQ delta IQ, phase-2 calibration request/disable, and RX IQ phase offset.
- FSM state: fast startup/adapt/calibration substate fields, continuous calibration/adaptation substate fields, common MPLL/RCAL calibration status, CR lock, TX DCC flags/status, TX EQ update, and OCLA monitor fields.
- IRQ state: individual RX/TX event status bits, clear bits, IRQ masks, and sideband events such as lane transceiver mode, RX phase-2 calibration, loopback, and DCC on-demand.
- PMA/MPHY state: PMA lane/supervisor override handshakes, TX/RX PMA data/control/status fields, receiver-detect status, RTUNE, MPHY configuration and status, PMA clock/reset/request behavior, and RX adaptation override status.
- ATE/test state: manufacturing or validation override controls for resets, requests, adaptation/data enables, TX pre/main/post coefficients, impedance/boost, lane clock selection, RX PLL/EQ/DCC/VCO/ref load values, term controls, RX voltage/current fields, and master MPLL loop selection.

## Dependencies And Consumers

This chunk depends only on the C preprocessor and the generated AMD register-header naming convention. It must be paired with matching DPCS 4.2.3 offset/base-index definitions to identify actual MMIO addresses; this `*_sh_mask.h` slice provides field layouts but not register addresses.

Likely consumers are AMDGPU Display Core and PHY/DPCS support code using generated register access helpers, including code that builds register tables with names matching these macros. Those consumers provide:

- MMIO address selection and per-lane indexing.
- Read-modify-write discipline for preserving unrelated bits.
- Polling and timeout loops for ack/status/FSM/lock bits.
- Write-one-to-clear or latched-status behavior for IRQ clear fields.
- Legal enum values for multi-bit rate, width, pstate, FSM state, EQ, PLL, termination, and ATE fields.
- Required ordering for reset, request, calibration, adaptation, PMA/PCS handoff, and interrupt unmasking.

The visible lane-instance repetition means the same consumer logic is likely parameterized by RAWLANE number or uses generated per-lane register structs/tables elsewhere.

## Risks And Invariants

- The chunk is boundary-fragmented. RAWLANE0 `TX_PCS_IN` begins before line 31575, and RAWLANE2 continues after line 33995.
- Lane-local register families are highly repetitive. If RAWLANE0, RAWLANE1, and RAWLANE2 are expected to be layout-identical, any accidental shift/mask drift between lane instances would silently program different bits for the same logical field.
- Multi-bit masks expose widths but not valid values, units, reset values, signedness, or sequencing constraints. This applies to rate/width/pstate, VCO/ref load values, EQ gains/taps, LOS thresholds, FSM encodings, PLL calibration status, TX coefficients, termination controls, and ATE values.
- Reserved masks are present throughout. Driver code must avoid treating reserved bits as ordinary programmable state unless hardware documentation explicitly permits it.
- Status, ack, IRQ, clear, mask, and override-enable fields are adjacent to value bits. Incorrect read-modify-write or write-one-to-clear handling can lose events, clear pending IRQs, leave overrides active, or corrupt lane state.
- ATE and override fields can bypass normal PCS/PMA/FSM ownership. Using them outside controlled test or bring-up flows risks link training failures, bad calibration, stuck resets/requests, disabled data paths, or invalid TX/RX analog settings.
- Numeric macro correctness cannot be proven from this slice alone; it relies on the generator input and hardware register specification.

## Unresolved Cross-Chunk References

- Lines before 31575 contain the `__SHIFT` definitions and earlier masks for `DPCSSYS_CR1_RAWLANE0_DIG_PCS_XF_TX_PCS_IN`, plus earlier RAWLANE0 PCS TX override input banks.
- Lines after 33995 contain the rest of RAWLANE2, including RX override output continuation, RX EQ override/phase-2 calibration, FSM, IRQ, PMA, TX/RX control, and later ATE/secondary override families.
- Companion DPCS 4.2.3 offset/base-index headers are required to map these field macros to actual register addresses.
- Driver source outside this header is required to resolve enum meanings, polling conditions, IRQ clear semantics, reset/request ordering, RX adaptation sequencing, PMA/PCS handoff rules, ATE safety constraints, and per-lane indexing.
- The generator source or hardware register database is not visible in this chunk, so reserved-bit policy, reset values, field access type, and lane-to-lane intentional differences remain unresolved.


### chunk_3beed08d9b67_0015 lines 33996-36448

# Chunk Research: chunk_3beed08d9b67_0015

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 33996-36448

## Scope

This chunk is a generated AMD DPCS 4.2.3 register shift/mask header slice. It contains C preprocessor field constants only: `REGISTER__FIELD__SHIFT` bit positions and `REGISTER__FIELD_MASK` bit masks for DPCS lane, FSM, IRQ, PMA, PCS, TX/RX control, and always-on lane registers. There are no functions, structs, enums, variables, includes, executable statements, or register address offsets in this range.

The range starts at the complete `DPCSSYS_CR1_RAWLANE2_DIG_PCS_XF_RX_OVRD_OUT_1` field block, immediately after preceding raw-lane-2 PCS override/termination fields. It ends after the complete `DPCSSYS_CR1_RAWAONLANE1_DIG_RX_ADPT_VGA` field block, before later always-on lane 1 adaptation fields. Within the requested lines there are 2,124 `#define` entries: 1,087 shift macros and 1,037 mask macros.

## APIs And Register Contracts

The exported API is the generated macro namespace consumed by AMDGPU register access code:

- `...__SHIFT` gives the least-significant bit position for a hardware register field.
- `..._MASK` gives the raw 16-bit field mask, usually with an `L` suffix.
- Prefixes encode the DPCS register bank and lane instance: `DPCSSYS_CR1_RAWLANE2_DIG_*`, `DPCSSYS_CR1_RAWLANE3_DIG_*`, `DPCSSYS_CR1_RAWAONLANE0_DIG_*`, and the beginning of `DPCSSYS_CR1_RAWAONLANE1_DIG_*`.

Major visible register groups:

- `RAWLANE2` tail: PCS RX override and RX equalization override fields, RX phase-2 calibration request/ack fields, FSM override/status/fast calibration flags, IRQ status/clear/mask fields, PMA lane/supervisor/TX/RX/MPHY override fields, TX/RX control status fields, and ATE/PCS test override fields.
- `RAWLANE3`: a near-complete parallel lane-3 block covering PCS TX/RX override and status inputs, RX adaptation feedback, lane number and reserved registers, ATE override controls, RX EQ and termination controls, phase-2 calibration, FSM controls and monitors, IRQ status/clear/masks, PMA interface override/status fields, TX/RX control, and final ATE/PCS override tails.
- `RAWAONLANE0`: always-on lane-0 analog/adaptation readback and control fields, including AFE/DFE offsets, RX IQ/ATT/VGA/CTLE/DFE adaptation values, fast calibration flags, MPLL disable/status, TX/RX override, LOS and signal-detect controls, RX override outputs, signal-detect calibration/readback codes, DCC calibration codes, TX DCC bank access, firmware configuration words, transceiver mode overrides, and TX DCC configuration.
- `RAWAONLANE1` beginning: always-on lane-1 AFE/DFE/RX adaptation readbacks through ATT and VGA adaptation values.

## Control Flow

There is no local control flow. File order is the only sequencing signal:

1. Finish lane-2 PCS/FSM/IRQ/PMA/TX/RX-control/ATE field declarations.
2. Define the corresponding lane-3 PCS, FSM, IRQ, PMA, TX/RX-control, and ATE field declarations.
3. Transition from raw per-lane PCS/PMA control into always-on lane 0 adaptation, calibration, signal-detect, DCC, firmware, and mode fields.
4. Begin the same always-on lane 1 adaptation/readback pattern and stop after its RX VGA adaptation field.

Runtime sequencing is external. Driver code includes this header, pairs these masks with companion address macros, packs or extracts fields through AMDGPU register helpers, then performs MMIO reads/writes or polling. Any required ordering, delays, write-one-to-clear behavior, or calibration handshake semantics are not represented by this header slice.

## State And Data Effects

This chunk allocates no storage and mutates no software state. It describes hardware state that downstream code may read, write, poll, or clear:

- PCS/PMA override state: TX/RX enable, electrical-idle, polarity, data, beacon, clock, rate, power state, PLL clock, reset, loopback, termination, and lane transceiver mode override values and enables.
- RX equalization and adaptation state: AFE gain, attenuator level, CTLE boost/pole, DFE tap values, IQ/phase adjustment, reference levels, slicer controls, adaptation figure-of-merit, and adaptation-done flags.
- Calibration state: RX startup/adapt/AFE/DFE/bypass/reference-level/IQ/VCO/continuous calibration flags, phase-2 calibration request/ack fields, common calibration MPLL/RCAL status, signal-detect calibration controls, VREFGEN and IOFF/ICONST calibration codes, RX DCC calibration codes, and TX DCC bank/data/continuous controls.
- FSM and monitor state: override jump address, command start, override enable, break control, memory-address monitor, FSM state, command-ready status, ALU flags, wait-count flags, read/write mask disabled flags, OCLA monitor data, and lock bits.
- Interrupt state: reset/request/rate/P-state/adaptation/phase-2/loopback/DCC/TX IRQ status bits, clear bits, and mask bits for raw lanes 2 and 3.
- Always-on lane firmware and mode state: firmware MM/adaptation/calibration configuration words, MPLL disable, signal-detect output overrides, filtered signal-detect counters, LOS mask control, statistics status, and lane transceiver mode input/override fields.

Names such as `*_OVRD_EN`, `*_ACK`, `*_REQ`, `*_CLR`, `*_MASK`, `*_DONE`, `*_INIT`, `*_CMD_START`, `*_LOCK`, and `*_DISABLE` indicate command, handshake, mask, or sticky status fields. Correct access mode and side effects must come from hardware metadata and usage sites outside this chunk.

## Dependencies

- This slice depends only on the C preprocessor and the surrounding generated header context.
- These macros must be paired with companion DPCS 4.2.3 register address/base-index definitions, likely from the matching generated `dpcs_4_2_3_d.h` style header. This chunk defines bit layouts but no MMIO addresses.
- Consumers are AMDGPU/DC/DPCS register helpers such as `REG_GET`, `REG_SET`, `REG_UPDATE`, field packing/extraction helpers, or equivalent MMIO access paths.
- Semantic correctness depends on AMD ASIC register metadata. Reset values, legal enum values, access permissions, reserved-bit rules, clear-on-write behavior, and calibration timing are not encoded here.
- Lane-instance consistency is a dependency: lane-2 and lane-3 raw-lane macros are parallel generated instances, while always-on lane-0 and lane-1 macros follow a related but separate register-bank pattern.

## Risks And Invariants

- Every shift/mask pair must match the hardware field width and offset. A wrong constant compiles cleanly but can corrupt neighboring hardware fields during read-modify-write operations.
- This file appears generated. Manual edits are high risk because repeated lane blocks can differ only by numeric lane prefix while carrying hundreds of similar field names.
- Lane-2 and lane-3 raw-lane blocks should remain structurally consistent where the hardware is symmetric. Any apparent mismatch should be checked against adjacent chunks and source metadata before assuming intentional lane-specific behavior.
- The always-on lane-1 block is incomplete in this range; comparing lane 0 and lane 1 from this chunk alone will produce false gaps.
- Reserved masks are exported beside active field masks. Callers should preserve reserved bits according to register access rules and avoid writing arbitrary values through full-register masks.
- Side-effect fields can be dangerous if treated as passive configuration. IRQ clear fields, calibration request/ack bits, FSM command-start/break controls, DCC bank access, reset controls, and lock bits may trigger transactions or clear hardware state.
- The constants use `L`-suffixed masks and mostly 16-bit layouts. Ad hoc signed arithmetic or incorrect register-width assumptions in consumers can mis-handle high-bit masks such as `0x8000L` or reserved masks such as `0xFFFEL`.

## Unresolved Cross-Chunk References

- The preceding chunk contains earlier `RAWLANE2` PCS override fields before `DPCSSYS_CR1_RAWLANE2_DIG_PCS_XF_RX_OVRD_OUT_1`, including the immediate context for the lane-2 PCS block that this range continues.
- The following chunk contains the rest of `RAWAONLANE1` after `DPCSSYS_CR1_RAWAONLANE1_DIG_RX_ADPT_VGA`, likely continuing CTLE, DFE, fast-flag, calibration, DCC, firmware, signal-detect, and mode fields in the lane-1 always-on pattern.
- Register address macros, base indices, and address-block declarations are outside this shift/mask slice; this chunk alone cannot map a field to an MMIO address.
- Runtime usage sites are outside the header. They are required to determine which raw-lane and always-on-lane fields are actively used during DPCS bring-up, link training, calibration, interrupt handling, power transitions, loopback/test modes, or firmware-assisted adaptation.
- Hardware documentation or generator metadata is needed to resolve valid values, reset defaults, access types, timing requirements, and which `RESERVED_*` fields must be preserved.


### chunk_e514c20877ff_0016 lines 36449-38938

# Chunk Research: chunk_e514c20877ff_0016

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`  
Line range: 36449-38938

## Scope

This chunk is a generated-style AMD DPCS 4.2.3 register shift/mask header segment. It contains C preprocessor constants only: `REGISTER__FIELD__SHIFT` bit positions and `REGISTER__FIELD_MASK` bit masks. It defines no functions, structs, enums, storage, runtime branches, loops, or direct MMIO operations.

The range starts at the beginning of `DPCSSYS_CR1_RAWAONLANE1_DIG_RX_ADPT_CTLE`, completes the remaining visible RAWAON lane 1 digital adaptation/control/status block, includes complete repeated RAWAON lane 2, lane 3, and lane X digital blocks, then enters the shared `DPCSSYS_CR1_SUPX` support block. It ends at `DPCSSYS_CR1_SUPX_ANA_MPLLA_ATB1__RESERVED_15_8_MASK`.

Major visible areas:

- `DPCSSYS_CR1_RAWAONLANE1_DIG_*`: tail of the always-on lane 1 receiver adaptation, DFE, slicer, calibration, fast flag, signal-detect, DCC, firmware, and transceiver-mode fields.
- `DPCSSYS_CR1_RAWAONLANE[2-3]_DIG_*`: full repeated always-on receiver lane blocks for lanes 2 and 3.
- `DPCSSYS_CR1_RAWAONLANEX_DIG_*`: a lane-X/generic copy of the same always-on receiver lane block.
- `DPCSSYS_CR1_SUPX_DIG_*`: support/shared digital ID, reference-clock, MPLLA/MPLLB override, spread-spectrum, charge-pump, prescaler, level, debug, and ASIC input fields.
- `DPCSSYS_CR1_SUPX_ANA_*`: support/shared analog prescaler, RTUNE, bandgap, power/measurement, MPLLA miscellaneous, override, and analog test-bus fields through `MPLLA_ATB1`.

## APIs And Macro Surface

The public API surface is macro-only. Each field is exposed through the generated naming convention:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Consumers pair these constants with matching DPCS 4.2.3 register offset/address definitions and AMDGPU register helpers to compose, update, or extract register fields.

Visible RAWAON lane macro families include:

- Receiver adaptation result fields: `RX_ADPT_ATT`, `RX_ADPT_VGA`, `RX_ADPT_CTLE`, `RX_ADPT_DFE_TAP1` through `TAP5`, `RX_ADPT_IQ`, `RX_ADAPT_FOM`, and `RX_ADAPT_DONE`.
- AFE/DFE offset and reference fields: attenuation and CTLE IDAC offsets, DFE summer/phase/data/bypass/error VDAC offsets, even/odd DFE reference levels, RX phase-adjust linear/map fields, and IQ phase adjustment.
- Calibration and status fields: `INIT_PWRUP_DONE`, `LANE_CMNCAL_MPLL_STATUS`, `LANE_CMNCAL_RCAL_STATUS`, `MPLL_DISABLE`, `MPLLA_COARSE_TUNE`, `MPLLB_COARSE_TUNE`, `RX_DCC_CAL_*`, `TX_DCC_*`, `CAL_IOFF_CODE`, `CAL_ICONST_CODE`, `CAL_VREFGEN_CODE`, `RX_VREFGEN_EN`, `STATS`, and `MPLL_BG_CTL`.
- Fast-path flags: `FAST_FLAGS` for startup/adaptation/AFE/DFE/bypass/reference/IQ/SUP/TX/RX/VCO fast phases, and `FAST_FLAGS_2` for continuous calibration/adaptation, DCC, VPHUD, VREF, RTUNE skip, and signal-detect calibration.
- Override and input/status controls: `TXRX_OVRD_IN`, `RX_OVRD_OUT_1` through `RX_OVRD_OUT_3`, `SIGDET_OUT_OVRD`, `SIGDET_OUT_IN`, `LANE_XCVR_MODE_OVRD_IN`, `LANE_XCVR_MODE_IN`, `RX_LOS_MASK_CTL`, `RX_SIGDET_FILT_CTRL`, `RX_SIGDET_CAL`, `RX_SIGDET_HF_CODE`, `RX_SIGDET_LF_CODE`, `RX_SIGDET_CONFIG`, and `TX_DCC_CONFIG`.
- Firmware configuration hooks: `FW_MM_CONFIG`, `FW_ADPT_CONFIG`, and `FW_CALIB_CONFIG`.

Visible `SUPX_DIG` macro families include:

- Identification and reference-clock controls: `IDCODE_LO`, `IDCODE_HI`, `REFCLK_OVRD_IN`, and shared `ASIC_IN` fields such as `PHY_RESET`, `REF_CLK_EN`, `REF_USE_PAD`, `RTUNE_REQ`, `RTUNE_ACK`, `MPLLA_STATE`, and `MPLLB_STATE`.
- MPLLA/MPLLB override and ASIC input surfaces: enable, div5 clock, TX clock divide, V2I, standby, VCO frequency, calibration force, fractional-N enable, multiplier, spread-spectrum enable/up-spread/PMIX/word-div2/config update/clock sync, SSC peak, SSC step size, and charge-pump proportional/integral fields.
- Divided and HDMI clock controls: `MPLLA_DIV_CLK_*`, `MPLLA_HDMI_CLK_*`, `MPLLB_DIV_CLK_*`, and `MPLLB_HDMI_CLK_*`.
- Support, prescaler, and level controls: `SUP_OVRD_IN`, `SUP_OVRD_OUT`, `PRESCALER_OVRD_IN`, `LVL_OVRD_IN`, `LVL_ASIC_IN`, and `BANDGAP_ASIC_IN`.
- Debug and analog-facing controls: `DEBUG`, `SUPX_ANA_PRESCALER_CTRL`, `SUPX_ANA_RTUNE_CTRL`, `SUPX_ANA_BG1`, `BG2`, `BG3`, `SUPX_ANA_SWITCH_PWR_MEAS`, `SUPX_ANA_MPLLA_MISC1`, `MPLLA_MISC2`, `MPLLA_OVRD`, and `MPLLA_ATB1`.

## Control Flow

There is no executable control flow in this chunk. The constants are compile-time metadata used by external driver code to implement hardware control flow through register reads, writes, read-modify-writes, polling loops, and interrupt/debug paths.

The implied hardware programming flows visible from field names are:

- Per-lane RX adaptation and calibration flows read or program attenuation, VGA, CTLE, DFE tap, slicer, phase, FOM, IQ, VREF, DCC, and signal-detect fields while bringing up or maintaining a display PHY lane.
- Fast flag registers summarize lane calibration/adaptation milestones and can support shortened or bypassed training/calibration sequences in external code.
- Override registers expose force/value pairs for RX/TX disable, signal-detect output, PMA signal-detect/VREF/termination/squelch controls, lane transceiver mode, and MPLL enable/disable, allowing debug, firmware, or sequencing code to override hardware-generated values.
- Common calibration status registers expose MPLL and RCAL init/done state, suggesting consumers may poll completion before enabling dependent lane behavior.
- `SUPX_DIG` PLL and reference-clock fields support shared PHY setup: reference clock selection, MPLLA/MPLLB configuration, spread-spectrum programming, charge-pump tuning, divided/HDMI clock setup, support-level overrides, RTUNE handshakes, and PHY reset/test states.
- `SUPX_ANA` fields expose analog debug and measurement controls for prescaler, bandgap, RTUNE, MPLLA override/reset/calibration, and analog test-bus selection.

Actual ordering, delays, access types, reset values, and error handling are not encoded here and must come from driver consumers or hardware register documentation.

## State Represented

The chunk models hardware register state at bit-field granularity:

- Lane receiver equalization/adaptation state: AFE offsets, DFE tap values, CTLE boost/pole values, slicer controls, IQ adaptation, FOM, adaptation done, and per-lane phase-adjust values.
- Lane calibration state: startup done, MPLL/RCAL init and done bits, DCC calibration codes, VREF generator controls, signal-detect calibration thresholds/codes, and fast/continuous calibration flags.
- Lane override state: RX/TX disable overrides, PMA squelch/VREF/termination/signal-detect override value and enable pairs, signal-detect output override, transceiver-mode override, and MPLLA/MPLLB disable controls.
- Firmware-facing state: memory-management, adaptation, and calibration configuration registers represented as raw values or small configuration fields.
- Shared support/PLL state: reference-clock selection, PHY reset and test bits, MPLLA/MPLLB enable/divider/multiplier/fractional-N/spread-spectrum/charge-pump configuration, HDMI/divided clock programming, RTUNE request/acknowledge, and level/bandgap controls.
- Analog/debug state: prescaler measurement and fast-start controls, RTUNE ATB/DAC/reference controls, bandgap reference selections, power measurement switch settings, MPLLA gear/filter/reset/calibration overrides, and analog test-bus measurement selection.
- Reserved state: many 16-bit registers include explicit `RESERVED_*` shift and mask definitions, typically covering unused high bits or gaps.

## Dependencies

This fragment depends only on the C preprocessor syntactically, but it is meaningful only within the broader generated AMD register ecosystem:

- Matching DPCS 4.2.3 offset/address headers are required to pair these field masks and shifts with actual MMIO registers.
- AMDGPU display and PHY code must use helper macros compatible with the generated `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` convention.
- Correct behavior depends on the hardware register database or generator inputs that produced this header and the corresponding address definitions.
- Adjacent chunks are required to understand continuity around lane 1 before this range and the remaining analog support registers after this range.
- Hardware documentation or external consumers are required to determine read-only, write-only, write-one-to-clear, self-clearing, sticky, or ordinary read/write semantics.

No local include, type, function, or global-data dependency is introduced by this chunk itself.

## Risks

- This is generated register data. A single wrong shift or mask can compile cleanly while causing runtime MMIO writes to affect the wrong hardware bit or adjacent reserved fields.
- The chunk starts at `RAWAONLANE1_DIG_RX_ADPT_CTLE`; earlier lane 1 always-on fields are outside the range, so a standalone report cannot describe the full lane 1 block.
- The chunk ends at `SUPX_ANA_MPLLA_ATB1`; subsequent `SUPX_ANA` fields, likely including more MPLLA/MPLLB analog controls, are outside the range.
- RAWAON lane 2, lane 3, and lane X blocks are mechanically repeated. Copy/generator drift between lane instances would be hard to detect by compilation alone and could map a field to the wrong lane bit position.
- Names expose many debug, ATE-like, override, test, RTUNE, bandgap, and analog measurement controls with the same macro strength as operational fields. Incorrect production use could disrupt PHY bring-up, calibration, or link stability.
- Most masks in this chunk are 16-bit-shaped `L` constants. Consumers must use the intended register access width and preserve reserved bits during read-modify-write sequences.
- Field names do not encode numeric value meaning or valid ranges. Multi-bit fields such as CTLE boost/pole, DFE taps, VCO frequency, multipliers, SSC peak/step size, charge-pump settings, VREF controls, and analog reference selectors require external encoding tables.

## Unresolved Cross-Chunk References

- Previous chunk: needed for the beginning of the `DPCSSYS_CR1_RAWAONLANE1_DIG_*` block before `RX_ADPT_CTLE`, including the early AFE/DFE/phase/adaptation registers that make lane 1 comparable with lanes 2, 3, and X.
- Previous chunk: needed to determine whether lane 1 has identical field layout to the full lane 2, lane 3, and lane X blocks visible here.
- Next chunk: needed for the continuation of `DPCSSYS_CR1_SUPX_ANA_*` after `MPLLA_ATB1`, especially any remaining MPLLA analog test, MPLLB analog, or shared analog support definitions.
- Offset/address header: needed to map these mask/shift names to MMIO addresses and to identify register spacing across RAWAON lanes and SUPX support blocks.
- Runtime AMDGPU consumers: needed to determine which fields are actively used, which are debug-only, which are polled, which are command/clear bits, and what sequencing protects PLL, RTUNE, calibration, and signal-detect updates.


### chunk_21d8de968914_0017 lines 38939-41350

# Chunk Research: chunk_21d8de968914_0017

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`  
Line range: 38939-41350

## Scope

This chunk is a generated ASIC register field header segment for AMD DPCS 4.2.3. It contains preprocessor constants only: register block comments followed by `#define` macros for field shifts and masks. There are no functions, types, runtime branches, or storage definitions in this range.

Within the requested range there are 245 register comment groups and 2,167 field macros: 1,145 `__SHIFT` definitions and 1,022 `_MASK` definitions. The macros describe 16-bit register layouts using hexadecimal bit positions and masks, normally with reserved upper-bit fields such as `RESERVED_15_8`, `RESERVED_15_13`, or `RESERVED_15_2`.

## API Surface

The exported API is the macro namespace itself. Consumers include this header and compose register values by shifting field values with `...__SHIFT` and masking with `..._MASK`.

Major macro families visible here:

- `DPCSSYS_CR1_SUPX_ANA_MPLLA_*` and `DPCSSYS_CR1_SUPX_ANA_MPLLB_*`: analog MPLL A/B measurement, override, control, and reserved fields.
- `DPCSSYS_CR1_SUPX_DIG_MPLLA_*` and `DPCSSYS_CR1_SUPX_DIG_MPLLB_*`: digital MPLL power-control override/status/timer/calibration/DAC/SSC fields.
- `DPCSSYS_CR1_SUPX_DIG_CLK_RST_*`: background and reference power-up timing fields.
- `DPCSSYS_CR1_SUPX_DIG_RTUNE_*`: resistor-tune debug/config/status/set-value/calibration-code fields.
- `DPCSSYS_CR1_SUPX_DIG_ANA_*`: digital-to-analog override/status fields for MPLL, RTUNE, bandgap, and PMIX paths.
- `DPCSSYS_CR1_LANEX_DIG_ASIC_*`: lane ASIC-facing TX/RX override, ASIC input, output, EQ, CDR VCO, and OCLA fields.
- `DPCSSYS_CR1_LANEX_DIG_TX_*`: lane TX power-state, power-up timing, DCC DAC, clock-align, and LBERT fields.
- `DPCSSYS_CR1_LANEX_DIG_RX_*`: lane RX power-state, VCO calibration, CDR, DPLL, adaptive control, status-counter, and LBERT fields.
- `DPCSSYS_CR1_LANEX_DIG_MPHY_*`: MPHY RX PWM, LS termination, and clock-stable count fields.
- `DPCSSYS_CR1_LANEX_DIG_ANA_*`: lane digital/analog TX/RX override, DAC, AFE, slicer, phase-adjust, status, signal-detect, and TX DCC fields.
- `DPCSSYS_CR1_LANEX_ANA_TX_*`: lane TX analog override/measurement/power/alternate-bus and the start of ATB measurement fields.

Representative field patterns include:

- Override pairs such as `OVRD_*` plus corresponding `*_REG` or `*_OVRD_EN` bits.
- Power-state fields for P0/P0S/P1/P2 with enable, reset, calibration, data/clock, impedance, common-mode, VCO, and adaptation settings.
- Status fields exposing lock, calibration result, DAC selection, VCO counters, CDR state, adaptation thresholds, and statistic counters.
- Banked-control helpers such as CR bank address/data fields for TX DCC and RX adaptation blocks.

## Control Flow

There is no runtime control flow. The apparent sequencing is register-map ordering:

1. The chunk begins in the middle of the SUPX MPLLA analog family at `DPCSSYS_CR1_SUPX_ANA_MPLLA_ATB2`.
2. It completes the remaining MPLLA analog entries and then mirrors nearly the same analog layout for MPLLB.
3. It defines digital MPLL A and B power-control/status/timer/calibration fields, followed by clock/reset, RTUNE, and digital/analog bridge controls.
4. It transitions into lane-wide ASIC interface fields, then lane TX control, then lane RX control/status/calibration fields.
5. It ends after entering lane analog TX measurement registers, with `DPCSSYS_CR1_LANEX_ANA_TX_ATB1` complete but the following ATB/TX analog groups outside this chunk.

Any operational sequencing, such as enabling overrides before writing values or waiting for lock/status bits, is implied by the field names and must be implemented by driver code outside this header.

## State And Data Model

The state modeled here is hardware register state, not C program state. Each macro names a field in a 16-bit DPCS register. `__SHIFT` constants identify the least-significant bit of the field. `_MASK` constants identify the complete bit range for fields that have explicit masks in this generated header.

Important state categories visible in this chunk:

- MPLL analog state: measurement muxes, PLL/bias controls, charge-pump controls, standby, lock calibration, VREG bypasses, DLL/divider controls, and analog test/bypass signals.
- MPLL digital state: override selection, fast power-up/lock bits, feedback/pixel clock enable, FSM state, lane-side state, output/feedback clock state, calibration/reset/analog enable/lock status, timers, DAC ranges, and SSC spread type.
- RTUNE state: debug selection, target values for RX/TX up/down paths, status values, counter configuration, and TX calibration code.
- Lane TX state: ASIC override values, TX power-state presets, impedance and DCC DAC controls, term-code overrides, equalization controls, loopback/test controls, fast-start, and clock alignment.
- Lane RX state: power-state presets, VCO calibration controls/status, CDR controls/status, DPLL frequency/bounds, adaptation config/status for ATT/VGA/CTLE/DFE taps, slicer/DAC controls, statistic counters, and signal-detect thresholds.
- Analog bridge state: explicit digital override outputs into analog TX/RX, AFE, VCO, DAC, DCC, MPHY, termination, signal-detect, and measurement buses.

Reserved fields are part of the generated register contract and should be preserved by read-modify-write users unless a hardware programming guide says otherwise.

## Dependencies

This chunk depends on the surrounding generated register map for complete usefulness:

- Address/offset macros are not in this `*_sh_mask.h` chunk. Call sites need matching register address definitions, commonly from companion `*_d.h` or register offset headers in the same ASIC register directory.
- The macros are inert without driver helpers that perform MMIO reads/writes and apply the shift/mask convention.
- Many A/B and TX/RX groups are structurally mirrored; code that programs both MPLLs or lanes may depend on the naming symmetry across chunks.
- Hardware semantics such as valid enumerated values, reset defaults, timing requirements, and write-one/self-clear behavior are not encoded here, except where a field name hints at it, for example `SELF_CLEAR_DISABLE`, `ACK`, `LOCK`, or `STAT`.

No local includes, function calls, external symbols, or C declarations appear in this line range.

## Risks

- Because this is generated hardware ABI data, incorrect edits can silently break register programming. Bit positions and masks should be treated as source-of-truth generated artifacts, not manually refactored.
- Several fields define a shift but no explicit same-field mask in this chunk, especially in analog 8-bit-style groups where only the reserved field has a mask. Consumers must not assume every `__SHIFT` has a matching `_MASK`.
- Reserved masks occupy large parts of many 16-bit registers. Writes that do not preserve reserved bits can affect undocumented hardware behavior.
- Names include apparent hardware spelling quirks such as `TUNNING`, `FITER`, and `TRESH`. Renaming them for spelling would break generated API compatibility with existing users.
- Override fields can bypass hardware-managed state. Misuse by downstream code could force clocks, resets, calibration, or analog controls into invalid combinations.
- Status and control fields are adjacent in the same header but not typed differently. Read-only versus writeable behavior must come from external documentation or driver usage, not these macros.

## Unresolved Cross-Chunk References

- The previous chunk contains the start of the MPLLA analog family, including `DPCSSYS_CR1_SUPX_ANA_MPLLA_MISC2`, `DPCSSYS_CR1_SUPX_ANA_MPLLA_OVRD`, and `DPCSSYS_CR1_SUPX_ANA_MPLLA_ATB1`, which this chunk continues at `MPLLA_ATB2`.
- The next chunk continues after `DPCSSYS_CR1_LANEX_ANA_TX_ATB1` with `DPCSSYS_CR1_LANEX_ANA_TX_ATB2` and later lane analog TX groups.
- Matching register address definitions and any generated field-default tables are outside this chunk.
- Actual call sites that use these macros to program DPCS MPLL, lane TX/RX power states, RX adaptation, CDR/DPLL, DCC, or signal-detect flows are outside this header segment.


### chunk_424e3b5b185c_0018 lines 41351-43797

# Chunk Research: chunk_424e3b5b185c_0018

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 41351-43797

## Scope

This chunk is a generated AMD DPCS 4.2.3 ASIC register shift/mask header slice. It contains C preprocessor constants only; there are no functions, structs, enums, includes, or executable statements in the requested range.

The slice starts in the middle of the `DPCSSYS_CR1_LANEX_ANA_TX_ATB1` register field list and ends in the middle of the `DPCSSYS_CR2_SUP_DIG_ANA_MPLLB_OVRD_OUT_0` mask list. Within those boundaries it defines 2,157 `#define` lines across 288 register-name groups: 1,217 `__SHIFT` definitions and 940 `_MASK` definitions. The imbalance is expected in this generated style because some fields only expose shifts in the visible portion, while many reserved, status, counter, and wider fields expose both shifts and masks.

The chunk covers two large hardware address domains:

- The tail of `DPCSSYS_CR1` lane-x analog/digital definitions: lane transmit/receive analog controls, raw-lane PCS/PMA exchange fields, lane FSM status/control, IRQ controls, and TX/RX control/status registers.
- The beginning and middle of `DPCSSYS_CR2` supervisor definitions after the `addressBlock: dpcssys_cr2_rdpcstxcrind` marker: supervisor reference-clock/MPLL override inputs, PLL spread-spectrum and charge-pump fields, supervisor ASIC inputs, analog bandgap/MPLL controls, MPLL power-control/status/timer/calibration fields, clock/reset power-up timing, RTUNE controls/status, and the start of supervisor analog MPLL override outputs.

## APIs And Data Defined

The exported interface is a generated hardware bitfield macro contract:

- `DPCSSYS_<REGISTER>__<FIELD>__SHIFT` gives the bit offset of a field within a hardware register.
- `DPCSSYS_<REGISTER>__<FIELD>_MASK` gives the field bit mask, usually as a 16-bit-looking hexadecimal literal with an `L` suffix.

No register addresses are defined in this chunk. Consumers must pair these field macros with the companion DPCS register offset header for the same ASIC generation.

Visible CR1 lane analog TX definitions include ATB measurement selection, DCC DAC and control override fields, termination-code update/reset/override controls, clock override controls, TX miscellaneous peaking/slew/inversion/vreg fields, and reserved/NC fields for generated layout preservation. The chunk starts after the first three `TX_ATB1` fields, so `MEAS_ATB_GD`, `MEAS_ATB_VDDH`, and `OVERRIDE_RXDETREF` are outside this range.

Visible CR1 lane analog RX definitions include CDR clock enable and VCO startup fields, IQ phase and loopback clock overrides, CDR/deserializer word-clock and phase-detector controls, slicer controls, RX power controls, signal-quality threshold/response fields, calibration mux controls, ATB/regref controls, ATB measurement selections, force controls, and reserved fields.

Visible CR1 raw-lane digital PCS exchange definitions include TX and RX override inputs/outputs, PCS input/output status, RX adaptation acknowledgement/FOM and transmitter pre/main/post direction fields, lane-number fields, ATE override controls, RX equalization delta/IQ and PH2 calibration fields, and TX/RX termination controls.

Visible CR1 digital FSM definitions include global FSM override/control fields, memory-address and status monitors, many fast-start/calibration/adaptation state selectors for RX and TX bring-up, common-calibration MPLL/RCAL status fields, fast-flag status bits, CR lock, TX DCC flags/status, OCLA selection, TX equalization update flags, and RX IQ phase-offset fields.

Visible CR1 IRQ definitions include reset/request/rate/pstate/adaptation interrupts and clear bits for RX, lane transceiver mode interrupts, RX PH2 calibration request/disable interrupts, lane RX-to-TX serial loopback interrupts, DCC on-demand IRQs, TX reset/request IRQs, and two IRQ mask registers. These macros expose separate status, clear, and mask field names where the hardware distinguishes latch state, acknowledgement, and interrupt enable/masking.

Visible CR1 PMA and TX/RX control definitions include lane/supervisor PMA override inputs/outputs, TX and RX PMA input/output status fields, lane RTUNE control, MPHY override fields, RX adaptation override output, TX FSM/clock/DCC status/OCLA controls, RX FSM/LOS/data-enable/adaptation status controls, and ATE-specific RX/TX PCS override registers.

Visible CR2 supervisor digital definitions include IDCODE placeholders, reference-clock override input controls, MPLLA/MPLLB div and HDMI clock override inputs, MPLLA/MPLLB override inputs, spread-spectrum peak and step-size fields, charge-pump override inputs, supervisor override inputs/outputs, prescaler and level override inputs, debug selection, MPLLA/MPLLB ASIC input mirrors, generic ASIC input fields, level and bandgap ASIC inputs, and charge-pump ASIC input fields.

Visible CR2 supervisor analog definitions include prescaler control, RTUNE analog control, bandgap control and measurement switch fields, MPLLA/MPLLB miscellaneous fields, MPLLA/MPLLB analog override controls, ATB selections, PLL control registers, and reserved MPLL analog registers.

Visible CR2 MPLL power-control definitions include mirrored MPLLA and MPLLB blocks for MPLL override outputs, power-control status, DAC max-range, lock and generic timers, PCLK stable timers, calibration values, analog DAC outputs, and SSC spread-type fields.

Visible CR2 clock/reset and RTUNE definitions include bandgap and reference power-up timing, reference VPHUD controls, RTUNE debug/config/status, set-value and status registers for RX/TXDN/TXUP, RTUNE timing counters, and a TX calibration code field.

The final visible CR2 analog override-output definitions include complete MPLLA override-output fields for enable/reset/calibration/divider/feedback/gearshift/standby/override-select state, MPLLA analog integral and charge-pump proportional/integral output fields, and most of the equivalent MPLLB override-output register zero. The last `MPLLB_OVRD_OUT_0__OVRD_SEL_MASK` is outside the requested line range.

## Control Flow

There is no direct runtime control flow in this chunk. All behavior is indirect through downstream driver code that includes this header and uses the macros in register access helpers.

The implied consumer flow is:

1. AMDGPU/DC code includes this DPCS 4.2.3 shift/mask header together with the matching register-offset header.
2. Register tables or helper macros bind address, shift, and mask names into register-access structs or direct read/modify/write calls.
3. Runtime code programs DPCS hardware by writing override, enable, reset, calibration, clock, lane routing, PLL, RTUNE, IRQ, and status bits using these constants.
4. Runtime code reads and extracts status fields for FSM state, calibration progress, IRQ state, PLL power state, RTUNE results, adaptation state, lane exchange status, and analog monitor/debug output.

Several groups imply hardware sequencing even though the sequence is not implemented here. Examples include TX/RX lane bring-up, RX adaptation and calibration, DCC/RTUNE calibration, PLL power-up/lock timing, IRQ latch/clear/mask handling, and PMA/PCS exchange during link training or diagnostics.

## State And Data Effects

The macros allocate no memory and mutate no software state by themselves. State effects occur only when external code uses these constants against memory-mapped or indirect DPCS registers.

Hardware state represented by this chunk includes:

- Lane TX analog measurement, DCC DAC, termination, clock, vreg, peaking, slew, and inversion controls.
- Lane RX clock/CDR/deserializer, slicer, power, signal-quality, calibration, ATB measurement, and force-control state.
- PCS/PMA override inputs and outputs that bridge raw lane digital logic with analog PMA state.
- RX adaptation, equalization, PH2 calibration, TX pre/main/post direction, termination, loopback, and ATE test-mode control/status fields.
- FSM override, fast-state, common-calibration, DCC, OCLA, and lock/status monitor fields.
- Per-lane IRQ status, clear, and mask fields for RX/TX requests, resets, rates, p-states, adaptation, PH2 calibration, lane mode changes, loopback, and DCC on-demand events.
- Supervisor reference-clock, MPLLA/MPLLB clock/PLL override, spread-spectrum, charge-pump, level, bandgap, prescaler, RTUNE, and power-up timing state.
- MPLLA/MPLLB power-control status, timers, DAC ranges, calibration values, and analog override output readbacks.

If a macro is wrong, the header will usually still compile. The failure mode would be incorrect hardware programming or status interpretation: stuck or skipped lane calibration, incorrect PLL lock/power sequencing, bad RTUNE/termination values, broken link training, missed or uncleared IRQs, invalid analog test-bus readings, or incorrect debug/status reporting.

## Dependencies

This chunk depends on the rest of the generated DPCS 4.2.3 header set:

- The include guard, generation provenance, earlier `DPCSSYS_CR1` definitions, and the first fields of `DPCSSYS_CR1_LANEX_ANA_TX_ATB1` are outside this range.
- The matching register-offset header is required because this file only provides field shifts and masks.
- Field semantics, access type, reset value, write-one-to-clear behavior, read-only/write-only behavior, and hardware side effects are not encoded here; they come from the ASIC register database and hardware specification.
- Runtime AMDGPU/DC code is expected to combine these names with generated register lists and access helpers. Any name drift breaks compilation in consumers; any bit drift may compile but program the wrong hardware bits.
- Similar DPCS headers for other ASIC versions may define near-identical names with different field availability or bit layouts, so consumers must not mix generation-specific offset and mask headers.

The language-level dependency is only the C preprocessor. There are no link-time symbols in this range.

## Risks And Invariants

- Boundary risk: the chunk starts mid-register at `DPCSSYS_CR1_LANEX_ANA_TX_ATB1` and excludes its line-41347 comment plus bit positions 0-2. A merged report must recover those from the previous chunk.
- Boundary risk: the chunk ends before `DPCSSYS_CR2_SUP_DIG_ANA_MPLLB_OVRD_OUT_0__OVRD_SEL_MASK` and before `MPLLB_OVRD_OUT_1`, `MPLLB_OVRD_OUT_2`, and later analog/RTUNE status groups. A merged report must recover those from the next chunk.
- Shift/mask alignment is the core invariant. Each `_MASK` must match the width and position implied by its corresponding `__SHIFT`; this generated file does not validate that relationship.
- Many low-level controls are mirrored between MPLLA and MPLLB, or between TX/RX paths. Mechanical generation drift in one mirror can affect only one PLL or one lane direction while leaving neighboring macros apparently correct.
- IRQ fields are dense and semantically close. Confusing status, clear, and mask macros can leave interrupts latched, acknowledge the wrong event, or suppress required IRQ delivery.
- Reserved and `NC` masks are still part of the generated layout contract. Consumers should preserve reserved bits unless the hardware specification says otherwise.
- PLL, clock, reset, power-up timer, and RTUNE fields are sequencing-sensitive. Incorrect constants may cause intermittent link bring-up or calibration failures rather than deterministic software crashes.
- Many literals use an `L` suffix and high-bit masks such as `0x8000L`. Consumers should avoid signed-width assumptions when shifting or composing values.

## Unresolved Cross-Chunk References

- Lines before 41351 contain the start of `DPCSSYS_CR1_LANEX_ANA_TX_ATB1` and preceding CR1 TX analog controls including `TX_OVRD_MEAS`, `TX_PWR_OVRD`, and `TX_ALT_BUS`.
- Lines after 43797 contain the missing `DPCSSYS_CR2_SUP_DIG_ANA_MPLLB_OVRD_OUT_0__OVRD_SEL_MASK` and the following `MPLLB_OVRD_OUT_1`, `MPLLB_OVRD_OUT_2`, analog RTUNE override output, analog status, and later DPCS definitions.
- The matching DPCS 4.2.3 register offset file is required to map these field macros to actual hardware register addresses.
- Runtime users in AMDGPU display, link training, PHY, PCS/PMA, IRQ, PLL, RTUNE, and diagnostics code are outside this header chunk.
- The ASIC register generator or hardware database that proves field widths, reset values, access permissions, and side effects is not visible in this source range.


### chunk_ccdfdca97ed8_0019 lines 43798-46200

# Chunk Research: chunk_ccdfdca97ed8_0019

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 43798-46200

## Scope

This chunk is a middle slice of the generated DPCS 4.2.3 shift/mask register header for AMDGPU display/PHY programming. It contains C preprocessor constants only: `#define` symbols for bit positions and masks. There are no functions, structs, enums, inline helpers, or executable statements.

The range starts at the final mask field of `DPCSSYS_CR2_SUP_DIG_ANA_MPLLB_OVRD_OUT_0`, then covers SUP digital analog override/status fields, all visible Lane0 TX-oriented digital/analog fields, and a large Lane1 digital TX/RX configuration/status region. It ends inside `DPCSSYS_CR2_LANE1_DIG_ANA_TX_EQ_OVRD_OUT_0`, after only that register's first shift macro. The chunk contains 2,173 visible `#define` lines and 230 visible register-comment blocks.

## APIs And Data Defined

- The public API is a generated set of macro constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Shift macros encode the field's least-significant bit position within a hardware register, for example `DPCSSYS_CR2_LANE0_DIG_ASIC_TX_OVRD_IN_0__REQ__SHIFT 0x0`.
- Mask macros encode the field bit mask, for example `DPCSSYS_CR2_LANE0_DIG_ASIC_TX_OVRD_IN_0__REQ_MASK 0x0001L`.
- Most visible registers are 16-bit-style field maps with masks such as `0x0001L`, `0x03FFL`, `0x7FFFL`, `0x8000L`, or reserved upper/lower bit ranges.

Major register families visible in this chunk:

- `DPCSSYS_CR2_SUP_DIG_ANA_*`: MPLLB analog override fields, RTUNE control, analog status, bandgap/reference regulator override controls, and MPLLA/MPLLB PMIX override controls.
- `DPCSSYS_CR2_LANE0_DIG_ASIC_*`: Lane0 ASIC-facing lane/TX/RX override inputs and outputs, including TX request, pstate, rate, width, MPLLB select, data enable, main/pre/post cursors, HDMI mode, clock-ready, detect-RX, invert, low-power detect, DC coupling, extended FIFO, MPHY mode, async drive, PMA symbols, beacon/nyquist, and reserved fields.
- `DPCSSYS_CR2_LANE0_DIG_TX_PWRCTL_*`: Lane0 TX pstate configuration for `P0`, `P0S`, `P1`, and `P2`; TX power-up timing registers; DCC bank address/data; DCC DAC control/range/selection/ack/address.
- `DPCSSYS_CR2_LANE0_DIG_TX_CLK_ALIGN_*` and `DPCSSYS_CR2_LANE0_DIG_TX_LBERT_*`: Lane0 TX clock alignment controls and loopback/BERT controls.
- `DPCSSYS_CR2_LANE0_DIG_RX_STAT_*`: Lane0 RX statistics setup, match masks/patterns, statistic source/control selection, sample counters, statistic counters 0-6, calibration comparator clock control, and statistic stop.
- `DPCSSYS_CR2_LANE0_DIG_ANA_TX_*` and `DPCSSYS_CR2_LANE0_ANA_TX_*`: Lane0 analog TX override outputs, termination code, EQ controls, analog status, DCC DAC overrides, measurement/power overrides, alternate/test bus controls, DCC control, termination code control, override clock, miscellaneous fields, and reserved registers.
- `DPCSSYS_CR2_LANE1_DIG_ASIC_*`: Lane1 lane/TX/RX ASIC override and ASIC signal fields. Compared with Lane0 in this chunk, Lane1 includes more RX-side override/input coverage: RX pstate/rate/width/request/data controls, AC/DC coupling, term, CDR, equalizer, VCO, EQ ASIC inputs, CDR/VCO ASIC inputs, RX outputs, and OCLA.
- `DPCSSYS_CR2_LANE1_DIG_TX_PWRCTL_*`: Lane1 TX pstate, power-up timing, DCC bank, DCC DAC, TX clock alignment, and TX LBERT fields mirroring the Lane0 TX power/control pattern.
- `DPCSSYS_CR2_LANE1_DIG_RX_PWRCTL_*`: Lane1 RX pstate configuration for `P0`, `P0S`, `P1`, and `P2`, plus RX power-up timing fields.
- `DPCSSYS_CR2_LANE1_DIG_RX_VCOCAL_*`, `DPCSSYS_CR2_LANE1_DIG_RX_CDR_*`, and `DPCSSYS_CR2_LANE1_DIG_RX_DPLL_*`: Lane1 RX VCO calibration controls/timers/status, CDR controls/status, DPLL frequency, and DPLL frequency bounds.
- `DPCSSYS_CR2_LANE1_DIG_RX_ADPTCTL_*`: Lane1 RX adaptation controls and status, including adaptation configuration, reset controls, attenuation/VGA/CTLE/DFE tap status, VDAC offsets, slicer controls, DAC control selection, and CR bank address/data.
- `DPCSSYS_CR2_LANE1_DIG_RX_STAT_*`: Lane1 RX statistic fields analogous to Lane0's RX statistic block.
- `DPCSSYS_CR2_LANE1_DIG_MPHY_RX_*` and `DPCSSYS_CR2_LANE1_DIG_ANA_TX_*`: Lane1 MPHY RX PWM/termination/stable-count fields and the start of Lane1 analog TX override/termination/EQ fields.

## Control Flow

This chunk has no runtime control flow. It contributes compile-time constants that downstream AMDGPU display and PHY code can use to compose MMIO register values.

The typical consuming flow is:

1. A DPCS 4.2.3 consumer includes this `*_sh_mask.h` header with the matching offset/address header.
2. Register helper macros or direct field-update code token-paste or reference a register/field name to retrieve the `__SHIFT` and `_MASK` symbols.
3. The mask isolates a field and the shift positions an encoded value for a read/modify/write operation.
4. The resulting MMIO access programs or observes DPCS SUP, lane, TX power, RX power, RX calibration, CDR/DPLL, adaptation, statistics, and analog TX state.

Although there are no branches here, incorrect constants can alter downstream control decisions. For example, polling a `*_DONE`, `*_ACK`, `*_STATUS`, `*_LOCKED`, `*_LOSS`, or counter-completion field with the wrong mask can make higher-level driver code wait incorrectly, clear the wrong event, or treat a lane as trained/configured when the hardware is not in that state.

## State And Data Effects

- The macros themselves are immutable compile-time data and perform no reads or writes.
- Consumers use these constants to mutate hardware state for DisplayPort/PHY lane behavior: TX/RX enablement, pstate selection, data rate/width, cursor/EQ shaping, PLL/MPLL/PMIX/RTUNE/termination controls, DCC DAC programming, RX adaptation, CDR/DPLL/VCO calibration, statistic counters, and MPHY-specific options.
- Several fields represent observed hardware state rather than persistent configuration, including analog status bits, DCC DAC acknowledgements, TX/RX ASIC output signals, VCO calibration status, CDR status, DPLL frequency capture, adaptation status fields, RX statistic counts, and sample-count done bits.
- Many registers expose override-enable pairs. A value field such as `REQ`, `PSTATE`, `RATE`, cursor, termination, or EQ field is commonly paired with an `*_OVRD_EN` field that determines whether the supplied value takes control from hardware/default logic.
- Reserved fields are explicitly represented with masks. Consumers should preserve reserved bits unless hardware documentation or established driver code requires otherwise.
- Counter and status fields such as `STAT_CNT_*`, `SMPL_CNT1_DONE`, `VLD_LOSS_CLR`, `SC1_STOP`, `RX_VCO_CAL_DONE`, and LBERT error/status fields may have read/clear or trigger semantics that are not encoded by the macro shape alone.

## Dependencies

- This header is only the shift/mask half of the generated register API. It depends on the matching DPCS 4.2.3 register offset header for absolute MMIO addresses and any register index mapping.
- Consumers depend on AMDGPU/DC register helper conventions that combine offset macros with these shift/mask symbols for packed field updates.
- The visible naming ties the constants to DPCS CR2 SUP and Lane0/Lane1 hardware blocks. The chunk does not define lane ownership, instantiation count, reset ordering, or which display links exercise each block.
- The numeric values appear generated from an ASIC register database. The generator and hardware specification are outside this chunk, so this file should be treated as an ABI-like hardware contract rather than ordinary hand-authored logic.
- Neighboring chunks provide missing context at both boundaries and the rest of the Lane1 analog TX EQ field family.

## Risks And Invariants

- Exact numeric fidelity is the primary invariant. A one-bit shift or mask error can cause a read/modify/write helper to alter the wrong hardware field.
- Every complete field should have synchronized `__SHIFT` and `_MASK` definitions. Local validation must account for this chunk starting and ending inside register definitions.
- Similar Lane0 and Lane1 register layouts invite copy/paste mistakes. The duplicated-looking pstate, power-up, DCC, statistic, and analog TX schemas are intentional but instance prefixes must not be mixed.
- Override-value and override-enable fields are semantically coupled. Setting a value mask without the corresponding `*_OVRD_EN` bit may have no effect; setting an override-enable bit with a stale value may force unintended hardware behavior.
- Status, acknowledgement, clear, and stop fields should not be treated as ordinary persistent configuration fields. Names such as `*_ACK`, `*_DONE`, `*_STATUS`, `*_CLR`, `*_STOP`, and `*_LOSS` require hardware-specific access semantics.
- Reserved masks are part of the generated ABI. Removing or renaming them can break code that uses complete field tables or generated validation, even when the reserved bits are not programmed directly.
- The `L` suffix on masks preserves the generated C literal form. Mechanical rewrites that alter literal width or signedness could affect macro arithmetic in consumers.
- The file is too large for ad hoc manual edits. Changes should come from the authoritative register generator/database or be validated against the ASIC specification and matching offset header.

## Unresolved Cross-Chunk References

- Line 43798 is only `DPCSSYS_CR2_SUP_DIG_ANA_MPLLB_OVRD_OUT_0__OVRD_SEL_MASK`; the corresponding comment, shift fields, and earlier masks for `DPCSSYS_CR2_SUP_DIG_ANA_MPLLB_OVRD_OUT_0` are in the previous chunk.
- Line 46200 is only `DPCSSYS_CR2_LANE1_DIG_ANA_TX_EQ_OVRD_OUT_0__TX_ANA_LOAD_CLK__SHIFT`; the rest of that register's shift/mask pairs and following Lane1 analog TX EQ registers continue in the next chunk.
- The matching `dpcs_4_2_3_offset.h` or equivalent offset header is outside this chunk, so register addresses, block base offsets, and address-index relationships are not verified here.
- Consumer code that sequences DPCS programming, determines write-one-to-clear behavior, and polls status bits is outside this chunk. Ordering and side effects are inferred from register/field names only.
- Hardware reset values, access permissions, field enumerations, legal value ranges, and timing requirements are not encoded by these masks and require the ASIC register specification or surrounding driver code.


### chunk_8cfdea72aeeb_0020 lines 46201-48613

# Chunk Research: chunk_8cfdea72aeeb_0020

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`

Line range: 46201-48613

## Scope

This chunk is a slice of a generated AMDGPU DPCS ASIC register bitfield header. It contains preprocessor constants only: 2,172 `#define` entries grouped by 241 visible register comments, covering 242 distinct register-name prefixes when the partial start/end registers are included. Each register exposes `__SHIFT` constants for bit positions and `_MASK` constants for bit masks, mostly for 16-bit register fields with masks ending in `L`.

The chunk begins inside `DPCSSYS_CR2_LANE1_DIG_ANA_TX_EQ_OVRD_OUT_0` and then completes the rest of lane 1 analog TX/RX mask definitions in this range. It then transitions to lane 2 digital ASIC, TX/RX power-control, RX calibration/status/adaptation/statistics, MPHY, and analog TX/RX mask definitions, ending inside `DPCSSYS_CR2_LANE2_ANA_TX_ATB2`.

## APIs and Exports

The public surface is a flat macro namespace consumed by C code that writes or reads ASIC registers. There are no functions, types, structs, enums, or inline helpers in this chunk.

Naming follows the pattern:

- `DPCSSYS_CR2_<lane/register>__<field>__SHIFT` gives the least-significant bit position for `<field>`.
- `DPCSSYS_CR2_<lane/register>__<field>_MASK` gives the bit mask for the same field.
- Register-group comments such as `//DPCSSYS_CR2_LANE2_DIG_TX_PWRCTL_TX_PSTATE_P0` partition the macro stream but do not affect compilation.

Major exported groups visible in this chunk:

- Lane 1 digital analog TX/RX overrides and statuses: TX equalization override pieces, RX control/power/VCO/calibration/DAC/AFE/CTLE/scope/slicer/IQ/phase/status/termination/MPHY/sigdet/TX-DCC override fields.
- Lane 1 analog TX/RX registers: TX measurement, power override, alternate bus, ATB, DCC DAC/control, termination, clock override, misc/reserved fields, RX clock/CDR/slicer/power/squelch/calibration/ATB/reserved fields.
- Lane 2 digital ASIC override/input/output registers: lane loopback and ACJTAG controls; TX request, pstate, rate, width, MPLLB, data-enable, beacon, cursor, async-driver, VREG bypass, pre/post-cursor, RX detection, clock master/other-lane synchronization, ASIC in/out status and ack fields.
- Lane 2 digital TX power-control registers: P0/P0S/P1/P2 power state bitfields, power-up timing fields, DCC bank address/data/DAC control/range/select/ack/address fields, TX clock alignment and LBERT control.
- Lane 2 digital RX power/calibration/control/status registers: RX P0/P0S/P1/P2 state fields, power-up timing, VCO calibration controls/timers/statuses, XAUI common mask, LBERT, CDR control/status, DPLL frequency/bounds.
- Lane 2 RX adaptation/statistics registers: adaptation configuration, reset, ATT/VGA/CTLE/DFE tap statuses, slicer and DFE offset controls, CR bank access, load/data masks, match/stat control, sample/count/status-stop fields.
- Lane 2 MPHY and analog interfaces: MPHY PWM/termination/stable-count fields; analog TX override, term-code, TX EQ, RX control/power/VCO/cal/DAC/AFE/CTLE/scope/slicer/IQ/status/termination/MPHY/sigdet/TX-DCC override; analog TX measurement/power/alt-bus/ATB fields.

## Control Flow

There is no runtime control flow in this chunk. The only sequencing is textual:

- Register comments group related shift/mask pairs.
- Lane 1 analog definitions run to `DPCSSYS_CR2_LANE1_ANA_RX_RESERVED1`.
- Lane 2 begins at `DPCSSYS_CR2_LANE2_DIG_ASIC_LANE_OVRD_IN`.
- Lane 2 then proceeds through digital ASIC override/ASIC interfaces, digital TX/RX power and calibration logic, RX adaptation/statistics, MPHY control, and digital/analog PHY control masks.

Any control behavior is implicit in downstream register programming code that combines these masks and shifts with register addresses from other headers.

## State and Data Model

The data model is hardware bitfield metadata:

- Most fields occupy a 16-bit register layout, with high reserved masks such as `0xFF00L`, `0xFFF0L`, `0xE000L`, or `0xC000L`.
- Boolean control/status bits use single-bit masks such as `0x0001L`, `0x0002L`, `0x4000L`, and `0x8000L`.
- Multi-bit fields encode rates, widths, P-states, equalization/cursor values, VCO values, calibration DAC values, counters, timers, and adaptation status values.
- Override registers commonly pair a data field with an `*_OVRD_EN`, `*_OVRD_IN_EN`, or similar enable bit. Consumers must set both the field and its override-enable bit when forcing hardware behavior.
- Status registers expose ACK, VALID, result, counter, calibration, CDR, DPLL, LBERT, adaptation, and statistical match/count fields.

The chunk does not own mutable software state. Its constants are compile-time data used to form read/modify/write values against memory-mapped or indexed hardware registers.

## Dependencies and Integration

This header chunk depends only on the C preprocessor. It has no includes or local helper dependencies in the visible range.

Integration dependencies are outside this chunk:

- Register address definitions for the same `DPCSSYS_CR2_*` registers are expected elsewhere in the ASIC register include tree.
- Downstream AMDGPU DRM display/PHY code likely uses these macros with register access helpers to shift, mask, compose, and decode register values.
- Adjacent chunks provide the missing beginning and continuation of register groups split by this chunk boundary.

Because this is generated hardware metadata, correctness depends on matching the ASIC specification for DPCS 4.2.3. The comments and macro names indicate the hardware domain, but the chunk itself does not validate values.

## Risks

- Boundary truncation: line 46201 starts after the `TX_ANA_LOAD_CLK__SHIFT` define for `DPCSSYS_CR2_LANE1_DIG_ANA_TX_EQ_OVRD_OUT_0`; line 48613 ends before the mask for `DPCSSYS_CR2_LANE2_ANA_TX_ATB2__RESERVED_15_8`.
- Reserved-field masks are exported like normal masks. Driver code should avoid writing nonzero reserved bits unless the hardware specification requires preserved values in a read/modify/write path.
- Many fields have nearly identical lane 1/lane 2 names. Copy/paste mistakes between lane prefixes could silently program the wrong lane if address macros are mismatched.
- Several override-enable names are subtle and inconsistent, for example `OVRD_EN`, `OVRD_IN_EN`, `ORVD_EN`, and self-clear-disable fields. Consumers need exact macro names and semantics, not inferred spellings.
- The macros do not encode field width independently from the mask. Downstream code must mask values before shifting or use helper macros that apply the mask.
- The `L` suffix on masks assumes they are compatible with the integer width used by register helpers; consumers should avoid sign-sensitive operations or unmasked shifts.

## Unresolved Cross-Chunk References

- The preceding chunk contains the `//DPCSSYS_CR2_LANE1_DIG_ANA_TX_EQ_OVRD_OUT_0` comment and at least `DPCSSYS_CR2_LANE1_DIG_ANA_TX_EQ_OVRD_OUT_0__TX_ANA_LOAD_CLK__SHIFT`, which are needed to view that register group as complete.
- The following chunk contains the remaining `DPCSSYS_CR2_LANE2_ANA_TX_ATB2` mask definitions and then continues with lane 2 analog TX DCC/termination/misc and likely later RX analog groups.
- Register address definitions, include guards, and any generated-file provenance banner are outside this line range.
- Downstream call sites that use these macros are outside this chunk, so actual register programming order, locking, polling, and hardware state transitions cannot be confirmed here.


### chunk_09e6103c7014_0021 lines 48614-51046

# Chunk Research: chunk_09e6103c7014_0021

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 48614-51046

## Scope

This chunk is a generated AMD DPCS 4.2.3 register shift/mask header slice. It is data-only C preprocessor content: there are no functions, structs, enums, inline helpers, branches, loops, or runtime statements.

The visible range contains 2,156 `#define` lines: 1,171 `__SHIFT` constants and 985 `_MASK` constants. Register blocks are introduced by `//DPCSSYS_CR2_*` comments and then expose bit positions and bit masks for 16-bit indexed DPCS registers. The chunk starts at the tail of `DPCSSYS_CR2_LANE2_ANA_TX_ATB2`, so only that register's `RESERVED_15_8_MASK` is visible here; its earlier fields are in the previous chunk. The chunk ends after the two `__SHIFT` definitions for `DPCSSYS_CR2_RAWLANE0_DIG_RX_CTL_RX_DATA_EN_OVRD_CTL`, with the corresponding masks outside this range.

Major visible families are:

- Tail of lane 2 analog TX/RX control and measurement fields, including TX DCC DAC, TX termination, TX clock override, TX miscellaneous controls, RX CDR/clock/slicer/power/squelch/calibration, RX ATB measurement, and reserved analog fields.
- Lane 3 digital ASIC interface fields for TX/RX override and observed ASIC input/output state, including request, reset, P-state, rate, width, MPLL selection, data enable, loopback, repeater/master-lane coordination, and acknowledgements.
- Lane 3 TX power-control fields for P0, P0S, P1, and P2 power-state programming, power-up timing, RX detect timing, and DCC DAC address/data/control handshakes.
- Lane 3 TX/RX status and analog-facing fields, including LBERT/clock-align controls, RX pattern matching/stat counters, digital-to-analog TX override outputs, TX equalization override slices, analog status, DCC calibration override, and analog TX direct controls.
- RAW common (`RAWCMN`) fields for PHY function reset, MPLLA/MPLLB clock divider and bandwidth overrides, spread-spectrum controls, MPLL state controls, SRAM init, OCLA probe controls, supervisor/analog overrides, firmware/id-code registers, RTUNE result arrays, AON common power gating, resource handshakes, VREF status, and reference-range overrides.
- RAW lane 0 (`RAWLANE0`) PCS, FSM, IRQ, PMA, TX control, and RX control fields, including TX/RX PCS override paths, adaptation requests, EQ/directive fields, ATE overrides, fast FSM timing/status flags, IRQ status/clear/mask fields, PCS-to-PMA override bridges, MPHY PWM controls, and early TX/RX control registers.

## APIs And Data Defined

The public API surface is macro names. Consumers include this header and use token-pasted symbolic names to build field updates for indexed DPCS registers.

Each register field is represented by one or both of:

- `DPCSSYS_CR2_<REGISTER>__<FIELD>__SHIFT`, the low bit position for the field.
- `DPCSSYS_CR2_<REGISTER>__<FIELD>_MASK`, the bit mask for the field.

Typical field shapes visible in this chunk include:

- Single-bit enables or status bits, such as `*_OVRD_EN`, `*_REQ`, `*_ACK`, `*_ENABLE`, `*_RESET`, `*_CLK_EN`, `*_DATA_EN`, and IRQ bits.
- Multi-bit packed values, such as `PSTATE`, `RATE`, `WIDTH`, `TX_MAIN_CURSOR`, `TX_PRE_CURSOR`, `TX_POST_CURSOR`, `MPLL_OFF_TIME`, `RX_LOS_MASK_CNT`, `VCO_LD_VAL_OVRD`, `RTUNE_*_VAL_*`, and equalization control slices.
- Reserved masks such as `RESERVED_15_8_MASK`, `RESERVED_15_10_MASK`, and `RESERVED_15_14_MASK`, which preserve generated register layout knowledge even though normal driver code should avoid writing those bits.

Representative blocks:

- `DPCSSYS_CR2_LANE3_DIG_ASIC_TX_OVRD_IN_0` at lines 48835-48859 defines TX override fields for request, P-state, rate, width, MPLLB selection, and data enable, with paired override-enable bits.
- `DPCSSYS_CR2_LANE3_DIG_TX_PWRCTL_TX_PSTATE_P0` through `_P2` at lines 49088-49181 define per-P-state analog/digital enable, reset, data, RX detect, vboost, and DCC compensation calibration bits.
- `DPCSSYS_CR2_LANE3_DIG_ANA_TX_OVRD_OUT` at lines 49432-49462 maps the digital control word driving analog TX clock/data/refgen/VCM/word-clock/MPLL/reset/serial/data-rate/RXDET override state.
- `DPCSSYS_CR2_RAWCMN_DIG_MPLLA_OVRD_IN` and `DPCSSYS_CR2_RAWCMN_DIG_MPLLB_OVRD_IN` at lines 49713-49772 define parallel MPLLA/MPLLB word-divider, TX clock divider, div10/div8 clock enable, and bandwidth override fields.
- `DPCSSYS_CR2_RAWLANE0_DIG_PCS_XF_TX_OVRD_IN` at lines 50124-50148 defines RAWLANE0 TX PCS override state for P-state, low-power disable, width, rate, MPLLB select, MPLL enable, master MPLL state, and TX async enable.
- `DPCSSYS_CR2_RAWLANE0_DIG_IRQ_CTL_IRQ_MASK` at lines 50749-50773 defines a dense interrupt mask word for RX reset/request/rate/P-state/adapt events, lane mode, PH2 calibration, loopback, DCC on-demand, and TX reset/request events.
- `DPCSSYS_CR2_RAWLANE0_DIG_PMA_XF_TX_OVRD_OUT` at lines 50880-50912 defines PMA-side TX request/reset/beacon/async/clock-sync/loopback/data-enable override bits.

## Control Flow

There is no executable control flow in this chunk. The effective control flow is imposed by including driver code:

1. A DCN/DPCS consumer includes `dpcs_4_2_3_offset.h` for indexed register addresses and this `dpcs_4_2_3_sh_mask.h` for fields.
2. Register-table or field-update macros paste a register and field name into `DPCSSYS_CR2_*__*__SHIFT` and `DPCSSYS_CR2_*__*_MASK`.
3. MMIO/indexed-register helpers use the matching offset plus shift/mask constants to read, compose, update, or test hardware register fields.

The direct include found in this repository is `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c`, which includes both `dpcs/dpcs_4_2_3_offset.h` and `dpcs/dpcs_4_2_3_sh_mask.h`. This chunk therefore influences DCN 3.1.6/DPCS programming indirectly through generated constants rather than through callable code.

## State And Data Effects

The chunk itself has no mutable state. Its constants describe hardware state that other code may read or modify.

Hardware state represented by these fields includes:

- Lane 2 and lane 3 analog TX/RX controls: TX termination, DCC DAC, clock enables, VREF, peaking/slew/inversion, RX CDR, RX slicer, RX AFE/DFE/deserializer/loopback/fast-start, squelch, calibration muxes, and ATB measurement selections.
- Lane 3 logical TX/RX state: requests, acknowledgements, reset, P-state, rate, width, low-power disable, data enable, RX detect, beacon/async behavior, master-lane/repeater handshakes, and loopback controls.
- TX power sequencing: per-P-state analog and digital enables, power-up delays, VCM hold, vboost disable timing, RX detect time, reset/serial enable timing, and DCC update/ack state.
- Diagnostic/statistical state: RX pattern match masks, sample counters, statistic counters, OCLA enable/probe fields, LBERT controls, ATE overrides, and FSM monitor/status fields.
- Common PHY state: PHY reset, MPLLA/MPLLB dividers and SSC fields, MPLL state/bank selection, SRAM initialization, RTUNE arrays, power-gating overrides, resource handshakes, VREF calibration status, and reference range overrides.
- RAWLANE0 state: PCS/PMA TX and RX override values, RX adaptation controls, EQ/directive fields, fast FSM calibration/adaptation status, IRQ masks/clear bits, MPHY PWM controls, and TX/RX control FSM options.

Because many fields have separate value and override-enable bits, a consumer often needs to program both for the value to take effect. Misprogramming only the value bit or only the enable bit can leave hardware under automatic control or force an unintended override.

## Dependencies

- Matching offset header: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h`, where registers in this chunk have corresponding `ixDPCSSYS_CR2_*` indexed offsets such as `ixDPCSSYS_CR2_LANE3_DIG_TX_PWRCTL_TX_PSTATE_P0` and `ixDPCSSYS_CR2_RAWLANE0_DIG_PCS_XF_TX_OVRD_IN`.
- Direct consumer include: `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c` includes this header and the matching DPCS offset header.
- Neighbor generated variants: `dpcs_4_2_0_sh_mask.h`, `dpcs_4_2_2_sh_mask.h`, `dpcs_3_1_4_sh_mask.h`, and DCN register-map headers contain many similarly named fields. They are useful for comparison but must not be treated as interchangeable with the 4.2.3 ASIC contract.
- Register access helpers and register-table macros are outside this chunk. This header supplies only field positions and masks, not address calculation, locking, register access ordering, or semantic validation.
- The authoritative generator or hardware register database is not present in this chunk; comments and macro names are the available local schema.

## Risks And Invariants

- Generated-map fidelity is the main invariant. Any numeric change to a `__SHIFT` or `_MASK` macro can silently corrupt indexed register programming.
- Shift and mask pairs must remain consistent. For a field with shift `N`, its mask must cover the intended bit width at that offset. Manual edits are high risk because most mistakes still compile.
- Register names and field names are API. Token-pasting consumers depend on exact spelling, including suffixes such as `_OVRD_EN`, `_OVRD_VAL`, `_MASK`, and `__SHIFT`.
- Several registers intentionally expose reserved masks. Code that writes whole registers must preserve or intentionally handle reserved bits; blindly applying visible masks can affect undocumented hardware state.
- Many value bits are paired with override-enable bits. Treating a value macro as sufficient can fail to override hardware state; setting override-enable without the matching value can force a stale value.
- Lane-specific and raw-lane-specific names are not interchangeable. This chunk moves from lane 2 to lane 3 and then to RAWLANE0; copying a field name across lane prefixes may target the wrong logical lane or the wrong register file.
- P-state blocks for P0/P0S/P1/P2 are intentionally repetitive but not identical. For example P2 includes `TX_P2_ALLOW_VBOOST`; assuming exact field parity across states can lose P2-specific behavior.
- Dense IRQ mask and clear/status blocks are easy to misread because many registers share the same event names with status, clear, and mask semantics. A consumer must use the correct register group, not just the event field name.
- Chunk-local completeness checks will see false mismatches at both boundaries: line 48614 is a mask without the preceding field shifts in this chunk, and line 51046 begins a register whose masks are in the next chunk.

## Unresolved Cross-Chunk References

- The previous chunk contains the start of `DPCSSYS_CR2_LANE2_ANA_TX_ATB2`, including its measurement field shifts and masks before the lone `RESERVED_15_8_MASK` visible at line 48614.
- The next chunk contains the remainder of `DPCSSYS_CR2_RAWLANE0_DIG_RX_CTL_RX_DATA_EN_OVRD_CTL`, including masks for `RX_DATA_EN_OVRD_CNT` and `INT_REF_TRCK_CNT`, followed by later RAWLANE0 RX control and additional DPCS register families.
- The file-level include guard, license, earlier lane 0/1/2 definitions, later lanes/raw-lane blocks, and closing `#endif` are outside this chunk.
- Runtime semantics such as required programming order, delay requirements, lock context, and hardware generation quirks must be resolved from the DPCS/DCN driver code that consumes these macros and from the hardware register database.
- Absolute register addresses require the matching offset header and indexed-register access path; this chunk alone only identifies bit positions and masks.


### chunk_3cfc939d6ee8_0022 lines 51047-53461

# Chunk Research: chunk_3cfc939d6ee8_0022

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 51047-53461

## Scope

This chunk is a generated-style slice of the DPCS 4.2.3 shift/mask header used by AMD display code. It contains preprocessor definitions only: no functions, structs, enums, global storage, inline helpers, or executable statements.

The range contains 2,149 `#define` lines: 1,076 `__SHIFT` macros and 1,073 `_MASK` macros. It begins in the middle of `DPCSSYS_CR2_RAWLANE0_DIG_RX_CTL_RX_DATA_EN_OVRD_CTL`, continues through the tail of RAWLANE0, covers full RAWLANE1 and RAWLANE2 digital PCS/FSM/IRQ/PMA/TX/RX control blocks, and ends inside `DPCSSYS_CR2_RAWLANE3_DIG_PCS_XF_TX_OVRD_OUT`.

## APIs And Data Defined

The exported API surface is a large set of C preprocessor constants named:

- `DPCSSYS_CR2_RAWLANE<n>_<REGISTER>__<FIELD>__SHIFT`
- `DPCSSYS_CR2_RAWLANE<n>_<REGISTER>__<FIELD>_MASK`

These constants describe bit positions and masks for indexed DPCS registers whose addresses are defined in the paired offset header, especially `dpcs_4_2_3_offset.h`. Consumers combine these field constants with register offsets through AMD display register helper macros such as `REG_GET`, `REG_UPDATE`, and generated register/mask lists.

Major register groups visible in this chunk:

- RAWLANE0 tail: RX control continuation/status fields (`RX_DATA_EN_OVRD_CTL`, `OFFCAN_CONT_STATUS`, `ADAPT_CONT_STATUS`, `UPCS_OCLA`) and PCS override/status fields such as ATE RX/TX overrides, master MPLL loop, VCO/reference load override, RX valid override, and TX override input 2.
- RAWLANE1 complete block: PCS TX/RX input, output, override, adaptation, equalization, lane number, reserved registers, ATE override, RX EQ delta/IQ, TX/RX termination, RX phase calibration, FSM monitor/status/fast-state fields, interrupt request/clear/mask fields, PMA lane/supervisor/TX/RX/MPHY/adaptation fields, and TX/RX control fields.
- RAWLANE2 complete block: the same generated RAWLANE1 pattern, with all names changed to `RAWLANE2`.
- RAWLANE3 start: TX override input, TX override input 1, TX PCS input, and the first five shift definitions for TX override output.

Representative field families include link power/state controls (`PSTATE`, `LPD`, `RATE`, `WIDTH`), MPLL controls (`MPLLA`, `MPLLB`, `MPLL_EN`, master MPLL state/override), reset/request/ack handshakes, detect-RX request/result signals, VBOOST and IBOOST controls, serial/parallel loopback enables, RX loss/adaptation/equalization controls, TX pre/main/post cursor direction fields, DCC status, continuous calibration/adaptation flags, IRQ masks/clear/status fields, PMA TX/RX/supervisor override signals, OCLA enables, and reserved bit ranges.

## Control Flow

There is no runtime control flow in this chunk. The preprocessor range also contains no conditional compilation, include directives, or include-guard logic. The only ordering is the generated hardware-register order:

1. Finish a RAWLANE0 RX control register whose shift lines are before this chunk.
2. Finish RAWLANE0 control and PCS override definitions.
3. Define the full RAWLANE1 register-field sequence.
4. Repeat the same sequence for RAWLANE2.
5. Start the RAWLANE3 PCS TX sequence.

Runtime sequencing, polling, delays, and lock ordering are implemented by the display driver code that includes this header and writes the corresponding DPCS registers.

## State And Data Effects

This chunk has no direct state effects. It does not allocate memory, read hardware, write hardware, mutate driver objects, or acquire locks.

The constants indirectly affect hardware state when consumers use them to assemble register values. The fields in this range target DPCS raw-lane digital PCS and PMA behavior, including transmitter and receiver reset/request handshakes, link rate/width/power state controls, MPLL enable/state selection, lane loopback, RX loss/adaptation/equalization, TX boosting/equalization, PMA override paths, continuous calibration/adaptation status, and interrupt masking/clearing. Incorrect values here would cause consumers to write the wrong bit positions within otherwise-correct registers.

## Dependencies

Visible and inferred dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h` supplies the matching `ixDPCSSYS_CR2_RAWLANE*` register offsets. This shift/mask chunk supplies only field layout.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c` directly includes both `dpcs_4_2_3_offset.h` and `dpcs_4_2_3_sh_mask.h`.
- `reg_helper.h` and related AMD display helper macros consume `_MASK` and `__SHIFT` naming conventions to build typed register-field accessors.
- Link encoder/resource code depends on DPCS register tables and mask/shift lists to map logical transmitter lanes to per-lane DPCS registers.
- Hardware register database generation is an external dependency. The source tree shows this as generated ASIC metadata; local code alone does not prove the field layout matches silicon documentation.

## Risks And Invariants

- Boundary risk: line 51047 starts with `_MASK` definitions for `DPCSSYS_CR2_RAWLANE0_DIG_RX_CTL_RX_DATA_EN_OVRD_CTL`; the comment and both `__SHIFT` definitions for this register are immediately before the requested range.
- Boundary risk: line 53461 ends before the rest of `DPCSSYS_CR2_RAWLANE3_DIG_PCS_XF_TX_OVRD_OUT`, including `RESERVED_15_5__SHIFT` and all masks.
- The expected generated invariant is that each visible field has one `__SHIFT` and one `_MASK`. The visible range is imbalanced by three because both chunk boundaries cut through register definitions.
- RAWLANE1 and RAWLANE2 are highly repetitive. A generation or copy/paste error can be hard to spot because most differences are only lane numbers and register prefixes.
- Reserved masks are part of the public macro set. Consumer code should avoid treating reserved fields as programmable semantics unless hardware documentation says otherwise.
- IRQ clear/status/mask fields must retain their exact bit positions. A wrong mask can clear, miss, or unmask the wrong DPCS lane event.
- PCS/PMA override fields are powerful test/control surfaces. Accidental use of override-enable bits can force reset, request, rate, width, boost, loopback, adaptation, or MPLL state away from normal hardware sequencing.
- This header must stay synchronized with `dpcs_4_2_3_offset.h`; correct bit fields applied to the wrong `ixDPCSSYS_CR2_RAWLANE*` offset would still produce invalid hardware programming.
- Macro names are globally visible after inclusion. Mixing incompatible DPCS ASIC-family shift/mask headers in one translation unit can cause macro redefinition conflicts or wrong field layouts.

## Unresolved Cross-Chunk References

- The start of `DPCSSYS_CR2_RAWLANE0_DIG_RX_CTL_RX_DATA_EN_OVRD_CTL`, including the register comment and `RX_DATA_EN_OVRD_CNT__SHIFT` / `INT_REF_TRCK_CNT__SHIFT`, is before this chunk.
- Earlier RAWLANE0 definitions for PCS TX/RX, FSM, IRQ, PMA, TX control, and RX control setup are outside this chunk.
- The remainder of `DPCSSYS_CR2_RAWLANE3_DIG_PCS_XF_TX_OVRD_OUT` follows this chunk, starting with `RESERVED_15_5__SHIFT` and then its mask definitions.
- Later RAWLANE3 PCS RX, FSM, IRQ, PMA, TX/RX control, and any subsequent file-level definitions are outside this range.
- Actual register offsets, base indices, and address spaces require the paired offset header and DPCS base definitions included by DCN316 resource code.
- Runtime users and sequencing are not visible in this macro-only slice; behavior depends on cross-file register tables and helper macros in the AMD display stack.


### chunk_13f117804db1_0023 lines 53462-55937

# Chunk Research: chunk_13f117804db1_0023

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 53462-55937

## Scope

This chunk is a generated-style slice of the AMD DPCS 4.2.3 shift/mask header. It contains preprocessor constants only: 2,112 `#define` lines and 364 visible register-comment markers in the requested range. There are no C functions, structs, enums, storage objects, inline helpers, conditionals, includes, or executable statements.

The range begins inside the `DPCSSYS_CR2_RAWLANE3_DIG_PCS_XF_TX_OVRD_OUT` register definition: the first five field shifts and the register comment are before the requested line range, while the reserved shift and all masks are inside the chunk. It then covers a large tail of the `RAWLANE3` digital PCS/FSM/IRQ/PMA/TX/RX register field map, complete `RAWAONLANE0` and `RAWAONLANE1` always-on analog lane field maps, and most of the `RAWAONLANE2` always-on analog lane field map. The range ends inside `DPCSSYS_CR2_RAWAONLANE2_DIG_LANE_XCVR_MODE_OVRD_IN`, after two shift definitions but before the reserved shift and masks.

## APIs And Data Defined

The exported API surface is the global macro namespace used by DPCS register programming code:

- `DPCSSYS_CR2_<BLOCK>__<FIELD>__SHIFT`: field bit position.
- `DPCSSYS_CR2_<BLOCK>__<FIELD>_MASK`: field bit mask.

Visible register families:

- `DPCSSYS_CR2_RAWLANE3_DIG_PCS_XF_*` fields for lane 3 PCS transmit/receive handshakes, override inputs/outputs, PCS inputs/outputs, RX adaptation status, TX pre/main/post direction readback, lane number, reserved registers, ATE overrides, RX equalization deltas, termination controls, RX phase calibration, master MPLL loop, and additional RX/TX override groups.
- `DPCSSYS_CR2_RAWLANE3_DIG_FSM_*` fields for FSM override control, memory/status monitors, fast RX startup/adaptation/calibration bypass controls, supply/TX/RX fast-state status, continuous calibration/adaptation status, fast flags, CR lock, TX DCC flags/status, OCLA, TX EQ update, common calibration status, and RX IQ phase offset.
- `DPCSSYS_CR2_RAWLANE3_DIG_IRQ_CTL_*` fields for RX/TX reset and request IRQs, rate/pstate/adaptation IRQs, lane transceiver-mode IRQs, phase-2 calibration IRQs, loopback IRQs, DCC on-demand IRQs, clear registers, and IRQ mask registers.
- `DPCSSYS_CR2_RAWLANE3_DIG_PMA_XF_*` fields for lane/supply/TX/RX PMA override and PMA input signals, receiver adaptation override output, MPHY override state, and lane RTUNE control.
- `DPCSSYS_CR2_RAWLANE3_DIG_TX_CTL_*` and `DPCSSYS_CR2_RAWLANE3_DIG_RX_CTL_*` fields for TX/RX FSM control, TX clock control, DCC/continuous adaptation status, LOS mask control, RX data-enable override, and OCLA/UPCS observation controls.
- `DPCSSYS_CR2_RAWAONLANE0_DIG_*`, `DPCSSYS_CR2_RAWAONLANE1_DIG_*`, and `DPCSSYS_CR2_RAWAONLANE2_DIG_*` fields for always-on analog lane telemetry and controls. Each lane block includes AFE/DFE offsets, adaptation FOM/done/status, DFE reference levels and taps, phase adjustment, MPLL coarse tune/status/disable, fast calibration flags, common calibration status, TX/RX disable overrides, LOS and signal-detect controls, RX PMA squelch/termination/sigdet overrides, calibration code registers, RX/TX DCC code/bank registers, MPLL background control, signal-detect output override/input readback, firmware config/calibration fields, lane transceiver mode override/readback, and RX/TX DCC/sigdet configuration.

The constants are 16-bit field layouts in this chunk; masks are expressed with `L` suffixes and generally use values from `0x0001L` through `0xFFFFL`. Several multi-bit fields are packed with adjacent enable bits, for example RX override fields with `*_OVRD_VAL` plus `*_OVRD_EN`, fast flag bit vectors, DCC calibration code fields, and firmware config byte lanes.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is generated register-map order:

1. Finish the already-open `RAWLANE3` TX override output register.
2. Define lane 3 PCS RX/TX, FSM, IRQ, PMA, TX control, RX control, and ATE/extended PCS field masks.
3. Define the complete `RAWAONLANE0` always-on analog lane block.
4. Define the complete `RAWAONLANE1` always-on analog lane block.
5. Define most of the `RAWAONLANE2` always-on analog lane block, ending mid-register.

Runtime sequencing, polling, and error handling are external to this header. Consumers choose these fields when composing values for MMIO reads/writes against matching DPCS offset macros.

## State And Data Effects

This chunk has no direct state effects. It does not read or write hardware, allocate memory, mutate driver state, take locks, or emit code.

The constants indirectly define hardware state transitions when used by AMDGPU register helpers. Incorrect definitions here could affect:

- Lane 3 PCS handshakes and overrides for RX/TX reset, request, data enable, loopback, adaptation, rate, width, pstate, low-power detect, clock sync, VCO/reference load values, and equalization controls.
- Lane 3 FSM and IRQ state observation/masking/clear behavior for reset/request/rate/pstate/adaptation/phase-calibration events.
- Lane 3 PMA interface control for transmitter, receiver, supply, MPHY, RTUNE, and adaptation signals.
- Always-on analog lane calibration and telemetry for lanes 0, 1, and 2, including AFE/DFE offsets, DCC calibration, signal detect, squelch, termination, VREF, MPLL, lane mode, firmware configuration, and fast-calibration bypass flags.

Reserved masks are part of the visible data contract. Consumers doing read-modify-write operations must avoid treating reserved fields as safe software-controlled state unless hardware documentation explicitly allows it.

## Dependencies

Visible and inferred dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h` supplies matching `ixDPCSSYS_CR2_*` register offset macros, for example lane 3 PCS RX override offsets around `0x3305` and `RAWAONLANE2_DIG_FW_ADPT_CONFIG` at `0x424c`.
- Other DPCS shift/mask headers such as `dpcs_3_1_4_sh_mask.h`, `dpcs_4_2_0_sh_mask.h`, and `dpcs_4_2_2_sh_mask.h` contain highly similar macro layouts. They are useful comparison points, but consumers must include the ASIC-specific header matching the active register map.
- AMDGPU register access layers and display/link management code depend on this header as register metadata. This file alone does not show call sites, because the macros are typically fed through generated register tables, `REG_SET`/`REG_UPDATE`-style helpers, or ASIC-specific include selections.
- The hardware register database/generator is an external source of truth. The local source proves the generated contract present in the tree, not that every field matches silicon documentation.

## Risks And Invariants

- Boundary risk at the start: lines 53456-53461 contain the `DPCSSYS_CR2_RAWLANE3_DIG_PCS_XF_TX_OVRD_OUT` comment and non-reserved shift fields, but the requested chunk begins at line 53462. This chunk therefore contains masks for fields whose corresponding shifts are partially outside the range.
- Boundary risk at the end: `DPCSSYS_CR2_RAWAONLANE2_DIG_LANE_XCVR_MODE_OVRD_IN` continues after line 55937 with the reserved shift and all masks. A consumer of only this chunk report should not assume that register is fully visible here.
- The macro namespace is global after inclusion. Mixing incompatible ASIC-generation headers in one translation unit can create duplicate macro definitions or silently use the wrong field layout.
- Shift/mask pairs must stay synchronized. A correct mask with a stale shift, or vice versa, corrupts field encoding while still compiling cleanly.
- Offset and shift/mask headers must stay synchronized. A correct field layout applied to the wrong `ixDPCSSYS_CR2_*` address is still a hardware programming bug.
- The register names are highly repetitive across lanes and generations. Copy/generator drift is hard to review manually because many adjacent blocks differ only by lane number or suffix.
- Many fields are override enables paired with override values. Setting a value bit without its enable bit may be inert; setting an enable bit with an unintended value may force hardware out of its normal FSM-controlled behavior.
- IRQ clear/mask fields are particularly sensitive because naming alone does not reveal write-one-to-clear, level/edge, or read side effects. Those semantics are outside this header.
- Calibration, DCC, signal-detect, MPLL, and DFE/AFE fields can affect link bring-up and signal integrity. Bad values may produce intermittent display failures rather than deterministic software errors.
- Reserved field masks cover large portions of many registers. Read-modify-write code should preserve reserved bits unless the hardware sequence states otherwise.

## Unresolved Cross-Chunk References

- The beginning of `DPCSSYS_CR2_RAWLANE3_DIG_PCS_XF_TX_OVRD_OUT` is before this range at lines 53456-53461.
- The preceding `DPCSSYS_CR2_RAWLANE3_DIG_PCS_XF_TX_PCS_IN` register is immediately before the range and likely belongs to the same lane 3 PCS transfer interface sequence.
- The remainder of `DPCSSYS_CR2_RAWAONLANE2_DIG_LANE_XCVR_MODE_OVRD_IN` is after this range at lines 55938-55941.
- The next `DPCSSYS_CR2_RAWAONLANE2_DIG_LANE_XCVR_MODE_IN`, `RX_SIGDET_CONFIG`, `TX_DCC_CONFIG`, and subsequent lane blocks continue after this chunk.
- File-level license text, include guards, earlier lane/register blocks, later register blocks, and the final `#endif` are outside the requested range.
- Actual access sequences, delays, lock ordering, polling loops, and interrupt handling are unresolved here and must be recovered from consumer driver code and hardware documentation.


### chunk_58bb51caf809_0024 lines 55938-58401

# Chunk Research: chunk_58bb51caf809_0024

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 55938-58401

## Scope

This chunk is a middle slice of the generated AMD DPCS 4.2.3 shift/mask header. It contains C preprocessor constants for bit positions and bit masks in DPCSSYS CR2 RAWAON lane, supervisor, analog PLL, rtune, and generic LANEX ASIC override/status registers.

The range is data-only header content. It defines no functions, structs, enums, storage, or executable logic. The visible API consists of `#define` constants with names shaped as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. These constants are meant to pair with register offsets from `dpcs_4_2_3_offset.h`; the chunk itself does not define addresses.

The requested slice begins inside the prior `DPCSSYS_CR2_RAWAONLANE2_DIG_LANE_XCVR_MODE_OVRD_IN` block and ends inside `DPCSSYS_CR2_LANEX_DIG_ASIC_RX_OVRD_OUT_0`, before that register's mask constants and the following `LANEX_DIG_ASIC_LANE_ASIC_IN` block.

## APIs And Data Defined

- The public macro API contains 2,140 `#define` lines in this range: 1,179 `__SHIFT` macros and 961 `_MASK` macros.
- The field macros describe 16-bit register layouts. Most masks have `L` suffixes and values from `0x0001L` through `0xFFFFL`; this DPCS 4.2.3 header uses compact 16-bit masks in this chunk.
- The visible macro families are:
  - `DPCSSYS_CR2_RAWAONLANE2_*`: trailing lane-2 lane-transceiver mode override, lane-transceiver mode input, RX signal-detect config, and TX DCC config fields.
  - `DPCSSYS_CR2_RAWAONLANE3_*`: complete lane-3 RAWAON digital field definitions for RX adaptation, DFE offsets, MPLL coarse tune, startup/power status, fast flags, signal detect, calibration, DCC, firmware config, and lane mode control.
  - `DPCSSYS_CR2_RAWAONLANEX_*`: the generic RAWAON lane-X version of the same field layout seen for lane 3, with identical register themes and mostly identical bit positions.
  - `DPCSSYS_CR2_SUPX_DIG_*`: supervisor digital control/status fields for ID code, reference clock overrides, MPLLA/MPLLB clock overrides, MPLL override and ASIC input mirrors, supervisor override output, level and bandgap controls, PLL power-control state, clock/reset timers, rtune control/status, analog override outputs, and analog status.
  - `DPCSSYS_CR2_SUPX_ANA_*`: analog supervisor fields for prescaler, rtune, bandgap, MPLLA/MPLLB misc/override/ATB/control/reserved registers.
  - `DPCSSYS_CR2_LANEX_DIG_ASIC_*`: beginning of generic lane-X ASIC-side override fields for lane loopback, TX override inputs/outputs, RX override inputs, RX equalization override inputs, and the first RX override output register.
- Count by visible prefix: 17 lane-2 RAWAON defines, 416 lane-3 RAWAON defines, 416 generic RAWAONLANEX defines, 855 SUPX digital defines, 214 SUPX analog defines, and 222 LANEX digital ASIC defines.

Notable field groups include:

- RX adaptation and DFE state: `RX_ADPT_ATT`, `RX_ADPT_VGA`, `RX_ADPT_CTLE`, `RX_ADPT_DFE_TAP1` through `TAP5`, `RX_ADAPT_DONE`, DFE even/odd reference levels, data/error/bypass VDAC offsets, IQ phase adjust, and adaptation control registers.
- Fast path and calibration switches: `FAST_FLAGS` and `FAST_FLAGS_2` bits for startup, RX adaptation, AFE/DFE/bypass/reflvl/IQ calibration, TX/RX DCC calibration, VPHUD/VREF calibration, RX signal-detect calibration, VCO wait/calibration, and TX common-mode/RX-detect shortcuts.
- Signal detect and LOS: `RX_SIGDET_CONFIG`, `RX_SIGDET_FILT_CTRL`, `RX_SIGDET_CAL`, HF/LF code registers, `SIGDET_OUT_OVRD`, and `SIGDET_OUT_IN`.
- PLL and clock controls: MPLLA/MPLLB coarse tune, supervisor refclk selection, divided/HDMI clock overrides, MPLL override inputs, SSC peak/step size, charge-pump overrides, MPLL power-control status/timers/calibration, and spread-type fields.
- Analog and tuning controls: bandgap, prescaler, rtune target/stat values, TX calibration code, PLL control bits, PLL reserved fields, and analog override output mirrors.
- ASIC lane interface overrides: TX/RX request/data-enable/pstate/rate/width/PLL-selection/de-emphasis/pre/post-cursor/electrical-idle/reset/invert/termination/equalization fields, plus corresponding override-enable bits.

## Control Flow

There is no runtime control flow in this chunk. The practical flow is compile-time and macro-substitution based:

1. A display resource file, including `dcn316_resource.c`, includes `dpcs_4_2_3_offset.h` and `dpcs_4_2_3_sh_mask.h`.
2. DPCS register tables and helper macros paste register and field tokens into the generated offset, shift, and mask macro names.
3. Runtime code uses the resulting constants when reading, writing, or updating MMIO fields for DisplayPort/PHY/DPCS bring-up, clocking, training, calibration, and lane control.

Wrong values in this chunk would not change C control flow directly, but they would make later register-field updates operate on the wrong bits. That can change hardware behavior during link setup, calibration, PLL programming, reset sequencing, signal detection, or TX/RX override handling.

## State And Data Effects

- The chunk itself has no mutable state and performs no I/O.
- Its constants describe mutable hardware state accessed elsewhere through MMIO.
- RAWAON lane fields expose per-lane receiver adaptation state, DFE calibration values, signal-detect results/configuration, lane mode, DCC calibration, firmware adaptation knobs, and power-up status.
- SUPX digital and analog fields expose shared/supervisor state for reference clocks, PLLs, bandgap, rtune, analog test/override paths, MPLL power-control state machines, timer thresholds, and calibration status.
- LANEX ASIC fields expose generic lane control and observation state at the PHY/ASIC boundary, including overrideable TX/RX requests, pstate/rate/width, polarity inversion, low-power detect, reset, termination, equalization, loopback, and acknowledgement/status bits.
- Many fields come in value plus `*_OVRD_EN` pairs. Consumers must set both consistently when forcing hardware inputs; setting only a value bit without the enable bit generally leaves the hardware-controlled path active.

## Dependencies

- This header is included by `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c` together with `dpcs_4_2_3_offset.h`.
- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h`; it supplies `ixDPCSSYS_*` register addresses that pair with these field masks and shifts.
- Consumers are expected to use AMD display register access/update helpers and token-pasting register-table macros from the DC/DIO/DPCS code. This chunk only supplies field metadata.
- Neighbor generated DPCS headers, such as `dpcs_4_2_0_sh_mask.h`, `dpcs_4_2_2_sh_mask.h`, and DCN-integrated variants, define similar field names. Similarity is useful for comparison but not authoritative for this ASIC.
- The source database or generator for these ASIC register definitions is not present in the chunk; numeric fields should be treated as generated hardware contracts.

## Risks And Invariants

- The central invariant is exact field layout fidelity. A wrong shift or mask can silently write a neighboring control bit in hardware while still compiling cleanly.
- Shift and mask macros for the same field must remain paired. For example, multibit fields such as `REF_CLK_RANGE`, `PSTATE`, `RATE`, `WIDTH`, `TX_VBOOST_LVL`, `TX_EQ_MAIN`, `EQ_DFE_TAP1`, and `EQ_DFE_TAP2` rely on the mask width matching the shift.
- Reserved masks are part of the documented layout and should not be reused casually. Some reserved fields occupy high bits such as `RESERVED_15_13`, `RESERVED_15_10`, or `RESERVED_15_9`.
- RAWAONLANE3 and RAWAONLANEX blocks are highly repetitive. Mechanical edits can easily update one instance but not the generic lane-X variant, or vice versa.
- MPLLA and MPLLB supervisor blocks are paired with nearly identical shapes. Copy/paste errors between A and B PLL fields would compile but direct writes to the wrong PLL control path.
- Override fields often have paired value and enable bits. Software sequencing must preserve expected ordering around reset, power, PLL, and signal-detect controls.
- The chunk includes both input override registers and output/status mirrors. Treating status fields as writable controls, or treating override inputs as passive status, would be a caller-side bug.
- Local validation must account for chunk boundaries: the first visible lines are not the start of a register block, and the last visible register block is incomplete.

## Unresolved Cross-Chunk References

- Lines before 55938 contain the beginning of `DPCSSYS_CR2_RAWAONLANE2_DIG_LANE_XCVR_MODE_OVRD_IN` and earlier lane-2 RAWAON field definitions. This chunk only sees that block's final reserved shift and masks.
- Lines after 58401 contain the remaining `DPCSSYS_CR2_LANEX_DIG_ASIC_RX_OVRD_OUT_0` shifts/masks and subsequent generic LANEX ASIC input/status blocks.
- Address definitions for every register named here are outside this chunk in `dpcs_4_2_3_offset.h`; absolute MMIO addresses cannot be derived from this chunk alone.
- Runtime users of these exact field macros are outside the requested range. The chunk shows the hardware field API, but not the driver sequences that decide when to program or poll each field.
- The generated source of truth for field widths, reserved bits, and ASIC-version differences is not visible, so cross-version differences must be verified against the corresponding offset/sh-mask headers or hardware database rather than inferred from names alone.


### chunk_cb88684eb1c0_0025 lines 58402-60825

# Chunk Research: chunk_cb88684eb1c0_0025

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 58402-60825

## Scope

This chunk is a middle slice of the generated DPCS 4.2.3 shift/mask header for AMD display PHY/DPCS registers. It is entirely C preprocessor data: no functions, structs, enums, inline helpers, or executable statements are defined here.

The visible range covers `DPCSSYS_CR2` lane and raw-lane field definitions. It starts inside the `DPCSSYS_CR2_LANEX_DIG_ASIC_RX_OVRD_OUT_0` register block and ends inside the `DPCSSYS_CR2_RAWLANEX_DIG_IRQ_CTL_IRQ_MASK` block. Within those boundaries it defines field shifts and masks for ASIC lane input/output, TX/RX power control, TX/RX calibration, CDR/VCO, RX adaptation and statistics, analog override/status registers, raw PCS transfer blocks, FSM fast-calibration/status registers, and the first RX IRQ status/clear/mask fields.

## APIs And Data Defined

- The public API is a set of `#define` macros named like `DPCSSYS_CR2_<REGISTER>__<FIELD>__SHIFT` and `DPCSSYS_CR2_<REGISTER>__<FIELD>_MASK`.
- The range contains 2,159 preprocessor definitions: 1,150 `__SHIFT` constants and 1,009 `_MASK` constants. The count difference is expected because the chunk begins and ends in the middle of register blocks.
- Shift constants encode bit positions in hexadecimal, commonly `0x0` through `0xf`.
- Mask constants encode bit coverage, usually as 16-bit `L` constants such as `0x0001L`, `0x00C0L`, or `0xF800L`.
- Register comments beginning with `//DPCSSYS_CR2_...` delimit generated register groups. These comments are not executable, but they are useful structure for the paired shift/mask definitions.

Major visible register families include:

- ASIC lane interface: `LANE_ASIC_IN`, `TX_ASIC_IN_*`, `TX_ASIC_OUT`, `RX_ASIC_IN_*`, `RX_ASIC_OUT_0`, RX EQ and RX CDR/VCO ASIC inputs.
- ASIC override registers: RX override output continuation, RX override input 6, TX override input/output continuation, and OCLA enable bits.
- TX power and calibration: TX P-state programming for P0/P0S/P1/P2, TX power-up timing, TX DCC CR-bank address/data, DAC control/range/select/ack/address, TX clock align, and TX LBERT control.
- RX power, calibration, and adaptation: RX P-states, RX power-up timing, VCO calibration control/time/status, CDR controls/status, DPLL frequency bounds, adaptation configuration, adaptation reset, equalizer status, DAC control selection, and CR-bank access.
- RX statistics: load value, data mask, match controls, stat controls, sample/count registers, calibration compensation clock control, and stat stop.
- MPHY and analog controls: RX PWM and termination controls, TX/RX analog override outputs, TX EQ override outputs, RX VCO/AFE/CTLE/scope/slicer/IQ/calibration controls, analog status, signal detect overrides, TX DCC DAC override outputs, and per-lane analog TX/RX test/measurement registers.
- Raw PCS transfer interface: TX/RX PCS override inputs, PCS inputs/outputs, RX adaptation ack/FOM, TX pre/main/post direction feedback, lane number, ATE override input, RX EQ delta/IQ overrides, TX/RX termination controls, and RX phase-2 calibration.
- Raw-lane FSM and IRQ controls: FSM override/status/monitoring, one-bit fast calibration gates, common calibration status, fast flag aggregation, CR locks, TX DCC flags/status, TX EQ update flag, RX IQ phase offset, RX IRQ status bits, RX IRQ clear bits, and the beginning of IRQ mask bits.

## Control Flow

There is no runtime control flow in this chunk. The macros are compile-time constants consumed by register access helpers and token-pasting register-list macros.

The hardware workflows represented by the fields do have sequencing implications in consumers:

1. DPCS register tables include the matching `dpcs_4_2_3_offset.h` addresses and this file's shift/mask definitions.
2. Register helper macros combine an address macro with a shift/mask pair to read, write, or update a field.
3. Higher-level display/link code can then drive lane reset, request/ack handshakes, rate/width/P-state changes, TX/RX enablement, VCO/CDR calibration, equalization/adaptation, test modes, and interrupt clear/mask handling.

Any bad shift or mask can redirect a field update within the correct register, so the indirect control-flow effect is hardware state corruption rather than ordinary C branching.

## State And Data Effects

- The chunk has no mutable C state and performs no reads or writes by itself.
- Its constants describe bit-level state inside DPCS hardware registers.
- TX state covered here includes reset, invert, data enable, request, low-power disable, P-state, rate, width, MPLL selection, detect-RX request, disable, beacon, async TX, main/pre/post cursor values, power-up timing, clock alignment, LBERT, DCC DAC controls, analog TX overrides, termination codes, and DCC measurement controls.
- RX state covered here includes reset, invert, data enable, request, low-power disable, P-state, rate, width, adaptation AFE/DFE enable, CDR tracking/SSC, alignment, termination, EQ attenuation/gain/CTLE/DFE taps, VCO load/reference values, PWM/termination controls, VCO calibration, CDR/DPLL controls, adaptation configuration/status, slicer/DAC levels, statistics, analog RX overrides, signal detect, and IQ phase controls.
- Raw PCS/FSM state includes PCS override values and override-enable bits, PCS inputs/outputs, lane identity, ATE override controls, RX phase-2 calibration controls, fast calibration enables, common calibration done/init flags, CR locks, TX DCC state, and IRQ status/clear/mask bits.
- Reserved fields are explicitly named and masked. Consumers should preserve them unless hardware documentation says otherwise.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c` includes both `dpcs/dpcs_4_2_3_offset.h` and this `dpcs/dpcs_4_2_3_sh_mask.h` header.
- The same resource file defines `DPCS_BASE__INST0_SEG*` base constants and builds DPCS register/mask lists through `DPCS_DCN31_REG_LIST(id)`, `DPCS_DCN31_MASK_SH_LIST(__SHIFT)`, and `DPCS_DCN31_MASK_SH_LIST(_MASK)`.
- The matching offset dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h`; for visible examples, it defines indexed addresses such as `ixDPCSSYS_CR2_LANEX_DIG_ASIC_TX_ASIC_IN_0` and `ixDPCSSYS_CR2_RAWLANEX_DIG_IRQ_CTL_IRQ_MASK`.
- Higher-level DPCS consumers live under AMD display link/resource code, especially DCN 3.1-style DIO/HPO/link encoder register-list and mask-list macros. This chunk supplies field positions; those consumers supply register instances and MMIO access flow.
- Neighbor generated DPCS headers such as `dpcs_4_2_0_sh_mask.h`, `dpcs_4_2_2_sh_mask.h`, and `dpcs_3_1_4_sh_mask.h` contain closely related field maps, but this file is the DPCS 4.2.3 contract used by DCN 3.1.6 resource code.

## Risks And Invariants

- Numeric fidelity is the key invariant. A single wrong shift or mask can make a register update touch the wrong hardware bit while still compiling cleanly.
- Shift and mask definitions must remain paired for each field. This range intentionally has incomplete pairs at both boundaries because it starts inside `DPCSSYS_CR2_LANEX_DIG_ASIC_RX_OVRD_OUT_0` and ends before the rest of `DPCSSYS_CR2_RAWLANEX_DIG_IRQ_CTL_IRQ_MASK`.
- The `DPCSSYS_CR2` prefix, register name, double-underscore field separator, and `__SHIFT`/`_MASK` suffixes are API, not formatting. Token-pasting consumers depend on exact spelling.
- Most masks are 16-bit even when similar DPCS 4.2.0 definitions use wider-looking zero-padded constants. Width/format changes should not be treated as semantic changes unless the numeric field coverage changes.
- Reserved masks are part of the hardware contract. Write helpers should avoid modifying reserved bits unless explicitly required by a documented workaround.
- Many override registers pair a value bit/field with an `*_OVRD_EN` bit. Programming an override value without its enable bit, or leaving an enable bit set unintentionally, can change PHY behavior during normal link training or power transitions.
- IRQ clear and IRQ mask registers are separate from IRQ status registers. Confusing `*_IRQ`, `*_IRQ_CLR`, and `*_IRQ_MSK` fields can either miss events or suppress future events.
- Manual edits are high risk because the file is generated and broad. Regeneration from the authoritative register database is safer than local hand edits.

## Unresolved Cross-Chunk References

- Lines before 58402 contain the beginning of `DPCSSYS_CR2_LANEX_DIG_ASIC_RX_OVRD_OUT_0`, including earlier shift definitions for `ACK`, `ACK_OVRD_EN`, `ADAPT_STS`, `ADAPT_STS_OVRD_EN`, `RX_ASYNC_DATA`, and `RX_ASYNC_DATA_OVRD_EN`.
- Lines after 60825 contain the remainder of `DPCSSYS_CR2_RAWLANEX_DIG_IRQ_CTL_IRQ_MASK`, including more IRQ mask shifts, all visible masks for that register, and subsequent IRQ/PCS/FSM definitions.
- Absolute register addressing requires the companion offset header and DPCS base segment definitions; this chunk only defines field positions and masks.
- The actual runtime sequences for link training, power state transitions, RX adaptation, calibration, and interrupt handling are outside this chunk in AMD display resource, DIO, HPO, link encoder, and register-helper code.
- The generator input or hardware register database that explains reserved fields, analog tuning ranges, and lane/raw-lane block ordering is not visible in this requested range.


### chunk_3ef03d91160c_0026 lines 60826-63253

# Chunk Research: chunk_3ef03d91160c_0026

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 60826-63253

## Scope

This chunk is a generated AMD DPCS 4.2.3 register shift/mask header slice. It contains only preprocessor constants: no C functions, data structures, or executable statements. The visible API is a large set of `#define` names that encode bit positions (`__SHIFT`) and bit masks (`_MASK`) for DPCS hardware registers.

The line range starts inside `DPCSSYS_CR2_RAWLANEX_DIG_IRQ_CTL_IRQ_MASK` and ends inside `DPCSSYS_CR3_LANE0_ANA_TX_OVRD_MEAS`, so both boundary register groups are incomplete in this chunk.

## APIs

- CR2 raw lane interrupt-control macros cover interrupt mask/status/clear fields for RX request/rate/pstate/adapt/reset, lane transceiver mode, phase-2 calibration, RX-to-TX serial loopback, DCC on-demand, TX reset, and TX request. These expose one-bit interrupt status, clear, and mask fields plus reserved ranges.
- CR2 raw lane PMA/PCS crossbar macros expose lane/supervisor/TX/RX override inputs and outputs, PMA acknowledgements, MPHY overrides, RX adaptation override, TX/RX FSM control/status, OCLA/UPCS observation controls, ATE RX/TX override inputs, master MPLL loop selection, and PCS TX/RX override outputs.
- A new address block begins at line 61283: `dpcssys_cr3_rdpcstxcrind`. Within this block, CR3 supervisor digital macros expose ID code fields, reference clock overrides, MPLLA/MPLLB divider and HDMI clock overrides, PLL override inputs, spread-spectrum peak/step fields, charge pump fields, supervisor state overrides, prescaler/lane-level overrides, ASIC input mirrors, and bandgap/CP mirror fields.
- CR3 supervisor analog macros expose prescaler, RTUNE, bandgap, MPLLA/MPLLB miscellaneous controls, MPLLA/MPLLB override/ATB/control/reserved fields, MPLL power-control override/status/timer/calibration/DAC fields, SSC spread type fields, clock/reset power-up timers, RTUNE configuration/status/set-value fields, and analog output override/status fields for MPLL, RTUNE, bandgap, and PMIX.
- CR3 lane0 ASIC macros expose lane loopback and ACJTAG override fields; TX request, pstate, rate, width, MPLLB selection, data enable, beacon, async, reset, PMA data, DCC, clock-state, shift, and acknowledgement override fields; RX request/rate/reset/clock/data/adaptation/loopback output fields; and mirrored ASIC input/output status fields.
- CR3 lane0 TX power-control macros define P0, P0S, P1, and P2 state programming bits for analog refgen, VCM hold, clock/word-clock, reset, serial enable, digital clock, data enable, RX detect, vboost, and DCC compensation calibration. The same section defines TX power-up timing fields and DCC calibration bank/DAC control fields.
- CR3 lane0 TX/RX diagnostic macros expose TX clock alignment and LBERT controls, RX stat load/mask/match fields, stat/correlation source and shift selection, sampling windows, counter registers, calibration compare clock controls, and stat stop control.
- CR3 lane0 analog TX macros define analog TX override fields, termination code override, termination clock override, TX equalization override, analog status bits, TX DCC DAC override fields, fast-start/clock-loopback/ACJTAG override fields, and the first shift-only fields for `DPCSSYS_CR3_LANE0_ANA_TX_OVRD_MEAS`.

## Control Flow

There is no software control flow in this chunk. The effective flow is imposed by hardware register programming:

- Consumers select a register offset from the paired `dpcs_4_2_3_offset.h` `ixDPCSSYS_*` definitions and combine it with this chunk's `__SHIFT` and `_MASK` field constants.
- Most override groups follow a value-plus-enable pattern, for example `*_OVRD_VAL` paired with `*_OVRD_EN`. Correct sequencing generally requires writing the value field before asserting the override-enable field.
- Interrupt handling is represented as status, mask, and clear register groups. Driver code must read status bits, use mask bits to suppress unwanted interrupts, and use the matching `*_IRQ_CLR` bit to acknowledge latched events.
- Power/clock/PLL/DCC groups imply hardware sequencing dependencies: ref clocks and bandgap/prescaler state feed MPLLA/MPLLB setup; PLL outputs feed lane TX/RX state; TX PSTATE and power-up timers govern analog/digital enable timing; DCC DAC request/update/ack fields require request/ack handshakes.

## State

- This header declares no software-owned state.
- Hardware state represented here includes interrupt latch/mask/clear state, PMA/PCS override state, supervisor reference-clock and PLL state, MPLLA/MPLLB analog and digital calibration state, RTUNE calibration state, lane0 TX/RX override and mirror state, TX power-state programming, DCC DAC calibration state, RX statistic counters, and analog TX equalization/termination/DCC state.
- Reserved masks such as `RESERVED_15_*` identify bits that should be preserved or avoided by register writers. Many registers are 16-bit field maps with masks ending in `L`.
- Some fields are wide multi-bit values split across adjacent registers, such as MPLL SSC peak/step fields, TX VCM/vboost timing fields, TX EQ leg pull enable/direction fields, and RX stat pattern/mask fields.

## Dependencies

- Depends on the paired offset header `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h`, which gives the `ixDPCSSYS_*` register addresses corresponding to these field masks.
- Included by `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c` together with `dpcs_4_2_3_offset.h`, making this part of the DCN 3.1.6 resource register definition surface.
- Depends on AMD display register-access macros outside this chunk that use the conventional generated naming scheme: register name plus field name plus `__SHIFT`/`_MASK`.
- Adjacent generated DPCS versions (`dpcs_4_2_0`, `dpcs_4_2_2`, `dpcs_3_1_4`) contain matching or similar register groups, useful for cross-checking generated values but not authoritative for this ASIC revision.
- The hardware contract is external to the source tree slice: meanings such as DCC, RTUNE, MPLLA/MPLLB, PMA, PCS, ATE, OCLA, LBERT, and ACJTAG are register-interface concepts, not defined in this header.

## Risks

- Because this is generated register metadata, a wrong shift or mask silently causes bad hardware programming. The most sensitive fields in this chunk are PLL, clock, reset, power-state, DCC, TX equalization, termination, and analog override controls.
- The chunk starts after the first four `DPCSSYS_CR2_RAWLANEX_DIG_IRQ_CTL_IRQ_MASK` shift fields. Any per-register review that treats this chunk alone as complete would miss `RX_REQ_IRQ_MSK`, `RX_RATE_IRQ_MSK`, `RX_PSTATE_IRQ_MSK`, and `RX_ADAPT_REQ_IRQ_MSK` shifts from the previous lines.
- The chunk ends before the rest of `DPCSSYS_CR3_LANE0_ANA_TX_OVRD_MEAS`; mask coverage and following TX analog measurement/power/ATB registers are outside this range.
- Many registers include `*_OVRD_EN` bits. Setting enable bits without a valid paired value can force unintended clocks, resets, data enables, PLL selections, loopbacks, or analog controls.
- Interrupt clear bits are single-bit write targets. Treating them like ordinary persistent status bits can clear interrupts unintentionally or fail to acknowledge latched events.
- Reserved bit masks are present throughout. Full-register writes that do not preserve reserved bits can alter undocumented hardware behavior.
- Several field groups encode multi-register values or handshakes. For example, DCC DAC select/request/update/ack fields and split timing/equalization fields require higher-level code to maintain ordering and combine pieces correctly.
- `DPCSSYS_CR3_SUP_DIG_IDCODE_LO` and `DPCSSYS_CR3_SUP_DIG_IDCODE_HI` expose only `DATA__SHIFT` in this visible slice, with no matching `_MASK` nearby. Consumers may need to treat the full register as data or consult adjacent/generated sources.

## Unresolved Cross-Chunk References

- The full beginning of `DPCSSYS_CR2_RAWLANEX_DIG_IRQ_CTL_IRQ_MASK` is immediately before this range and is required for a complete description of that register.
- The remainder of `DPCSSYS_CR3_LANE0_ANA_TX_OVRD_MEAS` and subsequent lane0 analog TX measurement/power/ATB register groups are immediately after this range.
- The generated header prologue, include guard, and earlier/later address blocks are outside this chunk.
- Actual read/write sites are mostly hidden behind AMD display register-access macros and resource tables; this chunk alone does not show which fields are exercised at runtime.
- Hardware sequencing rules for MPLL, RTUNE, DCC, PSTATE, analog TX equalization, and interrupt clearing must be confirmed against the display driver code and hardware documentation outside this line range.


### chunk_557b746a7f81_0027 lines 63254-65664

# Chunk Research: chunk_557b746a7f81_0027

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 63254-65664

## Scope

This chunk is a generated AMD DPCS 4.2.3 register shift/mask header section. It contains preprocessor constants only: each register field has a `__SHIFT` macro and, when visible in the range, a matching `MASK` macro. There are no functions, structs, enums, inline helpers, branches, or runtime statements in this chunk.

The range starts inside the `DPCSSYS_CR3_LANE0_ANA_TX_OVRD_MEAS` register definition, after its field shift macros and at its reserved mask. It then covers the tail of CR3 lane 0 analog TX registers, nearly all CR3 lane 1 digital and analog TX/RX field masks, and the beginning of CR3 lane 2 digital ASIC override definitions. The range ends at `DPCSSYS_CR3_LANE2_DIG_ASIC_LANE_ASIC_IN`, before the rest of lane 2 ASIC input/output and analog definitions.

## APIs And Register Surface

The API surface is the macro namespace exported by the header. Consumers include this header with the matching offset header, then use the `DPCSSYS_*__FIELD__SHIFT` and `DPCSSYS_*__FIELD_MASK` constants to compose register reads/writes through AMD display register helpers.

Major groups visible in this chunk:

- `DPCSSYS_CR3_LANE0_ANA_TX_*`: lane 0 analog TX power, alternate bus, ATB measurement, DCC DAC/control, termination code, override clock, miscellaneous TX tuning, and reserved registers.
- `DPCSSYS_CR3_LANE1_DIG_ASIC_*`: lane 1 digital/ASIC override and observed ASIC wiring for lane loopback, TX control, RX control, equalization, CDR/VCO load values, ACK/status outputs, and OCLA.
- `DPCSSYS_CR3_LANE1_DIG_TX_PWRCTL_*`: TX pstate definitions for P0/P0S/P1/P2, TX power-up timing registers, and DCC CR-bank/DAC control registers.
- `DPCSSYS_CR3_LANE1_DIG_TX_CLK_ALIGN_*` and `DPCSSYS_CR3_LANE1_DIG_TX_LBERT_*`: TX clock alignment and LBERT control fields.
- `DPCSSYS_CR3_LANE1_DIG_RX_PWRCTL_*`: RX pstate and RX power-up timing fields.
- `DPCSSYS_CR3_LANE1_DIG_RX_VCOCAL_*`: RX VCO calibration control, timing, and status fields.
- `DPCSSYS_CR3_LANE1_DIG_RX_CDR_*` and `DPCSSYS_CR3_LANE1_DIG_RX_DPLL_*`: RX CDR controls/status and DPLL frequency/bound fields.
- `DPCSSYS_CR3_LANE1_DIG_RX_ADPTCTL_*`: RX adaptation configuration, reset, ATT/VGA/CTLE/DFE status, slicer/VDAC offsets, DAC selector, and CR-bank access fields.
- `DPCSSYS_CR3_LANE1_DIG_RX_STAT_*`: RX statistic/match/control/sample/counter fields and calibration clock control.
- `DPCSSYS_CR3_LANE1_DIG_MPHY_*`: MPHY RX PWM, term low-speed, and analog PWM clock-stable count fields.
- `DPCSSYS_CR3_LANE1_DIG_ANA_*`: digital-to-analog override outputs and analog status for TX, RX, VCO, calibration, DAC control, AFE/CTLE, scope, slicer, IQ phase/sense, signal-change enable, term-code clock, MPHY, sigdet, and TX DCC DAC.
- `DPCSSYS_CR3_LANE1_ANA_TX_*` and `DPCSSYS_CR3_LANE1_ANA_RX_*`: lane 1 analog TX/RX local fields for power, ATB measurement, DCC, termination, clocking, slicer, signal detect, calibration, and reserved regions.
- `DPCSSYS_CR3_LANE2_DIG_ASIC_*`: initial lane 2 digital ASIC lane/TX/RX override fields through `RX_OVRD_OUT_0` and the first `LANE_ASIC_IN` fields.

The chunk contains 2,176 `#define` lines over 236 unique register names.

## Control Flow

There is no local control flow. The only sequencing is declarative:

- Comment lines identify a register.
- A run of `__SHIFT` macros names the bit offset of each field.
- A run of `MASK` macros names the bitmask for the same fields.
- Reserved and `NC*` fields are included so generated code can preserve or clear bit ranges consistently with the register specification.

Runtime control flow is created in external AMD display code that includes this header and passes these macros to register access helpers. In this tree, `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c` includes `dpcs/dpcs_4_2_3_offset.h` and this `dpcs_4_2_3_sh_mask.h`; the offset header supplies `ixDPCSSYS_*` addresses while this chunk supplies field encoding.

## State And Data

The state represented here is hardware register layout state, not C program state. Each field macro encodes one of:

- Boolean control/status bits such as `REQ`, `ACK`, `RESET`, `DISABLE`, `INVERT`, `DATA_EN`, `CLK_RDY`, loopback enable, override-enable, and pstate/rate/width selectors.
- Multi-bit tuning values such as TX pre/main/post cursor, DCC DAC selection/range, CDR phase detector settings, DPLL frequency bounds, VCO load values, adaptation thresholds, DFE tap values, slicer levels, and statistic counters.
- Analog measurement and test bus selectors such as ATB, JTAG, calibration muxes, DAC control, phase adjust, scope, and sigdet fields.
- Reserved or non-connected fields whose masks document bit ownership even when software should not use them semantically.

Most field masks are 16-bit values ending in `L`, matching the visible CR lane register field widths. Nearby older DPCS variants sometimes use wider-looking `0x0000....L` literals for equivalent masks, so preserving the literal style in this file matters for generated-header consistency even when the numeric value is the same.

## Dependencies

Direct dependencies are preprocessor-level:

- The matching address definitions live in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h`.
- The header is included by `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c`, which selects this DPCS register layout for DCN 3.1.6 resource code.
- Display register helper macros and structures outside this chunk consume the `_MASK` and `__SHIFT` names by token concatenation or explicit macro references. The visible nearby link-encoder headers define DPCS mask/shift lists for a subset of DPCS fields, but most names in this chunk are low-level generated register metadata rather than directly hand-referenced symbols.
- Hardware semantics come from the DPCS CR3 lane register specification. This file only records shifts and masks; it does not define valid value ranges beyond the mask width or the required programming order for power, calibration, CDR, or adaptation operations.

## Risks

- A wrong mask or shift silently corrupts register programming. Many fields are adjacent control/override-enable pairs, so off-by-one shifts can turn an override value into an enable bit or affect reserved bits.
- Lane numbering is part of the symbol contract. Lane 1 and lane 2 blocks are structurally similar; copy/paste mistakes between `LANE1` and `LANE2` would compile but target the wrong CR lane when paired with the offset header.
- The range includes power sequencing, CDR/VCO calibration, RX adaptation, DFE, and analog override fields. Incorrect use can destabilize link training, calibration, loopback, low-power states, or signal-detect behavior.
- Reserved and `NC*` masks should not be treated as free software-controlled bits. Their presence is for register-layout completeness and read/modify/write hygiene.
- Generated-header consistency matters. The same register families exist in other DPCS/DCN headers; changing only this file can create ASIC-version divergence that is hard to see at compile time.
- Since this chunk starts and ends mid-lane coverage, a merged report must avoid concluding that lane 0, lane 1, or lane 2 definitions are complete based only on this range.

## Unresolved Cross-Chunk References

- `DPCSSYS_CR3_LANE0_ANA_TX_OVRD_MEAS` begins before line 63254; this chunk only sees its reserved mask before continuing to later lane 0 analog TX registers.
- Earlier CR3 lane 0 digital/analog register definitions are outside this chunk, so lane 0 coverage is only partial here.
- The rest of `DPCSSYS_CR3_LANE2_DIG_ASIC_LANE_ASIC_IN` and subsequent lane 2 TX/RX/analog definitions continue after line 65664.
- Include guards, license header, address-block comments, and top-level generated-file context are outside this line range except as checked nearby.
- Register access sites that use these fields through token-pasting helper macros may not contain the literal macro names, so usage cannot be fully resolved from this chunk alone.


### chunk_64ca48833b85_0028 lines 65665-68077

# Chunk Research: chunk_64ca48833b85_0028

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 65665-68077

## Scope

This chunk is a generated-style AMD DPCS 4.2.3 register shift/mask header slice. It contains only C preprocessor constants for hardware register bit fields. There are no C functions, structs, enums, executable statements, storage definitions, or conditional-compilation branches in the requested range.

The range starts inside the `DPCSSYS_CR3_LANE2_DIG_ASIC_LANE_ASIC_IN` mask definitions, then covers a large part of CR3 lane 2 digital/analog PHY field definitions, and then begins the repeated CR3 lane 3 field set. The range ends inside `DPCSSYS_CR3_LANE3_DIG_ANA_TX_OVRD_OUT`, after the `TX_ANA_DATA_RATE_MASK` definition but before the remaining masks for that register.

## APIs And Data Defined

The exposed API is a set of `#define` names used by AMDGPU/DC register access code. Each symbol encodes a register block and field name:

- `DPCSSYS_CR3_LANE2_DIG_ASIC_*`: lane 2 ASIC-facing TX/RX control, status, override, loopback, equalization, CDR/VCO, and OCLA fields. Examples include TX request/reset/rate/width, RX adaptation and CDR tracking enables, TX/RX override enables, loopback selection, and ACK/status fields.
- `DPCSSYS_CR3_LANE2_DIG_TX_PWRCTL_*`: lane 2 TX power-state programming and DCC DAC controls. This includes P0/P0S/P1/P2 state fields, power-up timers, DCC bank address/data, DAC control/range/selection/ack/address, TX clock alignment, and TX LBERT control.
- `DPCSSYS_CR3_LANE2_DIG_RX_PWRCTL_*`, `DIG_RX_VCOCAL_*`, `DIG_RX_CDR_*`, and `DIG_RX_DPLL_*`: lane 2 RX power-state, VCO calibration, CDR, DPLL frequency, and related status fields.
- `DPCSSYS_CR3_LANE2_DIG_RX_ADPTCTL_*`: lane 2 RX adaptation configuration and status for attenuation, VGA, CTLE, DFE taps, slicer controls, adaptation reset, DAC control selectors, and CR bank access.
- `DPCSSYS_CR3_LANE2_DIG_RX_STAT_*`: lane 2 RX statistics, match-pattern, sample-count, counter, clock, and stop-control fields.
- `DPCSSYS_CR3_LANE2_DIG_MPHY_*` and `DPCSSYS_CR3_LANE2_DIG_ANA_*`: lane 2 digital-to-analog override/status fields for MPHY PWM/termination, TX analog override, TX termination and equalization, RX control/power/VCO/calibration, RX AFE/CTLE/scope/slicer, signal detect, DCC DAC, and status.
- `DPCSSYS_CR3_LANE2_ANA_*`: lane 2 direct analog TX/RX fields for override measurement, power override, alternate/test buses, DCC, termination, clocks, miscellaneous controls, CDR/deserializer, slicer, power, squelch, calibration, and analog test bus measurement/force/reserved registers.
- `DPCSSYS_CR3_LANE3_DIG_ASIC_*`: beginning of the corresponding lane 3 ASIC-facing fields, including lane override input, TX/RX overrides, TX ASIC inputs/outputs, RX ASIC output, and TX override output.
- `DPCSSYS_CR3_LANE3_DIG_TX_PWRCTL_*` and `DPCSSYS_CR3_LANE3_DIG_RX_STAT_*`: beginning of lane 3 TX power/DCC/clock/LBERT and RX statistics/match/counter/stop-control fields.
- `DPCSSYS_CR3_LANE3_DIG_ANA_TX_OVRD_OUT`: beginning of lane 3 analog TX override output fields, ending mid-register at `TX_ANA_DATA_RATE_MASK`.

Most fields are represented by a pair:

- `...__FIELD__SHIFT`: the bit offset for the field.
- `...__FIELD_MASK`: the bit mask for the field, generally a 16-bit `L`-suffixed hexadecimal literal in this DPCS slice.

Several fields also encode reserved bits, such as `RESERVED_15_2`, `RESERVED_15_11`, or plain `RESERVED`, which document the unused portions of the hardware register word and preserve full bit layouts for generated consumers.

## Control Flow

There is no runtime control flow in this chunk. The only parse-time behavior is preprocessor symbol definition.

The implied external control flow is register composition and decoding: driver code includes this header, combines these `_SHIFT` and `_MASK` constants with companion register address constants, and then reads or writes DPCS MMIO/indirect registers. Consumers are expected to shift values into place, mask values out of register reads, or use AMD register helper macros that take field names and generated masks.

## State And Data Effects

This chunk has no direct state mutation. It describes mutable hardware state in CR3 lane 2 and part of CR3 lane 3:

- Link/PHY lane state: lane TX-to-RX serial loopback, RX-to-TX parallel loopback, lane master/shift synchronization, clock ready, reset, invert, request, low-power detect, pstate, rate, width, MPLL selection, disable, detect-RX request, ACK, and RX detect result.
- TX electrical state: main/pre/post cursor values, beacon/asynchronous TX controls, analog clock/data/refgen/VCM/word-clock/MPLL/reset/serial/data-rate controls, driver source, termination code, equalization, DCC DAC, and TX power-up state timing.
- RX electrical state: termination, PWM, VCO/CDR/DPLL, CDR SSC/alignment/clock-shift, AFE attenuation/VGA, CTLE boost, DFE taps, slicer offsets/levels, squelch, calibration, analog phase/IQ controls, and adaptation status/reset.
- Test/debug state: LBERT controls/errors, OCLA flags, RX statistics match masks/patterns/counters, sample counters, correlation/stat source selection, stop bits, and analog test-bus/measurement controls.
- Override state: many registers expose a value bit adjacent to an `_OVRD_EN` bit, indicating a common hardware pattern where software can force analog or digital control signals instead of allowing normal PHY logic to drive them.

Correctness of these constants affects all downstream register operations that use the generated names. The constants themselves allocate no storage.

## Dependencies

Visible dependencies are naming and generated-header conventions rather than C include dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h` is the expected companion header that provides register address or offset constants for the same DPCS 4.2.3 block. This chunk provides only field shifts and masks.
- AMDGPU/DC register helper macros and accessors outside this file are responsible for applying these masks and shifts to actual register reads/writes.
- The field layouts depend on the AMD DPCS CR3 lane hardware specification. Names such as `PSTATE`, `MPLLB_SEL`, `CDR`, `DPLL`, `VCO`, `DFE`, `CTLE`, `LBERT`, and `OCLA` imply DisplayPort/PHY lane control semantics that are not implemented in this header.
- The lane 2 and lane 3 sections are part of a larger repeated-lane register schema. Earlier and later chunks are needed to confirm complete symmetry across all lanes and to map each field definition to its address constant.

No local includes, macros with parameters, or compile-time conditionals are visible in this line range.

## Risks And Invariants

- Chunk boundaries split register blocks. The first visible lines are only the mask half of `DPCSSYS_CR3_LANE2_DIG_ASIC_LANE_ASIC_IN`, and the final visible lines are only the beginning of `DPCSSYS_CR3_LANE3_DIG_ANA_TX_OVRD_OUT` masks.
- Shift/mask pairs must remain consistent. Single-bit shifts should map to one-bit masks, multi-bit fields such as pstate/rate/width/cursor/tap values must keep the mask width implied by the hardware, and reserved masks should fill only unused bits.
- The lane 2 and lane 3 definitions are highly repetitive. A wrong lane number, register suffix, typo in an override-enable field, or copied mask from a nearby lane could compile cleanly while programming the wrong hardware bit.
- Several generated names contain spelling irregularities that are part of the exported macro API, such as `SHIFT_MASTER_LANE_ORVD_EN`. Consumers may rely on the exact spelling, so cleanup-style renames would be breaking.
- Reserved fields are still part of the generated layout. External code should not write arbitrary values into reserved bits unless hardware documentation explicitly permits it.
- The literals use `L` suffixes and are generally 16-bit masks. Consumers should treat them as unsigned register bit patterns to avoid signedness surprises when promoted in expressions, even though this chunk does not contain high 32-bit masks.
- These constants encode hardware sequencing-sensitive controls, but sequencing, locking, polling, and delay requirements are not visible here. Register writes using reset, power, calibration, DPLL, or CDR fields need guidance from surrounding driver code or hardware docs.

## Unresolved Cross-Chunk References

- The complete `DPCSSYS_CR3_LANE2_DIG_ASIC_LANE_ASIC_IN` block starts before line 65665; this chunk sees only its masks, not its comment or shift definitions.
- The rest of `DPCSSYS_CR3_LANE3_DIG_ANA_TX_OVRD_OUT` continues after line 68077, including at least the remaining reserved, div4, RX detect, and override-enable masks.
- Lane 2 definitions before this chunk are needed to understand the preceding lane 2 override/status blocks and to verify the start of this chunk against the full lane 2 sequence.
- Lane 3 definitions after this chunk are needed to complete the lane 3 analog TX block and to see the rest of lane 3 RX/TX analog and adaptation coverage.
- Other lane sections in the same file are needed to determine whether CR3 lane 2 and lane 3 are exact replicas of lane 0/1 schemas or have hardware-specific omissions.
- Runtime users, register address constants, and access ordering are outside this `_sh_mask` chunk and must be researched in companion offset headers and AMDGPU/DC source files.


### chunk_3dbc4bf1a72c_0029 lines 68078-70511

# Chunk Research: chunk_3dbc4bf1a72c_0029

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 68078-70511

## Scope

This chunk is a generated DPCS 4.2.3 shift/mask header slice for AMD display PHY/control-space registers. It contains only C preprocessor constants and register-name comments. There are no functions, structs, enums, inline helpers, includes, or executable statements in this range.

The chunk starts in the middle of `DPCSSYS_CR3_LANE3_DIG_ANA_TX_OVRD_OUT`, covering only its last three mask constants, then continues through lane 3 analog TX/DCC/ATB fields, common raw PHY/PLL/power/tuning fields, all visible raw lane 0 PCS/FSM/IRQ/PMA/TX/RX control fields, and the beginning of the matching raw lane 1 PCS/FSM/IRQ field set. The range ends in the middle of `DPCSSYS_CR3_RAWLANE1_DIG_IRQ_CTL_RX_PH2_CAL_DIS_IRQ_CLR`, after its two shift definitions but before its mask definitions.

Within the requested lines there are 2,144 `#define` lines: 1,111 `__SHIFT` definitions and 1,033 `_MASK` definitions, grouped under 290 visible register comments.

## APIs And Data Defined

- The public API surface is a set of macros named `DPCSSYS_CR3_*__<FIELD>__SHIFT` and `DPCSSYS_CR3_*__<FIELD>_MASK`.
- Shift macros define the low bit position for a field inside an indexed DPCS register. Mask macros define the corresponding bit mask, mostly 16-bit values with an `L` suffix such as `0x0001L`, `0x03FFL`, `0xF800L`, and `0xFFFFL`.
- Register comments identify the register each field group belongs to, for example `DPCSSYS_CR3_LANE3_DIG_ANA_TX_TERM_CODE_OVRD_OUT`, `DPCSSYS_CR3_RAWCMN_DIG_MPLLA_OVRD_IN`, `DPCSSYS_CR3_RAWLANE0_DIG_PCS_XF_TX_OVRD_IN`, and `DPCSSYS_CR3_RAWLANE1_DIG_IRQ_CTL_IRQ_MASK`.
- These are field-level companions to `ixDPCSSYS_CR3_*` address macros in `dpcs_4_2_3_offset.h`. For example, the visible lane 3 analog TX fields correspond to indexed offsets around `0x13a0-0x13ef`, common raw fields around `0x2000-0x2040`, and raw lane 0 fields starting at `0x3000`.

Major visible register families:

- Lane 3 analog TX digital override/status fields: TX termination code overrides, termination clock override, TX EQ override words, analog status bits, TX DCC DAC override controls, fast-start/clock-loopback override bits, and reserved field masks.
- Lane 3 analog TX direct controls: measurement override, power override, alternate bus selection, ATB measurement controls, DCC DAC/control, termination code/control, override clock, miscellaneous TX configuration, and reserved TX registers.
- Raw common digital PHY controls: common control, MPLLA/MPLLB override and bandwidth fields, SSC override words, lane FSM operation extension, MPLL state control, TX calibration code, SRAM init-done, OCLA, supervisor analog override, PCS/FW ID fields, AON resistor-tune values for RX/TX pull-down/TX pull-up instances 0-7, SRAM bypass-load config, power-gate override in/out, supervisor override, VREF stats, resistor override, ASIC in/out, reference range override, and misc configuration.
- Raw lane 0 PCS transfer fields: TX/RX override inputs and outputs, PCS input/output state, RX adapt acknowledgements and figure-of-merit, TX pre/main/post direction, lane number, ATE overrides, RX EQ delta/IQ override, TX/RX termination control, RX phase-2 calibration, and extra late ATE/master-MPLL fields.
- Raw lane 0 FSM fields: override control, memory address/status monitors, fast calibration/adaptation controls for startup, AFE, DFE, bypass, reference-level, IQ, supervisor, TX common mode/RX detect, RX power-up/VCO waits, continuous calibration/adaptation, fast flags, CR locks, TX DCC flags/status, OCLA, TX EQ update flag, common calibration status, and RX IQ phase offset.
- Raw lane 0 IRQ fields: reset-return request, RX reset/request/rate/pstate/adapt request/adapt disable IRQ status and clear registers, combined RX/lane/DCC IRQ mask, TX IRQ mask, lane transceiver-mode IRQ and clear, RX phase-2 calibration request/disable IRQ and clear, lane RX-to-TX serial loopback IRQ and clear, DCC on-demand IRQ, and TX reset/request IRQ plus clear registers.
- Raw lane 0 PMA/TX/RX control fields: lane override in/out, supervisor PMA override and inputs, TX/RX PMA override/output fields, lane RTUNE, MPHY override in/out, RX adaptation override, TX FSM/clock/DCC/OCLA controls, and RX FSM/loss-of-signal/data-enable/off-cancel/adaptation/OCLA controls.
- Raw lane 1 PCS/FSM/IRQ fields: this chunk repeats the same PCS and FSM field layout visible for raw lane 0 and proceeds through the first part of the raw lane 1 IRQ group.

## Control Flow

There is no runtime control flow in this chunk. The macros are compile-time constants consumed by register-access code and by token-pasting register-table macros.

The implied consuming flow is:

1. `dcn316_resource.c` includes both `dpcs/dpcs_4_2_3_offset.h` and `dpcs/dpcs_4_2_3_sh_mask.h`.
2. Display PHY/DPCS code names an indexed register through an `ixDPCSSYS_CR3_*` offset macro.
3. Field update helpers combine a `__SHIFT` and `_MASK` macro to clear, position, and write a field value.
4. Hardware observes the resulting DPCS indexed-register read or write.

Because the file is macro data, behavioral effects are indirect. A wrong shift or mask can make otherwise correct code update the wrong bits in DPCS lane analog controls, PLL/common controls, PCS/FSM state controls, PMA controls, or IRQ status/mask/clear registers.

## State And Data Effects

- This chunk has no mutable C state and performs no reads or writes by itself.
- The constants describe bit layout for hardware state in DPCS control registers.
- Consumer writes may affect TX analog enable/reset/data-rate/termination/EQ/DCC behavior, ATB and measurement routing, MPLLA/MPLLB override behavior, SSC controls, common AON tuning, power-gating override state, PCS TX/RX override state, RX adaptation and calibration state, FSM fast-calibration policy, PMA lane state, TX/RX controller state, and interrupt mask/clear/status state.
- Consumer reads may interpret status fields such as analog status, calibration results, SRAM init-done, PCS outputs, FSM status monitors, DCC status, adaptation status, and IRQ status bits.
- Many fields are single-bit control/status flags, but several are multi-bit fields with nontrivial widths, such as TX termination code, EQ pre/post controls, DCC calibration controls, MPLL multiplier/divider/reference-frequency fields, SSC fraction/frequency-spread fields, AON RTUNE values, FSM monitor fields, and IRQ mask aggregates.
- `RESERVED_*` fields are still exposed as masks and shifts. Consumers should preserve them unless an ASIC-specific sequence explicitly requires otherwise.

## Dependencies

- Direct include dependency found in `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c`, which includes the DPCS 4.2.3 offset and shift/mask headers for DCN 3.1.6 resource setup.
- Register addresses for these fields come from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h`, which defines the matching `ixDPCSSYS_CR3_*` indexed register offsets.
- Absolute MMIO/indexed-register access also depends on the DPCS base segment definitions in the including resource code, such as `DPCS_BASE__INST0_SEG*`.
- Runtime users depend on AMD display register helpers and generated register-list macros outside this chunk; this file only supplies field geometry.
- Neighbor ASIC variants `dpcs_4_2_0_sh_mask.h`, `dpcs_4_2_2_sh_mask.h`, and DCN 4.1.0 generated headers contain closely related field layouts. They can help identify generated-pattern intent, but DPCS 4.2.3 remains the authoritative contract for this include path.

## Risks And Invariants

- The core invariant is exact generated hardware-field fidelity. A one-bit shift or mask error can silently redirect a field update inside a 16-bit indexed PHY register.
- The first three lines belong to a register block that starts before this chunk. Local tools must not infer that `DPCSSYS_CR3_LANE3_DIG_ANA_TX_OVRD_OUT` lacks its shift definitions or earlier masks.
- The last register block is incomplete in this chunk. Local tools must not infer that `DPCSSYS_CR3_RAWLANE1_DIG_IRQ_CTL_RX_PH2_CAL_DIS_IRQ_CLR` lacks masks; they are immediately outside the requested range.
- Raw lane 0 and raw lane 1 definitions are intentionally parallel. Copy/paste or regeneration mistakes that mix `RAWLANE0` and `RAWLANE1` names would compile but target the wrong lane field set.
- Several `IRQ_MASK` register names contain the word `MASK` while also defining `__SHIFT` fields. Automated counters should distinguish macro suffix `_MASK` from register names such as `DPCSSYS_CR3_RAWLANE0_DIG_IRQ_CTL_IRQ_MASK__RX_REQ_IRQ_MSK__SHIFT`.
- IRQ status and clear registers use near-identical one-bit layouts. Confusing status, clear, and mask register names can leave interrupts uncleared or masked unexpectedly.
- Override-enable fields are paired with value fields throughout the analog, PCS, PMA, and FSM sections. Programming a value field without its corresponding override-enable field may have no effect; setting an override-enable bit with the wrong value field can force unwanted PHY state.
- Reserved masks cover unused bits in many 16-bit registers. Generic write paths must preserve reserved bits unless the hardware sequence explicitly documents a full-register write.
- Mask widths vary between compact 16-bit-looking values in this DPCS 4.2.3 header and wider zero-padded forms in some neighboring generated variants. Formatting differences should not be treated as semantic differences, but numeric values must match the ASIC field width.

## Unresolved Cross-Chunk References

- Lines before 68078 contain the comment, shifts, and earlier masks for `DPCSSYS_CR3_LANE3_DIG_ANA_TX_OVRD_OUT`; this chunk only sees `TX_DIV4_EN_MASK`, `TX_RXDET_EN_MASK`, and `TX_OVRD_EN_MASK`.
- Lines after 70511 contain the two masks for `DPCSSYS_CR3_RAWLANE1_DIG_IRQ_CTL_RX_PH2_CAL_DIS_IRQ_CLR`, followed by the rest of raw lane 1 IRQ status/clear fields and later raw lane 1 PMA/TX/RX groups.
- The complete raw lane 1 block must be compared with raw lane 0 outside this chunk to verify that all intended lane-parallel registers are present.
- The offset header gives register addresses, but this chunk alone cannot prove which runtime register sequences use each field or whether a field is read-only, write-one-to-clear, sticky, or write-preserved.
- The generated source database for DPCS 4.2.3 is not present here, so reserved-field intent, reset values, side effects, and hardware timing requirements remain external.


### chunk_c5de9dbcbb4e_0030 lines 70512-72935

# Chunk Research: chunk_c5de9dbcbb4e_0030

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`  
Line range: 70512-72935

## Scope

This chunk is a generated AMD DPCS 4.2.3 register bitfield header slice. It contains only preprocessor constants and register-name comments: no functions, structs, storage objects, includes, or executable C control flow.

The visible API pattern is consistent across the range:

- `...__<FIELD>__SHIFT` defines the field bit offset.
- `...__<FIELD>_MASK` defines the field mask, normally within a 16-bit register value.

Within this line range there are 2,143 `#define` entries: 1,072 shift constants and 1,071 mask constants. The one-count mismatch is caused by the chunk boundaries: it starts after the shifts for one register and ends before the masks for another.

## APIs And Exports

The exported constants describe mask/shift metadata for `DPCSSYS_CR3_RAWLANE*` hardware register fields. They are consumed by AMDGPU register programming code together with companion register-address definitions outside this chunk.

The range covers:

- End of `RAWLANE1` interrupt clear/status definitions and the rest of lane 1 PMA, TX control, RX control, and ATE/PCS override groups.
- A full lane-shaped `RAWLANE2` block covering PCS transmit/receive overrides, PCS-facing input/output state, RX adaptation/equalization/phase calibration, FSM status/control, interrupt status/clear/mask registers, PMA-facing handshakes, TX/RX control, and ATE override groups.
- Beginning and most of the matching `RAWLANE3` block from PCS TX/RX override definitions through FSM, IRQ, PMA, TX control, and RX control definitions; the chunk stops inside `RAWLANE3_DIG_RX_CTL_UPCS_OCLA`.

Prominent exported register families include:

- `DIG_PCS_XF_*`: PCS cross-fabric TX/RX override, PCS input/output, lane number, reserved registers, ATE overrides, RX EQ/adaptation, TX/RX termination, and phase calibration fields.
- `DIG_FSM_*`: lane FSM override control, memory/status monitors, fast-state flags, common calibration status, DCC status, lock bits, OCLA enable bits, TX EQ update flag, and RX IQ phase offset.
- `DIG_IRQ_CTL_*`: one-bit IRQ status and clear fields for reset, request, rate, pstate, adaptation, phase calibration, loopback, DCC on-demand, and TX request/reset, plus IRQ mask registers.
- `DIG_PMA_XF_*`: lane/supervisor PMA override and PMA-facing state, TX/RX request/reset/data-enable overrides, RTUNE request/ack, MPHY override fields, and RX adaptation PMA map overrides.
- `DIG_TX_CTL_*` and `DIG_RX_CTL_*`: TX FSM/clock/DCC/OCLA controls and RX FSM/LOS/data-enable/continuous-adaptation status controls.

## Control Flow

There is no software control flow in this chunk. The field names expose hardware protocols that outside code must sequence correctly:

- Override pattern: many registers pair a value field with an enable field, such as `*_OVRD_VAL` plus `*_OVRD_EN`, `*_ATE_OVRD_VAL` plus `*_ATE_OVRD_EN`, or lane-specific data-enable override value/en bits. A caller generally must set the value and enable fields together for the override to take effect.
- Request/acknowledge pattern: TX, RX, adaptation, RTUNE, and phase calibration definitions expose request, acknowledge, status, and clear fields. Examples include `REQ`, `ACK`, `RX_ADAPT_ACK`, `LANE_RTUNE_REQ`, `RTUNE_ACK`, `PH2_CAL_REQ_VAL`, and corresponding IRQ/IRQ clear bits.
- FSM observation/control pattern: `DIG_FSM_FSM_OVRD_CTL`, `MEM_ADDR_MON`, `STATUS_MON`, `FAST_*`, `CMNCAL_*_STATUS`, and `CR_LOCK` fields provide low-level state-machine control or observability but do not encode the required driver-side ordering.
- Interrupt pattern: each one-bit IRQ status register usually has a matching `*_IRQ_CLR` register, and grouped mask registers expose per-event mask bits. Correct handling depends on external IRQ service code.

## State And Data Model

The state represented here is hardware register state, not software memory. The macro names divide it into several logical state clusters:

- Lane configuration state: `PSTATE`, `RATE`, `WIDTH`, `LPD`, `MPLLB_SEL`, `MPLL_EN`, master MPLL state, and lane-number fields for PCS/PMA programming.
- TX state: reset/request handshakes, detect-RX request/result, beacon enable, async enable/data, TX data enable, TX clock enable/source, DWORD clock sync override, TX DCC continuous status, TX equalization update, and TX pre/main/post direction feedback.
- RX state: reset/request handshakes, RX data enable, RX valid, RX clock enable, LOS threshold/mask timing, adaptation request/continuous/off-cancel controls, adaptation FOM/ACK, AFE/DFE adaptation enables, RX EQ gain/attenuation/CTLE/DFE fields, VCO/ref load values, and phase calibration fields.
- PMA/PHY state: MPLLA/MPLLB lane/supervisor enables, TX/RX PMA acknowledge bits, RX/TX loopback enables, RTUNE handshakes, MPHY PWM/async/termination controls, PMA data enable overrides, and IQ phase adjust map override.
- FSM/calibration state: fast calibration/adaptation bits, continuous calibration/adaptation flags, common MPLL/RCAL init/done status, DCC flags/status, lock status, OCLA observation enables, and RX IQ phase offset.
- Reserved fields: many registers explicitly define `RESERVED_*` masks and shifts, commonly covering all unused high bits of a 16-bit register.

## Dependencies

This chunk is useful only when combined with external driver and generated-header context:

- Companion DPCS 4.2.3 register offset/address headers must provide the register addresses matching these mask/shift macro names.
- AMDGPU/DCN register access helpers are expected to combine these masks and shifts for read-modify-write operations.
- Hardware sequencing rules, valid enumerated values, and side effects are not present here; they must come from AMD hardware documentation or call sites.
- Adjacent chunks are required for complete per-register definitions at both boundaries.

There are no local include dependencies or direct symbol references inside this line range.

## Risks

- Boundary truncation: line 70512 begins in the middle of `DPCSSYS_CR3_RAWLANE1_DIG_IRQ_CTL_RX_PH2_CAL_DIS_IRQ_CLR`; its `*_SHIFT` definitions are above this chunk. Line 72935 ends in the middle of `DPCSSYS_CR3_RAWLANE3_DIG_RX_CTL_UPCS_OCLA`; its masks are below this chunk.
- These constants are hardware ABI data. A wrong mask or shift can cause a read-modify-write to alter the wrong PHY/PCS bit.
- The lane prefixes are repetitive (`RAWLANE1`, `RAWLANE2`, `RAWLANE3`), and lane 2/lane 3 register families are structurally similar. Copy/paste or macro-selection mistakes can silently program the wrong lane.
- Override enable bits can force resets, requests, PLL state, loopback, data enable, termination, equalization, adaptation, and calibration behavior. Enabling an override with an incorrect value can disrupt link training or signal integrity.
- Reserved masks are exported but should generally be preserved unless hardware documentation explicitly permits writing them. Whole-register writes are riskier than masked updates.
- IRQ status/clear/mask fields are one-bit and similarly named; using a status mask where a clear mask is required, or clearing before sampling, can lose hardware events.

## Unresolved Cross-Chunk References

- Lines before 70512 contain the comment and shift constants for `DPCSSYS_CR3_RAWLANE1_DIG_IRQ_CTL_RX_PH2_CAL_DIS_IRQ_CLR`; this chunk only has its two mask constants.
- Earlier chunks are needed to describe the start of the `RAWLANE1` PCS/FSM/IRQ sequence and to confirm whether lane 1 mirrors the complete lane 2 pattern.
- Lines after 72935 contain the masks for `DPCSSYS_CR3_RAWLANE3_DIG_RX_CTL_UPCS_OCLA` and then continue into additional `RAWLANE3` ATE/PCS definitions.
- Companion address headers and higher-level AMDGPU call sites are outside this file slice, so this chunk cannot identify MMIO addresses, runtime call paths, valid field values, or required programming order by itself.


### chunk_ba3761663566_0031 lines 72936-75430

# Chunk Research: chunk_ba3761663566_0031

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 72936-75430

## Scope

This chunk is a generated-style slice of the AMD DPCS 4.2.3 shift/mask register header. It contains preprocessor constants for hardware register bitfields and comment labels for register groups. There are no functions, structs, enums, variables, include directives, conditional preprocessor blocks, or executable C statements in this line range.

The visible API surface is macro-only:

- `<REGISTER>__<FIELD>__SHIFT` gives the starting bit position for a register field.
- `<REGISTER>__<FIELD>_MASK` gives the already-positioned bit mask for that field.

The range contains 2,103 `#define` lines: 1,119 shift macros and 994 mask macros. It also contains 392 register comment labels. The mismatch between shifts and masks is expected for this slice because the range starts and ends inside register groups and because several generated `DATA` or full-width fields expose shifts without a visible matching mask in this header version.

## APIs And Data Defined

Major macro families visible in this chunk:

- Tail of `DPCSSYS_CR3_RAWLANE3_DIG_RX_CTL_UPCS_OCLA`: only the final masks for `DATA_EN`, `CLK_EN`, and reserved bits are visible. The comment label and corresponding shifts are before this range.
- `DPCSSYS_CR3_RAWLANE3_DIG_PCS_XF_*`: PCS/ATE override and observation fields for RAWLANE3. These cover RX override values/enables for rate, width, P-state, low-power detect, RX-to-TX parallel loopback, RX LOS/LFPS threshold controls, adaptation request/continuous controls, VCO/ref load overrides, RX valid override, TX override fields for P-state, rate, width, MPLL selection/enables, master MPLL state, TX async enables/data, DETRX request, voltage/current boost, beacon, and TX-to-RX serial loopback.
- `DPCSSYS_CR3_RAWAONLANE0_DIG_*` through `DPCSSYS_CR3_RAWAONLANE3_DIG_*`: four mechanically repeated always-on lane blocks, each with 82 visible register labels. These define per-lane AFE/DFE/RX/TX calibration and control bitfields.
- `DPCSSYS_CR3_RAWAONLANEX_DIG_*`: a generic or lane-indexed always-on lane block that mirrors the per-lane schema. This chunk contains the first 55 visible `RAWAONLANEX` register groups and ends inside its signal-detect calibration register.

The repeated `RAWAONLANE{0,1,2,3,X}` schema includes:

- AFE and DFE offset/readback style fields: ATT/CTLE IDAC offsets, DFE summer/phase/data/bypass/error offsets, even/odd reference levels, phase-adjust linear/map values, and RX IQ phase adjustment.
- RX adaptation outputs and status: IQ, ATT, VGA, CTLE, DFE tap 1-5 adaptation values, adaptation figure of merit, adaptation done, slicer control, and lane common-calibration MPLL/RCAL status.
- Fast-path and calibration controls: `FAST_FLAGS`, `FAST_FLAGS_2`, initialization power-up done, ADPT control registers 0-7, MPLL disable, MPLL bandgap control, RX signal-detect calibration/configuration, RX VREF generator enable, RX DCC calibration codes, TX DCC bank address/data/continuous mode, and TX DCC config.
- Signal-detect and PMA override interfaces: RX LOS mask count, RX signal-detect filter control, stats, RX override outputs for PMA squelch, VREF generator, term enable, signal-detect LF/HF enables, signal-detect output override/input mirrors, and calibrated HF/LF signal-detect code values.
- Firmware and mode configuration: firmware MM/adaptation/calibration config fields, lane transceiver mode override/input fields, and TX/RX disable override fields.

## Control Flow

There is no runtime control flow in this chunk. The visible preprocessor content is unconditional: no `#if`, `#ifdef`, `#else`, `#endif`, `#include`, or `#undef` appears in the requested lines.

The only ordering is the generated register-map order. Register comment labels are normally followed by all `_SHIFT` definitions for that register and then by `_MASK` definitions. Consumer code supplies all behavior by combining these field macros with the corresponding DPCS 4.2.3 offset macros and AMDGPU/DC register-access helpers.

## State And Data Effects

This chunk has no direct state effects. It does not access MMIO, allocate memory, poll hardware, lock, or mutate driver data.

The macros indirectly describe how AMDGPU display/PHY code reads and writes DPCS CR3 lane hardware:

- PCS/ATE override fields can force lane rate, width, P-state, low-power behavior, loopback paths, TX async signals, MPLL state, and RX-valid reporting.
- Always-on lane adaptation fields expose the results or configured values for analog front-end, CTLE, VGA, IQ, DFE, phase, and reference-level tuning.
- Fast flags and calibration controls can skip or accelerate RX startup, continuous adaptation, RX/TX DCC, VREF, VPHUD, signal-detect, VCO, and related calibration flows.
- Signal-detect fields configure thresholds, filters, calibration codes, override values, and status bits used by link bring-up and lane detect logic.
- Firmware configuration fields provide packed control words for firmware-managed MM, adaptation, and calibration behavior.

Because these are numeric bit positions and masks, an incorrect macro can compile cleanly while causing silent hardware misprogramming at runtime.

## Dependencies

Visible and inferred dependencies:

- Matching register offset/address macros live in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h`, using names such as `ixDPCSSYS_CR3_RAWAONLANE0_DIG_AFE_ATT_IDAC_OFST`.
- Runtime use depends on AMDGPU/DC register helpers that combine offset macros, `_MASK` macros, and `__SHIFT` macros for field set/get/update operations.
- Semantic correctness depends on the AMD hardware register database or generator that emitted this header. This chunk alone cannot validate whether a field is write-only, read-only, write-one-to-clear, sticky, latched, or side-effecting.
- The macro namespace is global after inclusion. Consumers must avoid mixing incompatible ASIC shift/mask headers with colliding register-field macro names.
- The `RAWAONLANE0` through `RAWAONLANE3` blocks are repeated instance schemas. Consumers must pair the selected lane's field macros with the matching lane offset; this header does not provide a typed or indexed abstraction.
- The `RAWAONLANEX` family appears to be a generic lane or broadcast/indexed schema, but the exact runtime addressing model is not defined in this chunk.

## Risks And Invariants

- Boundary risk: line 72936 starts in the middle of `DPCSSYS_CR3_RAWLANE3_DIG_RX_CTL_UPCS_OCLA`; only its final masks are visible here. Earlier shifts and masks for that register are outside the chunk.
- Boundary risk: line 75430 ends inside `DPCSSYS_CR3_RAWAONLANEX_DIG_RX_SIGDET_CAL`; only three shift macros are visible for that register, while remaining shifts/masks continue in the next chunk.
- Shift/mask pairs must stay synchronized. A correct-looking field name with a wrong bit position or mask would corrupt the intended hardware field without a compiler diagnostic.
- Many override registers use value plus enable pairs, such as `*_OVRD_VAL` and `*_OVRD_EN`. Enabling an override with a stale value, or setting a value without its enable bit, can leave the lane in an unintended state.
- Calibration and fast/skip bits affect link bring-up quality and stability. Misusing `FAST_FLAGS`, `FAST_FLAGS_2`, DCC code registers, VREF, signal-detect, or DFE/CTLE/VGA adaptation fields can break training or degrade signal integrity.
- Several registers include reserved high-bit masks. Consumers should use named masks and preserve reserved bits during read-modify-write operations.
- Some simple `DATA` fields expose only a shift in this generated header slice, especially in packed firmware/config or raw value registers. Consumer code must not infer a mask unless the matching macro is actually present or provided by another generated convention.
- Repeated lane schemas are high risk for copy/paste mistakes. Lane index, offset macro, and field macro prefixes must agree across `RAWAONLANE0`, `RAWAONLANE1`, `RAWAONLANE2`, `RAWAONLANE3`, and any `RAWAONLANEX` usage.
- Masks use `L` integer suffixes and many fields are 16-bit-wide register slices. Consumer code should combine them with appropriate unsigned register-width types.

## Unresolved Cross-Chunk References

- The file-level license, include guard, earlier DPCS register families, and the beginning of `DPCSSYS_CR3_RAWLANE3_DIG_RX_CTL_UPCS_OCLA` are outside this chunk.
- The matching DPCS 4.2.3 offset macros are outside this chunk in the offset header.
- Earlier RAWLANE3 PCS/RX/TX register groups precede this slice, so this report does not reconstruct the full RAWLANE3 map.
- The continuation of `DPCSSYS_CR3_RAWAONLANEX_DIG_RX_SIGDET_CAL` and the rest of the `RAWAONLANEX` always-on lane schema follow this line range.
- Runtime sequencing for ATE/PCS overrides, firmware config words, calibration fast paths, signal-detect programming, DCC/VREF tuning, and link-training side effects is defined by consumer C code or hardware documentation, not by this header chunk.


### chunk_02c5f29948e7_0032 lines 75431-77854

# Chunk Research: chunk_02c5f29948e7_0032

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`  
Line range: 75431-77854

## Scope And Role

This chunk is a generated AMDGPU DPCS 4.2.3 register field mask header section. It defines C preprocessor constants for bit shifts and masks; it does not define functions, structs, enums, or executable logic.

The visible API is the macro namespace for CR3 DPCS supervisor/common/lane registers. Downstream AMD display/link code uses these macros with companion register address headers and register read/modify/write helpers to compose or decode 16-bit hardware register words.

The range starts in the middle of `DPCSSYS_CR3_RAWAONLANEX_DIG_RX_SIGDET_CAL`, covers the remaining CR3 raw always-on lane X calibration fields, a large CR3 `SUPX` common/supervisor/PLL/analog block, and most of a CR3 `LANEX` TX/RX control block through the first line of `RX_ADPTCTL_ADPT_CFG_9`.

## APIs And Visible Entry Points

The exported names follow the generated convention:

- `DPCSSYS_CR3_*__FIELD__SHIFT`: bit position for a field in the register word.
- `DPCSSYS_CR3_*__FIELD_MASK`: bit mask for isolating or clearing that field.
- Register comment markers such as `//DPCSSYS_CR3_SUPX_DIG_REFCLK_OVRD_IN` group the macros that immediately follow.

Major visible register families:

- `DPCSSYS_CR3_RAWAONLANEX_DIG_*`: RX signal-detect calibration/tune fields, RX VREF generator enable, calibration code fields, RX DCC calibration codes for I/Q common/data-fine paths, TX DCC bank address/data/control, MPLL bandgap control, signal-detect override/input mirrors, firmware config words, lane transceiver mode override/input, RX signal-detect filter config, and TX DCC config.
- `DPCSSYS_CR3_SUPX_DIG_*`: ID code words; reference-clock, MPLLA/MPLLB divide/HDMI/SSC/fractional/charge-pump override inputs; supervisor override input/output; prescaler and level controls; debug; ASIC input mirrors; bandgap and charge-pump mirrors; MPLL power-control override/status/timer/calibration/DAC fields; clock/reset power-up timing; RTUNE config/status/set/stat fields; and digital-to-analog override/status outputs.
- `DPCSSYS_CR3_SUPX_ANA_*`: analog prescaler, RTUNE, bandgap, switch power measurement, MPLLA/MPLLB miscellaneous/override/ATB/control/reserved fields.
- `DPCSSYS_CR3_LANEX_DIG_ASIC_*`: lane, TX, RX, equalizer, CDR/VCO, OCLA, ASIC input, override input, and override output fields. These cover request/ack, pstate, rate, width, data enable, MPLL select, TX cursor values, HDMI mode, polarity, low-power detect, RX CDR/alignment, EQ parameters, VCO/ref load, and status mirrors.
- `DPCSSYS_CR3_LANEX_DIG_TX_PWRCTL_*`: TX P-state definitions for P0, P0S, P1, and P2; TX power-up timing fields; TX DCC bank/DAC controls; TX clock alignment; and TX LBERT controls.
- `DPCSSYS_CR3_LANEX_DIG_RX_PWRCTL_*`, `RX_VCOCAL_*`, `RX_LBERT_*`, `RX_CDR_*`, `RX_DPLL_*`, and `RX_ADPTCTL_*`: RX P-state definitions, RX power-up timing, VCO calibration controls/status, RX alignment mask, RX LBERT control/error fields, CDR gain/counter/status fields, DPLL frequency/bounds, and adaptation controller config fields `ADPT_CFG_0` through the first shift of `ADPT_CFG_9`.

## Control Flow

There is no runtime control flow in this chunk. The file is declarative register metadata.

The local structural flow is sequential:

1. Finish the tail of `RAWAONLANEX` signal-detect calibration and define additional raw always-on lane calibration, DCC, firmware, and signal-detect fields.
2. Define CR3 `SUPX` digital common controls for reference clock selection, MPLLA/MPLLB configuration, supervisor handshakes, prescaler/level state, ASIC input mirrors, MPLL power-control state machines, RTUNE, and analog override outputs.
3. Define CR3 `SUPX` analog control fields for prescaler, RTUNE, bandgap, MPLLA, and MPLLB.
4. Define generic CR3 `LANEX` lane/TX/RX override and ASIC mirror fields.
5. Define lane TX power-control P-states/timers/DCC/test controls.
6. Define lane RX power-control P-states/timers, VCO calibration, LBERT/CDR/DPLL, and adaptation controller configuration fields, ending mid-register at `ADPT_CFG_9`.

Downstream control flow is expected to come from register programming sequences that include this header, mask out old field values, shift new values by `__SHIFT`, and apply `_MASK` constants during register writes or status polling.

## State And Data

All state represented here is hardware state encoded in register bitfields. Most masks are 16-bit constants with an `L` suffix, indicating the generated convention treats each register as a 16-bit field container even though the literal type may be wider in C.

Important state categories:

- Calibration and signal-detect state: LF/HF signal-detect thresholds, calibration enable bits, LF/HF tune codes, signal-detect output overrides, RX signal-detect filter counters/hold, RX VREF pull-up, firmware calibration/adaptation config, and raw DCC calibration result/code fields.
- Clock and PLL state: reference clock enable/source/range, bandgap enable, HDMI mode, MPLLA/MPLLB divide clock multipliers, HDMI dividers, VCO/frequency/SSC/fractional settings, charge-pump proportional/integral settings, PLL lock/status state, MPLL timers, DAC range/calibration data, spread-spectrum generator spread type, and PCLK-stable timers.
- Supervisor and analog state: supervisor request/ack paths for RTUNE and prescaler, TX calibration code overrides, prescaler DCO and clock-detect fields, level detect/ASIC mirrors, analog bandgap controls, MPLL analog controls, ATB selections, reserved analog words, RTUNE config counters, RTUNE RX/TX set values and status values, and analog override outputs.
- Lane override and mirror state: lane loopback enables, TX/RX request and data enable, P-state/rate/width, MPLL select, TX cursor/pre/post controls, HDMI mode, polarity, low-power detect, DC coupling, FIFO and MPHY mode, reset, TX/RX ACK and detection status, RX equalization, RX VCO/ref load values, CDR tracking/SSC/alignment, CDR clock shift, lock mode, and phase shift.
- TX power/test state: TX P0/P0S/P1/P2 analog and digital enables, reset/serial/data enables, RX detect allowance, VBOOST allowance in P2, DCC compensation calibration, TX power-up timing splits across several registers, DCC DAC selection/request/update/ack, clock alignment shifts and FIFO bypass, and TX LBERT pattern/error trigger controls.
- RX power/calibration/test state: RX P0/P0S/P1/P2 analog AFE/clock/deserializer/CDR enables, VCO reset/continuous calibration, digital clock enable, RX power-up timing, VCO calibration mode/targets/timers/status, XAUI comma alignment mask, RX LBERT sync/error count, CDR phase detector/gain/SSC counters/status, DPLL frequency and bounds, and adaptation controller enables, thresholds, gains, saturation, and initial error values.

## Dependencies

This chunk depends on the generated AMDGPU ASIC register include ecosystem:

- Companion DPCS 4.2.3 offset/address headers provide register addresses. This file only provides field positions and masks.
- Earlier and later sections of `dpcs_4_2_3_sh_mask.h` provide adjacent register definitions in the same macro namespace.
- Callers depend on the exact generated spelling, including register prefixes, field names, case, and `_OVRD_EN`/`_OVR_EN` variants.
- Register access helper macros/functions elsewhere in the AMDGPU driver are expected to combine address macros with these masks/shifts for read/modify/write operations.

The generated pattern is itself a dependency: each complete register group usually has all shift definitions followed by matching mask definitions. Several data-only fields expose only a `DATA__SHIFT` or full-width `DATA_MASK` where the generator has no separate subfields.

## Risks And Edge Cases

- The chunk starts mid-register at `DPCSSYS_CR3_RAWAONLANEX_DIG_RX_SIGDET_CAL__RESERVED_15_7__SHIFT`. The earlier comment marker and the first shift definitions for LF/HF threshold and calibration enable are outside this range.
- The chunk ends after only `DPCSSYS_CR3_LANEX_DIG_RX_ADPTCTL_ADPT_CFG_9__ERR_SLE_ADPT_INIT__SHIFT`. Its remaining shift/mask definitions are outside this range, so this chunk alone cannot fully describe `ADPT_CFG_9`.
- Some `DATA__SHIFT` fields have no visible matching `DATA_MASK` in this chunk, for example `FW_MM_CONFIG`, `TX_DCC_CONFIG`, and ID code words. This may be intentional generator output, but consumers need the companion address/register-width convention to know whether the field is full-width.
- Many fields use value/enable pairs such as `*_OVRD_VAL` with `*_OVRD_EN`, or state bits with corresponding override-enable bits. Setting only the value bit may not affect hardware; setting an enable bit with stale value bits may force an unintended state.
- Reserved fields are explicitly given masks. Downstream read/modify/write paths should avoid writing arbitrary reserved bits unless the hardware programming sequence requires preserving the read value.
- MPLLA and MPLLB blocks are near mirrors. Copying an `MPLLA` mask into an `MPLLB` register, or vice versa, can compile cleanly while programming the wrong register field.
- TX/RX P-state groups are repeated across P0, P0S, P1, and P2 with similar layouts but not identical fields. P2 adds `ALLOW_VBOOST` and shifts the DCC compensation bit relative to P0/P0S/P1.
- Several multi-word values are split across registers, such as SSC peak/stepsize, fractional quotient/remainder/denominator, TX VCM/VBOOST timing, and VCO/ref load/status values. Callers must update all pieces consistently.
- Masks are literal hardware contracts. Manual edits can silently corrupt link training, PLL lock, calibration, power sequencing, or signal-detect behavior while still compiling.

## Unresolved Cross-Chunk References

- The full beginning of `DPCSSYS_CR3_RAWAONLANEX_DIG_RX_SIGDET_CAL` is immediately before line 75431 and is required for a complete field list.
- The remainder of `DPCSSYS_CR3_LANEX_DIG_RX_ADPTCTL_ADPT_CFG_9`, including `ERR_SLO_ADPT_INIT` and masks, starts after line 77854.
- Later chunks are needed for RX adaptation reset/status fields after `ADPT_CFG_9`, including attenuation, VGA, CTLE, and DFE tap status/control groups.
- Earlier chunks are needed for preceding raw always-on lane X override registers, especially the `RX_OVRD_OUT_*` signal-detect and PMA override fields that feed into the calibration/status macros at this chunk boundary.
- Register address definitions and any higher-level AMDGPU programming sequences are not present in this shift/mask header; they must be resolved from companion generated DPCS headers and driver source.


### chunk_c397a8eedefe_0033 lines 77855-80295

# Chunk Research: chunk_c397a8eedefe_0033

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`  
Line range: 77855-80295

## Scope

This chunk is a generated AMD DPCS 4.2.3 ASIC register shift/mask header slice. It contains only C preprocessor constants and register-heading comments; there are no functions, structs, enums, executable statements, or local storage.

The requested range contains 2,152 visible `#define` directives and 287 visible comment lines. It starts inside `DPCSSYS_CR3_LANEX_DIG_RX_ADPTCTL_ADPT_CFG_9`, after that register heading and the `ERR_SLE_ADPT_INIT__SHIFT` line have already appeared before line 77855. It then covers:

- The remainder of the `DPCSSYS_CR3_LANEX_DIG_RX_ADPTCTL` adaptation-control/status field macros, including reset bits, ATT/VGA/CTLE/DFE status codes, slicer/VDAC offsets, DAC selector fields, and the CR bank address/data pair.
- `DPCSSYS_CR3_LANEX_DIG_RX_STAT` match, counter, sample, statistic-control, and stop fields.
- CR3 lane analog/PHY-facing digital override/status blocks for MPHY RX, analog TX/RX controls, termination, equalization, VCO, calibration, signal detect, DCC, and miscellaneous TX/RX lane controls.
- CR3 raw-lane PCS/PMA/FSM/IRQ/TX/RX control and ATE override blocks for lane command/status handshakes, loopback, power/rate/width/P-state, adaptation, calibration, and interrupt fields.
- A transition at line 79901 to `addressBlock: dpcssys_cr4_rdpcstxcrind`, followed by CR4 supervisor digital ID, reference-clock, MPLLA/MPLLB override, spread-spectrum, charge-pump, prescaler, level, debug, and ASIC input field macros.

The chunk ends inside `DPCSSYS_CR4_SUP_DIG_MPLLB_ASIC_IN_2`, after only `MPLLB_SSC_EN`, `MPLLB_SSC_UP_SPREAD`, and `MPLLB_PMIX_EN` shift macros are visible. Both the first and last register groups are split across chunk boundaries.

## APIs And Data Defined

The public API is the generated macro naming contract for DPCS register bitfields:

- `DPCSSYS_CR3_*__*__SHIFT` and `DPCSSYS_CR4_*__*__SHIFT` constants define bit offsets.
- Matching `DPCSSYS_CR3_*__*_MASK` and `DPCSSYS_CR4_*__*_MASK` constants define already-positioned masks.
- `//DPCSSYS_*` comments group macros by hardware register, and `// addressBlock: ...` comments identify generated register address blocks, but these comments are not C symbols.

Most visible fields are 16-bit register fields with `L`-suffixed masks. Full-width payload fields use `0xFFFFL`; byte fields commonly use `0x00FFL` or `0xFF00L`; enable/status bits use one-bit masks; and generated `RESERVED_*` masks identify unused or reserved bit ranges. Consumers must combine these field macros with register offset/base-index symbols from `dpcs_4_2_3_offset.h`, such as `regDPCSSYS_CR3_DPCSSYS_CR_ADDR` for the indirect CR address space and the generated `DPCSSYS_CR3_*`/`DPCSSYS_CR4_*` register offsets elsewhere in that file.

Visible CR3 lane APIs include:

- RX adaptation controls/status: reset selection for ATT/VGA/CTLE/TAP1 adaptation; ATT, VGA, CTLE, and DFE TAP1-5 adaptation result codes; ASM1 done flags; DFE data/error even/odd VDAC offsets; slicer controls and levels; ASM1 reset; DAC selector fields; and CR-bank address/data accessors.
- RX statistics and pattern matching: load/start, data mask, pattern A/B masks and values, correlation/statistic source selectors, sample/count enables, count outputs 0-6, valid-loss/status controls, calibration compare clock control, and statistic stop.
- Digital-to-analog override/status fields: TX clock/data/refgen/reset/serial/rate/div4/RX-detect enables, TX termination and EQ controls, RX data-rate/word-clock/DFE/adaptation controls, RX power/VCO/calibration/AFE/scope/slicer controls, analog status readback, MPHY PWM/squelch, signal-detect, TX DCC DAC, TX power/misc/ATB, and RX clock/CDR/power/squelch/calibration/ATB fields.
- Raw-lane PCS/PMA/FSM/IRQ/TX/RX control fields: TX/RX override in/out words, PCS in/out handshakes, RX adaptation ACK/FOM and directed TX pre/main/post values, lane number/reserved words, ATE override fields, EQ delta/IQ, termination controls, RX phase-2 calibration, FSM override/status/fast-step controls, calibration status, fast flags, IRQ status/clear/mask families, PMA interface overrides, TX/RX FSM controls, OCLA/UPCS gates, and continuous calibration/adaptation status.

Visible CR4 supervisor APIs include:

- IDCODE low/high full-register data fields.
- Reference clock override fields for clock enable/source/range, bandgap enable, HDMI mode, and pre-high-power override.
- MPLLA/MPLLB divide-clock and HDMI-clock override fields.
- MPLLA/MPLLB override and ASIC-input fields for enable, div5 clock, TX clock divider, multiplier, V2I, standby, VCO frequency, calibration force, fractional-N enable/configuration, clock sync, SSC enable/up-spread/PMIX/word-div2, SSC peak/stepsize split fields, fractional quotient/remainder/denominator, and charge-pump proportional/integral controls including gain-scheduled override fields.
- Supervisor-level controls for prescaler override, RTUNE request/ack, calibration code, alternate reference-clock low-power selection, DCO range/finetune, MPLL reference dividers, clock detection, MPLLA/MPLLB/bandgap state override outputs, RX VREF, TX VBOOST, debug bus selection, and reference DCO clock selection.

## Control Flow

There is no runtime control flow in this chunk. The declaration order mirrors the generated hardware register database:

1. Finish a CR3 lane RX adaptation configuration register that began before the chunk.
2. Emit CR3 lane RX adaptation, statistic, MPHY, analog TX/RX, and analog status field constants.
3. Emit CR3 raw-lane PCS, PMA, FSM, IRQ, TX control, RX control, and ATE field constants.
4. Switch to the CR4 supervisor indirect address block.
5. Emit CR4 supervisor ID/refclk/MPLL/SSC/prescaler/level/debug/ASIC-input field constants until the chunk stops mid-register.

Runtime behavior occurs only in driver code that includes this header and performs MMIO or indirect CR register reads/writes. Typical consumers use AMD display register helper macros or token-pasting helpers to combine a register offset, a field mask, and a field shift in read/modify/write operations.

## State And Invariants

The state represented here is hardware register layout, not software-owned mutable state. Important invariants visible in this chunk:

- Complete field definitions should have coherent shift/mask pairs. For example, a one-bit field at shift `0xa` should pair with a `0x0400L`-style mask, and a 16-bit payload should pair with `0xFFFFL`.
- Reserved fields are explicitly named and masked. Register update code should normally preserve those bits unless hardware documentation says otherwise.
- Override registers frequently pair value fields with enable fields, such as `*_OVRD_VAL` plus `*_OVRD_EN`, or a data/control field plus `*_OVRD_EN`. Software must treat those as paired hardware contracts.
- Status, done, ACK, IRQ, calibration-result, and valid/readback fields represent hardware-observed state. Their write semantics are not described by this header.
- Split high/low values, such as SSC peak/stepsize fields and pattern/data-mask fragments, depend on consumers assembling or disassembling multi-register values consistently.
- The CR3 raw-lane and CR4 supervisor register families are independent hardware namespaces even though they share generated field naming conventions.
- The chunk's first and last register groups are incomplete, so local validation cannot prove those groups have complete shift/mask coverage.

## Dependencies

- The matching register offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h`; this chunk does not define MMIO addresses by itself.
- The visible direct in-tree consumer is `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c`, which includes both `dpcs/dpcs_4_2_3_offset.h` and `dpcs/dpcs_4_2_3_sh_mask.h`.
- Register access depends on AMDGPU/DC display register helper macros outside this generated header. Those helpers determine read/modify/write behavior and any write-one-to-clear or read-only treatment.
- Sibling generated headers such as `dpcs_4_2_2_sh_mask.h`, `dpcs_4_2_3_offset.h`, and DCN register headers provide consistency references and address-level context, but the DPCS 4.2.3 generated database is authoritative for these macro names and bit encodings.

## Risks

- The chunk starts mid-register at `DPCSSYS_CR3_LANEX_DIG_RX_ADPTCTL_ADPT_CFG_9`; the heading and first shift macro are outside the requested range. A parser that treats line 77855 as a fresh register start will lose context for `ERR_SLE_ADPT_INIT`.
- The chunk ends mid-register at `DPCSSYS_CR4_SUP_DIG_MPLLB_ASIC_IN_2`; masks and remaining shift macros for that register are outside the requested range.
- A wrong shift or mask can compile cleanly while corrupting adjacent hardware bits, including reserved bits, IRQ masks, PLL controls, calibration fields, or override enables.
- Generated spelling is part of the API. Tokens such as `ASM1_DON`, `TRESH`, `PTTRN`, and `OVRD` should not be manually normalized unless all generated headers and consumers are regenerated together.
- The many repeated value/enable override pairs are easy to misuse. Enabling an override with a stale value, or writing only the value without enabling the override, can produce confusing PHY, lane-training, clocking, or diagnostic behavior.
- These are untyped preprocessor constants. The compiler cannot prevent combining a CR3 raw-lane shift with a CR4 supervisor mask, or using a field from one register family against another register offset.
- The raw-lane, analog, PLL, and calibration fields encode hardware-specific values whose legal ranges and side effects are not described in this header.
- Because this file is generated, manual edits risk being overwritten and can diverge from matching offset headers or sibling IP-version headers.

## Unresolved Cross-Chunk References

- The beginning of `DPCSSYS_CR3_LANEX_DIG_RX_ADPTCTL_ADPT_CFG_9` is before line 77855, including its comment heading and `ERR_SLE_ADPT_INIT__SHIFT`.
- Earlier CR3 lane RX adaptation configuration registers, including `ADPT_CFG_0..8`, are outside this chunk and provide context for the adaptation-control sequence.
- The remainder of `DPCSSYS_CR4_SUP_DIG_MPLLB_ASIC_IN_2` continues after line 80295, including additional shift fields and the corresponding masks.
- Later CR4 supervisor ASIC-input blocks, including subsequent MPLLB SSC split fields and div/HDMI clock ASIC-input registers, are outside this chunk.
- Address-level register definitions for visible fields are in `dpcs_4_2_3_offset.h`, not in this shift/mask slice.
- The semantic meaning of adaptation codes, DFE/CTLE/VGA/ATT levels, P-states, lane modes, MPLL encodings, SSC values, charge-pump values, DCC banks, signal-detect thresholds, and MPHY controls comes from AMD hardware documentation and driver call sites outside this generated header.


### chunk_f19b6692feda_0034 lines 80296-82707

# Chunk Research: chunk_f19b6692feda_0034

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`  
Line range: 80296-82707

## Scope

This chunk is part of a generated AMDGPU DPCS ASIC register bitfield header. It exports preprocessor macros only: each visible hardware register field is represented as a `__SHIFT` macro and usually a matching `_MASK` macro. There are no C functions, structs, enums, storage definitions, inline helpers, or runtime branches in this slice.

The chunk contains 2,178 `#define` lines across 235 visible register blocks. All visible names are under the `DPCSSYS_CR4_` namespace, so this slice documents the CR4 display/PHY register bank rather than CR0-CR3 or later banks.

## API Surface

The public API is the macro namespace consumed by AMD display and PHY code when assembling or extracting register fields. The macros are constants, not callable APIs, but they form a compile-time contract with register address definitions elsewhere in the same generated ASIC register set.

Major exported groups in this chunk:

- `DPCSSYS_CR4_SUP_DIG_MPLLB_ASIC_IN_*`: MPLLB SSC, PMIX, divider, fractional-N update, sync, SSC peak, and step-size field masks. The chunk starts mid-block at `DPCSSYS_CR4_SUP_DIG_MPLLB_ASIC_IN_2__MPLLB_WORD_DIV2_EN__SHIFT`.
- `DPCSSYS_CR4_SUP_DIG_MPLLA_DIV_CLK_ASIC_IN`, `DPCSSYS_CR4_SUP_DIG_MPLLA_HDMI_CLK_ASIC_IN`, `DPCSSYS_CR4_SUP_DIG_MPLLB_DIV_CLK_ASIC_IN`, and `DPCSSYS_CR4_SUP_DIG_MPLLB_HDMI_CLK_ASIC_IN`: divided-clock and HDMI clock selection fields for both MPLL A and MPLL B.
- `DPCSSYS_CR4_SUP_DIG_ASIC_IN`, `LVL_ASIC_IN`, and `BANDGAP_ASIC_IN`: supervisor-level PHY reset, reference clock, test, RTUNE handshake, MPLL state, voltage/reference level, and bandgap enable fields.
- `DPCSSYS_CR4_SUP_DIG_MPLLA_*` and `DPCSSYS_CR4_SUP_DIG_MPLLB_*`: charge-pump, analog, power-control, status, timer, calibration, DAC, and SSC spread-type fields for both PLLs. Most A/B blocks mirror each other.
- `DPCSSYS_CR4_SUP_ANA_*`: analog prescaler, RTUNE, bandgap, switch/power measurement, MPLL miscellaneous, override, ATB, control, and reserved registers.
- `DPCSSYS_CR4_SUP_DIG_RTUNE_*`: RTUNE debug/config/status, set values, observed status values, counters, and TX calibration code fields.
- `DPCSSYS_CR4_SUP_DIG_ANA_*_OVRD_OUT` and related status macros: digital-to-analog override output fields for MPLLA, MPLLB, RTUNE, bandgap, PMIX, and aggregate analog status.
- `DPCSSYS_CR4_LANE0_*`: lane 0 digital ASIC lane/TX override and status macros, TX power-state sequencing, DCC DAC access, TX clock alignment, LBERT, RX status/match/stat counters, analog TX override/status, and analog TX control registers.
- `DPCSSYS_CR4_LANE1_*`: lane 1 digital ASIC lane/TX/RX override macros, RX equalization and CDR/VCO ASIC inputs, RX/TX status outputs, OCLA, TX power-state sequencing, DCC DAC access, TX clock alignment, LBERT, and the beginning of RX power-control P-state fields.

## Control Flow

There is no executable control flow in this chunk. The only ordering is the generated register-map order:

1. Supervisor digital and analog CR4 definitions.
2. MPLLA/MPLLB duplicated field layouts.
3. Clock/reset and RTUNE definitions.
4. Supervisor analog override/status definitions.
5. Lane 0 digital, TX power, RX statistic, and analog TX definitions.
6. Lane 1 digital, RX/TX override, TX power, and initial RX power definitions.

Runtime control flow lives in downstream driver code that includes this header and uses these macros with register read/write helpers. This chunk only supplies bit positions and masks.

## State Model

No software state is stored here. The macros describe hardware register state:

- PLL state: enable, standby, fractional-N configuration, spread-spectrum settings, PMIX, divider, DAC, lock timers, calibration, and status fields.
- Supervisor state: PHY reset, reference clock selection/enable, burn-in/powerdown test controls, RTUNE request/acknowledge, bandgap/reference controls, and analog measurement routing.
- Lane state: per-lane override enable bits, requested lane rate/width/P-state, TX polarity/invert, data enable, resets, loopback, beacon, TX power-state controls, DCC DAC command/acknowledge fields, LBERT pattern/test controls, RX status match/stat collection, RX equalization and CDR/VCO controls, and RX power-state enables/resets.
- Reserved fields are explicitly named and masked in many registers, especially `RESERVED_15_8`, `RESERVED_15_10`, `RESERVED_15_2`, `RESERVED_15_9`, and `RESERVED_15_14`. Downstream code should preserve or intentionally program these bits according to hardware guidance, not infer semantics from the macro names.

## Dependencies

This header depends only on the C preprocessor and its include guard from the start of `dpcs_4_2_3_sh_mask.h`. The chunk itself introduces no includes.

Functional dependencies are external:

- Matching register address macros are expected in the companion DPCS register offset/header files for ASIC version `dpcs_4_2_3`.
- Downstream AMDGPU display/PHY code must pair these `_MASK` and `__SHIFT` macros with register access helpers to pack and unpack bitfields.
- Macro names encode hardware register and field identity. Consumers depend on exact spelling and numeric mask/shift constants; there is no type checking.

## Risks

- The chunk starts inside `DPCSSYS_CR4_SUP_DIG_MPLLB_ASIC_IN_2`; shifts for `MPLLB_SSC_EN`, `MPLLB_SSC_UP_SPREAD`, and `MPLLB_PMIX_EN` are in the previous chunk, while their masks are visible here. A per-file merge must join adjacent chunks before claiming complete coverage of that register.
- The chunk ends inside `DPCSSYS_CR4_LANE1_DIG_RX_PWRCTL_RX_PSTATE_P1`; only the first two `__SHIFT` macros are in range. The remaining shifts and all masks for this register continue after line 82707.
- Because this is generated register metadata, manual edits are high risk. A one-bit mask or shift error can silently program the wrong hardware field.
- A/B PLL and lane 0/lane 1 blocks are highly repetitive. Copy/paste or generator drift can produce plausible but incorrect macro names or values that are hard to catch by compilation alone.
- Reserved masks are exposed as writable constants. Downstream callers that use broad writes instead of masked read-modify-write may alter reserved hardware bits.
- The macros use `L`-suffixed integer constants and are untyped. Expression width and sign behavior are usually safe for these 16-bit masks, but consumers should still avoid assumptions beyond the constants provided.

## Unresolved Cross-Chunk References

- Previous chunk: complete beginning of `DPCSSYS_CR4_SUP_DIG_MPLLB_ASIC_IN_2`, including the block comment and the first three shift macros at lines 80292-80295.
- Next chunk: rest of `DPCSSYS_CR4_LANE1_DIG_RX_PWRCTL_RX_PSTATE_P1`, plus following lane 1 RX power-control blocks.
- Whole-file context: companion address-register definitions and downstream users are outside this chunk, so actual read/write paths, initialization sequences, and hardware sequencing constraints cannot be verified from this slice alone.


### chunk_332ec23af6ee_0035 lines 82708-85117

# Chunk Research: chunk_332ec23af6ee_0035

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 82708-85117

## Scope

This chunk is a generated AMD DPCS 4.2.3 shift/mask header segment for the `DPCSSYS_CR4` lane register space. It exports C preprocessor constants for register bitfield shifts and masks; it contains no C functions, structs, data objects, runtime branches, loops, or direct register I/O.

The line range starts in the middle of `DPCSSYS_CR4_LANE1_DIG_RX_PWRCTL_RX_PSTATE_P1`, after that register's first two shift macros were defined by the previous chunk. It then completes lane 1 RX power, VCO calibration, RX CDR/DPLL, adaptation/status, MPHY, digital/analog override, and analog TX/RX field definitions. The range then begins lane 2 and continues through lane 2 ASIC interface, TX power, RX power, VCO calibration, CDR/DPLL, and RX adaptation configuration fields. It ends at the comment for `DPCSSYS_CR4_LANE2_DIG_RX_ADPTCTL_ATT_STATUS`; the actual ATT status field macros are in the next chunk.

## API Surface

The exported API is the generated macro set:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Major lane 1 register families in this chunk include:

- RX power-control P-states and timings: `RX_PSTATE_P1`, `RX_PSTATE_P2`, and `RX_PWRUP_TIME_1` through `RX_PWRUP_TIME_3`.
- RX VCO calibration controls, timing, and status: `RX_VCO_CAL_CTRL_0` through `_2`, `RX_VCO_CAL_TIME_0` through `_1`, and `RX_VCO_STAT_0` through `_2`.
- RX alignment, LBERT, CDR, DPLL, and frequency-bound controls: `RX_ALIGN_XAUI_COMM_MASK`, `RX_LBERT_CTL`, `RX_LBERT_ERR`, `RX_CDR_CDR_CTL_0` through `_4`, `RX_CDR_STAT`, `RX_DPLL_FREQ`, and `RX_DPLL_FREQ_BOUND_0/_1`.
- RX adaptation controls and status: `RX_ADPTCTL_ADPT_CFG_0` through `_9`, reset controls, ATT/VGA/CTLE/DFE status registers, slicer controls, DFE VDAC offsets, error levels, DAC selector registers, and CR bank address/data.
- RX statistics and counters: load value, data mask, match controls, statistic controls, sample count, statistic counters 0-6, calibration compare clock control, and stat stop.
- MPHY RX low-speed and PWM controls.
- Digital-to-analog override outputs for TX, RX, term codes, TX EQ, RX VCO, RX calibration, RX DAC/AFE/CTLE/scope/slicer/IQ/calibration, analog status, MPHY, signal detect, and TX DCC DAC.
- Lane 1 analog TX/RX field definitions for override measurement, power override, alternate bus, ATB, DCC, term code, clocks, misc, reserved, RX clock/CDR/slicer/power/squelch/calibration/ATB/force registers.

Major lane 2 register families in this chunk include:

- Digital ASIC override and ASIC input/output interfaces for lane, TX, RX, RX EQ, RX CDR VCO, OCLA, and late extra override groups.
- TX power-control P-states `P0`, `P0S`, `P1`, `P2`; TX power-up timings; TX DCC CR bank, DAC control/range/select/ack/address; TX clock alignment; and TX LBERT control.
- RX power-control P-states `P0`, `P0S`, `P1`, `P2`; RX power-up timings; RX VCO calibration controls/timers/status; RX alignment/LBERT; RX CDR/DPLL/frequency-bound controls; and RX adaptation configuration registers `ADPT_CFG_0` through `ADPT_CFG_9` plus `RST_ADPT_CFG`.

The corresponding register index macros are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h`, for example lane 1 RX power/adaptation offsets around `0x1140`-`0x117f` and lane 2 offsets around `0x1200`-`0x127f`.

## Control Flow

There is no executable control flow. The implied consumer flow is:

1. Select the matching `ixDPCSSYS_CR4_*` register offset from `dpcs_4_2_3_offset.h`.
2. Pack or decode a field using this chunk's `__SHIFT` and `_MASK` constants.
3. Access the register through AMDGPU display/DPCS register helpers supplied elsewhere.

At the hardware level, the fields support ordered lane bring-up and diagnostics: program or observe ASIC override paths, enable TX/RX analog and digital blocks by P-state, apply timing windows, control DCC and VCO calibration, tune or monitor CDR/DPLL behavior, run RX adaptation, and read counters/status.

## State Represented

Lane 1 state represented here includes RX analog front-end, clock regulator, clock, DESER, CDR, VCO reset/calibration/continuous-calibration, and digital-clock enable bits for P1/P2; RX power-up timing fields; VCO calibration state, final counter, correctness/up/too-fast status, and FSM state; LBERT sync/error fields; CDR phase/frequency update gains, SSC on/off counters, DPLL frequency and bounds; adaptation thresholds, mu values, CTLE/VGA/ATT/DFE enablement and status; slicer/DAC/VDAC offsets; statistics match/counting state; and extensive analog override/status mirrors for TX/RX.

Lane 2 state represented here includes the digital ASIC-facing and override controls for lane/TX/RX paths, including TX voltage/current/PISO/ELECIDLE/driver enables and RX termination, AFE, CDR, VCO, EQ, adaptation, and detection controls. It also includes TX P-state and DCC state, RX P-state and calibration state, CDR/DPLL state, and adaptation setup state through reset control.

Most registers are 16-bit field layouts with explicit `RESERVED_*` masks where generated metadata reserves unused bits. Several registers expose full-width data or address fields, such as CR bank address/data, while many status/configuration fields are narrow bit ranges.

## Dependencies

This header segment depends structurally on the matching generated offset header, `dpcs_4_2_3_offset.h`; the mask/shift macros alone do not provide MMIO or indexed-register addresses. Repository include search shows `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c` includes both the DPCS 4.2.3 offset header and this shift/mask header, making these macros part of the DCN 3.1.6 display resource register description.

Runtime dependencies live outside this chunk: AMD display register helpers perform the actual reads, writes, polling, and bitfield packing. This chunk is generated register metadata and should be treated as an ABI-like hardware contract for the DPCS 4.2.3 IP version.

## Risks

- Boundary risk: the chunk starts mid-definition for `DPCSSYS_CR4_LANE1_DIG_RX_PWRCTL_RX_PSTATE_P1`, so its full field list requires the preceding chunk.
- Boundary risk: the chunk ends before `DPCSSYS_CR4_LANE2_DIG_RX_ADPTCTL_ATT_STATUS` fields, so lane 2 adaptation status coverage continues in the next chunk.
- Hardware ABI risk: changing a shift or mask can silently target the wrong CR4 lane bit and affect link bring-up, power sequencing, calibration, adaptation, or diagnostics.
- Repetition risk: lane 1 and lane 2 families are highly symmetric but not textually identical in chunk coverage. Manual edits can easily mix lane prefixes, P-state suffixes, or status/control masks.
- Access-semantic risk: names such as `STAT`, `STATUS`, `ACK`, `CAL_DONE`, `REQ`, `RESET`, `OVRD_EN`, and `RESERVED` imply read-only, latch, handshake, or reserved behavior, but the header does not encode access type.
- Range risk: callers must constrain source values before packing into narrow fields such as timing counters, DPLL bounds, CDR gains, adaptation thresholds, DFE taps, DAC controls, and analog override values.
- Version risk: related DPCS headers such as `dpcs_4_2_0_sh_mask.h` and `dpcs_4_2_2_sh_mask.h` contain similar CR4 lane layouts, but they are separate ASIC/IP contracts and are not interchangeable without comparing the paired offsets and masks.

## Unresolved Cross-Chunk References

- Lines before 82708 contain the start of `DPCSSYS_CR4_LANE1_DIG_RX_PWRCTL_RX_PSTATE_P1`, including `RX_P1_ANA_AFE_EN` and `RX_P1_ANA_CLK_VREG_EN` shift definitions and likely the register comment.
- Lines after 85117 define `DPCSSYS_CR4_LANE2_DIG_RX_ADPTCTL_ATT_STATUS` and continue lane 2 RX adaptation status and later lane 2 register families.
- Offset/base context is not in this `_sh_mask.h` chunk and must be resolved from `dpcs_4_2_3_offset.h` plus the consuming DPCS base definitions in DCN resource code.
- Reset values, legal enum meanings, timing units, calibration polling requirements, and read/write side effects are not visible in this generated field list.


### chunk_878f6abaf9f5_0036 lines 85118-87543

# Chunk Research: chunk_878f6abaf9f5_0036

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`  
Line range: 85118-87543

## Scope

This chunk is part of a generated AMD DPCS 4.2.3 shift/mask header. It exports C preprocessor macros only: each register field has a `__SHIFT` macro and usually a corresponding `_MASK` macro. There are no functions, types, runtime branches, or local storage in this range.

The line range starts inside `DPCSSYS_CR4_LANE2_DIG_RX_ADPTCTL_ATT_STATUS` and ends inside `DPCSSYS_CR4_RAWLANE0_DIG_PCS_XF_RX_PCS_IN`, so the first and last register groups are incomplete within this chunk.

## API Surface

The public API is a set of register-field constants named with the pattern:

- `DPCSSYS_CR4_<block>__<field>__SHIFT`
- `DPCSSYS_CR4_<block>__<field>_MASK`

Major register families covered here:

- `DPCSSYS_CR4_LANE2_DIG_RX_ADPTCTL_*`: lane 2 RX adaptation status and control fields for ATT/VGA/CTLE/DFE taps, DFE data/error VDAC offsets, slicer controls, adaptation reset, DAC control selection, and CR bank address/data.
- `DPCSSYS_CR4_LANE2_DIG_RX_STAT_*`: lane 2 RX statistic/load/match/control/counter fields including sample counter, statistic counters 0-6, match controls, clock controls, and statistic stop.
- `DPCSSYS_CR4_LANE2_DIG_MPHY_*`: lane 2 MPHY RX PWM/termination/stable-count fields.
- `DPCSSYS_CR4_LANE2_DIG_ANA_*` and `DPCSSYS_CR4_LANE2_ANA_*`: lane 2 analog TX/RX override, status, calibration, termination, EQ, DCC, ATB, power, clock, and reserved register fields.
- `DPCSSYS_CR4_LANE3_DIG_ASIC_*`: lane 3 ASIC-facing override/input/output fields for lane loopback, TX request/pstate/rate/width/data enable, TX cursor/drive controls, HDMI mode, RX adaptation status, and ASIC input/output mirrors.
- `DPCSSYS_CR4_LANE3_DIG_TX_PWRCTL_*`: lane 3 TX power-control pstate configuration, power-up timing, DCC CR bank, DCC DAC control/range/select/ack/address, TX clock alignment, and LBERT control.
- `DPCSSYS_CR4_LANE3_DIG_RX_STAT_*`: lane 3 RX statistic fields parallel to the lane 2 RX statistic group.
- `DPCSSYS_CR4_LANE3_DIG_ANA_*` and `DPCSSYS_CR4_LANE3_ANA_*`: lane 3 analog TX override/status/DCC/power/ATB/termination/misc/reserved fields.
- `DPCSSYS_CR4_RAWCMN_DIG_*`: common raw PHY controls for PHY reset, MPLLA/MPLLB overrides, SSC/fract-N settings, common control, MPLL state, calibration/status, AON rtune values, SRAM config, power-gate/supply/resistor/reference overrides, and miscellaneous common configuration.
- `DPCSSYS_CR4_RAWLANE0_DIG_PCS_XF_*`: rawlane0 PCS crossbar TX/RX override and PCS input/output fields.

All values are hexadecimal integer constants, mostly 16-bit masks with `L` suffixes. Consumers combine these macros with corresponding register offsets from the paired DPCS 4.2.3 offset header and AMD register helper macros to read, write, mask, and shift hardware register fields.

## Control Flow

There is no executable control flow in this chunk. The only ordering is generated register-map ordering:

1. Lane 2 RX adaptation/statistic and analog field definitions continue from the previous chunk.
2. The chunk transitions to lane 3 ASIC, TX power-control, RX statistic, and analog field definitions.
3. It then moves to CR4 raw common definitions.
4. It ends in rawlane0 PCS TX/RX crossbar field definitions.

Any actual sequencing, polling, reset ordering, read-modify-write behavior, or self-clearing behavior is implemented by consumer driver code and hardware, not by this header.

## State Model

The macros describe hardware state fields, not software-owned state. Visible state categories include:

- Adaptation status and control: `ATT_ADPT_CODE`, `VGA_ADPT_CODE`, `CTLE_*_ADPT_CODE`, `DFE_TAP*_ADPT_CODE`, `ASM1_DONE`/`ASM1_DON`, `RESET_ASM1`, adaptation request/continuous/off-cancel controls, and DFE/slicer offset fields.
- RX statistic machinery: pattern masks/matches, statistic source/shift selections, counter enables, pause/clock controls, sample counts, statistic counters, and stop controls.
- TX analog and power state controls: TX reference generation, VCM hold, clock enables, reset, serial/data enable, RX detect allowance, DCC compensation calibration, VBOOST, and timing fields.
- RX analog controls: AFE, CDR, deserializer, VCO, calibration muxes, DAC controls, ATT/VGA/CTLE settings, scope, slicer, IQ phase adjustment, and status readbacks.
- ASIC and PCS handshakes: request/ack, reset, pstate, rate, width, LPD, MPLL selection/enables, detect-RX request/result, data enable, loopback, adaptation enables, and override-enable bits.
- Common PHY controls: PHY function reset, MPLLA/MPLLB divider/bandwidth/SSC/fract-N overrides, MPLL state/bank selection, SRAM init indication, rtune values, power-gate controls, supply and resistor overrides, reference range override, and common miscellaneous controls.

Many fields are paired as `<signal>_OVRD_VAL` and `<signal>_OVRD_EN`; the value bit has effect only when the corresponding override-enable bit is asserted by consumer code or hardware rules.

## Dependencies

- This header depends on the C preprocessor; it has no include-time computation in this chunk.
- The macros are meaningful only with the matching DPCS 4.2.3 register offset definitions and the hardware register database for the target ASIC/IP revision.
- The direct include pattern for this DPCS 4.2.3 shift/mask header elsewhere in the repository is the DCN 3.1.6 resource path, which includes `dpcs/dpcs_4_2_3_offset.h` together with this file.
- Consumer code is expected to use AMD GPU/display register access helpers that know the base address, instance, offset, mask, and shift conventions.
- The comments beginning with `//DPCSSYS_...` are register group markers generated into the header; they are not parsed by C but are useful for chunk and register-family boundaries.

## Risks

- Bitfield drift risk: these constants are ASIC/IP-version-specific. Reusing a same-named or similar field from another DPCS/DCN header can silently program the wrong bit.
- Boundary risk: this chunk starts after the comment for `DPCSSYS_CR4_LANE2_DIG_RX_ADPTCTL_ATT_STATUS`; the register name is inferable from the macro names but the full group begins in the previous chunk. It also ends before all masks for `DPCSSYS_CR4_RAWLANE0_DIG_PCS_XF_RX_PCS_IN` are visible.
- Reserved-field risk: many groups expose `RESERVED*` shift/mask macros. Consumer code should not treat those as writable feature fields unless hardware documentation explicitly requires preserving or setting them.
- Override risk: fields ending in `_OVRD_EN`, `_OVRD_VAL`, `_SELF_CLEAR_DISABLE`, reset, clock, power, and calibration names can change live PHY behavior. Incorrect read-modify-write or stale masks can disrupt display link bring-up, PHY calibration, or power transitions.
- Width/sign risk: most masks are 16-bit fields with `L` suffixes, but field widths vary. Callers must shift and mask before composing register values, especially for multi-register fields such as split timing, EQ, and rtune values.
- Generated-header maintenance risk: manual edits to one shift or mask can compile cleanly while breaking hardware programming. Changes should be regenerated or checked against the authoritative register database and the paired offset header.

## Unresolved Cross-Chunk References

- Previous chunk: the `DPCSSYS_CR4_LANE2_DIG_RX_ADPTCTL_ATT_STATUS` group marker and any immediately preceding lane 2 adaptation reset/config fields are outside this line range.
- Next chunk: remaining masks for `DPCSSYS_CR4_RAWLANE0_DIG_PCS_XF_RX_PCS_IN` and the following `DPCSSYS_CR4_RAWLANE0_DIG_PCS_XF_RX_PCS_IN_1` group continue after line 87543.
- Offset definitions are not in this file. The corresponding register addresses/offsets must be taken from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h`.
- Legal values, reset values, access permissions, side effects, and required sequencing are not specified by these macros. They require hardware documentation or the driver code that consumes these fields.


### chunk_696112237305_0037 lines 87544-89971

# Chunk Research: chunk_696112237305_0037

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 87544-89971

## Scope

This chunk is a generated AMD DPCS 4.2.3 register field header slice. It contains only C preprocessor constants for bit shifts and masks; there are no functions, structs, enums, executable statements, includes, or local declarations in this range. The public surface is the set of `#define` names that encode fields for `DPCSSYS_CR4_RAWLANE*` hardware registers.

The visible range starts in the middle of RAWLANE0 RX PCS input definitions, covers the tail of RAWLANE0, covers a large contiguous RAWLANE1 block, and enters the beginning of RAWLANE2 FSM fast-control definitions.

## APIs And Exports

The exported API is macro-only:

- `...__<FIELD>__SHIFT` macros define the field's least-significant bit position.
- `...__<FIELD>_MASK` macros define the corresponding 16-bit register mask, with constants carrying an `L` suffix.
- Comment lines such as `//DPCSSYS_CR4_RAWLANE1_DIG_PCS_XF_RX_PCS_IN` divide the macro stream by register name.

Visible register families include:

- RAWLANE0 PCS/XF receive fields and ATE overrides: RX PCS load values, equalization fields, RX/TX direction hints, lane number, reserved registers, ATE override inputs, RX EQ override inputs, termination control, RX phase-2 calibration, ATE RX/TX override extensions, and TX loopback controls.
- RAWLANE0 FSM, IRQ, PMA, TX_CTL, and RX_CTL fields: FSM override/status/fast flags, common calibration status, CR lock, TX DCC flags/status, OCLA enables, RX/TX IRQ status and clear bits, IRQ masks, PMA lane and supervisor overrides, PMA RX/TX handshakes, RTUNE, MPHY overrides, RX adapt PMA override, TX FSM/clock/DCC controls, and RX FSM/LOS/data-enable/adapt/offcan controls.
- RAWLANE1 mostly repeats the lane schema, beginning with TX PCS/XF overrides and continuing through RX PCS/XF, FSM, IRQ, PMA, TX_CTL, RX_CTL, and ATE override blocks.
- RAWLANE2 begins with PCS/XF TX/RX blocks and continues into the first FSM registers, ending at the comment for `DPCSSYS_CR4_RAWLANE2_DIG_FSM_FAST_RX_PWRUP`.

No callable API is defined here. Consumers are expected to combine these masks and shifts with separately defined register addresses and AMD driver bitfield helpers.

## Control Flow

There is no runtime control flow in the chunk. The only ordering is the generated register-map order:

1. RAWLANE0 RX PCS/XF tail definitions continue from a prior chunk.
2. RAWLANE0 FSM, IRQ, PMA, TX_CTL, RX_CTL, and ATE extension registers are listed in sequence.
3. RAWLANE1 definitions repeat the same hardware-lane pattern in a more complete visible block.
4. RAWLANE2 definitions begin and proceed through RX PCS/XF and early FSM fast flags before the line range ends.

The naming pattern is significant to downstream code: register name, double underscore, field name, then either `__SHIFT` or `_MASK`. Generated consumers can derive field identity by pairing same-prefix shift and mask macros.

## State Modeled By This Chunk

The macros model hardware register state, not C program state. All visible fields are packed into 16-bit register masks. Important state categories include:

- Link and PCS state: `REQ`, `RESET`, `ACK`, `RATE`, `WIDTH`, `PSTATE`, `LPD`, `MPLLB_SEL`, `MPLL_EN`, master MPLL state bits, data-enable bits, and RX/TX override enable bits.
- RX adaptation/equalization state: AFE/DFE enable, adapt request/ack, continuous adapt/offcan, FOM, TX pre/main/post direction fields, reference/VCO load values, CTLE/VGA/DFE tap fields, IQ phase adjustment, and phase-2 calibration request/ack.
- Test and override state: ATE override value/enable pairs, async TX/RX data controls, loopback enable overrides, VBOOST/IBOOST, LOS LFPS/threshold overrides, termination override values, and PCS/PMA data-enable overrides.
- FSM state: jump address/control bits, memory address monitor, status monitor fields such as `STATE`, `CMD_RDY`, ALU flags, wait counter, read/write mask disable status, fast calibration/adaptation booleans, CR register/memory locks, TX DCC flags/status, and OCLA enables.
- Interrupt state: RX/TX reset/request/rate/pstate/adapt/phase-cal/loopback/DCC IRQ status bits, matching clear bits, and mask registers.
- PMA state: lane MPLL enable override in/out, supervisor state, PMA TX/RX request/reset/beacon/async/data-enable overrides, PMA ACK bits, lane RTUNE request/ack, MPHY PWM/term controls, and RX adapt phase-adjust override.

Reserved masks are part of the published layout. They should be treated as hardware-reserved fields by consumers unless another authoritative hardware table says otherwise.

## Dependencies And Integration

This header fragment depends implicitly on the surrounding generated register package:

- Register address macros are expected to live in a companion offset/header file for the same DPCS 4.2.3 block; this chunk only supplies masks and shifts.
- Driver call sites likely use AMD register access helpers that take a register address plus these `__SHIFT`/`_MASK` definitions to set or extract fields.
- The repeated RAWLANE0/RAWLANE1/RAWLANE2 naming implies that higher-level code may select a physical lane and then use lane-specific register names rather than a single indexed macro.
- Hardware semantics such as write-one-to-clear IRQ behavior, reserved-bit preservation, calibration sequencing, and valid encodings are not encoded in these macros.

There are no direct source-level dependencies in this chunk such as headers, types, or functions.

## Risks

- The chunk begins and ends at non-semantic boundaries. RAWLANE0 RX PCS definitions are already in progress at line 87544, and RAWLANE2 `FAST_RX_PWRUP` is only introduced by comment at line 89971 with its field macros outside this range.
- Because this is a generated, repetitive hardware map, copy/paste or generation drift between RAWLANE0, RAWLANE1, and RAWLANE2 definitions is a primary risk. A single wrong shift or mask would silently corrupt MMIO field access.
- Reserved masks occupy many high bits. Any write path that fails to preserve reserved bits could alter undocumented hardware state.
- IRQ and clear-register names are visible, but the chunk does not document access semantics. Treating clear bits as ordinary state bits could cause lost interrupts or unintended clears.
- The macros do not enforce field widths, valid encodings, volatile access ordering, or lane/register pairing. Safety depends on external register helpers and call-site discipline.
- Some fields with similar names exist in PCS and PMA blocks with different directions and override semantics; using a PCS mask with a PMA address, or a RAWLANE1 mask with a RAWLANE2 address, would still compile.

## Unresolved Cross-Chunk References

- Lines before 87544 define the start of `DPCSSYS_CR4_RAWLANE0_DIG_PCS_XF_RX_PCS_IN`; this chunk only sees the final masks for `ADAPT_CONT`, `OFFCAN_CONT`, `RESET`, and reserved bit 15, then subsequent RX PCS registers.
- Register base addresses and offsets for all visible names are outside this chunk and must be reconciled with companion DPCS 4.2.3 register offset headers.
- Earlier chunks likely contain RAWLANE0 TX PCS/XF and RX override input definitions that pair with the RAWLANE0 RX/ATE/FSM/PMA tail visible here.
- Later chunks continue RAWLANE2 after the `DPCSSYS_CR4_RAWLANE2_DIG_FSM_FAST_RX_PWRUP` comment and likely complete RAWLANE2 FSM, IRQ, PMA, TX_CTL, RX_CTL, and later lane definitions.
- Hardware behavioral meaning for calibration, adaptation, IRQ clear, and reserved fields is not visible in this generated mask slice and must come from adjacent driver code or hardware documentation.


### chunk_1b15ffad3d1d_0038 lines 89972-92425

# Chunk Research: chunk_1b15ffad3d1d_0038

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 89972-92425

## Scope

This chunk is a generated AMD DPCS 4.2.3 shift/mask header slice for `DPCSSYS_CR4` DisplayPort PHY register fields. It contains C preprocessor constants only: register comment markers followed by `__SHIFT` and `_MASK` macros for bit positions and bit ranges. There are no functions, structs, enums, storage definitions, executable statements, or include-guard transitions in this range.

The slice starts in the tail of the `DPCSSYS_CR4_RAWLANE2_DIG_FSM_FAST_RX_PWRUP` group, continues through the remaining raw lane 2 digital FSM/IRQ/PMA/TX/RX/PCS groups, covers a large raw lane 3 digital PCS/FSM/IRQ/PMA/TX/RX region, then enters always-on lane register views for `RAWAONLANE0` and the beginning of `RAWAONLANE1`. It ends inside the `DPCSSYS_CR4_RAWAONLANE1_DIG_FAST_FLAGS_2` group, so that register's masks continue after this chunk.

The requested line range contains 2,124 `#define` directives and 330 register comment groups. Of the defines, 1,090 are `__SHIFT` macros and 1,034 are `_MASK` macros.

## APIs And Data Defined

- The exported API surface is the generated macro namespace `DPCSSYS_CR4_*__<FIELD>__SHIFT` and `DPCSSYS_CR4_*__<FIELD>_MASK`.
- These macros describe bitfield packing and extraction for indexed DPCS registers. They are intended to be used with matching register-address macros from `dpcs_4_2_3_offset.h`, for example `ixDPCSSYS_CR4_RAWLANE2_*`, `ixDPCSSYS_CR4_RAWLANE3_*`, and `ixDPCSSYS_CR4_RAWAONLANE*_*`.
- Most visible fields describe 16-bit register layouts, with masks expressed as hexadecimal constants ending in `L`. Some earlier file regions use wider display register fields, but this chunk's raw lane and always-on lane groups are mostly 16-bit CR register fields.
- Reserved fields are explicit generated API entries, for example `RESERVED_15_1`, `RESERVED_15_2`, `RESERVED_15_8`, and `RESERVED_15_15`. They document occupied or unused bit ranges but do not supply access policy.

Major macro families visible in this chunk:

- Raw lane 2 FSM and fast-calibration controls: fast RX VCO wait/calibration, common MPLL/RCAL status, continuous RX calibration/adaptation flags, packed fast flags, CR register/memory locks, TX DCC flags/status, OCLA enables, TX EQ update flag, and RX IQ phase offset.
- Raw lane 2 IRQ controls: reset-return request; RX reset/request/rate/P-state/adapt request/adapt disable IRQ flags and clear bits; packed IRQ masks; lane transceiver mode, phase-2 calibration, lane RX-to-TX serial loopback, DCC on-demand, TX reset, and TX request IRQ/clear fields.
- Raw lane 2 PMA transfer/override bridge: lane override input/output, supervisor override/input, TX override output, RX override output/input, lane retune control, MPHY override input/output, and RX adaptation override output. These fields include TX/RX reset, request/ack, rate, P-state, polarity, loopback, DCC, adaptation, EQ, signal-detect, and MPHY handoff bits.
- Raw lane 2 TX/RX control and PCS transfer fields: TX FSM and clock control, TX DCC continuous status, OCLA/UPCS OCLA, RX FSM/LOS/data-enable controls, RX off-cancel/adaptation status, ATE RX/TX override inputs, master MPLL loop, and the tail of PCS TX override input groups.
- Raw lane 3 PCS transfer fields: TX override inputs/outputs and TX PCS inputs; RX override inputs/outputs and RX PCS inputs/outputs; RX adaptation ack/FOM; RX TXPRE/TXMAIN/TXPOST direction fields; lane number and reserved register views; ATE override input; RX EQ delta/IQ override; TX/RX termination override/input; and RX phase-2 calibration.
- Raw lane 3 FSM, IRQ, PMA, TX, RX, and PCS families: these largely mirror lane 2 but include the earlier lane 3 PCS fields that began before its FSM block in this chunk.
- Always-on lane 0 digital register views: AFE IDAC offsets, RX adaptation IQ/FOM/ATT/VGA/CTLE/DFE taps, DFE VDAC/reference offsets, RX phase adjust/map, MPLL coarse tune, initial power-up status, fast flags, slicer controls, lane common calibration status, generic adaptation controls 0-7, MPLL disable, lane transceiver mode, LOS and signal-detect filters, RX override outputs, RX DCC calibration code groups, TX DCC bank/control, MPLL bandgap control, signal-detect override/input, firmware configuration, and TX DCC configuration.
- Always-on lane 1 beginning: the same AFE/RX-adaptation/DFE/MPLL/fast-flag/adaptation-control pattern as lane 0 through the first part of `FAST_FLAGS_2`.

Representative field patterns:

- Single-bit control or status groups use a field at shift `0x0` plus a high reserved mask, such as `FAST_RX_VCO_WAIT`, `RX_REQ`, `TX_REQ`, `RX_ADAPT_DONE`, or `LANE_MPLLA_DISABLE`.
- Packed status/control groups aggregate many single-bit flags, such as `DIG_FSM_FAST_FLAGS`, `DIG_IRQ_CTL_IRQ_MASK`, `DIG_FAST_FLAGS`, and `DIG_FAST_FLAGS_2`.
- Multi-bit analog/adaptation values use contiguous low masks, such as 8-bit `*_IDAC_OFST`, `*_VDAC_OFST`, `*_REF_LVL`, `*_ADPT_ATT`, 10-bit `VGA_ADPT_VAL`, split CTLE boost/pole fields, and 12- or 13-bit DFE tap values.
- Full-width register payloads use `VAL_MASK 0xFFFFL`, for example `DPCSSYS_CR4_RAWAONLANE0_DIG_ADPT_CTL_0` through `_7` and their lane 1 counterparts.

## Control Flow

There is no runtime control flow in this chunk. The operational flow is compile-time macro expansion by AMD display register helper code:

1. A consumer includes the matching DPCS offset header and this shift/mask header for ASIC register version 4.2.3.
2. Register helper macros select an indexed register address from `dpcs_4_2_3_offset.h`.
3. Field helper macros combine a register name with this chunk's `__SHIFT` and `_MASK` symbols to compose write values, isolate read fields, or perform read-modify-write updates.
4. The resulting indexed MMIO operation programs or observes DPCS raw lane and always-on lane hardware state.

Incorrect constants in this chunk affect control flow only indirectly. A wrong shift or mask can make the consumer write the wrong bit, preserve the wrong reserved range, poll the wrong status flag, or report an incorrect calibration/status value.

## State And Data Effects

- This header does not mutate software state by itself.
- The constants describe mutable hardware state for CR4 raw lanes and always-on lane views: PHY reset/request/ack handshakes, RX/TX P-state transitions, fast calibration, continuous calibration, DCC, VCO/MPLL/RCAL common calibration, CDR/phase and IQ controls, loopback, LOS/signal-detect, RX adaptation, TX equalization, and diagnostic observation.
- IRQ-related macros describe stateful interrupt pending, clear, and mask registers. The header does not encode whether a clear field is write-one-to-clear, self-clearing, or level-sensitive.
- Override families encode value and enable paths across PMA/PCS/ASIC-like transfer registers. The macros do not enforce sequencing between override value fields and corresponding enable/ack/status bits.
- Always-on lane fields expose retained or low-power lane state such as adaptation results, calibration codes, signal-detect configuration, firmware configuration bits, MPLL disable status, and coarse tune values.
- Status-looking fields include suffixes such as `*_STATUS`, `*_DONE`, `*_ACK`, `*_FOM`, `*_IN`, `*_OUT`, `*_PMA_IN`, `*_PCS_IN`, and `*_OVRD_OUT`; write-looking fields include `*_OVRD_IN`, `*_IRQ_CLR`, `*_MASK`, `*_CTL`, `*_CONFIG`, `*_DISABLE`, `*_BANK_ADDR`, and `*_BANK_DATA`. The header itself does not encode access permissions.

## Dependencies

- The direct include site visible in this tree is `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c`, which includes both `dpcs/dpcs_4_2_3_offset.h` and `dpcs/dpcs_4_2_3_sh_mask.h`.
- The address/index side of this macro API is in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h`.
- Runtime use depends on AMD display/DC register helper infrastructure that token-pastes register and field names, applies masks/shifts, and performs indexed DPCS register access.
- Semantic correctness depends on the external AMD hardware register database or generator that produced this header. This chunk supplies names, shifts, and masks only; it does not include reset values, field enumerations, legal ranges, timing requirements, access type, or programming sequences.
- Sibling generated revisions such as `dpcs_4_2_0_sh_mask.h`, `dpcs_4_2_2_sh_mask.h`, and their offset headers provide cross-version comparison points but are not authoritative for this 4.2.3 slice.

## Risks And Invariants

- Numeric fidelity is the critical invariant. These macros are hardware ABI data; a one-bit typo can silently misprogram a PHY lane or break polling of link-training/calibration status.
- Each non-reserved field generally needs a matching `__SHIFT` and `_MASK` macro with the same register and field prefix. This chunk intentionally has more shifts than masks because some generated `DATA`/full payload fields are represented by a shift plus only reserved masks, or by field names whose writable data mask is omitted in the generated layout.
- Register prefixes are part of the contract. Confusing `RAWLANE2`, `RAWLANE3`, `RAWAONLANE0`, `RAWAONLANE1`, `DIG_FSM`, `DIG_IRQ_CTL`, `DIG_PMA_XF`, `DIG_PCS_XF`, `DIG_TX_CTL`, `DIG_RX_CTL`, or `CR4` can compile if a similarly named macro exists but target a different lane/block.
- Reserved and not-currently-documented bit ranges should be preserved by callers unless the hardware specification explicitly says otherwise. Many groups reserve most high bits, for example `RESERVED_15_1`, `RESERVED_15_8`, or `RESERVED_15_15`.
- IRQ clear and mask fields are behavior-sensitive. Misusing `*_IRQ_CLR` or `*_IRQ_MSK` fields can lose lane events, leave events stuck pending, or suppress required link/power/adaptation notifications.
- Override and calibration fields are high-risk because they can alter PHY electrical behavior: RX/TX reset, loopback, P-state, power-up, DCC calibration, VCO/MPLL/RCAL, RX adaptation, CTLE/DFE, signal-detect, TX EQ, termination, and MPLL disable settings.
- The chunk crosses lane boundaries and ends mid-register. Any automated parser or merged report must carry context across the previous and next chunks to avoid treating partial groups as complete.
- The file is generated and oversized. Manual edits risk divergence from the paired offset header, sibling DPCS revisions, and the silicon register source.

## Unresolved Cross-Chunk References

- Lines before 89972 contain the beginning of `DPCSSYS_CR4_RAWLANE2_DIG_FSM_FAST_RX_PWRUP` and earlier raw lane 2 FSM fields, including fast RX startup/adaptation/calibration groups.
- Lines after 92425 continue `DPCSSYS_CR4_RAWAONLANE1_DIG_FAST_FLAGS_2` masks and then proceed into the rest of always-on lane 1 register views.
- Offset/address definitions are outside this chunk in `dpcs_4_2_3_offset.h`.
- Runtime programming sequences for fast/continuous RX calibration, IRQ handling, PMA/PCS overrides, TX/RX reset handshakes, P-state changes, DCC/VCO/MPLL/RCAL calibration, RX adaptation, signal-detect, and firmware configuration are implemented outside this generated header.
- Access permissions, reset values, sticky/self-clearing behavior, write-one-to-clear behavior, valid encodings, reserved-bit policy, and cross-lane duplication rules are not visible in this chunk.


### chunk_2a9ab2cd4807_0039 lines 92426-94917

# Chunk Research: chunk_2a9ab2cd4807_0039

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 92426-94917

## Scope

This chunk is part of a generated AMD DPCS 4.2.3 register shift/mask header. It contains preprocessor-only bitfield definitions: 1,166 `__SHIFT` macros and 954 `_MASK` macros across 2,492 lines. There are no functions, structs, inline helpers, or runtime statements in this range.

The chunk starts in the middle of `DPCSSYS_CR4_RAWAONLANE1_DIG_FAST_FLAGS_2` and continues through lane-local RAWAON digital field groups for lane 1 tail, full lane 2, full lane 3, and generic lane X. It then enters shared `DPCSSYS_CR4_SUPX_DIG_*` and `DPCSSYS_CR4_SUPX_ANA_*` support/PLL fields and ends inside `DPCSSYS_CR4_SUPX_ANA_MPLLB_CTR4`.

## API Surface

The exposed API is the macro naming convention consumed by AMD display/DPCS register access code:

- Register-field shifts use `REGISTER__FIELD__SHIFT`.
- Register-field masks use `REGISTER__FIELD_MASK`.
- Masks are mostly 16-bit literals with `L` suffix, commonly `0xFFFFL`, reserved upper-byte masks such as `0xFF00L`, or narrow field masks such as `0x007FL`.
- The macros do not include register addresses; those are expected from companion address headers or generated register tables.

Major macro families in this chunk:

- `DPCSSYS_CR4_RAWAONLANE1_DIG_*`: tail of lane 1 fields, including fast flags, RCAL status, TX/RX overrides, RX LOS/sigdet controls, RX DCC calibration codes, TX DCC bank access, firmware config, and lane transceiver mode fields.
- `DPCSSYS_CR4_RAWAONLANE2_DIG_*`, `DPCSSYS_CR4_RAWAONLANE3_DIG_*`, and `DPCSSYS_CR4_RAWAONLANEX_DIG_*`: repeated lane-local definitions for adaptation, DFE/AFE offsets, phase adjustment, MPLL coarse tune, power-up status, fast calibration flags, MPLL disable, sigdet, DCC calibration, firmware config, and lane mode.
- `DPCSSYS_CR4_SUPX_DIG_*`: shared support digital fields for IDCODE, refclk overrides, MPLLA/MPLLB div and HDMI clock overrides, MPLL override input registers, SSC peak/stepsize fields, fractional-N fields, charge-pump override fields, support-level overrides, prescaler overrides, debug, ASIC input mirrors, reset/refclk/rtune handshakes, bandgap, and CP ASIC inputs.
- `DPCSSYS_CR4_SUPX_ANA_*`: shared support analog fields for prescaler, rtune, bandgap/reference selection, analog test bus measurement, MPLLA analog misc/override/ATB/control/reserved fields, and the beginning of matching MPLLB analog fields.

## Control Flow

There is no executable control flow in this chunk. Control semantics are implicit in how downstream code composes register values:

- `*_OVRD_EN`, `*_OVR_EN`, `OVRD_*`, and `*_OVRD` fields gate whether software override values are honored by hardware.
- `*_INIT`, `*_DONE`, `*_PWRUP_DONE`, `RTUNE_REQ`, and `RTUNE_ACK` fields represent hardware sequencing or status handshakes that driver code may poll or assert elsewhere.
- Paired value/enable fields appear repeatedly, for example TX/RX disable overrides, sigdet output overrides, PLL clock/divider overrides, and MPLL analog reset/calibration overrides.
- Split multi-register values such as SSC peak/stepsize and fractional-N quotient/remainder/denominator require ordered writes by consumers outside this header.

## State Modeled

The lane-local state covers receiver adaptation and calibration:

- AFE/DFE offsets, reference levels, phase adjust, IQ adjust, ATT/VGA/CTLE/DFE tap adaptation, adaptation-done status, and FOM readings.
- Fast calibration flags for RX/TX DCC, VPHUD, VREF, sigdet, continuous calibration/adaptation, and TX rtune skip.
- RX signal detection controls, thresholds, filter controls, low/high frequency calibration codes, LOS mask count, and sigdet output overrides.
- Per-lane MPLLA/MPLLB disable and coarse tune controls.
- Firmware-facing memory/adaptation/calibration config and lane transceiver mode override fields.

The shared `SUPX` state controls common PHY support resources:

- Reference clock enable/source/range, bandgap enable, HDMI mode, support pre-HP override, global PHY reset, test powerdown/burnin, rtune request/acknowledge, and alternate low-power refclk selection.
- MPLLA/MPLLB enable, divider, HDMI clocking, VCO frequency, standby, calibration force, clock sync, fractional-N mode, SSC, PMIX, word-div2, and charge-pump parameters.
- Analog prescaler, RTUNE, bandgap/reference, analog test bus, MPLL override/reset/calibration, VREG, SPO, CP, DLL, bypass, and PLL tuning controls.

## Dependencies

This header depends on the C preprocessor and on downstream AMDGPU/DC code using the exact generated macro names. It likely pairs with DPCS 4.2.3 address definitions in neighboring `asic_reg/dpcs` headers. The macros are meaningful only when combined with register read/write helpers that know the base address, instance selection, and register width.

The repeated lane families depend on consistent naming across `RAWAONLANE1`, `RAWAONLANE2`, `RAWAONLANE3`, and `RAWAONLANEX`; code generators or consumers may derive names mechanically. The `SUPX` families depend on symmetry between MPLLA and MPLLB definitions, especially for divider, HDMI clock, override, SSC, fractional-N, ASIC mirror, CP, and analog control groups.

## Risks

- Because this is generated hardware ABI data, incorrect masks or shifts can silently corrupt hardware programming rather than causing compile-time failures.
- The chunk contains many reserved fields. Downstream code should preserve reserved bits unless hardware documentation explicitly permits writing them.
- Override-enable patterns are risky: setting value bits without the matching override enable may do nothing, while setting override enables incorrectly can bypass hardware control.
- Shared `SUPX` fields affect common PLL, reference clock, reset, bandgap, prescaler, and rtune resources; misuse can affect multiple lanes or links, not just one RAWAON lane.
- Multi-register fields such as SSC peak/stepsize and fractional-N components require consistent cross-register programming. Partial updates can leave transient invalid PLL state.
- `RAWAONLANEX` appears to be a generic or broadcast-style lane group. Consumers must distinguish it from concrete lane 1/2/3 fields to avoid programming the wrong instance.
- The first and last registers in this chunk are incomplete due to chunk boundaries, so any validation of field completeness must include neighboring chunks.

## Unresolved Cross-Chunk References

- Lines before 92426 contain the start of `DPCSSYS_CR4_RAWAONLANE1_DIG_FAST_FLAGS_2`, including the register comment and shifts for bits 0-4. This chunk begins at bit 5.
- Lines after 94917 contain the rest of `DPCSSYS_CR4_SUPX_ANA_MPLLB_CTR4`, including additional shifts and the reserved mask, followed by later MPLLB analog registers.
- Earlier chunks are needed for the beginning of the RAWAONLANE1 register group and any lane 0 or CR4 context preceding this range.
- Later chunks are needed for the completion of MPLLB analog controls and any subsequent SUPX/DPCS 4.2.3 mask definitions.
- Companion address headers are needed to map these field macros to actual MMIO register offsets and instances.


### chunk_0f78fe2d060c_0040 lines 94918-97326

# Chunk Research: chunk_0f78fe2d060c_0040

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`  
Line range: 94918-97326

## Scope

This chunk is a generated AMD DPCS 4.2.3 register shift/mask header slice. It contains C preprocessor constants only: `#define` macros for field bit shifts and masks, separated by register-name comments. There are no functions, structs, enums, includes, runtime branches, allocations, locks, or mutable software state in this range.

The range starts mid-register in the `DPCSSYS_CR4_SUPX_ANA_MPLLB_CTR4` field set and then covers a broad CR4 supervisor/lane register block. It includes the CR4 supervisor MPLLB analog tail, MPLLA/MPLLB digital MPLL power-control and spread-spectrum fields, clock/reset and RTUNE controls, digital-to-analog supervisor override/status fields, a large `DPCSSYS_CR4_LANEX_*` digital lane section for ASIC-facing TX/RX controls, TX/RX power and calibration controls, RX adaptation/statistics fields, analog TX/RX override/status fields, and the start of direct lane analog TX/RX definitions. The chunk ends mid-register after `DPCSSYS_CR4_LANEX_ANA_RX_CDR_DES__PHDET_EVEN_REG__SHIFT`; the remaining fields for that register are outside this range.

Within lines 94918-97326, the slice contains 2,168 `#define` directives and 241 visible register-comment groups. Most visible register layouts are 16-bit, with masks such as `0x0001L`, `0x03FFL`, `0xF800L`, or `0xFF00L`.

## APIs And Data Defined

The API surface is the generated macro namespace:

- `<REGISTER>__<FIELD>__SHIFT` defines a field's least-significant bit position.
- `<REGISTER>__<FIELD>_MASK` defines the bit range occupied by the field.
- The macros are designed to be paired with matching `ixDPCSSYS_CR4_*` offset/index symbols in the companion DPCS 4.2.3 offset header.
- Some fields have shifts but no same-field masks visible in this chunk, especially small analog register groups where only reserved or named aggregate fields receive masks.

Major register families visible in this chunk:

- `DPCSSYS_CR4_SUPX_ANA_MPLLB_*`: MPLLB analog control tail registers such as `CTR4`, `CTR5`, `RESERVED1`, and `RESERVED2`, exposing filter, charge-pump/reference, standby, bypass, VREG, DLL/divider, and reserved fields.
- `DPCSSYS_CR4_SUPX_DIG_MPLLA_*` and `DPCSSYS_CR4_SUPX_DIG_MPLLB_*`: mirrored digital MPLL A/B power-control override, status, DAC max range, lock/gearshift/preset/PCLK timers, calibration override, analog DAC output, and SSC spread-type registers.
- `DPCSSYS_CR4_SUPX_DIG_CLK_RST_*`: bandgap/reference power-up timing, fast-wait flags, background/lane/kick-start timing, and VPHUD reference controls.
- `DPCSSYS_CR4_SUPX_DIG_RTUNE_*`: RTUNE debug, config, status, RX/TX up/down set values and status values, timing counters, and TX calibration code.
- `DPCSSYS_CR4_SUPX_DIG_ANA_*`: digital outputs into analog MPLLA/MPLLB, RTUNE, bandgap, PMIX, and analog status paths.
- `DPCSSYS_CR4_LANEX_DIG_ASIC_*`: lane ASIC override inputs/outputs and ASIC mirror inputs/outputs for TX/RX request, data enable, P-state, rate, width, reset, invert, low-power disable, MPLLB selection, detect-RX, HDMI/MPHY modes, RX CDR/SSC/align/disable controls, RX termination/PWM controls, EQ controls, CDR VCO load values, repeat/other-lane synchronization, and OCLA selection.
- `DPCSSYS_CR4_LANEX_DIG_TX_*`: TX power-state layouts for `P0`, `P0S`, `P1`, and `P2`, TX power-up timing, DCC CR bank address/data, DCC DAC control/range/selection/ack/address, clock alignment, and TX LBERT.
- `DPCSSYS_CR4_LANEX_DIG_RX_*`: RX power-state layouts for `P0`, `P0S`, `P1`, and `P2`, RX power-up timing, VCO calibration control/status/time registers, RX alignment and LBERT, CDR controls/status, DPLL frequency/bounds, RX adaptive control config/status, DFE/slicer/DAC offsets, reset selectors, CR bank address/data, and statistic match/control/counter registers.
- `DPCSSYS_CR4_LANEX_DIG_MPHY_*`: MPHY RX PWM, LS termination, and analog PWM clock-stable count fields.
- `DPCSSYS_CR4_LANEX_DIG_ANA_*`: digital-to-analog TX/RX override outputs, TX term-code and EQ overrides, RX control/power/VCO/DAC/AFE/scope/slicer/phase/signal-change controls, analog status, RX term-code controls, MPHY and signal-detect overrides, and TX DCC DAC overrides.
- `DPCSSYS_CR4_LANEX_ANA_TX_*` and beginning `DPCSSYS_CR4_LANEX_ANA_RX_*`: direct analog TX measurement, power override, alternate-bus, ATB, DCC, term-code, clock, misc/reserved registers, plus the first RX clock/CDR-deserializer fields.

## Control Flow

There is no runtime control flow in this chunk. The operational pattern is compile-time macro expansion followed by runtime register helper use elsewhere:

1. A platform file includes `dpcs/dpcs_4_2_3_offset.h` and this `dpcs/dpcs_4_2_3_sh_mask.h` header.
2. Register helper macros or field tables combine an offset/index symbol, a `__SHIFT` symbol, and a `_MASK` symbol.
3. Driver code builds read/modify/write values by shifting field values into position and applying the corresponding mask.
4. The resulting register operations program or inspect DPCS CR4 supervisor/lane hardware through the DPCS/RDPCS control-register access path.

The direct include site visible in the tree is `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c`, which includes both `dpcs_4_2_3_offset.h` and `dpcs_4_2_3_sh_mask.h`. Exact runtime sequencing for CR4 PLL, RTUNE, TX/RX power-state, CDR, DPLL, adaptation, DCC, and analog override operations is not encoded in this header.

## State And Data Effects

This file slice has no software state effects by itself. It does not read memory, write memory, perform MMIO, or allocate storage. It describes hardware register state that downstream code may manipulate.

Important state categories modeled by the macros:

- MPLL A/B digital state: override selection, feedback/pixel clock enable, fast power-up/lock, DTB selection, div10 enable, FSM status, lane-side status, output/feedback clock enable, calibration/reset/analog enable, lock status, timers, DAC range/input/output, and SSC spread-type override.
- Supervisor analog and support state: MPLLB analog control tail, bandgap and reference power-up timing, VPHUD controls, RTUNE calibration controls/status/counters, and digital-to-analog override/status paths.
- TX lane state: ASIC request/acknowledge handshake fields, data enable, P-state, rate, width, reset, clock-ready, detect-RX, HDMI/MPHY mode, TX main/pre/post cursor values, serial/data/refgen/VCM/word-clock/MPLL controls, termination, DCC calibration, clock alignment, loopback, and LBERT.
- RX lane state: request/data/P-state/rate/width and reset controls, CDR/SSC/alignment/disable, LPD/invert/adaptation/termination, RX EQ values, VCO reference/load values, PWM/termination controls, power-state presets, VCO calibration controls/status, DPLL frequency/bounds, RX adaptation thresholds/status for ATT/VGA/CTLE/DFE taps, slicer/DAC offsets, RX statistics, and RX LBERT.
- Analog bridge state: TX/RX analog override outputs, RX AFE/CTLE/scope/slicer/IQ controls, signal-detect thresholds/calibration, TX DCC controls, TX/RX term-code controls, analog status counters/results, and ATB measurement selections.

Many registers expose value bits next to override-enable bits. The data model is therefore not just raw values; it also contains mux/override selectors that decide whether software-forced values or hardware/ASIC-managed values are active.

## Dependencies

- Matching register indexes are defined in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h`. Examples visible for this chunk include `ixDPCSSYS_CR4_SUPX_DIG_MPLLA_MPLL_PWR_CTL_MPLL_OVRD` at `0x8061`, `ixDPCSSYS_CR4_LANEX_DIG_RX_ADPTCTL_ADPT_CFG_0` at `0x9060`, `ixDPCSSYS_CR4_LANEX_DIG_ANA_TX_OVRD_OUT` at `0x90a0`, and `ixDPCSSYS_CR4_LANEX_DIG_ANA_TX_OVRD_OUT_2` at `0x90c4`.
- The visible include site is `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c`.
- Runtime access depends on AMDGPU display register helpers and any generated register/field tables that understand the `__SHIFT` and `_MASK` naming convention.
- The line range depends on neighboring chunks for semantic completeness: it begins after earlier `DPCSSYS_CR4_SUPX_ANA_MPLLB_CTR4` fields and ends before the rest of `DPCSSYS_CR4_LANEX_ANA_RX_CDR_DES`.
- Sibling generated DPCS headers such as `dpcs_4_2_0_sh_mask.h` and `dpcs_4_2_2_sh_mask.h` contain homologous CR4 field families. They are useful comparison sources but are separate ASIC/IP contracts and should not be substituted for DPCS 4.2.3.

## Risks And Invariants

- Numeric fidelity is the key invariant. A wrong bit position or mask can silently program the wrong PLL, TX/RX lane, adaptation, CDR/DPLL, DCC, signal-detect, or analog override field.
- Prefixes are semantically significant. `CR4`, `SUPX`, `LANEX`, `MPLLA`, `MPLLB`, `TX`, `RX`, `ASIC_IN`, `ASIC_OUT`, `OVRD_IN`, and `OVRD_OUT` distinguish different hardware paths even when the field names are otherwise mirrored.
- Mirrored MPLLA/MPLLB and TX/RX field groups should retain exact generated symmetry where the hardware layout is mirrored. Manual spelling normalization would break token-paste users.
- Some names contain hardware spelling quirks, for example `FITER`, `TRESH`, and `ORVD`. These are part of the generated API and should not be corrected casually.
- Fields named `RESERVED`, `RESERVED_15_*`, or `NC*` are still generated macros. Consumers should normally preserve reserved bits during read/modify/write unless an authoritative hardware sequence says otherwise.
- Several fields imply side effects or handshakes by name, such as `ACK`, `REQ`, `LOCK`, `CAL_DONE`, `SELF_CLEAR_DISABLE`, `*_CLK`, `*_UPDATE_EN`, and `*_OVRD_EN`. The header does not encode read-only/write-only behavior, write-one-to-clear semantics, timing requirements, or valid enumerated values.
- Many fields are multi-bit values, not booleans. Examples include `DTB_SEL`, `FSM_STATE`, `DAC_IN`, `LOCK_TIME`, `GEARSHIFT_TIME`, `SUP_ANA_TERM_CTRL`, `RTUNE_VALUE`, TX cursor fields, DPLL frequency/bounds, adaptation thresholds, DFE tap codes, VCO counters, scope phase, and signal-detect tune fields.
- The chunk boundaries are not register-aligned. The first visible lines omit the beginning of `MPLLB_CTR4`, and the last visible lines omit masks and later fields for `ANA_RX_CDR_DES`.

## Unresolved Cross-Chunk References

- Previous chunk: the comment and first fields for `DPCSSYS_CR4_SUPX_ANA_MPLLB_CTR4`, including at least the field before visible `CTR_FIL_REG__SHIFT`, are outside this range.
- Previous chunks: earlier CR4 supervisor analog MPLLA/MPLLB setup fields provide context for the MPLLB analog tail visible here.
- Next chunk: the rest of `DPCSSYS_CR4_LANEX_ANA_RX_CDR_DES` is required to complete the final register in this range; only the first four shift definitions are visible here.
- Next chunks: later `DPCSSYS_CR4_LANEX_ANA_RX_*` analog RX, PMA/PCS, interrupt, calibration, or related lane fields may continue the same direct analog lane sequence.
- Offset definitions, reset values, legal field values, access widths, and read/write permissions are outside this chunk.
- Actual driver sequences for enabling overrides, waiting for locks/acknowledgements, updating self-clearing analog controls, and preserving reserved bits are outside this header and must be resolved from consuming code or hardware documentation.


### chunk_b8bfc8581e37_0041 lines 97327-99845

# Chunk Research: chunk_b8bfc8581e37_0041

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 97327-99845

## Scope

This chunk is a middle slice of the generated AMD DPCS 4.2.3 shift/mask header. It contains C preprocessor field definitions only: register field `__SHIFT` constants and `_MASK` constants for DPCS/DPCSSYS lane registers and C20 PHY CR0 supervisor/common registers. There are no functions, structs, enums, typedefs, executable statements, or include-guard boundaries in this requested range.

The range starts inside the `DPCSSYS_CR4_LANEX_ANA_RX_CDR_DES` register group at `SIGDET_VREF_EXT_EN`, so the first fields of that register are in the previous chunk. It then covers the rest of the CR4 lane analog RX block, a large CR4 raw-lane digital PCS/FSM/IRQ/PMA/TX/RX control block, and the start of the `c20_phy_cr0_rdpcspipecrind` address block. The range ends at `C20_PHY_CR0_RAWCMN_DIG_AON_RTUNE_TXDN_VAL_0__RESERVED_15_10__SHIFT`; the following `TXAVG_VAL_0` and later RTUNE lane value registers continue in the next chunk.

The chunk has 2,519 physical lines, 2,129 `#define` lines, 1,630 `__SHIFT` definitions, 499 `_MASK` definitions, 387 register heading comments, and one visible address-block marker.

## APIs And Data Defined

The public API is macro-only. Consumers paste symbolic register and field names into register-table initializers and bitfield helpers. The naming convention is:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset for a field.
- `<REGISTER>__<FIELD>_MASK` gives the field mask.
- Register heading comments such as `//DPCSSYS_CR4_RAWLANEX_DIG_PCS_XF_TX_OVRD_IN` group the field macros but do not create C symbols.

Major visible macro families are:

- `DPCSSYS_CR4_LANEX_ANA_RX_*`: analog receive clock/data-recovery, slicer, power, signal detect, calibration, ATB measurement/force, and reserved fields. Examples include CDR word-clock override, slicer odd/even controls, AFE/DFE/deserializer/loopback/fast-start enables, SQ threshold/response, calibration mux selection, and analog test bus measurement fields.
- `DPCSSYS_CR4_RAWLANEX_DIG_PCS_XF_*`: PCS transfer interface fields for TX/RX override input, PCS input, override output, PCS output, adaptation acknowledge/FOM, TX pre/main/post cursor direction, lane number, ATE override, RX EQ override, RX phase-2 calibration, term control, master MPLL loop, and loopback/data-valid overrides.
- `DPCSSYS_CR4_RAWLANEX_DIG_FSM_*`: lane firmware/state-machine override, status monitor, fast-state timing or step fields for RX startup/adaptation/calibration, continuous calibration/adaptation, TX common-mode/RX detect, fast flags, CR lock, TX DCC flags/status, OCLA, TX EQ update flag, common calibration status, and RX IQ phase offset.
- `DPCSSYS_CR4_RAWLANEX_DIG_IRQ_CTL_*`: reset/request/rate/pstate/adaptation/phase-calibration/loopback/DCC/TX interrupt status and clear fields plus IRQ mask fields.
- `DPCSSYS_CR4_RAWLANEX_DIG_PMA_XF_*`: PMA lane/supervisor/TX/RX override and PMA input/output fields, RTUNE control, MPHY override, and RX adaptation override output fields.
- `DPCSSYS_CR4_RAWLANEX_DIG_TX_CTL_*` and `RX_CTL_*`: TX/RX FSM control, clock control, LOS/data enable override, DCC/offcan/adaptation status, and OCLA/UPCS OCLA fields.
- `C20_PHY_CR0_SUP_DIG_*`: CR0 supervisor digital register fields for IDCODE, refclk overrides, MPLLA/MPLLB divider, HDMI, PLL override/ASIC inputs, SSC values, VCO controls, supervisor override input/output, level controls, debug, ASIC input/output, RTUNE controls/status, clock/reset timing, PLL power/calibration state, PLL SSC outputs/config, and analog transfer status/override/control register fields.
- `C20_PHY_CR0_RAWCMN_DIG_*`: CR0 raw common digital fields for common control, clock gating, MPLL config/input, ATE ALU, firmware/static status, async/recal bank overrides, CTLE offset config, context selection and restore controls, context config sets for supervisor/MPLLA/MPLLB, AON SRAM/power-gating, MPLL tune/calibration/recalibration, AON supervisor override/input/output, common calibration status, and the first AON RTUNE value registers.

## Control Flow

This chunk has no local runtime control flow. Its values are consumed indirectly by display and PHY code that includes `dpcs_4_2_3_sh_mask.h` with the matching `dpcs_4_2_3_offset.h`.

The visible include path in this tree is `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c`, which includes both DPCS 4.2.3 generated headers. That file also defines `DPCS_BASE__INST0_SEG*` constants and register-list expansion macros, then builds DCN 3.1.6 register, shift, and mask tables. The field macros in this chunk therefore affect control flow only when later code uses table entries to pack, mask, update, poll, or interpret MMIO register fields.

Typical consuming flow is:

1. DCN 3.1.6 resource code includes the generated DPCS offset and shift/mask headers.
2. Register-list macros select an offset macro from `dpcs_4_2_3_offset.h` and a field macro from this header.
3. Register access helpers combine a base segment, register offset, mask, and shift to update or read a hardware bitfield.
4. Hardware behavior changes in the DPCS/PHY lane or common block: TX/RX power state, PLL state, refclk, calibration, adaptation, interrupt masking, loopback, RTUNE, or debug capture.

## State And Data Effects

The header itself has no mutable software state and performs no reads or writes. The constants describe hardware register bit layout. When used by consumers, they influence:

- RX analog state: CDR/word clock, slicer controls, AFE/DFE/deserializer/loopback enables, signal qualification, calibration muxes, and ATB measurement/force.
- TX/RX PCS lane handshake state: reset/request, pstate, low-power detect, width, rate, MPLL selection/enables, DETRX, vboost/iboost, beacon, adaptation request/disable, phase calibration, data valid, and loopback fields.
- Lane FSM and calibration state: fast RX startup/adaptation/calibration step timing, continuous adaptation/calibration, TX DCC status, CR lock, common MPLL/RCAL status, and RX IQ phase offset.
- IRQ state: status and clear bits for RX/TX events, adaptation events, phase calibration events, lane mode, loopback, and DCC, plus IRQ mask bits.
- PMA/MPHY state: lane mode, TX/RX analog overrides, equalization/adaptation outputs, RTUNE controls, reference clock, PLL force/acknowledge, power-gating, and calibration/tune bank selection.
- C20 CR0 common state: supervisor refclk/PLL/SSC/HDMI override and ASIC inputs, RTUNE results, clock/reset power-up timing, MPLLA/MPLLB power and calibration state, analog control register fields, firmware/static status, context restore/selection, and AON common calibration flags.

## Dependencies

- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h`; this chunk only defines field shifts and masks, not register offsets or base-index macros.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c` includes this header and is the visible DCN 3.1.6 resource consumer in this repository.
- Address calculation depends on generated DPCS base constants such as `DPCS_BASE__INST0_SEG0` through `DPCS_BASE__INST0_SEG5`, visible in `dcn316_resource.c` and SoC IP offset headers.
- Higher-level consumers are the AMD display-core register table and MMIO helper patterns that use register offset, shift, and mask tables for read/modify/write operations.
- Closely related generated headers, especially `dpcs_4_2_0_sh_mask.h`, contain parallel register layouts. They are useful for comparison but are separate ASIC contracts and differ in details such as mask literal width.

## Risks And Invariants

- The key invariant is exact generated bit layout. A changed shift or mask can silently write the wrong bits in hardware while still compiling cleanly.
- Shift and mask pairs must remain semantically aligned. Some fields have a `__SHIFT` without a visible `_MASK` in this chunk because the register is single-field, because the paired mask is outside the requested boundary, or because the generator omitted masks for some C20 fields. Chunk-local pair checks must account for those patterns.
- The first register is split by the chunk boundary: `DPCSSYS_CR4_LANEX_ANA_RX_CDR_DES` starts before line 97327. Any per-register summary for it needs the previous chunk for `OVRD_WORD_CLK_EN`, `WORD_CLK_EN_REG`, `PHDET_ODD_REG`, and `PHDET_EVEN_REG`.
- The range ends mid-series in `C20_PHY_CR0_RAWCMN_DIG_AON_RTUNE_*`; follow-on RTUNE value registers are outside the chunk.
- Reserved and `NC*` fields are still part of the generated ABI. Treating them as free bits or removing them can break mask-table layout or hardware-safe read/modify/write behavior.
- Many override registers use paired value/enable fields, for example `*_OVRD_VAL` with `*_OVRD_EN`. Programming the value without the enable, or using the enable shift for the value, changes whether software or hardware controls a signal.
- Several domains are safety-critical for link bring-up: PLL/refclk, power-gating, reset, calibration, DCC, and RTUNE fields. Bad masks here can cause display link training failures, unstable clocks, missed interrupts, or bad lane equalization.
- Register names encode lane/common instance and block semantics. Renaming macros or changing suffix order breaks token-pasting consumers even if the numeric constants are preserved.
- This is a generated file. Manual edits risk divergence from the ASIC register database and related offset headers.

## Unresolved Cross-Chunk References

- The previous chunk contains the start of `DPCSSYS_CR4_LANEX_ANA_RX_CDR_DES` and earlier CR4 analog TX/RX register groups.
- The next chunk contains the rest of `C20_PHY_CR0_RAWCMN_DIG_AON_RTUNE_*`, additional C20 PHY CR0 common registers, and eventually the file's later generated content and closing include guard.
- The matching register offsets and base indexes are outside this chunk in `dpcs_4_2_3_offset.h`; absolute MMIO addresses cannot be resolved from this chunk alone.
- The high-level register-list macros that decide which of these fields enter DCN 3.1.6 tables are outside the chunk, mostly in display resource and hardware object headers.
- The authoritative hardware semantics for reserved fields, calibration sequences, PLL timing, and RTUNE result interpretation are not present in this generated header slice.


### chunk_e99334758097_0042 lines 99846-102397

# Chunk Research: chunk_e99334758097_0042

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 99846-102397

## Scope

This chunk is a generated-style slice of the AMD DPCS 4.2.3 register field header. It contains preprocessor field-shift definitions for C20 PHY CR0 common and lane registers. There are no functions, structs, enums, storage objects, conditionals, includes, or executable statements in this range.

The requested range contains 424 register comment markers and 2,128 `#define` lines. Every definition in this slice is a `__SHIFT` macro; no `__MASK` macros appear in this chunk, and `rg "__MASK"` finds none in this header. Consumers that need masks must source them from generated companion data or different headers/macros.

The chunk begins in the middle of the raw common always-on RTUNE value block, covers common SRAM/firmware/supervisor/APB fields, then defines most of the lane-0 digital TX/RX PHY shift surface. It then starts the lane-1 surface, covering lane-1 digital ASIC TX, TX power/stat/clock/LBERT/analog-transfer TX blocks, lane-1 ASIC RX override/input/output fields, and the beginning of lane-1 RX power-state fields. The range ends inside `C20_PHY_CR0_LANE1_DIG_RX_PWRCTL_RX_PSTATE_P2`.

## APIs And Data Defined

The API surface is a flat macro namespace:

- `C20_PHY_CR0_<BLOCK>__<FIELD>__SHIFT`: bit position of `<FIELD>` within the named PHY register.
- `RESERVED_*__SHIFT`: generated placeholders that identify reserved bit ranges and indirectly document occupied bit positions.

Major register families visible in this chunk:

- `C20_PHY_CR0_RAWCMN_DIG_AON_*`: common always-on RTUNE result values for RX/TXDN/TXAVG indexes 0-7, SRAM override/input/output fields, firmware/raw version fields, RTUNE recalibration signals, SRAM address fields, supervisor clock/firmware-stop overrides and status, APB timeout/arbitration config, MPLL context restore, metadata location, and SRAM recovery address controls.
- `C20_PHY_CR0_LANE0_DIG_ASIC_*`: lane-0 ASIC-facing lane, TX, and RX override/input/output layouts. TX fields cover clock-ready, reset, invert, data enable, request, low-power detect, pstate, rate, width, wide-transfer alignment, MPLLB selection, detect-RX request, flyover, TX boost/equalization/DCC controls, ACK/result/status outputs, and miscellaneous overrides. RX fields cover analogous reset/invert/data/request/LPD/pstate/rate/width controls, DFE/CDR/signal-detect/VCO/equalizer overrides, ASIC input snapshots, ACK/valid/adaptation status outputs, IQ/bias/CTLE/DFE tap controls, and miscellaneous override fields.
- `C20_PHY_CR0_LANE0_DIG_TX_*`: lane-0 TX power-control pstate layouts for P0/P0S/P1/P2, TX power-up timing registers, TX control/status fields, DCC offset/status fields, TX statistic capture controls/counters, clock-alignment controls/status, LBERT control/pattern fields, level-calc status, and FIFO control.
- `C20_PHY_CR0_LANE0_DIG_RX_*`: lane-0 RX power-control pstate/timing/control/status fields, VCO calibration control/time/status fields, LBERT error/control, CDR and DPLL controls/status, adaptation-control configuration/status/reset fields, DFE/slicer/DCC/IQ calibration offsets, fast flags, SSM configuration/final-code fields, statistic match/control/sample/count fields, and IQC reset/config/status fields.
- `C20_PHY_CR0_LANE0_DIG_ANA_XF_*`: lane-0 digital-to-analog transfer/register-interface fields for TX and RX. These include TX/RX override outputs, termination-code override outputs, DCC and calibration controls, status/equalization inputs and outputs, analog CREG fields, RX signal-detect/VCO/calibration/DAC/AFE/scope/slicer/IQ/IQC/loopback/sample-select controls, and RX status fields.
- `C20_PHY_CR0_LANE1_DIG_ASIC_*`: lane-1 repeats the same ASIC-facing TX and RX field families as lane 0 for the portion included here.
- `C20_PHY_CR0_LANE1_DIG_TX_*`: lane-1 repeats the TX power, timing, DCC, statistic, clock-align, LBERT, level-calc, FIFO, and TX analog-transfer field families visible for lane 0.
- `C20_PHY_CR0_LANE1_DIG_RX_PWRCTL_RX_PSTATE_P0/P0S/P1/P2`: start of lane-1 RX power-state bit layouts. P0, P0S, and P1 are complete in this chunk; P2 is partial at the chunk boundary.

## Control Flow

There is no runtime control flow in this chunk. There is also no preprocessor branching inside the requested range.

The only ordering is the generated register-map order:

1. Finish a common RTUNE value sequence that started before the chunk.
2. Define common always-on control/status fields for SRAM, firmware, RTUNE recalibration, APB, clocks, power supervisor state, and metadata/recovery addresses.
3. Define lane-0 digital ASIC TX, TX power/stat/test/analog-transfer, ASIC RX, RX power/VCO/CDR/adaptation/stat/IQC/analog-transfer fields.
4. Start the same lane-oriented sequence for lane 1 and proceed through TX and ASIC RX fields.
5. End while defining lane-1 RX power-state P2 fields.

Runtime sequencing, polling, delays, and locking are handled by AMD display/DPCS consumer code. This header supplies only bit positions used when that code builds register writes or decodes register reads.

## State And Data Effects

This chunk has no direct state effects. It does not access hardware, allocate memory, mutate driver state, take locks, or issue I/O.

The constants indirectly affect hardware when included by display/resource/link-encoder code and passed to register helper macros. Incorrect shifts here could misprogram:

- DPCS common SRAM boot/load, firmware stop/ack, APB timeout, clock selection, power supervisor, RTUNE recalibration, and metadata/recovery controls.
- Lane TX request/reset/data/rate/width/pstate/boost/equalization/DCC/flyover/loopback behavior.
- Lane RX reset/data/rate/width/pstate, CDR/VCO/signal-detect, equalization, DFE tap, slicer, IQ/IQC, DCC, and adaptation behavior.
- TX/RX power-state enable bits and timing values, including analog clock/VREG/CDR/DFE/serializer/deserializer enables.
- Built-in test/statistic paths such as LBERT, statistic counters, match masks, sampled counters, and status snapshots.

Because the macros are only bit offsets, correct use also depends on matching register address macros from `dpcs_4_2_3_offset.h` and field masks or mask-construction conventions used by consumers.

## Dependencies

Visible and inferred dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h` is the natural companion offset header for these field shifts.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c` includes both `dpcs/dpcs_4_2_3_offset.h` and this shift header, defines DPCS base segments, and feeds DPCS shift data into `DPCS_DCN31_MASK_SH_LIST(__SHIFT)` for link-encoder register tables.
- `sources/linux/drivers/gpu/drm/amd/display/dc/dio/dcn31/dcn31_dio_link_encoder.h` defines `DPCS_DCN31_MASK_SH_LIST(mask_sh)`, the consumer macro pattern used by DCN 3.1-family resource files.
- The same `DPCS_DCN31_MASK_SH_LIST(__SHIFT)` / `_MASK` resource pattern appears in DCN 3.1, 3.1.4, 3.1.5, and 3.1.6 resource files, so DPCS shift/mask naming consistency is shared across those display-generation paths.
- Other generated ASIC register headers expose related C20 PHY fields, including `dcn_3_2_0_sh_mask.h`, which contains similar `C20_PHY_CR0_*` shift and mask definitions. This chunk alone does not prove whether those fields are semantically identical for DPCS 4.2.3.
- Hardware register database generation is an external dependency. The source is generated register metadata, and local source alone does not validate that each shift matches silicon documentation.

## Risks And Invariants

- Boundary risk: line 99846 starts at `C20_PHY_CR0_RAWCMN_DIG_AON_RTUNE_TXAVG_VAL_0`; earlier RTUNE entries for index 0 are outside this chunk.
- Boundary risk: lines 102392-102397 begin `C20_PHY_CR0_LANE1_DIG_RX_PWRCTL_RX_PSTATE_P2` but stop after `RX_P2_ANA_CLK_EN__SHIFT`. The remaining P2 fields continue after the requested range.
- This header range defines only shifts. Code that blindly expects `__MASK` names in this same DPCS header would fail or need masks from another generated source.
- Field names are highly repetitive across lanes and pstate levels. Generation or copy errors can be hard to spot, especially differences such as P0/P0S/P1/P2 prefixes and lane0/lane1 prefixes.
- The lane-1 P2 block includes `RX_P0_ANA_BLEEDER_EN__SHIFT` under a P2 register name at the visible start of the block. That may be intentional generated naming or a source-data inconsistency; this chunk alone cannot disambiguate it.
- Many fields control analog PHY behavior. Incorrect shifts can produce display link bring-up failures, failed clock recovery, bad signal detect, broken EQ/adaptation, unstable power transitions, or writes into reserved bits.
- Reserved field shifts document occupied ranges but should not be treated as writable feature fields by consumers.
- Since this is a global preprocessor namespace, mixing incompatible ASIC-family headers in one translation unit can create duplicate macro definitions or cause consumer macros to bind to the wrong generation's field layout.

## Unresolved Cross-Chunk References

- The earlier part of the raw common always-on RTUNE sequence, including preceding index-0 RX/TXDN fields, is before this chunk.
- The remainder of `C20_PHY_CR0_LANE1_DIG_RX_PWRCTL_RX_PSTATE_P2` and subsequent lane-1 RX power/timing/control/status/VCO/CDR/adaptation/stat/IQC/analog-transfer fields are after this chunk.
- Any later lane-2/lane-3 or additional PHY instance definitions are outside the requested range.
- File-level license text, include guards, earlier DPCS register families, later generated field blocks, and final `#endif` are outside this chunk.
- Actual field widths cannot be fully recovered from shifts alone without masks, adjacent field analysis, or hardware documentation.
- Runtime rules for which fields are read-only, write-only, sticky, write-one-to-clear, reserved, or sequence-sensitive are not encoded here and must be resolved from consumer code or the hardware register specification.


### chunk_df619ecf8ea0_0043 lines 102398-104951

# Chunk Research: chunk_df619ecf8ea0_0043

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 102398-104951

## Scope

This chunk is a middle slice of the generated AMD DPCS 4.2.3 shift/mask header. The visible range is preprocessor-only register field metadata: it defines `__SHIFT` constants for DPCS PHY CR0 lane register bitfields. It contains no functions, structs, enums, executable statements, address offsets, or mask values.

The range starts inside the `C20_PHY_CR0_LANE1_DIG_RX_PWRCTL_RX_PSTATE_P2` field list, continues through the rest of Lane1 RX power/VCO/CDR/adaptation/stat/IQC/analog RX field shifts, then covers a large Lane2 surface: ASIC TX override/input/output fields, TX power/DCC/stat/clock-align/LBERT/FIFO/analog TX fields, ASIC RX override/input/output fields, RX power/VCO/CDR/adaptation/stat/IQC/analog RX fields. The chunk ends inside the opening Lane3 ASIC TX input group at `C20_PHY_CR0_LANE3_DIG_ASIC_TX_ASIC_IN_0__DATA_EN__SHIFT`.

Within this requested window there are 2,121 `#define` lines across 434 commented register groups. All visible definitions are `__SHIFT` constants; no `__MASK` constants appear in this chunk.

## APIs And Data Defined

- The public API surface is generated C preprocessor constants named like `C20_PHY_CR0_LANE<n>_<BLOCK>_<REGISTER>__<FIELD>__SHIFT`.
- Each constant gives the least-significant bit position for one hardware register field, generally within a 16-bit DPCS PHY register. Values are small hexadecimal bit indexes such as `0x0`, `0x5`, `0xa`, and `0xf`.
- Lane1 visible definitions are RX-oriented and include power-state timing/control/status, RX VCO calibration controls/status, LBERT receive test controls, CDR/DPLL controls, adaptation configuration/status, slicer/DFE/DCC offsets, statistic counters/match controls, IQC controls, and analog RX override/calibration/status/control-register fields.
- Lane2 definitions cover both transmit and receive sides. TX-side groups include ASIC lane/TX overrides, TX ASIC inputs/outputs, TX power states and power-up timing, TX DCC offsets/status, TX statistic counters, TX clock alignment, TX LBERT pattern/test fields, TX level/FIFO controls, and analog TX override/DCC/equalization/status/CREG fields.
- Lane2 RX-side groups include ASIC RX overrides and ASIC inputs for reset/invert/data enable/request/low-power/pstate/rate/width/sigdet/VCO/equalization/DFE fields, RX power-state and timing controls, VCO/CDR/DPLL controls, adaptation and SSM controls, statistics, IQC, analog RX override/calibration/loopback/slicer/AFE/CREG fields.
- The chunk opens Lane3 with the same ASIC TX override and ASIC input shape seen for Lane2, but only through the first few `TX_ASIC_IN_0` fields before the requested range ends.
- Consumers are expected to pair these shift constants with matching mask constants and register offsets from generated AMD ASIC register headers. This chunk supplies field positions only, not register addresses or access helpers.

## Control Flow

There is no runtime control flow in this chunk. The macros affect code indirectly when included by AMD display/DPCS code and used in register-update macros.

The typical consuming flow is:

1. A DPCS/DCN source file includes `dpcs_4_2_3_sh_mask.h`; in this tree `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c` includes it directly.
2. Register-table or field-update macros refer to generated names for a specific lane, register, and field.
3. The `__SHIFT` value is combined with a matching mask to pack a field value before MMIO writes or to unpack a field after MMIO reads.
4. Hardware state changes then occur through the consuming register access helpers, not through this header itself.

Because these constants are compile-time metadata, a bad shift does not create direct C control-flow changes. It instead routes bits to the wrong hardware field, which can alter PHY lane power sequencing, TX/RX overrides, calibration, test, equalization, or status interpretation.

## State And Data Effects

- The chunk has no mutable C state and performs no reads or writes.
- Its constants describe hardware state layout for DPCS PHY CR0 lane registers.
- Consumer writes using these shifts can affect lane loopback, transceiver mode, TX/RX reset and data-enable controls, low-power/pstate/rate/width signaling, TX cursor/equalization/DCC settings, RX VCO/CDR/DPLL behavior, adaptation thresholds and coefficients, slicer/DFE offsets, LBERT modes and patterns, calibration enables, analog measurement muxes, termination codes, and status override behavior.
- Consumer reads using these shifts can decode power-state FSM status, VCO calibration completion and direction, CDR gain state, adaptation tap/status values, statistic counters, IQC status, calibration comparator status, signal-detect values, TX acknowledge/RX detect results, and analog status outputs.
- Reserved fields are explicitly represented with `RESERVED_*__SHIFT` macros. Their presence preserves bit layout but does not imply they are safe for software use.

## Dependencies

- This header is part of the generated AMD register set under `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/`.
- The direct include found in this repository is `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c`, which uses the DPCS 4.2.3 register metadata for DCN 3.1.6 resources.
- Correct use depends on companion generated offset/base headers for the actual register addresses and on matching mask definitions for the same field names. This requested slice itself exposes only shift macros.
- Register access depends on AMD display/DPCS MMIO helpers and token-pasting register macros outside this chunk.
- The field naming and bit positions mirror repeated lane instances. Lane1, Lane2, and Lane3 groups are related by generated naming patterns, but each lane-specific macro name is a separate API token.

## Risks And Invariants

- Exact generated-map fidelity is the central invariant. Changing any shift value can silently write or decode the wrong bitfield in PHY hardware.
- Macro names are API. Renaming a lane, block, register, field, or suffix can break token-pasting consumers even if the numeric value is unchanged.
- The range starts mid-register: line 102398 continues `LANE1_DIG_RX_PWRCTL_RX_PSTATE_P2`, whose earlier fields and comment header are before this chunk. Chunk-local parsers must not treat the first visible macro as a complete register group.
- The range ends mid-register family: `LANE3_DIG_ASIC_TX_ASIC_IN_0` continues after line 104951. Chunk-local checks will see only `CLK_RDY`, `RESET`, `INVERT`, and `DATA_EN` for that register.
- Lane duplication is intentional. Many Lane2 names mirror Lane1 or Lane3 with the same bit positions; duplicate values are expected and are not evidence of redundant or dead definitions.
- `RESERVED_*` entries should be preserved. Removing them can make automated width inference or generated documentation lose the register's full bit layout.
- Some generated names look suspicious but may be source-database artifacts, such as the earlier Lane1 `RX_PSTATE_P2` field named `RX_P0_ANA_BLEEDER_EN` just before this chunk. Validation should compare against the ASIC register source, not infer corrections from naming alone.
- Because no masks appear in this range, a shift-only validation cannot prove field width. Width must be inferred from masks or neighboring field positions outside this local slice.

## Unresolved Cross-Chunk References

- The beginning of `C20_PHY_CR0_LANE1_DIG_RX_PWRCTL_RX_PSTATE_P2` is before line 102398, including its comment header and lower field definitions.
- The remainder of Lane3 `C20_PHY_CR0_LANE3_DIG_ASIC_TX_ASIC_IN_0` and later Lane3 TX/RX register groups continue after line 104951.
- Matching `__MASK` definitions for these fields are outside the visible range or absent from this slice; field widths cannot be confirmed here.
- Register offset definitions for these DPCS registers are outside this chunk, so absolute MMIO addresses and base-index selection cannot be resolved locally.
- Runtime users that program these fields are outside the chunk; this report can identify the hardware field surfaces but not every call path or initialization sequence that reaches them.


### chunk_fe72ebe09be2_0044 lines 104952-107542

# Chunk Research: chunk_fe72ebe09be2_0044

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 104952-107542

## Scope

This chunk is a generated-style C preprocessor register-field definition segment. It contains only `#define` macros for `__SHIFT` constants, plus comment lines naming the register to which each field belongs. There are no functions, structs, enums, or executable statements in this range.

The chunk starts inside `C20_PHY_CR0_LANE3_DIG_ASIC_TX_ASIC_IN_0` at the `REQ` field and ends inside `C20_PHY_CR0_RAWLANE1_DIG_TX_FW_XF_OVRD_IN_1` after `PSTATE_OVRD_EN`. The source range therefore has both an incomplete opening register group and an incomplete closing register group.

## APIs And Macro Surface

The exposed API is the preprocessor naming contract:

`C20_PHY_CR0_<block>__<field>__SHIFT`

Each macro value is a hexadecimal bit position within a 16-bit register field layout. Consumers are expected to use these shift constants together with corresponding mask constants and register address/offset definitions elsewhere in the AMD DPCS ASIC register headers.

Major macro groups visible in this chunk:

- `C20_PHY_CR0_LANE3_DIG_ASIC_TX_*`: Lane3 TX ASIC interface fields for request/low-power/pstate/rate/width, TX cursor settings, RX detect, acknowledge, calibration status, and TX miscellaneous override.
- `C20_PHY_CR0_LANE3_DIG_TX_*`: Lane3 TX power-state, power-up timing, DCC, statistics, clock alignment, LBERT, level-calculation, FIFO, and TX analog crossbar override/status fields.
- `C20_PHY_CR0_LANE3_DIG_ASIC_RX_*`: Lane3 RX ASIC override/input/output fields for reset, invert, data enable, request, pstate, rate, width, DFE bypass, VCO, signal detect, EQ/DFE taps, CDR, valid/ack status, and RX miscellaneous override.
- `C20_PHY_CR0_LANE3_DIG_RX_*`: Lane3 RX power control, VCO calibration, CDR/DPLL, adaptation controller, statistics, IQC, and RX analog crossbar fields.
- `C20_PHY_CR0_RAWLANE0_DIG_TX_*`: Rawlane0 TX PCS/FW/PMA interface, lane context configuration, request/ack handshakes, interrupt mask/enable/status/clear fields, TX FSM control, termination, and MPLL calibration controls.
- `C20_PHY_CR0_RAWLANE0_DIG_RX_*`: Rawlane0 RX PCS/FW/PMA interface, context configuration, request/ack/adaptation/margining controls, interrupt mask/enable/status/clear fields, RX control/status/FOM/margin/phase-adjust fields.
- `C20_PHY_CR0_RAWLANE0_DIG_FSM_*`: Rawlane0 firmware/FSM override, status, scratch/debug registers, lock bits, fast-mode flags, skip-calibration flags, and RX calibration status.
- `C20_PHY_CR0_RAWLANE1_DIG_TX_*`: Beginning of the Rawlane1 TX PCS/FW interface and context configuration, mirroring the Rawlane0 TX PCS/FW naming pattern until the chunk boundary.

## Control Flow Encoded By Fields

There is no C control flow, but many field names encode hardware control flow:

- Request/acknowledge handshakes appear repeatedly as `REQ`, `ACK`, `RESET`, `PSTATE`, and `*_OVRD_EN` pairs across ASIC, PCS, FW, and PMA interfaces.
- TX and RX power sequencing is represented by per-state power bits (`P0`, `P0S`, `P1`, `P2`) and timing fields such as `TX_REFGEN_EN_TIME`, `TX_CLK_EN_TIME`, `RX_VREG_EN_TIME`, `RX_CDR_EN_TIME`, and fast-path bypass flags.
- Calibration and adaptation flows are represented through DCC, VCO, IQC, CTLE/VGA/ATT/DFE, SSM, and FSM skip/fast controls. Status fields expose FSM state, done bits, calibration results, and counter outcomes.
- Interrupt control follows the common mask/enable/status/clear pattern, especially in Rawlane0 TX/RX IRQ groups. These fields imply that drivers or firmware must clear latched interrupt bits through matching `*_IRQ_CLR` registers.
- PCS/FW/PMA interfaces use context and override fields to steer lane rate, width, pstate, MPLL selection, loopback, recalibration, termination, DCC behavior, RX margining, and adaptation.

## State Represented

The chunk models PHY lane state at several layers:

- Lane3 TX state: ASIC input/output, TX power states, TX analog controls, DCC calibration state, TX statistic counters, clock alignment, LBERT pattern generation, FIFO bypass, TX termination, and TX equalization/cursor override state.
- Lane3 RX state: ASIC override and status, RX power states, RX VCO calibration, CDR/DPLL tuning, equalizer/adaptation state, RX statistic/match counters, IQ calibration, RX signal-detect calibration, AFE/slicer/IQ controls, loopback, termination, and analog status.
- Rawlane0 state: PCS/FW/PMA TX and RX handshakes, lane context configuration, interrupt state, adaptation/margining state, PMA request/ack state, FSM execution/debug/lock state, and many calibration policy flags.
- Rawlane1 state: initial TX PCS/FW state only; this chunk does not include the complete Rawlane1 TX block.

Most registers appear to be 16-bit layouts, with fields ending at `RESERVED_15_*` or full-width `VAL`/counter fields. Reserved fields are explicitly named and should be treated as nonsemantic padding unless later documentation says otherwise.

## Dependencies

Visible direct dependencies are only the C preprocessor and inclusion by other C/C header files. The macros are not useful alone; consumers need:

- The matching mask macros for the same register fields, likely in another part of this same `*_sh_mask.h` generated header.
- Register address or offset definitions for the same `C20_PHY_CR0_*` register names, likely in a paired ASIC register offset header.
- Read/modify/write helpers in AMD DRM DPCS/PHY code that combine masks, shifts, and register offsets.
- Hardware/firmware sequencing knowledge for when override-enable, self-clear, interrupt-clear, fast, and skip bits may be written.

## Risks And Sharp Edges

- The range starts and ends mid-register group. A reader using only this chunk will miss the first fields of `LANE3_DIG_ASIC_TX_ASIC_IN_0` and the remaining fields of `RAWLANE1_DIG_TX_FW_XF_OVRD_IN_1`.
- All symbols are untyped preprocessor macros. Name typos or copy/paste between Lane3, Rawlane0, and Rawlane1 can compile if another macro exists but target the wrong field.
- The repeated override pattern separates override value from override enable. Setting a value field without the matching `*_OVRD_EN`, or leaving an override enabled after temporary use, can produce confusing hardware state.
- Many fields are self-clear, status, or clear-on-write style by naming (`*_CLR`, `*_SELF_CLEAR_DISABLE`, `*_DONE`, `*_IRQ`). Generic read/modify/write helpers must preserve semantics and avoid writing unintended one-shot bits.
- Reserved fields are defined with shifts, but writing them is risky. Generated headers expose them mechanically; driver code should not treat them as supported controls.
- The chunk contains a likely naming anomaly in `C20_PHY_CR0_LANE3_DIG_RX_PWRCTL_RX_PSTATE_P2__RX_P0_ANA_BLEEDER_EN__SHIFT`, where the register name is `P2` but the field token says `RX_P0_ANA_BLEEDER_EN`. This may be a generator/source naming defect or hardware naming carryover and should be verified against neighboring mask definitions or hardware docs before use.
- Large repeated blocks for Rawlane0 and Rawlane1 imply generated symmetry. Manual edits to one lane's fields would be high risk unless all replicated lane blocks are checked.

## Unresolved Cross-Chunk References

- Lines before 104952 are required to complete `C20_PHY_CR0_LANE3_DIG_ASIC_TX_ASIC_IN_0`; this chunk starts after `CLK_RDY`, `RESET`, `INVERT`, and `DATA_EN`.
- Lines after 107542 are required to complete `C20_PHY_CR0_RAWLANE1_DIG_TX_FW_XF_OVRD_IN_1` and the rest of Rawlane1 TX/RX/FSM register coverage.
- The corresponding `__MASK` definitions for these `__SHIFT` macros are outside this visible chunk, either earlier/later in the same oversized header or in a generated companion section.
- Register offset/address definitions, access helpers, and actual call sites are outside this chunk, so this report cannot confirm which fields are actively used by the Linux AMDGPU driver.


### chunk_c259ecdbabaa_0045 lines 107543-110214

# Chunk Research: chunk_c259ecdbabaa_0045

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 107543-110214

## Scope

This chunk is a generated AMD DPCS 4.2.3 register bitfield shift header slice. It contains only C preprocessor `#define` constants and register-heading comments; there are no functions, structs, enums, executable statements, or runtime data objects.

The range starts in the middle of `C20_PHY_CR0_RAWLANE1_DIG_TX_FW_XF_OVRD_IN_1`, because the heading and first fields for that register are immediately before line 107543. It then covers the end of RAWLANE1 TX firmware interface fields, the rest of RAWLANE1 TX/RX PCS/FW/IRQ/CTL/PMA/FSM shift fields, a complete repeated RAWLANE2 digital lane block, and most of the repeated RAWLANE3 digital lane block. It ends inside `C20_PHY_CR0_RAWLANE3_DIG_FSM_SKIP_RX_BYPASS_STARTUP_CAL`; the reserved-field shift for that register and later RAWLANEAON definitions continue after the requested range.

## APIs And Data Defined

The exported API surface is the generated macro naming convention:

- `C20_PHY_CR0_RAWLANE<n>_<REGISTER>__<FIELD>__SHIFT` gives a bit offset within a hardware register field.
- Comment headings such as `//C20_PHY_CR0_RAWLANE2_DIG_RX_IRQ_CTL_IRQ_MASK` group related field macros but do not create C symbols.
- This requested range contains shift macros only. Matching `_MASK` macros for these registers are expected elsewhere in the same generated header, outside this line range.

Major visible register families include:

- TX PCS/FW interface fields for lane-level override inputs, normal inputs, outputs, context configuration, request/ack handshakes, lane numbering, power state, rate, width, MPLL selection, DCC controls, term controls, loopback, deskew, TX cursor/unique-id fields, and firmware power-up completion.
- TX interrupt and control fields for rate, request, reset, RX-to-TX parallel loopback, RTUNE, TX termination, lane transceiver mode, interrupt masks, interrupt enables, interrupt status, clear bits, FSM control, clock selection, rate IRQ acknowledge, and MPLLA/MPLLB restart-calibration enables.
- TX PMA transfer fields for lane and supervisor MPLL state, lane override inputs/outputs, PMA request/reset overrides, ACK, and RTUNE request/ack flow.
- RX PCS/FW interface fields for reset/request/ack handshakes, power state, low-power disable, data enable, inversion, CDR SSC enable, adaptation request, CDR tracking, lane width/rate, MPLL selection, CTLE boost, DFE tap enable, termination control, CDR frequency and tolerance, RX equalization fields, context configuration, and firmware adaptation feedback.
- RX interrupt and control fields for reset, request, rate, pstate, adaptation request/disable, termination, RX margin events, margin clear/init/finish/global events, masks, enables, status, clear registers, adaptation mode/selection/FOM, reference-error and IQ readback, phase-adjust linear/map controls, margin deltas/status/errors, FSM control, and IQ/phase-update helper registers.
- RX PMA transfer fields for PMA request/reset override outputs, ACK input, and RX ACK override input.
- Per-lane firmware state-machine fields for FSM override/jump controls, jump bank, breakpoint controls, memory-address monitor, status monitor, firmware configuration stage, scratch/debug registers, CR lock bits, fast-path controls, skip-calibration controls, and RX calibration status.

RAWLANE2 and RAWLANE3 largely repeat the same register names and field layouts seen for RAWLANE1. RAWLANE1 is incomplete at the beginning of the chunk because earlier TX PCS and the start of TX FW override fields are in the previous chunk.

## Control Flow

There is no runtime control flow in this chunk. The defines affect behavior only through compile-time macro expansion in driver code that includes this header.

The usual consuming flow is:

1. A DPCS 4.2.3 consumer includes the offset header for register addresses and this shift/mask header for bitfield positions.
2. AMD register helper macros or token-pasting helpers combine register names, field names, offsets, masks, and shifts.
3. MMIO read/modify/write helpers use `__SHIFT` and `_MASK` constants to extract or insert field values.
4. Hardware behavior changes only when external driver code writes the corresponding register fields.

The visible field groups participate in PHY lane bring-up, power sequencing, link-rate transitions, interrupt handling, TX/RX request-ack protocols, RX adaptation, margining, calibration skip/fast modes, debug override, and firmware FSM diagnostics.

## State And Data Effects

This chunk itself has no mutable state and performs no reads or writes. Its constants describe hardware register layout.

State affected by consumers includes:

- TX lane state: reset, request, acknowledge, P-state, low-power disable, rate, width, MPLL/MPLLA/MPLLB state, TX clock enable, deskew controls, DCC settings, term code, cursor settings, loopback, RX-detect result, and TX lane transceiver mode.
- RX lane state: reset, request, acknowledge, valid/data-enable status, inversion, P-state, rate, width, CDR SSC/tracking, adaptation request/disable, CTLE/DFE/equalization controls, termination controls, margining state, phase-adjust controls, and RX PMA handshakes.
- Interrupt state: TX and RX IRQ mask/enable/status/clear bits, including rate, request, reset, loopback, RTUNE, termination, lane mode, adaptation, pstate, and margining events.
- Firmware FSM state: override jump command fields, command-ready/status monitor bits, ALU/wait/mask monitor bits, firmware configuration completion flags, scratch/debug values, CR register/memory locks, and fast/skip calibration controls.
- Debug and override state: many registers pair an override value field with a corresponding `*_OVRD_EN` bit. Consumers must coordinate value and enable fields to avoid forcing stale hardware states.

Reserved fields are exposed as shift macros throughout the chunk. Their presence documents bit positions but should not be treated as permission to write reserved bits.

## Dependencies

- The matching offset header for DPCS 4.2.3 register addresses is outside this chunk, likely `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h`.
- Matching `_MASK` macros for the same registers are outside the requested line range in this same `dpcs_4_2_3_sh_mask.h` header.
- Consumers depend on AMDGPU/DC register-access helpers that apply offset, shift, and mask constants to MMIO reads and writes.
- Semantic meaning for multibit values such as `PSTATE`, `RATE`, `WIDTH`, cursor fields, DCC controls, CTLE/DFE fields, CDR frequency/tolerance, margin controls, FSM jump addresses, and skip/fast calibration bits depends on hardware documentation or the generated register database, not on this chunk alone.
- The RAWLANE1/2/3 repeated layout depends on adjacent chunks for RAWLANE0, the start of RAWLANE1, the end of RAWLANE3, and subsequent AON-lane registers.

## Risks And Invariants

- Macro spelling is ABI-like within the generated driver headers. Token-pasting register helpers require exact `C20_PHY_CR0_RAWLANE...`, field, and `__SHIFT` names.
- Shift values must remain coherent with the corresponding masks outside this range. A wrong shift can silently corrupt neighboring bitfields while compiling cleanly.
- The chunk boundaries split two register groups: the first visible lines belong to a heading before line 107543, and the final visible line starts a register whose reserved shift continues after line 110214.
- RAWLANE1/2/3 definitions are highly repetitive. Generation or manual edit errors can accidentally duplicate the wrong lane prefix or carry a field layout to the wrong lane.
- Hardware-control fields cover reset, clock, power, calibration, CDR, equalization, IRQ, and firmware FSM behavior. Incorrect values may break link training, lane power sequencing, RX lock, PHY calibration, diagnostic flows, or debug override recovery.
- Override registers commonly require setting both a value and an enable bit. Enabling an override with stale values, or setting override values without enable bits, can produce confusing or partial behavior.
- Reserved field macros should be preserved and not repurposed by consumers unless an authoritative hardware contract says otherwise.

## Unresolved Cross-Chunk References

- Lines before 107543 contain the heading and earlier fields for `C20_PHY_CR0_RAWLANE1_DIG_TX_FW_XF_OVRD_IN_1`, plus earlier RAWLANE1 TX PCS definitions.
- Lines after 110214 contain the rest of `C20_PHY_CR0_RAWLANE3_DIG_FSM_SKIP_RX_BYPASS_STARTUP_CAL`, additional RAWLANE3 FSM skip-calibration fields, RAWLANE3 RX calibration status, and RAWLANEAON register fields.
- The matching mask constants and register address offsets are outside the requested range.
- The C files and register-helper macros that actually read/write these fields are outside this header chunk.
- Legal values and sequencing requirements for the hardware fields are not visible in this generated shift-only slice.


### chunk_59745c34594e_0046 lines 110215-112945

# Chunk Research: chunk_59745c34594e_0046

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 110215-112945

## Scope

This chunk is a generated AMDGPU DPCS ASIC register shift header segment. It contains C preprocessor `#define` constants for bit shifts only; there are no functions, structs, executable statements, or local data objects. The definitions describe fields in 16-bit PHY control/status registers under the `C20_PHY_CR0` namespace, primarily `RAWLANEAON` lane always-on digital TX/RX blocks.

The chunk starts inside the `C20_PHY_CR0_RAWLANE3_DIG_FSM_SKIP_RX_BYPASS_STARTUP_CAL` register definition, continues through the end of the RAWLANE3 RX FSM skip/status group, contains complete `RAWLANEAON0`, `RAWLANEAON1`, and `RAWLANEAON2` TX/RX shift maps, and ends inside the `RAWLANEAON3` TX shift map at `C20_PHY_CR0_RAWLANEAON3_DIG_TX_CAL_DONE__VAL__SHIFT`.

## APIs and Exposed Definitions

The exposed API is macro-level: consumers include this header and use `...__SHIFT` constants to construct, extract, or update hardware register bitfields. The companion `...__MASK` constants and register address constants are expected to be defined elsewhere in the same generated ASIC register header family.

Visible definition groups include:

- `C20_PHY_CR0_RAWLANE3_DIG_FSM_*__SHIFT` fields for RX FSM skip controls and RX calibration status.
- `C20_PHY_CR0_RAWLANEAON{0,1,2}_DIG_TX_*__SHIFT` fields for lane-local TX firmware states, SRAM recovery, CCA counters, startup/continuous algorithm skip controls, fast flags, override inputs, MPLLA/MPLLB DCC calibration banks, TX DCC codes, calibration bank select, and TX disable input.
- `C20_PHY_CR0_RAWLANEAON{0,1,2}_DIG_RX_*__SHIFT` fields for RX startup and adaptation algorithm controls, fast flags, analog/DSP calibration offsets, DCC/IQ calibration banks, calibration status, adaptation results, TX-equivalent adaptation thresholds, adaptation controller knobs, margin/CDR controls, overrides, PMA outputs, RX inputs, and RX status outputs.
- `C20_PHY_CR0_RAWLANEAON3_DIG_TX_*__SHIFT` fields for the beginning of the fourth always-on lane TX block, from TX firmware state through `DIG_TX_CAL_DONE`; the later TX DCC code and RX definitions for lane 3 are outside this chunk.

Most single-bit control/status fields have shift `0x0` with a corresponding `RESERVED_15_*` shift. Multi-field registers commonly place paired values at `0x0` and `0x8`, or low/high selectors at `0x0` and `0x4`. Several full/half-rate DCC control registers follow the same banked pattern for banks 0-3.

## Control Flow

There is no runtime control flow in this chunk. The effective control semantics are encoded by register naming:

- `SKIP_*` fields control whether PHY firmware or hardware sequencing omits TX/RX startup, rate, continuous, or adaptation calibration steps.
- `FAST_*` fields select shortened power-up, calibration, or adaptation paths.
- `*_OVRD_IN_*` and `*_OVRD_EN` fields indicate override-capable inputs where software can force lane state or protection behavior if the corresponding override enable bit is set.
- `*_CAL_DONE*`, `*_ADAPT_DONE*`, `*_OUT_*`, and `*_STATUS` fields represent observable completion/status bits consumed by polling or diagnostic paths elsewhere.

Any actual ordering, polling, timeout, or error handling lives in driver code that writes/reads these registers; this header only supplies bit positions.

## State and Register Model

The state represented here is hardware state for C20 PHY lane 3 FSM plus always-on digital lane blocks 0-3:

- RAWLANE3 FSM state: RX calibration skip controls for VGA slicer, buffer, adaptation reload, DFE coarse/fine startup adaptation, DCC range rate/startup calibration, VGA/CTLE/ATT startup calibration, RX margining, and reset calibration completion.
- Per-lane TX state for lanes 0-2: firmware state bits, SRAM recovery control/address/iteration fields, CCA counters, startup/continuous DCC skip controls, fast flags, high-performance protection and transceiver-mode inputs, init-power-up done, disable override, MPLLA/MPLLB DCC banks and calibration completion, aggregate TX DCC codes, recalibration bank select, and TX disable.
- Per-lane RX state for lanes 0-2: startup/continuous calibration skips, adaptation skip controls, fast flags, VDAC/IDAC offsets, sigdet and trim calibration, DCC and IQ calibration banks, banked adaptation outputs for ATT/VGA/CTLE/DFE/IQ/reference error, adaptation done status, TX-EQ feedback thresholds, controller parameters, margin/CDR controls, override inputs/outputs, PMA override outputs, RX input enables, and signal detect outputs.
- Partial lane 3 TX state: the chunk defines lane 3 TX controls/status through aggregate `TX_CAL_DONE` only.

The macros do not store values themselves. They define bit offsets used against hardware register values, likely `uint16_t` or wider register access values, with reserved fields documenting unused high bits.

## Dependencies

This chunk depends on generated naming consistency across AMDGPU ASIC register headers:

- Address/register-name definitions for the same `C20_PHY_CR0_*` registers must exist in a companion offset/header file.
- Field masks for the same register fields must exist earlier or elsewhere in `dpcs_4_2_3_sh_mask.h`.
- Driver code must combine these `__SHIFT` constants with matching masks and register access helpers from the AMDGPU DRM stack.
- Hardware semantics come from the DPCS 4.2.3/C20 PHY register specification; they are not documented in this header beyond symbolic names.

The chunk is also structurally dependent on adjacent generated sections because it begins and ends in the middle of logical register families.

## Risks

- Manual edits are high risk: the file is generated-like and consists of thousands of repetitive macros. A one-character mismatch in lane number, bank number, field name, or shift value could silently corrupt register programming.
- Because lanes 0-2 repeat nearly identical TX/RX layouts, copy/paste or generator bugs could be hard to catch by inspection.
- Reserved-field shifts are exposed alongside active fields. Callers must not treat reserved definitions as writable feature bits.
- The chunk boundary splits complete logical groups. A per-file summary must merge adjacent chunks before making claims about the full RAWLANE3 FSM or RAWLANEAON3 lane layout.
- Shift values imply 16-bit fields, but callers using wider register values must still apply the matching mask; shifting alone is insufficient to preserve neighboring fields.

## Unresolved Cross-Chunk References

- Previous chunk: contains the start of `C20_PHY_CR0_RAWLANE3_DIG_FSM_SKIP_RX_BYPASS_STARTUP_CAL`; this chunk starts with only its reserved-field shift, so the active `SKIP_RX_BYPASS_STARTUP_CAL` field is outside this chunk.
- Previous chunk: likely contains earlier RAWLANE3 FSM skip controls such as DCC continuous/rate, sigdet, VGEN, IQC, DCC data/bypass/phase, and full/half/error startup calibration fields.
- Next chunk: contains the remaining fields for `C20_PHY_CR0_RAWLANEAON3_DIG_TX_CAL_DONE`, then lane 3 TX DCC code/bank/input definitions and the full lane 3 RX definition block.
- External code references are not visible in this chunk; usage must be checked in AMDGPU source files that include `dpcs_4_2_3_sh_mask.h` and write/read matching DPCS registers.


### chunk_b4476f2a0cf3_0047 lines 112946-115540

# Chunk Research: chunk_b4476f2a0cf3_0047

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 112946-115540

## Scope

This chunk is a generated C preprocessor register-field slice from the AMD DPCS 4.2.3 shift/mask header. It contains only `#define` macros whose names end in `__SHIFT`, grouped under `//<register>` comments. There are no functions, structs, enums, inline helpers, include directives, or executable statements in this range.

The visible window contains 2,079 shift macros across 517 register comment groups. The opening line is the final visible field of `C20_PHY_CR0_RAWLANEAON3_DIG_TX_CAL_DONE`, whose register comment and `VAL` field are immediately before this chunk. The closing lines begin `C20_PHY_CR0_RAWLANEX_DIG_RX_PCS_XF_OVRD_IN_3` and stop before that register's final fields.

## APIs And Data Defined

The API surface is preprocessor data for register bitfield packing and extraction. Each macro maps a hardware field name to its starting bit position inside a 16-bit register-like field definition. Consumers combine these `__SHIFT` constants with matching `__MASK` constants elsewhere in the same generated header, with address macros from `dpcs_4_2_3_offset.h`, and with AMD display register update helpers.

Major visible field families include:

- `C20_PHY_CR0_RAWLANEAON3_DIG_*`: lane AON3 TX/RX calibration, DCC, startup calibration/adaptation skip bits, continuous adaptation controls, fast flags, VDAC/IDAC offsets, DFE phase/data/bypass/error offsets, IQ calibration and margining, per-bank DCC/adaptation status, RX override input/output, PMA override, signal detect, and lane input/output status.
- `C20_PHY_CR0_LANEX_DIG_ASIC_*`: generic lane ASIC TX/RX override, ASIC input, ASIC output, lane loopback/mode, reset/invert/data/request/low-power/P-state/rate/width fields, TX equalization, RX CDR/VCO/signal-detect/equalization override fields, and status outputs.
- `C20_PHY_CR0_LANEX_DIG_TX_*`: TX power-state control for P0/P0S/P1/P2, power-up timing, TX control/status, TX DCC controls, TX statistics, TX clock alignment, TX LBERT pattern/control, FIFO control, analog transfer TX overrides/status, and TX analog CREG fields.
- `C20_PHY_CR0_LANEX_DIG_RX_*`: RX power-state control for P0/P0S/P1/P2, RX power-up/control/status, VCO calibration, LBERT, CDR and DPLL fields, adaptation controller configuration/status, slicer and DFE offset fields, SSM state-machine fields, statistics counters/match/control fields, IQ correction controls, and analog transfer RX override/status/CREG fields.
- `C20_PHY_CR0_RAWLANEX_DIG_TX_*`: raw lane TX PCS/FW transfer, IRQ mask/enable/status/clear registers, TX control FSM bits, TX clock/term/power-up/restart-calibration controls, PMA transfer overrides, PLL state fields, RTUNE request/ack fields, and TX request/reset forwarding.
- `C20_PHY_CR0_RAWLANEX_DIG_RX_*`: start of raw lane RX PCS transfer override inputs for reset/request, P-state, low-power detect, data enable, invert, CDR SSC, adaptation/margining, recalibration, and the first visible fields of `RX_PCS_XF_OVRD_IN_3`.

Representative field groups show the expected generated pattern: a comment names the register, followed by one or more `REGISTER__FIELD__SHIFT` definitions with hexadecimal bit positions such as `0x0`, `0x8`, or `0xf`. Many groups include `RESERVED_*__SHIFT` fields to preserve the generated bit layout for unused high bits.

## Control Flow

There is no runtime control flow in this chunk. It influences driver behavior only through compile-time macro expansion.

The typical consuming flow is:

1. `dcn316_resource.c` includes `dpcs/dpcs_4_2_3_offset.h` and `dpcs/dpcs_4_2_3_sh_mask.h`.
2. Register-list macros or resource initialization code refer to symbolic DPCS register and field names.
3. The matching offset header supplies the DPCS register address, while this header supplies field shifts and masks.
4. MMIO helpers use the generated field metadata to assemble, update, or decode register values for link PHY, lane, TX, RX, PMA, PCS, firmware-transfer, calibration, adaptation, and interrupt control paths.

Because these are compile-time constants, a wrong value changes later register programming semantics without adding any visible local branch or call path in this header.

## State And Data Effects

The chunk has no mutable C state and performs no reads or writes. Its constants describe hardware state fields that consumers may read or program.

Visible state domains include TX and RX calibration completion, DCC range/code values, per-bank RX adaptation results, signal-detect controls, CDR/VCO settings, power-state enables for P0/P0S/P1/P2, DFE/equalization taps, IQ correction, statistics counters, LBERT test controls, interrupt mask/status/clear bits, PCS/FW transfer handshakes, PMA PLL state, RTUNE request/ack, margining, and recalibration controls.

The field positions are mostly within a 16-bit layout and often use packed multi-bit fields. Examples include paired low/high threshold fields, `*_OVRD_VAL` plus `*_OVRD_EN` pairs, `*_IRQ` plus `*_IRQ_CLR` pairs, and repeated bank/status fields for banked calibration or adaptation state.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c` directly includes this exact header along with `dpcs_4_2_3_offset.h`.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h` is the sibling address map for these field definitions.
- Other generated DPCS headers in the same directory (`dpcs_4_2_2_sh_mask.h`, `dpcs_4_2_0_sh_mask.h`, `dpcs_4_0_0_sh_mask.h`, and older variants) provide similar ASIC-specific contracts, but this chunk is for DPCS 4.2.3.
- DCN/DPCS register access depends on AMD display MMIO abstractions and token-pasting register-list macros outside this chunk. This header provides field shifts only; it does not define the register addresses, masks for all visible shifts in this slice, or the access functions.
- The same C20 PHY field names also appear in `dcn_3_2_0_sh_mask.h`, where matching `__MASK` macros are visible near the shift macros. That suggests generated reuse across ASIC header families, but this chunk's authoritative contract remains `dpcs_4_2_3_sh_mask.h`.

## Risks And Invariants

- Exact numeric fidelity is the primary invariant. Changing a shift value can silently write a field into the wrong bit position or decode the wrong hardware status.
- Macro names are API. AMD display code often relies on generated names and token pasting, so renaming a register prefix, field name, or suffix can break compilation even when the numeric value is unchanged.
- Reserved-field macros are not dead decoration. They preserve the generated layout and can be used by validation, debug, or register-table code that expects complete bit coverage.
- Repeated banks and repeated P-state blocks are easy to corrupt by copy/paste. Bank 0/1/2/3 calibration/adaptation groups, TX/RX P0/P0S/P1/P2 power-state groups, and DFE tap groups must keep their instance-specific names.
- `*_OVRD_VAL` and `*_OVRD_EN` fields are semantically paired. Misaligning only one member can force or fail to force hardware state during PHY bring-up, training, margining, or debug flows.
- IRQ status and clear fields must retain their separate names and bit positions. Confusing `*_IRQ`, `*_IRQ_CLR`, masks, and enable flags can cause stuck, masked, or spuriously acknowledged lane events.
- This chunk cannot be validated as a standalone header fragment because it begins and ends inside larger generated context and contains no include guard boundaries.

## Unresolved Cross-Chunk References

- The register comment and `VAL` field for `C20_PHY_CR0_RAWLANEAON3_DIG_TX_CAL_DONE` are immediately before this chunk at lines 112944-112945; this chunk only includes its `RESERVED_15_1` shift.
- `C20_PHY_CR0_RAWLANEX_DIG_RX_PCS_XF_OVRD_IN_3` continues after the requested range with `LOOPBACK_SEL`, `LOOPBACK_SEL_OVRD_EN`, and `RESERVED_15_15` shifts at lines 115541-115543, followed by `RAWLANEX_DIG_RX_PCS_XF_OVRD_IN_4`.
- The matching `__MASK` definitions for the visible `__SHIFT` macros are outside this requested line range, either earlier/later in the same generated header or in closely related generated headers. This chunk alone cannot verify field widths.
- The offset/address definitions for these registers are outside the chunk in `dpcs_4_2_3_offset.h`.
- The actual driver code that reads or writes these fields is outside this header, primarily through DCN 3.1.6 resource setup and shared AMD display PHY/register helper code.
- The generation source for the ASIC register database is not visible, so the reason for each reserved range, repeated bank, or cross-header duplicate cannot be proven from this chunk alone.


### chunk_3c12892284f4_0048 lines 115541-118213

# Chunk Research: chunk_3c12892284f4_0048

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 115541-118213

## Scope

This chunk is a generated AMD DPCS 4.2.3 register shift/mask header slice. It contains only preprocessor constants and grouping comments: 2,002 `#define`s and 665 `//REGISTER` or `// addressBlock` comments in the requested range. There are no functions, types, include directives, conditionals, or executable statements.

Most visible definitions are `REGISTER__FIELD__SHIFT` constants for C20 PHY CR0 and CR1 register fields. A short middle section contains 19 `_MASK` constants for lane PIPE LPC PHY VDR and recalibration fields; those masks belong to address-blocks that are otherwise mostly shift definitions in adjacent chunks.

The range starts in the middle of `C20_PHY_CR0_RAWLANEX_DIG_RX_PCS_XF_OVRD_IN_3`, with only `LOOPBACK_SEL`, `LOOPBACK_SEL_OVRD_EN`, and the reserved high bit visible. The range ends exactly at the last shift in `C20_PHY_CR1_SUP_DIG_ANA_XF_MPLLB_ANA_CREG00`; the following `MPLLB_ANA_CREG01` group begins after this chunk.

## APIs And Data Contract

The API surface is the generated macro namespace consumed by AMDGPU register helper macros. Each definition maps a hardware register field token to either a low-bit position or, for the small PIPE subsection, an already-positioned mask.

Primary contracts visible here:

- `REGISTER__FIELD__SHIFT` gives the bit offset of `FIELD` inside `REGISTER`.
- `REGISTER__FIELD_MASK` gives the shifted bit mask for `FIELD`.
- Register comments group consecutive field definitions and must match generated address-definition headers that provide the register addresses or indices.
- Names use the generated DPCS C20 PHY hierarchy: `C20_PHY_CR0_RAWLANEX_*`, `C20_PHY_CR0_RAWLANEAONX_*`, `C20_PHY_LANE{0,1}_PIPE0_UPCSLANE_PIPE_LPC_PHY_*`, and `C20_PHY_CR1_SUP_DIG_*`.

Representative fields include:

- `C20_PHY_CR0_RAWLANEX_DIG_RX_PCS_XF_IN_1__PSTATE__SHIFT`, `DATA_EN`, `INVERT`, `CDR_SSC_EN`, `ADAPT_REQ`, and `MARGIN_IQ` for raw lane RX PCS inputs.
- `C20_PHY_CR0_RAWLANEX_DIG_RX_IRQ_CTL_IRQ_MASK__RX_MARGIN_*_IRQ_MSK__SHIFT` and matching clear/status groups for RX margining interrupts.
- `C20_PHY_CR0_RAWLANEX_DIG_FSM_SKIP_RX_*__SHIFT` flags controlling or reporting firmware FSM fast/skip behavior for RX/TX calibration phases.
- `C20_PHY_CR0_RAWLANEAONX_DIG_TX_MPLLA_DCC_*` and `MPLLB_DCC_*` fields for always-on TX DCC calibration banks and aggregate done/status fields.
- `C20_PHY_CR0_RAWLANEAONX_DIG_RX_ADPT_*_BANK_{0,1}` fields for RX adaptation result banks, DFE tap offsets, IQ, reference error, and adaptation-done status.
- `C20_PHY_CR1_SUP_DIG_MPLLA_*`, `MPLLB_*`, `RTUNE_*`, and `ANA_XF_*` fields for supervisor PLL, spread-spectrum, resistor tuning, and analog crossbar control.

These constants are normally accessed indirectly through token-pasting helpers such as `REG_SET`, `REG_GET`, `REG_SET_N`, `FN`, `FD`, or `CGS_REG_FIELD_SHIFT/MASK` style macros elsewhere in the AMD driver. The chunk itself does not read or write registers.

## Register Families Covered

The first visible block continues raw-lane CR0 RX PCS/FW metadata:

- RX PCS override and input/output handshakes, including reset, request, P-state, low-power detect, data enable, invert, CDR SSC, adaptation request/in-progress, margin IQ/VDAC, recalibration bank selection, loopback, context selection, and ACK.
- RX PCS context configuration for EQ attenuation, VGA, CTLE offset/boost/pole/zero, AFE rate/bias/VCM, DFE tap1, adaptation mode, margin delta, CDR VCO config, DCC range, rate/width, signal-detect thresholds, termination control, continuous adaptation/offcan, and unique ID.
- RX FW crossbar overrides, inputs, outputs, adaptation ACK/FOM, TX pre/main/post direction hints, and RX clock control.

The next block is raw-lane RX interrupt and control metadata:

- IRQ masks, enable flags, status bits, and clear bits for reset, request, rate, P-state, adaptation request/disable, termination control, margin IQ/VDAC start, margin error clear, margin init/finish, and global margin events.
- RX control/status registers for termination code, offcan/adapt continuous status, adaptation mode/selection, PPM drift, CDR detector status, PMA misc control, adaptation FOM/reference errors, IQ left/right, phase-adjust linear/map update controls, margin deltas/status/error, FSM control, rate IRQ ACK, and IQ code read/write paths.
- RX PMA crossbar input/output and override fields.

The largest middle block covers CR0 firmware FSM and always-on lane state:

- Firmware FSM override, jump bank, control, breakpoints, address/status monitors, firmware configuration stage, scratch registers, CR lock, debug registers, and fast/skip flags.
- TX always-on firmware states, SRAM recording controls, CCA counters, startup/continuous algorithm controls, fast flags, high-power protection and transceiver-mode overrides, initial power-up done, MPLLA/MPLLB DCC banks, calibration-done banks, DCC code readbacks, calibration bank select, and TX input state.
- RX always-on startup/continuous algorithm controls, fast flags, VGEN/signal detect/AFE/reference offsets, DFE and DCC bank values, IQ calibration ranges and results, RX DCC aggregate codes, IQ control, adaptation limits, adaptation banks 0 and 1, TX equalization direction/threshold controls, adaptation controls 0 through 28, margin range, CDR detector/recovery controls, overrides, signal-detect filters, PMA overrides, and RX input/output state.

Two short PIPE LPC PHY address blocks expose lane 0 and lane 1 mask constants:

- `c20_phy_lane0_pipe0_rdpcspipemsgbusind` and `c20_phy_lane1_pipe0_rdpcspipemsgbusind` contain `_MASK` entries for VDR override, TX pre/main/post overrides, HDP variants, recalibration bank/force/skip, deskew enable, and recalibration override fields.
- These are the only `_MASK` definitions counted inside this line range; the corresponding shifts and most surrounding PIPE fields are outside the requested slice.

The final CR1 supervisor block covers common PLL, clock, tuning, power, and analog interface metadata:

- ID code, refclk override, MPLLA/MPLLB div-clock and HDMI overrides, MPLLA/MPLLB override inputs, bandwidth, VCO, and SSC override/input fields.
- ASIC input/output mirrors for PLL, div-clock, generic ASIC, level, TX termination offsets, and MPLLB calibration state.
- RTUNE debug/config/status, RX/TX termination set/stat/code fields, and fast flags.
- Clock/reset background and ref power-up timing/status fields.
- MPLLA and MPLLB power-control calibration, status, power-up timing, tune, skip-cal tune, FSM configuration, SSC output/ramp/config fields.
- Analog crossbar status/output and override fields for BG, REF, supervisor VREF, MPLLA/MPLLB output/PMIX control, RTUNE, supervisor analog CREGs, and MPLLA/MPLLB analog CREG fields through `MPLLB_ANA_CREG00`.

## Control Flow

There is no local control flow in this chunk. Runtime control flow is created by code that includes this header and uses a register helper to combine:

1. A register address or index from a paired generated address header.
2. A field token that expands to this chunk's shift or mask macro.
3. A read, write, or read-modify-write helper that applies the shift/mask.
4. Hardware sequencing logic outside this header for power, reset, PLL, CDR, DCC, adaptation, IRQ, margining, RTUNE, and firmware FSM operations.

This file therefore provides compile-time bitfield metadata only. It does not encode polling rules, delays, write-one-to-clear behavior, reset ordering, lock checks, or hardware ownership.

## State And Semantics

The state represented here is hardware register layout rather than software storage. Field names show several semantic categories:

- `*_OVRD_EN`, `*_OVRD_VAL`, and paired override fields select whether software forces a value over normal PHY/FW/ASIC behavior.
- `RESET`, `REQ`, `ACK`, `PSTATE`, `LPD`, `DATA_EN`, `CLK_EN`, `PWRUP_TIME`, `PWR_GOOD`, and `INIT_PWRUP_DONE` fields participate in power, clock, and handshake state.
- `MARGIN_*`, `RECAL_*`, `CAL_*`, `DCC_*`, `IQ_*`, `AFE_*`, `CTLE_*`, `VGA_*`, `DFE_*`, `CDR_*`, `DPLL_*`, `MPLLA_*`, and `MPLLB_*` fields map to PHY calibration, adaptation, PLL, and signal integrity controls.
- `IRQ_*`, `*_IRQ_CLR`, `*_STATUS`, `*_STAT`, `*_DONE`, `*_ERR`, and `DEBUG` fields are readback, sticky status, clear, or diagnostic surfaces depending on the hardware register definition.
- `RESERVED_*` fields explicitly mark unused bit ranges. Their presence in the header does not imply they are safe for arbitrary writes.

Because most macros in this slice are shifts without local masks, consumers depend on matching `_MASK` definitions elsewhere in the same file. If a shift and mask pair diverge across chunks, register helpers can silently write or decode the wrong bits.

## Dependencies

This chunk depends on the surrounding header for file guard, license, and the rest of the generated macro set. It also depends on paired generated address headers for the actual DPCS register offsets or indirect indices; this slice only defines field layout.

Visible dependencies and consumers are external:

- AMDGPU display and common register helpers that paste `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` names.
- DPCS 4.2.3 PHY programming code that selects CR0 raw lane, lane PIPE, and CR1 supervisor address blocks.
- Hardware/firmware documentation or generator input that defines whether each field is read-only, write-only, write-one-to-clear, sticky, self-clearing, reserved, or sequence-sensitive.
- Adjacent chunks in this same oversized header for the corresponding mask definitions and for groups that begin before or after this range.

The address-block comments visible in this chunk are:

- `c20_phy_lane0_pipe0_rdpcspipemsgbusind`
- `c20_phy_lane1_pipe0_rdpcspipemsgbusind`
- `c20_phy_cr1_rdpcspipecrind`

## Risks And Edge Cases

- The chunk begins mid-register. The previous lines are needed for the `C20_PHY_CR0_RAWLANEX_DIG_RX_PCS_XF_OVRD_IN_3` group comment and earlier `MARGIN_VDAC`, recalibration, and possibly related field definitions.
- The chunk is mostly shift-only. The matching masks for these fields are not visible here, so a standalone verifier cannot prove that each mask width and shift position align.
- The 19 mask constants in the PIPE LPC PHY subsection appear without the corresponding shift constants in this chunk. Consumer code using those fields needs both halves from adjacent ranges.
- Override pairs are sequence-sensitive. Enabling `*_OVRD_EN` without programming the intended paired value can force reset, clock, EQ, PLL, margining, RTUNE, or calibration state unexpectedly.
- Interrupt clear fields are named but not semantically typed. Whether a field is write-one-to-clear, read-clear, self-clearing, or level-sensitive is not encoded in the macro.
- Reserved fields are represented by shifts or masks. Code that writes full-register literals can accidentally set reserved bits unless it preserves hardware reset values.
- Calibration, CDR/DPLL, MPLLA/MPLLB, DCC, RTUNE, power, and firmware FSM fields likely require ordering, settling time, and status polling that this generated metadata cannot express.
- Generated-header drift is high impact: a typo in a register token breaks macro expansion, while an incorrect numeric shift or mask can produce compile-clean but hardware-corrupting writes.

## Unresolved Cross-Chunk References

- Previous chunk: needed for the start of `C20_PHY_CR0_RAWLANEX_DIG_RX_PCS_XF_OVRD_IN_3`, including its register comment and earlier field definitions.
- Adjacent mask regions: needed for the `_MASK` partners corresponding to most `__SHIFT` macros in this range.
- Adjacent shift regions: needed for the `__SHIFT` partners corresponding to the lane 0 and lane 1 PIPE LPC PHY `_MASK` definitions visible here.
- Next chunk: needed for `C20_PHY_CR1_SUP_DIG_ANA_XF_MPLLB_ANA_CREG01` and later MPLLB analog CREG fields that continue the CR1 analog block after line 118213.
- Paired address headers and consumer code are required to determine actual register addresses, access method, sequencing, and read/write semantics for the fields documented here.


### chunk_14778caa12fa_0049 lines 118214-120790

# Chunk Research: chunk_14778caa12fa_0049

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`  
Line range: 118214-120790

## Scope

This chunk is a generated-style AMD DPCS 4.2.3 register shift-mask header region. It contains only preprocessor `#define` constants for bit-field shift positions; there are no C functions, structs, runtime branches, or direct register accesses in the chunk. The visible definitions all use the `C20_PHY_CR1_...__...__SHIFT` naming convention and provide hexadecimal bit offsets, mostly within 16-bit PHY control/status registers.

The range contains 2,115 `__SHIFT` macro definitions. It begins inside the supervisor/common PHY analog MPLLB register block, covers RAW common digital and lane0 TX/RX register fields, then enters lane1 TX register fields and stops in the middle of lane1 TX analog DCC calibration definitions.

## APIs And Macro Surface

- `C20_PHY_CR1_SUP_DIG_ANA_XF_MPLLB_ANA_CREG01` through `CREG07`, plus `CREG0_OVRD` and `CREG1_OVRD`, define MPLLB analog control, override, calibration, clock, reset, PLL, VREG, SPO, PFD, DLL/DSQ, and test/ATB bit positions.
- `C20_PHY_CR1_RAWCMN_DIG_*` defines CR1 common digital controls and status: PHY function reset, CREG clock gating, MPLLA/MPLLB init calibration and SSC overrides, MPLL off/force-on timing, ATE ALU control/data/flags/accumulator, firmware power-up/config status, static config status, common calibration status, async MPLL clock overrides, recalibration bank overrides, fractional-update controls, CTLE offset config, CREG access selection, context restore selection, and debug registers.
- `C20_PHY_CR1_RAWCMN_DIG_AON_*` defines always-on common state: SRAM power-gate and override signals, MPLLA/MPLLB tune banks and tune-done status, recalibration state, supervisor input/output override mirrors, PMA recalibration bank selection, common calibration and RTUNE status, RTUNE values for indexes 0-7, SRAM control/status, firmware/raw version fields, SRAM metadata/record offsets, APB configuration, supervisor status, and MPLL context-restore control.
- `C20_PHY_CR1_LANE0_DIG_ASIC_*` defines lane0 ASIC-facing lane, TX, and RX override/input/output fields. These include clock and reset gating, power-state request/acknowledge, PLL clock selection, data-rate/reference selection, RX detect, signal-detect, VCO and EQ override groups, and miscellaneous override enables.
- `C20_PHY_CR1_LANE0_DIG_TX_*` defines lane0 TX power control, timing, status, DCC, statistics, clock alignment, LBERT, FIFO, analog transmit override/status, TX analog CREG, and TX DCC/equalization fields.
- `C20_PHY_CR1_LANE0_DIG_RX_*` defines lane0 RX power control, VCO calibration, LBERT, CDR/DPLL, adaptation control, DFE/slicer/DCC offsets, fast flags, SSM, RX statistics and match controls, IQC, analog RX override/power/VCO/calibration/DAC/scope/slicer/IQ/loopback/update/term-code/status fields, and RX analog CREG fields.
- `C20_PHY_CR1_LANE1_DIG_ASIC_*` and `C20_PHY_CR1_LANE1_DIG_TX_*` begin the lane1 counterpart for ASIC lane/TX and TX power/stat/clock-align/LBERT/FIFO/analog override/DCC definitions. The lane1 RX section is not visible in this chunk.

These macros are a compile-time API for other driver code that builds field values by shifting raw values into register bit positions, or that pairs these shift constants with mask constants in adjacent parts of the same header. This chunk itself provides the shift offsets only.

## Control Flow

There is no executable control flow. The effective "flow" is declarative register layout order:

1. Supervisor common analog MPLLB fields.
2. RAW common digital control/status/context/AON fields.
3. Lane0 ASIC TX/RX interface fields.
4. Lane0 TX digital and analog-control fields.
5. Lane0 RX digital and analog-control fields.
6. Lane1 ASIC TX interface fields.
7. Lane1 TX digital and analog-control fields, ending mid-DCC-calibration group.

The register groups are ordered as contiguous hardware register descriptions. Consumers determine sequencing externally, likely through register programming tables or helper macros elsewhere in the AMDGPU display/PHY code.

## State Represented

- Common PHY state: reset, clock gating, CREG access, firmware/static config completion, common calibration completion, MPLL recalibration selection/force/skip controls, fractional update behavior, and context restore selection.
- MPLLA/MPLLB always-on state: tune-bank values, current tune values, in-recalibration bits, tune-done bits, recalibration bank selection, and RTUNE measured values.
- SRAM and firmware state: AON SRAM isolation/power-gating overrides, SRAM init/done/error signals, EOF/BOC/record-address metadata, firmware versions, raw version, and APB handshaking.
- Lane0 TX state: power-state recipes for P0/P0S/P1/P2, power-up timing, TX clock/align controls, TX DCC calibration/status, statistics counters, LBERT pattern generation, FIFO bypass/start pointer, analog clock/reset/serial/data/refgen/VCM/VREG/RXDET/VBOOST/term-code controls, TX equalization status and override fields, and TX analog CREG fields.
- Lane0 RX state: power-state recipes, RX clock/data/squelch/ready state, VCO calibration control/status, CDR and DPLL frequency bounds, adaptation and DFE/slicer settings, RX statistics match/count controls, IQC configuration/status, analog RX controls for equalization, power, signal-detect calibration, VCO, DAC, AFE, scope, slicers, IQ/IQC, loopback, DFE sample selection, term-code, status outputs, and RX analog CREG fields.
- Lane1 partial TX state: lane/ASIC TX override/input/output groups, TX power-state recipes and timing, TX status/statistics/clock alignment/LBERT/FIFO, analog TX override outputs, term-code, and the start of TX analog DCC calibration fields.

Most fields are individual enable, override-enable, reset, status, or reserved positions. Multi-bit fields are represented by a starting shift only, with width inferred from the corresponding mask macro or reserved range outside this chunk's visible data.

## Dependencies

- Depends on the rest of `dpcs_4_2_3_sh_mask.h` for adjacent field definitions and likely matching `__MASK` constants. This chunk alone does not expose field widths except where reserved-field names imply a range.
- Depends on ASIC register address headers and AMDGPU register helper macros elsewhere in the tree to map these shift constants to actual MMIO or indirect PHY register accesses.
- Naming suggests generated hardware-register data for C20 PHY CR1, so correctness depends on the upstream hardware register database rather than local handwritten logic.
- Lane0 and lane1 definitions are structurally duplicated. Consumers may use lane-specific macro names directly rather than deriving lane offsets dynamically.

## Risks

- Off-by-one or stale shift values would silently corrupt hardware programming because these macros are raw bit positions used by register field packing.
- Reserved fields are defined like normal fields. Accidental writes through reserved masks/fields could set undocumented bits unless consumers intentionally preserve/reset them.
- Several fields are override enables paired with override values. Setting one without the other, or using a value field where an override-enable field is required, can leave firmware/hardware state machines in unexpected states.
- The chunk mixes read/status-style fields (`*_STATUS`, `*_DONE`, `*_STATE`, counter values) and write/control-style fields (`*_OVRD`, `*_CTL`, `*_EN`, reset controls) with identical macro form. Callers need register access semantics from address/register documentation, not from these names alone.
- The line range boundary cuts through logical register groups. Any analysis or generation that treats this chunk as complete would miss the preceding MPLLB CREG00 fields and following lane1 TX analog DCC/equalization fields.
- Field widths cannot be reliably inferred from `__SHIFT` values alone. Consumers need corresponding masks or register specs for multi-bit values such as data rates, timing values, counters, tune banks, EQ/DFE settings, and status FSM states.

## Unresolved Cross-Chunk References

- The MPLLB analog block starts before this chunk. `C20_PHY_CR1_SUP_DIG_ANA_XF_MPLLB_ANA_CREG00` immediately precedes line 118214 and is required for a complete MPLLB analog CREG summary.
- This chunk ends at `C20_PHY_CR1_LANE1_DIG_ANA_XF_TX_ANA_DCC_CAL_COMP_EN__VAL__SHIFT`; the matching reserved field and subsequent lane1 TX DCC calibration/equalization/status/CREG definitions continue after line 120790.
- Lane1 RX definitions are not visible here. They likely mirror lane0 RX groups later in the file, but this chunk only proves lane1 ASIC/TX and early TX analog coverage.
- Matching mask definitions, register offsets, and any helper macros that compose `(value << SHIFT) & MASK` are outside this line range.
- Runtime users of these macros are not visible in this header slice; cross-reference to AMDGPU DPCS/PHY programming code is required to identify which fields are actively used versus generated but unused.


### chunk_ff2a64f4ba83_0050 lines 120791-123343

# Chunk Research: chunk_ff2a64f4ba83_0050

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 120791-123343

## Scope

This chunk is a generated-style hardware register field header section for AMD DPCS 4.2.3 `C20_PHY_CR1` lane registers. It contains only preprocessor constants and register comment markers. There are no functions, structs, enums, storage objects, inline helpers, conditional compilation blocks, or executable statements in this requested range.

The visible range contains 2,121 `#define` lines and 432 register comment markers. Every visible define is a `__SHIFT` constant; no `_MASK` constants appear inside this line range. The range is split across hardware register boundaries: it starts with the final visible field of `C20_PHY_CR1_LANE1_DIG_ANA_XF_TX_ANA_DCC_CAL_COMP_EN` and ends in the middle of `C20_PHY_CR1_LANE2_DIG_ANA_XF_RX_PWR_OVRD_OUT_0`.

## APIs And Data Defined

The exported API is the generated macro naming convention:

- `C20_PHY_CR1_LANE<n>_<BLOCK>_<REGISTER>__<FIELD>__SHIFT`: bit offset for a named field within a DPCS lane register.
- Register comment markers such as `//C20_PHY_CR1_LANE2_DIG_RX_ADPTCTL_ADPT_CFG_0` group the following field macros by hardware register.

Major register families visible in this chunk:

- `LANE1_DIG_ANA_XF_TX`: tail of TX analog DCC calibration control, TX EQ override/status outputs, TX analog status, and TX analog control registers `CREG00` through `CREG05` plus override control registers.
- `LANE1_DIG_ASIC_RX`: RX ASIC override inputs, ASIC input mirrors, EQ override fields, RX output/status fields, and miscellaneous override groups.
- `LANE1_DIG_RX_PWRCTL`, `RX_VCOCAL`, `RX_CDR`, `RX_DPLL`, `RX_LBERT`: RX power-state configuration, power-up timers, status, VCO calibration controls/status, CDR controls/status, DPLL frequency bounds, and LBERT controls/error reporting.
- `LANE1_DIG_RX_ADPTCTL`: RX adaptation configuration, reset, ATT/VGA/CTLE/DFE status, DFE data/error/bypass VDAC offsets, slicer controls, RX DCC IDAC offsets, fast flags, saturation limits, and SSM configuration/final-code fields.
- `LANE1_DIG_RX_STAT` and `RX_IQC`: RX pattern/statistic match controls, sample/stat counters, load values, stop controls, calibration-comparator clock control, IQC reset/config/status fields, and extended load values.
- `LANE1_DIG_ANA_XF_RX`: RX analog override outputs, power overrides, signal-detect calibration, VCO overrides, calibration DAC controls, AFE override inputs, scope/slicer/IQ/IQC controls, loopback/update/sample controls, termination-code overrides, RX analog status inputs/outputs, and RX analog control registers `CREG00` through `CREG11` plus override registers.
- `LANE2_DIG_ASIC_LANE` and `LANE2_DIG_ASIC_TX`: start of lane 2 ASIC-facing lane and TX override/input/output field maps, including loopback, TX request/P-state/rate/width/data/clock/reset/cursor/control overrides, ASIC input mirrors, TX ACK output, and TX misc overrides.
- `LANE2_DIG_TX_*`: lane 2 TX power-state configuration, power-up timers, control/status, DCC offset/status, statistic counters, clock-align controls/status, LBERT pattern/control registers, level calculation status, and FIFO control.
- `LANE2_DIG_ANA_XF_TX`: lane 2 TX analog override outputs, termination-code overrides, DCC enables/config/calibration controls/data, TX EQ override/status outputs, and TX analog control registers matching the lane 1 TX analog pattern.
- `LANE2_DIG_ASIC_RX`, `LANE2_DIG_RX_*`, and `LANE2_DIG_ANA_XF_RX` beginning: lane 2 RX ASIC override/input/output maps, RX power/VCO/CDR/DPLL/adaptation/stat/IQC fields, and the start of RX analog override output/power override fields.

Most registers are 16-bit field maps. Fields include single-bit enables, override-enable bits, status bits, sticky/done flags, reset/request/data-enable controls, reserved ranges, and multi-bit values for rates, widths, P-states, cursor levels, EQ/adaptation settings, VCO/CDR/DPLL tuning, DCC calibration/offsets, timers, counters, SSM state, slicer levels, IQC settings, and analog control codes.

## Control Flow

There is no runtime control flow in this chunk. The file section has no branches, loops, calls, register access helpers, or sequencing logic.

The only ordering is generated register-map order:

1. Finish the lane 1 TX analog DCC calibration field group and continue through lane 1 TX analog status/control field definitions.
2. Define lane 1 RX ASIC override/input/output field maps.
3. Define lane 1 RX digital power, VCO calibration, LBERT, CDR, DPLL, adaptation, statistic, IQC, and analog-interface field maps.
4. Transition to lane 2 and define lane/ASIC TX, TX power/DCC/stat/clock-align/LBERT/FIFO, and TX analog-interface field maps.
5. Continue into lane 2 RX ASIC, RX digital power/calibration/adaptation/stat/IQC, and begin RX analog-interface field maps.

Any real programming order, polling loop, reset delay, read-modify-write operation, or write-one-to-clear behavior is external to this header and must be supplied by consumers and hardware documentation.

## State And Data Effects

This chunk has no direct state effects. It does not read or write MMIO, allocate memory, mutate software state, acquire locks, or emit executable code.

The constants indirectly affect hardware state when consumers combine them with register offsets and register access helpers. The represented fields can control or observe:

- TX/RX lane resets, requests, acknowledgements, data enables, low-power detect, P-states, rates, widths, inversion, loopback, and transceiver/termination behavior.
- TX analog clocking, PLL clock enables, serial/data enables, VCM hold, voltage regulator bypass/fast-start/bleeder controls, RX detect, EQ cursor settings, DCC calibration controls, IBOOST/RBOOST, and termination-code overrides.
- RX power sequencing, clock/CDR/deserializer/AFE enables, VCO calibration, CDR tracking/load controls, DPLL frequency bounds, signal-detect calibration, and analog override/status surfaces.
- RX adaptation and equalization state, including ATT/VGA/CTLE/DFE tap values, DFE offsets, slicer controls, DCC IDAC offsets, fast flags, SSM state, statistic counters, pattern matching, and IQC controls.

Incorrect shift values or incorrect use of these constants would normally compile but could target the wrong hardware bit. Likely failure modes include broken link bring-up, stuck RX/TX power state transitions, incorrect EQ/adaptation, invalid calibration codes, failed signal detect, bad CDR/VCO tuning, or accidental writes to reserved bits.

## Dependencies

Visible and inferred dependencies:

- This header supplies field bit positions only for this range. Corresponding register offsets and instance/base-address definitions are expected in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h`.
- Consumers in the AMDGPU/display stack are expected to pair these `__SHIFT` macros with register offsets and generated or adjacent mask definitions through register access helpers.
- The field names imply an external hardware register database or generator. This chunk provides names and bit offsets, but not reset values, access permissions, legal encoded values, side effects, sticky semantics, or timing requirements.
- Lane consistency depends on adjacent generated sections. Lane 1 and lane 2 contain many mirrored TX/RX field groups; this chunk can show the visible repetition but cannot validate all corresponding fields across the full file.
- Correct behavior depends on external code that knows whether a register is read-only, write-only, read/write, self-clearing, write-one-to-clear, reserved-preserving, or safe for full-register writes.

## Risks And Invariants

- Boundary risk: line 120791 is the second field of `C20_PHY_CR1_LANE1_DIG_ANA_XF_TX_ANA_DCC_CAL_COMP_EN`; the `VAL` shift and register marker are immediately before the requested range.
- Boundary risk: line 123343 ends after `RX_ANA_CLK_EN_OVRD_EN` in `C20_PHY_CR1_LANE2_DIG_ANA_XF_RX_PWR_OVRD_OUT_0`; remaining fields for CDR, deserializer, and bleeder controls continue after this chunk.
- This exact range contains only `__SHIFT` constants. If masks are needed, they must be resolved outside this line range or from the generated header structure elsewhere.
- Override value and override-enable fields are often adjacent. Confusing the value bit with the enable bit can silently leave hardware in normal mode or force an unintended analog/digital override.
- Reserved fields are named and shifted. Callers should preserve reserved bits unless the hardware programming guide explicitly allows writing fixed values.
- Multi-bit fields such as rate, width, P-state, cursor level, CDR/VCO/DPLL values, DFE/CTLE/VGA/ATT settings, timers, counters, pattern masks, and analog control codes require caller-side range checks before shifting. These macros do not enforce field width or legal encodings.
- Repeated lane 1/lane 2 and TX/RX naming patterns are easy to misuse in handwritten code. A macro with a plausible name can still address the wrong lane, direction, or data path.

## Unresolved Cross-Chunk References

- The full `C20_PHY_CR1_LANE1_DIG_ANA_XF_TX_ANA_DCC_CAL_COMP_EN` register definition begins before line 120791.
- The rest of `C20_PHY_CR1_LANE2_DIG_ANA_XF_RX_PWR_OVRD_OUT_0` and following lane 2 RX analog-interface registers continue after line 123343.
- Earlier lane 1 TX ASIC/power/DCC/stat/clock-align/LBERT/FIFO and earlier TX analog override fields are outside this chunk.
- Later lane 2 RX analog calibration/control/status/register fields are outside this chunk.
- Register offsets, masks, base addresses, include guards, generation provenance, reset values, legal value tables, and MMIO access sequences are not visible in this requested range.


### chunk_4e68dc77b3c6_0051 lines 123344-125899

# Chunk Research: chunk_4e68dc77b3c6_0051

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`

Line range: 123344-125899

## Scope

This chunk is a generated AMD DPCS 4.2.3 ASIC register bitfield header slice. It contains C preprocessor constants only: 2,113 `#define` entries, all ending in `__SHIFT`, across 444 register comment groups. There are no functions, structs, typedefs, inline helpers, executable statements, or local data objects.

The visible API surface is the set of `REGISTER__FIELD__SHIFT` macro names used by downstream AMDGPU register access code to position field values before combining them with masks from the companion mask section or adjacent generated headers. The slice covers:

- The tail of lane 2 analog RX transfer macros, beginning in the middle of `C20_PHY_CR1_LANE2_DIG_ANA_XF_RX_PWR_OVRD_OUT_0`.
- A broad lane 3 CR1 block: ASIC lane/TX/RX interface macros, TX and RX power/control/status/calibration/adaptation/statistic macros, and lane 3 analog TX/RX transfer macros.
- The start of raw lane 0 CR1 TX/RX PCS, firmware, IRQ, control, and PMA/PCS transfer macros, ending at `C20_PHY_CR1_RAWLANE0_DIG_RX_CTL_CDR_DET_STATUS`.

## APIs And Macro Surface

Every API symbol in this chunk follows the generated naming pattern:

- `C20_PHY_CR1_<BLOCK>__<FIELD>__SHIFT`: least-significant bit index for `<FIELD>` within the named register group.
- Register group comments of the form `//C20_PHY_CR1_...` delimit related bitfields but do not create C symbols.

No `__MASK` macros appear inside this line range. Consumers need matching mask definitions from other parts of this header or related generated files to safely compose or decode register values.

Major macro families visible in this chunk:

- `C20_PHY_CR1_LANE2_DIG_ANA_XF_RX_*`: lane 2 analog RX transfer fields for power override, signal detect calibration, VCO override, calibration DAC controls, AFE override inputs, scope/slicer/IQ controls, loopback, sample selection, termination, status, AFE status input, and RX analog CREG fields.
- `C20_PHY_CR1_LANE3_DIG_ASIC_*`: lane 3 ASIC-facing lane, TX, and RX input/output/override fields. These define override value/enable pairs for reset, invert, request, low-power detect, pstate, rate, width, equalization, signal detect, VCO, adaptation, termination, and lane mode.
- `C20_PHY_CR1_LANE3_DIG_TX_*`: lane 3 TX power-state, power-up timing, DCC, statistic, clock-align, LBERT, FIFO, and analog transfer fields. The analog TX transfer region includes TX output override fields, termination code controls, DCC calibration/control/data, EQ override/status fields, status in/out, and TX analog CREG fields.
- `C20_PHY_CR1_LANE3_DIG_RX_*`: lane 3 RX power-state and timing fields, VCO calibration controls/status, LBERT, CDR controls/status, DPLL frequency bounds, adaptation controls/status, DCC offsets, fast flags, statistic counters/match controls, IQC controls, and analog RX transfer fields.
- `C20_PHY_CR1_RAWLANE0_DIG_TX_*`: raw lane 0 TX PCS and firmware transfer fields, TX IRQ mask/enable/status/clear fields, TX control FSM/clock/term/power-done controls, MPLL restart calibration controls, and TX PMA transfer fields.
- `C20_PHY_CR1_RAWLANE0_DIG_RX_*`: raw lane 0 RX PCS and firmware transfer fields, RX IRQ mask/enable/status/clear fields, term/adaptation controls, PPM drift, and CDR detector status.

Representative field categories include:

- Override pairs: `*_OVRD_VAL` or function-specific value fields paired with `*_OVRD_EN`.
- Power-state programming: `P0`, `P0S`, `P1`, and `P2` TX/RX state fields controlling analog enable, clock enable, DFE, CDR, VCO reset/calibration, termination, and digital clocks.
- Calibration and adaptation: VCO calibration, DCC offset/calibration, slicer offsets, DFE tap status, adaptation mode/enable/reset/status, IQ calibration, and CDR/DPLL controls.
- Interrupt handling: IRQ mask, enable flags, latched status fields, and matching clear fields for TX and RX request/rate/reset/adaptation/margin/termination events.
- Status and counters: power state machine status, CDR status, VCO status, EQ/adaptation figures of merit, statistic match/count/sample controls, and firmware handshake outputs.

## Control Flow

There is no runtime control flow in this chunk. The only sequencing is the generated declaration order:

1. Finish a lane 2 analog RX transfer section that began before this chunk.
2. Define lane 3 CR1 blocks in a hardware-oriented order: ASIC lane/TX, TX power/stat/analog, ASIC RX, RX power/calibration/CDR/adaptation/stat/analog.
3. Transition into raw lane 0 CR1 TX/RX PCS and firmware-facing blocks, then IRQ/control fields.

Behavioral control flow is external: driver code selects a register address, uses these `__SHIFT` constants to pack or unpack bitfields, and writes or reads hardware through AMDGPU register helpers. This header itself has no branching, validation, or ordering guarantees beyond macro availability.

## State And Hardware Semantics

The state modeled by these macros is hardware register state, not C program state.

Lane 2 state visible at the start of the chunk is analog RX state: RX power override bits for CDR/deserializer/bleeder enable, signal detect calibration, VCO configuration/frequency tuning, RX calibration/DAC/rtrim controls, AFE tuning, slicer/scope/IQ controls, loopback and sample-selection controls, termination codes, status outputs, and analog CREG fields.

Lane 3 state is the dominant section. It includes:

- ASIC interface state for lane mode, serial and parallel loopback, TX/RX request/ack/reset/pstate/rate/width/LPD handshakes, signal detect, VCO, adaptation, equalization, and termination.
- TX state for P-state programming, power-up timing, TX DCC calibration, statistical capture, clock alignment, LBERT pattern/control, FIFO behavior, analog TX overrides, termination code strobes, EQ settings, and TX analog CREG trim/configuration.
- RX state for P-state programming, VCO calibration and status, LBERT error reporting, CDR and DPLL controls, adaptation configuration and status, DFE/slicer/DCC offsets, statistic/match counters, IQC controls, analog RX overrides, termination, status outputs, and RX analog CREG trim/configuration.

Raw lane 0 state at the end of the chunk represents a lower-level PCS/firmware interface:

- TX PCS overrides and inputs for reset, pstate, rate, width, request, low-power detect, data enable, loopback, termination, detect-RX request, MPLLB select, beacon, and lane mode.
- TX firmware handshake state for reset/req/ack, pstate/rate/width/LPD overrides, equalization direction fields, lane number, and power-up done.
- TX IRQ state for reset/rate/request, RX-to-TX parallel loopback enable/disable, RTUNE, TX termination control, and lane transceiver mode.
- TX PMA transfer state for lane and supervisor override/input/output signals and RTUNE controls.
- RX PCS/firmware/IRQ/control state for reset, request, pstate, rate, width, DFE bypass, adaptation request, delta IQ, ack, RX valid override, adaptation FOM/ack, TX pre/main/post direction, clock controls, margin IRQs, term code, adaptation mode/selection, PPM drift, and CDR detector status.

Most fields use 16-bit register positions, with many `RESERVED_15_*` fields marking unused upper portions. Multi-bit fields are implied by successive shift starts and by the companion masks outside this slice.

## Dependencies

The macros depend on generated hardware naming contracts rather than local C symbols:

- Companion register offset/address definitions are required to know which MMIO or indirect register each group names.
- Companion `__MASK` macros are required for safe field isolation; this chunk exposes only shift positions.
- AMDGPU register helper macros or functions elsewhere likely depend on the exact `REGISTER__FIELD__SHIFT` spelling to build `REG_SET`, `REG_GET`, or generated table entries.
- The lane-numbered blocks depend on structural duplication across lanes. Lane 3 names in this chunk likely align with lane 0, lane 1, and lane 2 definitions elsewhere, but the C preprocessor does not enforce cross-lane equivalence.
- IRQ status and clear fields depend on hardware semantics outside this header: writing a clear field, enabling a mask, or acknowledging firmware handshakes must follow the register programming sequence defined by the PHY firmware/hardware contract.

## Risks

- Boundary truncation at the start: the chunk begins inside `C20_PHY_CR1_LANE2_DIG_ANA_XF_RX_PWR_OVRD_OUT_0`; earlier fields and the register comment are outside this range.
- Boundary continuation at the end: `C20_PHY_CR1_RAWLANE0_DIG_RX_CTL_CDR_DET_STATUS` is complete, but the next raw lane 0 RX control groups continue after line 125899.
- This range contains only shift constants. Using a shift without the correct matching mask can leak bits into reserved or neighboring fields.
- Many override registers pair value bits with enable bits. Enabling an override with stale value bits, or setting a value without its enable, can silently produce unexpected PHY behavior.
- Reserved fields are exposed as named shifts. Driver code should preserve or write reserved bits only according to the generated mask and hardware sequence.
- Lane 3, lane 2, and raw lane 0 names are visually similar. Copying a field macro across lane/register families can compile but target the wrong hardware bit position or address.
- Some generated names appear typo-preserving or hardware-specific, such as `RX_P0_ANA_DESER_EN` versus `RX_ANA_DESERIAL_EN`, and `P0`-looking fields inside `RX_PSTATE_P2`. Consumers should not normalize these spellings without checking the generated source.
- IRQ status/clear fields are adjacent and similarly named. Confusing status with clear or mask/enable fields can drop interrupts or leave stale interrupt state.

## Unresolved Cross-Chunk References

- Previous chunk should contain the start of `C20_PHY_CR1_LANE2_DIG_ANA_XF_RX_PWR_OVRD_OUT_0`, including the group comment and shifts for `RX_ANA_AFE_EN`, VREG, clock, and other lower bits.
- Previous chunks likely contain earlier lane 2 digital ASIC/TX/RX and analog TX/RX definitions needed to compare lane 2 against the lane 3 block here.
- Next chunk should continue raw lane 0 RX control groups after `C20_PHY_CR1_RAWLANE0_DIG_RX_CTL_CDR_DET_STATUS`, beginning with subsequent `RAWLANE0_DIG_RX_CTL_*` fields.
- Other generated headers or later/earlier chunks are needed for the companion `__MASK` definitions and for the register offset/address macros that make these shift constants usable.
- Cross-lane consistency for lane 3 versus lane 0/1/2 cannot be fully established from this slice alone.


### chunk_69ace32a2d03_0052 lines 125900-128564

# Chunk Research: chunk_69ace32a2d03_0052

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 125900-128564

## Scope

This chunk is generated DPCS 4.2.3 register metadata. It contains preprocessor `#define` constants for bitfield shift positions, not executable C code. Within the requested range there are 2012 `__SHIFT` definitions across about 653 register-field groups, all under the C20 PHY CR1 rawlane digital register namespace.

The range begins in the middle of the rawlane0 RX control block and ends in the middle of rawlane3 RX firmware crossbar input register definitions. No `__MASK` constants are present in this slice; consumers must pair these shift values with matching masks from other portions of the same generated header or related generated register macros.

## APIs And Exposed Contract

The public interface of this chunk is a large set of C preprocessor constants named in the form:

`C20_PHY_CR1_RAWLANE<n>_<block>_<register>__<field>__SHIFT`

The definitions provide numeric bit offsets for use by AMD display/DPCS register helper code when packing, unpacking, or testing register fields. The chunk covers these main register families:

- `C20_PHY_CR1_RAWLANE0_DIG_RX_CTL_*`, `DIG_RX_PMA_XF_*`, and `DIG_FSM_*` tail definitions for lane 0. These include RX adaptation, margining, RX IRQ enables, PMA request/reset/ack overrides, FSM jump/breakpoint/status/debug registers, firmware scratch/debug registers, fast-mode bits, and skip-calibration toggles.
- Full `C20_PHY_CR1_RAWLANE1_DIG_TX_*`, `DIG_RX_*`, and `DIG_FSM_*` definitions for lane 1. This is the most complete lane in the chunk and includes PCS/FW/PMA crossbar fields, TX and RX IRQ control fields, TX/RX control/status fields, and lane FSM controls.
- Full `C20_PHY_CR1_RAWLANE2_DIG_TX_*`, `DIG_RX_*`, and `DIG_FSM_*` definitions for lane 2, mirroring the lane 1 layout with lane-number-specific macro names.
- Initial `C20_PHY_CR1_RAWLANE3_DIG_TX_*` and `DIG_RX_*` definitions for lane 3. The chunk covers lane 3 TX PCS/FW/IRQ/CTL/PMA groups and RX PCS groups through the start of `DIG_RX_FW_XF_IN_0`.

Representative field categories include:

- Link/lane control: `PSTATE`, `LPD`, `DATA_EN`, `INVERT`, `RATE`, `WIDTH`, `LANE_LINK_NUM`, `CNTX_SEL`, `MPLL_EN`, `MPLLA/MPLLB` state and selection fields.
- Loopback and training: `RX2TX_PAR_LB_EN`, `TX2RX_SER_LB_EN`, `DETRX_REQ`, `DETRX_RESULT`, deskew controls, recalibration force/skip controls, and CTLE/DFE/VGA/equalization settings.
- IRQ control: TX and RX IRQ masks, enables, status bits, and clear bits for reset, request, rate, pstate, adaptation, margining, term control, rtune, and lane mode events.
- RX adaptation and margining: adaptation mode/select/FOM/reference error fields, IQ/phase adjust fields, margin IQ/VDAC fields, margin status/error fields, and CDR/PPM status fields.
- FSM and firmware control: jump override, command start, breakpoint, memory address/status monitors, config stage, scratch/debug registers, CR lock, fast-path control, calibration skip bits, and calibration status.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is generated hardware-register ordering. Runtime behavior emerges when driver code includes this header and uses the constants in register read/modify/write helpers.

The implicit control sequence represented by the register families is:

1. Software or firmware selects rawlane-specific TX/RX/PCS/FW/PMA registers through matching offset macros.
2. Code writes or reads fields using these `__SHIFT` constants, usually with a matching mask macro.
3. Hardware state machines, PHY firmware, PCS/PMA crossbar handshakes, and IRQ logic interpret the resulting bit positions.

The FSM register groups expose control-flow hooks into hardware microsequencers, such as `FSM_JMP_ADDR`, `FSM_JMP_EN`, `FSM_CMD_START`, `FSM_OVRD_EN`, breakpoint enables, status bits, and many `FAST_*` or `SKIP_*` controls. These are hardware-side state-machine controls rather than C branches.

## State

The chunk defines symbolic access to hardware state but does not store state itself. The state represented by the fields includes:

- Per-lane TX state: PCS/FW/PMA request/reset/ack handshake state, power state, low-power detect, data enable, invert, beacon, MPLL enable/state, deskew, receiver-detect, loopback, rate/width/context configuration, term codes, and TX calibration status.
- Per-lane RX state: PCS/FW/PMA request/reset/ack handshake state, pstate/lpd/data/invert/CDR/adaptation/margin controls, RX context equalizer configuration, CDR/VCO/ref-load settings, signal-detect thresholds, term/DCC/bypass controls, IQ/phase/margin measurements, and RX calibration status.
- Per-lane IRQ state: masks, enable flags, latched event bits, and clear strobes for TX/RX rate/reset/request/pstate/adaptation/margining/term events.
- Per-lane FSM state: current state, command-ready, ALU flags, wait-counter state, register/memory lock bits, firmware config-stage bits, scratch/debug values, and skip/fast calibration mode bits.

Most registers appear to be 16-bit field maps, with many definitions reserving unused upper bit ranges through `RESERVED_15_*` fields.

## Dependencies

The direct include site found for this generated DPCS 4.2.3 shift/mask header is `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c`, which includes `dpcs/dpcs_4_2_3_sh_mask.h` alongside the matching DPCS offset header. The constants in this chunk depend on the offset header and AMD display register helper infrastructure to form actual MMIO accesses.

Visible generated peers and dependencies include:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h`, which should provide the register offsets corresponding to the register names used here.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`, which contains matching-looking C20 PHY CR1 rawlane field definitions for comparison; it is not a substitute for this DPCS 4.2.3 contract.
- Other chunks of this same header, which provide adjacent rawlane0/rawlane3 definitions and likely the remaining masks or fields not present in this exact slice.

No direct non-generated users of the sampled macro names were found outside generated headers and the broad include site. They may be consumed indirectly through register-list macros and generated register table initialization rather than by spelling each field macro directly in C code.

## Risks

- Field shifts are a hardware ABI. Any incorrect value silently targets the wrong hardware bit and can break link bring-up, power sequencing, calibration, interrupt handling, or margining.
- Lane 1 and lane 2 definitions are highly repetitive. Copy/paste or generator drift could produce lane-specific mismatches that are hard to notice in review because the names differ only by `RAWLANE<n>`.
- The chunk contains only `__SHIFT` definitions. Code that uses these values without the correct matching mask can corrupt reserved bits or adjacent fields.
- Many control fields override hardware or firmware behavior, including reset/request handshakes, PMA/PCS/FW crossbar inputs, FSM jumps, breakpoint controls, calibration skips, and fast-mode controls. Misuse can leave a lane in a stuck, uncalibrated, or falsely acknowledged state.
- Reserved fields are explicitly named. Treating reserved bit ranges as normal writable fields risks undefined hardware behavior.
- The range begins and ends mid-lane/mid-register-family. Automated consumers or reviewers must merge this with neighboring chunks before making file-level conclusions.

## Unresolved Cross-Chunk References

- Lines before 125900 contain the earlier rawlane0 TX/RX and RX control context that leads into the rawlane0 tail seen here.
- Lines after 128564 continue `C20_PHY_CR1_RAWLANE3_DIG_RX_FW_XF_IN_0`; this chunk ends after `RESET`, `REQ`, and `DELTA_IQ` shift definitions, before the full register group is visible.
- Remaining rawlane3 RX firmware, RX IRQ, RX control, RX PMA, and FSM definitions are outside this range.
- Matching `__MASK` definitions for the shift constants in this slice are not visible here and must be resolved from other generated sections before validating complete bitfield access.
- Exact higher-level call paths are unresolved because this generated header is included broadly by the DCN 3.1.6 resource path; individual field usage may be mediated through register-list macros rather than direct textual references to each field.


### chunk_bda051c29425_0053 lines 128565-131296

# Chunk Research: chunk_bda051c29425_0053

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 128565-131296

## Scope

This chunk is a generated AMD DCN/DPCS register field header section. It does not define executable C code; it defines preprocessor constants for bit shift positions in DPCS 4.2.3 PHY control/status registers. The macro naming pattern is `REGISTER__FIELD__SHIFT`, where the value is the bit index used by register helper code to compose, extract, or update MMIO/indirect-register fields.

The range starts in the middle of `C20_PHY_CR1_RAWLANE3_DIG_RX_FW_XF_IN_0`, carrying only its trailing `RESERVED_15_6` shift. It then covers the rest of the `RAWLANE3` RX/FSM shift definitions and proceeds through repeated always-on lane groups `RAWLANEAON0`, `RAWLANEAON1`, and the beginning of `RAWLANEAON2`. The range ends inside `C20_PHY_CR1_RAWLANEAON2_DIG_RX_ADPT_ATT_BANK_0`.

## APIs

The visible API surface is a large set of `#define` constants consumed by AMD display register access macros and resource tables. Major register groups in this chunk are:

- `C20_PHY_CR1_RAWLANE3_DIG_RX_FW_XF_*`: firmware/RX cross-interface override, acknowledge, figure-of-merit, TX pre/main/post direction, clock enable/reset, and output acknowledge fields.
- `C20_PHY_CR1_RAWLANE3_DIG_RX_IRQ_CTL_*`: RX interrupt mask, enable, status, and clear shifts for request, rate, pstate, adapt request/disable, reset, termination control, and margining events.
- `C20_PHY_CR1_RAWLANE3_DIG_RX_CTL_*`: RX termination code, adaptation mode/selection/status, PPM drift, CDR detector status, PMA miscellaneous control, margining deltas/status/error, FSM interrupt enables, IQ phase adjustment, and PMA handshaking fields.
- `C20_PHY_CR1_RAWLANE3_DIG_FSM_*`: PHY firmware state-machine override/jump controls, breakpoints, memory/status monitors, firmware scratch/debug registers, fast-mode flags, calibration-skip knobs, and RX calibration status.
- `C20_PHY_CR1_RAWLANEAON0_DIG_TX_*` and `C20_PHY_CR1_RAWLANEAON1_DIG_TX_*`: always-on lane TX firmware state, SRAM recording controls, startup/continuous algorithm controls, fast flags, HP protection and transceiver-mode overrides, TX disable, DCC range/code banks for MPLLA/MPLLB, calibration done banks, and recalibration bank selectors.
- `C20_PHY_CR1_RAWLANEAON0_DIG_RX_*`, `RAWLANEAON1_DIG_RX_*`, and the beginning of `RAWLANEAON2_DIG_RX_*`: RX startup/continuous calibration skip controls, startup adaptation skip controls, fast flags, VGEN/sigdet/AFE/reference/DFE offsets, AFE CTLE/VGA/buffer offsets, RX DCC/IQ calibration banks, calibration done/status selectors, IQ control, and initial adaptation result fields.

Fields are mostly 16-bit register slices. Common field starts are `0x0`, `0x1`, `0x2`, `0x4`, `0x5`, `0x7`, `0x8`, `0x9`, `0xa`, `0xd`, `0xe`, and `0xf`, matching low/high halves, packed bit flags, or reserved upper ranges. This chunk contains shift definitions only; corresponding masks and register offsets are outside the visible range or in sibling generated headers.

## Control Flow

There is no local runtime control flow. The effective control flow is produced at compile time by C preprocessor substitution in code that includes this header. Driver code selects a register, combines an offset from `dpcs_4_2_3_offset.h` with a shift/mask pair from this header, and then uses AMD display register helper macros to read, update, or poll the hardware field.

The order of definitions is still meaningful for maintainability and generation consistency: fields are grouped by register comment headers, then by lane block (`RAWLANE3`, `RAWLANEAON0`, `RAWLANEAON1`, `RAWLANEAON2`). The repeated `RAWLANEAON*` sections mirror each other so lane-specific code can use predictable macro names.

## State

The state represented here is hardware state, not C storage:

- RX firmware handshake and override state, including acknowledge, valid, request/reset, clock enable, and adaptation figure-of-merit fields.
- RX interrupt state and control state, including mask/enable/status/clear bits for link rate, pstate, adaptation, reset, termination, and margining flows.
- RX calibration/adaptation state, including termination code, adaptation mode, IQ/phase adjustment, PPM drift, CDR state, DFE/AFE/VGA/CTLE offsets, DCC code banks, IQ calibration banks, and adaptation done/result values.
- PHY firmware state-machine state, including override/jump controls, breakpoints, scratch/debug registers, fast-path flags, and skip bits for startup, rate, and continuous calibration steps.
- TX calibration state for always-on lane blocks, including MPLLA/MPLLB DCC banks, full/half-rate calibration done flags, TX DCC code fields, and TX disable/override controls.

Reserved field macros are part of the generated contract. They indicate unused or reserved bit ranges and also document where consumers must avoid writing arbitrary values unless a hardware sequence explicitly requires it.

## Dependencies

Visible and inferred dependencies include:

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c`, which includes `dpcs/dpcs_4_2_3_offset.h` and this `dpcs_4_2_3_sh_mask.h` header for DCN 3.1.6 resource/register definitions.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h`, which provides the register addresses matching these shift macros.
- AMD display register helper macros and structures that conventionally pair `*_SHIFT` and `*_MASK` constants for field encode/decode operations.
- Hardware register specifications for the DPCS 4.2.3 C20 PHY CR1 lane blocks. The chunk is generated from those specs and should stay synchronized with the offset header and any corresponding mask definitions.
- Similar generated headers, such as `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`, which contain matching or closely related `C20_PHY_CR1_RAWLANEAON*` field names and can provide cross-generation comparison points.

## Risks

- A wrong shift value silently corrupts hardware programming. For packed fields such as DCC CM/DIFF code halves, calibration done flags, or startup skip bits, a one-bit error can update the wrong control bit while appearing syntactically valid.
- These macros are generated and highly repetitive. Manual edits can desynchronize `*_SHIFT` values from the matching `*_MASK` values or from offsets in `dpcs_4_2_3_offset.h`.
- The chunk includes many `RESERVED_*` fields. Treating reserved ranges as writable control fields can violate hardware programming requirements and cause unpredictable PHY behavior.
- The chunk crosses repeated lane instances. Copy/paste changes between `RAWLANEAON0`, `RAWLANEAON1`, and `RAWLANEAON2` can accidentally mix lane prefixes, causing code for one lane to address fields in another lane's register namespace.
- The visible range starts and ends mid-register-family. Any analysis or regeneration that treats this chunk as self-contained may miss the preceding field for `RAWLANE3_DIG_RX_FW_XF_IN_0` and following adaptation-bank fields for `RAWLANEAON2`.
- Because the file is a header consumed through broad AMD display include paths, macro-name changes are API breaks even though no function signature changes.

## Unresolved Cross-Chunk References

- The beginning of `C20_PHY_CR1_RAWLANE3_DIG_RX_FW_XF_IN_0` is before line 128565; only `RESERVED_15_6__SHIFT` is visible here.
- The `RAWLANEAON2` RX adaptation result block continues after line 131296 with VGA, CTLE, DFE tap, IQ, reference-error, and adaptation-done fields.
- Corresponding `*_MASK` constants for this line range are not visible in this chunk. They must be checked elsewhere in this header or generated sibling headers before editing or using the shifts directly.
- Register offset definitions for every visible `C20_PHY_CR1_*` register are outside this file in `dpcs_4_2_3_offset.h`.
- The actual call sites that read, write, or poll these fields are outside the chunk. This report identifies the hardware-field API but does not prove which fields are actively used by DCN 3.1.6 code.


### chunk_1d88f8b01bd3_0054 lines 131297-133927

# Chunk Research: chunk_1d88f8b01bd3_0054

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 131297-133927

## Scope

This chunk is a generated-style section of the AMD DPCS 4.2.3 shift/mask header. It defines C preprocessor `__SHIFT` constants for C20 PHY CR1 lane-related registers. The range is data-only: there are no functions, structs, enums, inline helpers, executable statements, masks, or address offsets here.

The visible content contains 583 register comment blocks and 2,048 `#define` lines, all of them shift definitions. The macros use the pattern `<REGISTER>__<FIELD>__SHIFT` and assign hexadecimal bit positions within 16-bit-looking register fields, including many `RESERVED_*` field boundaries.

## APIs And Data Defined

- Public API surface is a large set of preprocessor constants consumed by register access macros and generated register tables.
- The first visible register block is `C20_PHY_CR1_RAWLANEAON2_DIG_RX_ADPT_VGA_BANK_0`; the range starts after the beginning of the wider RAWLANEAON2 RX adaptation-bank sequence.
- The last visible register block is `C20_PHY_CR1_LANEX_DIG_ANA_XF_RX_ANA_CREG02`, but only three fields are visible in this chunk: `RX_ANA_MEAS_ATB_RX_9_6`, `RX_ANA_MEAS_ATB_SUM_O`, and `RX_ANA_MEAS_ATB_SUM_E`.
- Major visible prefixes are:
  - `C20_PHY_CR1_RAWLANEAON2_DIG_RX`: 84 register blocks covering RX adaptation status, DFE offsets, TX-equalization feedback thresholds, generic adaptation controls, CDR detection, overrides, and RX in/out status.
  - `C20_PHY_CR1_RAWLANEAON3_DIG_TX`: 61 register blocks covering TX firmware states, SRAM recovery, startup/continuous algorithm controls, high-power protection overrides, lane mode, MPLLA/MPLLB DCC calibration banks, calibration done status, DCC code outputs, and TX inputs.
  - `C20_PHY_CR1_RAWLANEAON3_DIG_RX`: 180 register blocks covering RX calibration/adaptation algorithm controls, VDAC/IDAC offsets, DCC/IQ calibration banks 0-3, adaptation banks 0-1, CDR control, overrides, and RX in/out status.
  - `C20_PHY_CR1_LANEX_DIG_ASIC`: 45 register blocks bridging ASIC-visible lane/TX/RX override inputs and outputs, including EQ, CDR/VCO, signal-detect, and miscellaneous override controls.
  - `C20_PHY_CR1_LANEX_DIG_TX`: 31 register blocks covering TX power-state controls, power-up timing, DCC status, statistics, clock alignment, LBERT, and FIFO control.
  - `C20_PHY_CR1_LANEX_DIG_ANA_XF_TX`: 35 register blocks for TX analog transfer controls, term-code overrides, DCC calibration controls, equalization status/overrides, analog status, and TX analog CREG fields.
  - `C20_PHY_CR1_LANEX_DIG_RX`: 106 register blocks for RX power-state controls, VCO calibration, LBERT, CDR, DPLL frequency bounds, adaptation controller configuration/status, DFE/slicer/DCC offsets, SSM state, statistics, and IQC controls.
  - `C20_PHY_CR1_LANEX_DIG_ANA_XF_RX`: 41 register blocks for RX analog transfer controls, power and VCO overrides, signal-detect calibration, RX calibration DAC controls, AFE overrides, scope/slicer/IQ controls, loopback, term-code overrides, status, and RX analog CREG fields.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time behavior is macro expansion.

The typical consuming flow is:

1. A driver source includes this generated shift/mask header together with DPCS offset/base headers.
2. Register-table macros paste a register name and field name into `<REGISTER>__<FIELD>__SHIFT`.
3. Read/modify/write helpers use the shift value, usually with a matching mask macro from another part of the same header, to pack or extract a field value.
4. Hardware programming paths then read or write the corresponding PHY register through AMDGPU/DRM register-access helpers.

These definitions therefore influence control flow indirectly. An incorrect shift can make later code enable the wrong override bit, poll the wrong status bit, or encode calibration values into the wrong bit slice.

## State And Data Effects

- The chunk has no mutable state and performs no MMIO access itself.
- Its constants describe bit positions for hardware state controlled elsewhere.
- Visible state domains include RX adaptation results, DFE tap and slicer offsets, IQ calibration, CDR/DPLL/VCO controls, TX/RX power states, lane mode overrides, ASIC override paths, MPLL and DCC calibration banks, LBERT test controls, statistic counters, analog transfer controls, term-code controls, loopback, signal detect, and analog calibration/status registers.
- Many registers expose paired value and override-enable fields, for example `*_OVRD_VAL` with `*_OVRD_EN`, or a control value with a self-clear-disable bit. Consumers must program these in the expected sequence; the chunk only supplies bit positions.
- Banked state is prominent. The range includes adaptation banks 0-1, DCC/IQ calibration banks 0-3, MPLLA/MPLLB DCC banks 0-3, and repeated RX/TX per-lane register shapes.

## Dependencies

- This file depends on the generated DPCS register naming contract for ASIC DPCS 4.2.3. The macro names are the API; token-pasting consumers require exact spelling and suffix order.
- Matching mask macros are outside this specific line range, likely elsewhere in `dpcs_4_2_3_sh_mask.h` using the same `<REGISTER>__<FIELD>_MASK` naming pattern.
- Register offsets and base indices are not in this chunk. Consumers need the corresponding DPCS offset header and SoC base-address definitions to turn these fields into absolute MMIO accesses.
- Runtime users are AMD GPU DRM/display PHY bring-up, link training, calibration, diagnostics, and low-level register access paths that configure C20 PHY CR1 lane TX/RX behavior.
- The semantics of hardware fields such as DCC, CDR, IQC, SSM, VCO, LBERT, DFE, CTLE, VGA, and ATT are defined by the PHY hardware/register specification, not by this preprocessor-only chunk.

## Risks And Invariants

- Bit positions are hardware ABI data. Changing a numeric shift or macro name can silently corrupt PHY programming even when compilation still succeeds.
- `RESERVED_*` shifts are meaningful boundaries for field packing and diagnostics. Treating reserved fields as writable state may violate hardware requirements.
- Similar repeated blocks invite copy/paste mistakes. RAWLANEAON2 and RAWLANEAON3 blocks have closely matching RX adaptation sequences, and banks 0-3 often differ only in the bank suffix.
- Override-enable bits must not be confused with override values. Many fields place value bits at low positions and enable bits at higher positions in the same 16-bit register.
- Status and input/output naming is directional: `*_OVRD_IN`, `*_OVRD_OUT`, `*_ASIC_IN`, `*_ASIC_OUT`, `*_STAT_IN`, and `*_STAT_OUT` should not be treated as interchangeable even when field names look similar.
- The chunk is not a standalone header slice. It lacks include guards, surrounding mask definitions, offset definitions, and any code that explains legal programming order.
- Several calibration-related controls appear to be self-clearing or have self-clear-disable fields. Consumers must preserve those semantics when batching register writes.

## Unresolved Cross-Chunk References

- The line range begins within an ongoing generated register-map sequence. `RAWLANEAON2_DIG_RX_ADPT_VGA_BANK_0` is visible, while the likely preceding adaptation block for bank 0 is outside the chunk.
- The range ends inside `C20_PHY_CR1_LANEX_DIG_ANA_XF_RX_ANA_CREG02`; additional fields for that register may continue after line 133927.
- Matching `_MASK` constants for these `__SHIFT` definitions are not visible in this chunk, so field widths cannot be fully verified from the requested range alone.
- Register offset macros, base-address tables, and the C code that performs MMIO reads/writes are outside the chunk.
- The authoritative generator or hardware database for DPCS 4.2.3 is not visible here, so repeated fields, reserved ranges, and bank coverage must be treated as generated hardware contract rather than inferred source logic.


### chunk_17b5d7fe1c19_0055 lines 133928-136141

# Chunk Research: chunk_17b5d7fe1c19_0055

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 133928-136141

## Scope

This chunk is the final generated-header slice of `dpcs_4_2_3_sh_mask.h`. It contains only preprocessor field-shift constants for AMD DPCS/C20 PHY registers. There are no functions, structs, enums, storage objects, masks, or executable statements in this range.

The range contains 1,623 `#define` lines, all ending in `__SHIFT`, and 584 comment lines that label register groups and address blocks. It starts in the middle of `C20_PHY_CR1_LANEX_DIG_ANA_XF_RX_ANA_CREG02`, runs through raw lane TX/RX PCS/FW/PMA/FSM and always-on TX/RX calibration/adaptation register fields, then defines two `PIPE1_UPCSLANE_PIPE_LPC_PHY` address blocks for lane 0 and lane 1. The chunk ends at the file-level `#endif`.

## APIs And Data Defined

The exported API is a set of macro constants with the generated form:

- `C20_PHY_<block>_<register>__<field>__SHIFT`

Each macro gives the bit position of a field within a hardware register. Consumers combine these shift constants with matching register offsets and field masks from related generated headers when constructing register read/modify/write values.

Major macro families in this chunk:

- `C20_PHY_CR1_LANEX_DIG_ANA_XF_RX_ANA_*`: RX analog control-register field shifts for CREG02 tail through CREG11, plus reserved override registers. Fields include RX phase detector selection, signal detect, DFE/deserializer/loopback enables, loopback clock, ATB measurement/calibration controls, RX termination, VCO/VREG controls, shorting, fast start, VREF/regref overrides, squelch, PWM, slicer/scope ranges, and reserved fields.
- `C20_PHY_CR1_RAWLANEX_DIG_TX_PCS_XF_*`: TX PCS lane and PCS interface fields. These cover loopback enables, lane link number, reset/request handshakes, power state, low-power detect, data enable, inversion, clock ready, beacon/MPLL enable, master MPLL states, DETRX, deskew, recalibration force/skip, context selection, ACK/DETRX result, and TX context configuration such as rate, width, MPLLB select, VREG bypass, boost, DCC, term control, and unique ID.
- `C20_PHY_CR1_RAWLANEX_DIG_TX_FW_XF_*`, `TX_IRQ_CTL_*`, `TX_CTL_*`, and `TX_PMA_XF_*`: TX firmware and PMA interface shifts. These expose firmware reset/request/rate/MPLL handshakes, TX interrupt masks/enables/status/clear fields, controller FSM controls, clocks, off-channel continuation status, rate IRQ ACK, termination code, firmware power-up done, MPLL restart calibration controls, TX lane PMA override/input/output paths, RTUNE controls, and supervisor request fields.
- `C20_PHY_CR1_RAWLANEX_DIG_RX_PCS_XF_*`: RX PCS interface shifts. Fields cover reset/request, power state, data enable, polarity inversion, CDR SSC, adaptation request/in-progress, IQ and VDAC margining, margin error clear, recalibration force/skip/bank select, loopback selection, context selection, ACK, RX equalization context fields, CDR/VCO config, RX rate/width, signal-detect thresholds, term control, DCC bypass, clock bypass, continuous adaptation/off-channel continuation, and unique ID.
- `C20_PHY_CR1_RAWLANEX_DIG_RX_FW_XF_*`, `RX_IRQ_CTL_*`, `RX_CTL_*`, and `RX_PMA_XF_*`: RX firmware, interrupt, controller, and PMA shifts. These include firmware reset/request/rate/width/DFE/adaptation controls, adaptation ACK/FOM, TX pre/main/post direction hints, RX clock enables/resets, RX interrupt masks/enables/status/clear fields for reset/request/rate/pstate/adapt/margin events, termination/off-channel/adaptation status and mode, PPM drift, CDR detector status, PMA misc controls, phase adjust and IQ margin controls, margin status/error, FSM controls, rate IRQ ACK, IQ code read/write/update fields, and RX PMA ACK/rate/PLL-state signals.
- `C20_PHY_CR1_RAWLANEX_DIG_FSM_*`: firmware state-machine and debug shifts. This family covers FSM override/jump/control, breakpoints, address/status monitors, firmware stage and scratch registers, CR lock, debug registers, fast support flags, fast TX/RX startup/power/adaptation controls, many skip-calibration switches for TX/RX DCC, AFE, DFE, IQ, phase, VGEN, signal detect, margining, and RX calibration status.
- `C20_PHY_CR1_RAWLANEAONX_DIG_TX_*`: always-on TX firmware/calibration shifts. These cover TX firmware states, SRAM recording controls and counters, CCA loop/wait counters, startup/continuous algorithm controls, fast flags, HP protection and lane transceiver mode overrides, initial power-up done, MPLLA/MPLLB DCC control/full/half banks 0-3, per-bank and aggregate calibration done fields, DCC code readouts, calibration bank select, and raw TX input.
- `C20_PHY_CR1_RAWLANEAONX_DIG_RX_*`: always-on RX calibration/adaptation shifts. These define startup calibration/adaptation and continuous algorithm controls, fast flags, VGEN/signal-detect/AFE/RX reference offsets, DFE and VDAC offsets, CTLE/VGA/ATT IDAC offsets, VDAC range selection, RX DCC/IQ calibration banks 0-3, calibration done/bank select/code readouts, IQ control and limits, adaptation error/slicer mode, adaptation result banks for ATT/VGA/CTLE/DFE/IQ/reference error, adaptation done, TX EQ direction polarity and thresholds, generic `ADPT_CTL_0` through `ADPT_CTL_28`, IQ margin range, CDR detector/recovery controls, override/input/output fields, and RX PMA override outputs.
- `C20_PHY_LANE0_PIPE1_UPCSLANE_PIPE_LPC_PHY_*` and `C20_PHY_LANE1_PIPE1_UPCSLANE_PIPE_LPC_PHY_*`: two repeated LPC PHY message-bus address blocks. Each lane block defines RX margin controls, elastic-buffer and RX control fields, TX deemphasis/preset/FS/LF/margin/swing fields, HDP TX equivalents, common encode/decode bypass, C20 VDR indirect write/read address/data byte fields, custom SERDES/HDMI rate and width fields, LFPS control, debug address/value fields, TX EQ override fields for G1/G2/HDP, recalibration bank/force/skip controls, deskew controls, and recalibration/deskew override enables.

## Control Flow

There is no runtime control flow in this chunk. The only sequencing is generated declaration order:

1. Finish the already-open RX analog CREG02 group and define CREG03-CREG11/OVRD shift fields.
2. Define raw lane TX PCS, TX firmware, TX interrupts, TX controller, and TX PMA field shifts.
3. Define raw lane RX PCS, RX firmware, RX interrupts, RX controller, and RX PMA field shifts.
4. Define raw lane firmware FSM, debug, fast-path, and skip-calibration shifts.
5. Define always-on TX and RX firmware/calibration/adaptation shifts.
6. Define lane 0 and lane 1 `PIPE1_UPCSLANE_PIPE_LPC_PHY` message-bus field shifts.
7. Close the header guard with `#endif`.

Actual sequencing requirements, polling loops, delays, and lock ordering are not represented here; they live in the driver code and hardware programming model that consume these macros.

## State And Data Effects

This chunk has no direct state effects. It does not read or write registers, allocate memory, change driver state, or take locks.

The constants indirectly affect hardware state whenever included code shifts values into DPCS/C20 PHY registers. The affected hardware surfaces include RX analog enablement and measurement, TX/RX PCS-FW-PMA handshakes, lane loopback and link-numbering controls, MPLL and clock readiness state, TX/RX interrupt status/clear paths, equalization and adaptation controls, margining, CDR and DCC calibration, deskew, recalibration banking, VDR indirect access, and per-lane PIPE/LPC PHY controls.

Because these are `__SHIFT` values only, field width and bit-mask information must come from matching `__MASK` macros or helper metadata elsewhere. This chunk alone identifies bit start positions but not allowed values, reset values, access type, or write-one-to-clear behavior.

## Dependencies

Visible and inferred dependencies:

- This header depends on the C preprocessor. The macros become globally visible in every translation unit that includes the file.
- Consumers need the corresponding DPCS 4.2.3 register offset/address definitions to select the correct register before applying these field shifts.
- Consumers also need matching field masks. This specific file slice exposes no `__MASK` defines, so any read/modify/write helper must source masks from another generated location or derive them from separate metadata.
- The macro names encode ASIC-family and hardware-block contracts: `C20_PHY`, `CR1`, `RAWLANEX`, `RAWLANEAONX`, `LANE0/1`, `PIPE1`, `UPCSLANE`, `LPC_PHY`. Callers must use the constants with the matching hardware instance and address block.
- The repeated lane 0/lane 1 LPC PHY blocks depend on a shared register layout with instance-specific macro prefixes. Consumer code may select lane-specific names directly or through generated register tables.
- The correctness of this generated header depends on AMD's hardware register database. The local source does not prove that any shift value matches silicon documentation.

## Risks And Invariants

- Boundary risk: the chunk starts at line 133928 in the middle of `C20_PHY_CR1_LANEX_DIG_ANA_XF_RX_ANA_CREG02`. Earlier fields of CREG02, plus CREG00-CREG01, are outside this report.
- Boundary risk: this chunk ends at the file-level `#endif`; there are no following field definitions in this file, but the include guard opening and earlier file context are outside the requested range.
- Every visible definition is a shift macro. A tool that expects paired masks in the same header will fail or must resolve masks elsewhere.
- Register fields are densely packed into 16-bit-looking register layouts, with many shifts in the `0x0` through `0xf` range and reserved fields marking unused bit ranges. Off-by-one or wrong-width use in consumer code could overlap adjacent hardware controls.
- Many override fields follow a value plus `*_OVRD_EN` pattern. Setting an override value without the corresponding enable, or enabling an override with a stale value, can produce misleading driver behavior.
- Interrupt status and clear macro names are similar, especially in TX/RX IRQ control groups. Mixing status and clear register fields can drop interrupts or leave IRQs stuck.
- TX and RX PCS/FW/PMA groups share many names such as `RESET`, `REQ`, `ACK`, `PSTATE`, `LPD`, `RATE`, `WIDTH`, `MPLL`, and recalibration fields. Prefix accuracy is critical because a visually similar macro can target a different interface boundary.
- Lane 0 and lane 1 LPC PHY blocks are nearly identical. Generated-name mistakes or hand edits can silently program the wrong lane if instance prefixes are confused.
- Calibration and adaptation fields expose skip/fast/force controls for startup and continuous paths. Misuse can bypass required PHY calibration or mask real hardware readiness failures.
- Reserved-field shifts are exported like normal macros. Consumer code should not treat `RESERVED` fields as writable feature bits.

## Unresolved Cross-Chunk References

- `C20_PHY_CR1_LANEX_DIG_ANA_XF_RX_ANA_CREG02` begins before this chunk. The visible tail must be merged with earlier CREG02 fields to reconstruct the complete register layout.
- The file-level license, include guard opening, and all prior DPCS 4.2.3 register-field families are outside this range.
- Matching register offset/address macros for these shift constants are outside this chunk, likely in the companion DPCS 4.2.3 offset header.
- Matching mask definitions are not visible in this range and are not present as `__MASK` lines in the inspected file slice. Consumers need cross-file or generated metadata to determine field widths.
- Hardware behavior for CDR, DCC, adaptation, margining, interrupt clear semantics, VDR indirect access, and PIPE/LPC PHY sequencing is not encoded in this macro-only slice.
- Any per-file merged report should reconcile this final chunk with earlier chunks that define the same high-level `C20_PHY_CR1_*` and `C20_PHY_LANE*_PIPE1_*` register families.

