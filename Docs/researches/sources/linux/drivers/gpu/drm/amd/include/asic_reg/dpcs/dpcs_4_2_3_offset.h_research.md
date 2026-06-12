# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_f4fa6e61d9b5_0001: lines 1-2485
- chunk_34a59f415495_0002: lines 2486-4872
- chunk_dbd19c7f6310_0003: lines 4873-7259
- chunk_994e379b1d5e_0004: lines 7260-9646
- chunk_c5552db70fa7_0005: lines 9647-11969

## Synthesized Findings

### chunk_f4fa6e61d9b5_0001 lines 1-2485

# Chunk Research: chunk_f4fa6e61d9b5_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h`  
Line range: 1-2485

## Scope And Purpose

This chunk is the opening 1-2485 line segment of the AMD DPCS 4.2.3 register offset header. It is a generated-style C preprocessor interface, not executable C code. Its job is to publish numeric register offsets and register-space indices for the display DPCS/DCIO hardware blocks used by the AMD display driver.

The file starts with the AMD permissive license and include guard `_dpcs_4_2_3_OFFSET_HEADER` at lines 1-26. The rest of this chunk contains macro declarations only. Within this range there are 2,374 `#define` entries: 1,118 `reg...` offset macros, 559 `_BASE_IDX` companion macros, and 1,255 `ix...` indirect CR-index macros. All `_BASE_IDX` macros visible in this chunk have value `2`.

## Public API Surface

The API exposed by this chunk is entirely preprocessor symbols:

- `regDPCSSYS_CR[0-4]_DPCSSYS_CR_ADDR` and `regDPCSSYS_CR[0-4]_DPCSSYS_CR_DATA` define MMIO register offsets for the DPCS CR indirect address/data windows at lines 30-67. These correspond to per-instance bases `0x0`, `0x360`, `0x6c0`, `0xa20`, and `0xd80`.
- `regPWRSEQ0_*` and `regPWRSEQ1_*` expose panel power sequencing and backlight PWM registers at lines 70-135, including GPIO enable/control/mask/data, panel power-sequence control/state/delays/ref-dividers, PWM control/period/lock, and spare registers.
- `regRDPCSTX[0-4]_*` expose repeated RDPCS transmitter register windows at lines 138-575. Each instance includes transmitter control, clock control, interrupt control, PLL update data, CR address/data, SRAM control, scratch/spare, debug, `PHY_CNTL0` through `PHY_CNTL17`, fuse registers, RX load value, DPALT controls, and PLL update override registers.
- `regRDPCSPIPE0_RDPCSPIPE_PHY_CNTL6` and `regRDPCSPIPE1_RDPCSPIPE_PHY_CNTL6` are defined at lines 578-587. Lines 589-595 add explicit hack aliases for `regRDPCSPIPE2`, `regRDPCSPIPE3`, and `regRDPCSPIPE4`, reusing the pipe0/pipe1 offsets rather than defining distinct address blocks.
- `regDC_*`, `regDCIO_*`, `regUNIPHY*`, and GPIO/AUX/DDC/HPD symbols at lines 597-747 expose DCIO common and chip-level registers.
- `regDCIO_UNIPHY[1-4]_UNIPHY_MACRO_CNTL_RESERVED[0-57]` at lines 749-1226 expose repeated reserved UNIPHY macro-control slots for instances 1 through 4.
- `ixDPCSSYS_CR0_*` begins at line 1229 and continues through the chunk boundary. These are indirect CR register indices for CR0, not MMIO offsets. The chunk covers CR0 supervisor/common registers, lane0/lane1/lane2 complete raw-lane families, and most of rawlane3 up through `ixDPCSSYS_CR0_RAWLANE3_DIG_RX_CTL_RX_DATA_EN_OVRD_CTL` at line 2485.

The companion shift/mask definitions are not in this file. They are expected from the paired `dpcs_4_2_3_sh_mask.h`, which is included alongside this header by `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c`.

## Address-Block Layout

Visible address blocks in this chunk:

- `dpcssys_dpcssys_cr0_dispdec` through `dpcssys_dpcssys_cr4_dispdec`: five CR address/data MMIO windows, with base addresses stepping by `0x360`.
- `dpcssys_pwrseq0_dispdec_pwrseq_dispdec` and `dpcssys_pwrseq1_dispdec_pwrseq_dispdec`: two power-sequencer blocks, base `0x0` and `0x1b0`.
- `dpcssys_dpcs0_rdpcstx0_dispdec` through `dpcssys_dpcs0_rdpcstx4_dispdec`: five transmitter blocks, also following the `0x360` instance spacing.
- `dpcssys_dpcs0_rdpcspipe0_dispdec` and `dpcssys_dpcs0_rdpcspipe1_dispdec`: two pipe blocks for `RDPCSPIPE_PHY_CNTL6`, plus three bring-up hack aliases for pipe2/3/4.
- `dpcssys_dcio_dcio_dispdec` and `dpcssys_dcio_dcio_chip_dispdec`: common DCIO and GPIO/AUX/DDC/HPD register surfaces.
- `dpcssys_dcio_dcio_uniphy1_dispdec` through `dpcssys_dcio_dcio_uniphy4_dispdec`: four UNIPHY macro reserved ranges.
- `dpcssys_cr0_rdpcstxcrind`: CR0 indirect register index space beginning at `ixDPCSSYS_CR0_SUP_DIG_IDCODE_LO`.

There is notable address overlap by design. For example, `regDPCSSYS_CR0_DPCSSYS_CR_ADDR` and `regRDPCSTX0_RDPCS_TX_CR_ADDR` both resolve to `0x2934`; the former names the generic CR window while the latter names the same offset through the RDPCSTX0 address block. Similar aliases appear for instances 1-4.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time control is the include guard. The actual control flow is in consumers that choose these macros for MMIO or indirect CR accesses.

The implicit access pattern is:

1. Consumer code includes `dpcs_4_2_3_offset.h` and the paired `dpcs_4_2_3_sh_mask.h`.
2. For direct MMIO registers, code passes `reg...` offsets plus `_BASE_IDX` metadata into AMD display register accessor macros/tables.
3. For CR-indexed registers, code writes an `ixDPCSSYS_CR0_*` value through the CR address/data window, whose direct MMIO registers are defined by the `regDPCSSYS_CR0_*` or `regRDPCSTX0_RDPCS_TX_CR_*` symbols.

The direct include observed for this exact header is `dcn316_resource.c`, where it is included next to `dcn_3_1_6_offset.h`, `dcn_3_1_6_sh_mask.h`, and `dpcs_4_2_3_sh_mask.h`. That consumer also defines `DPCS_BASE__INST0_SEG*` values nearby, so these offsets depend on the driver register access layer combining offset macros with ASIC-specific segment/base metadata.

## State And Data Model

This chunk encodes hardware state addresses rather than software state. The relevant state categories are:

- Panel and backlight state: `PWRSEQ` panel sequencing control/state/delay/ref-divider registers and `BL_PWM` control/period/lock registers.
- Link/transmitter state: `RDPCSTX` control, clock, interrupt, PLL update, SRAM, debug, PHY control, fuse, DPALT, and PLL override registers for five instances.
- DCIO pin/link state: common DCIO clock/ref-clock, UNIPHY link/channel crossbar controls, generic GPIO, DDC GPIO, VGA DDC, GENLK, HPD, PWRSEQ GPIO, AUX controls, RX enable, pullup, and pad-power state registers.
- UNIPHY reserved state: reserved macro-control slots for UNIPHY1-4, which may be accessed by generated register tables even though the names do not describe fields.
- CR0 indirect PHY state: supervisor PLL/clock/rtune controls, lane ASIC override/status, TX power, RX status/adaptation, IRQ controls, PMA/PCS interfaces, TX/RX control, and debug/OCLA registers.

The `ixDPCSSYS_CR0_*` naming pattern carries an internal hierarchy in the macro name: CR instance (`CR0`), lane/rawlane (`LANE0`, `RAWLANE1`, etc.), functional area (`DIG_TX_PWRCTL`, `DIG_RX_STAT`, `DIG_IRQ_CTL`, `DIG_PMA_XF`, `DIG_PCS_XF`, `DIG_TX_CTL`, `DIG_RX_CTL`), and register semantic.

## Dependencies

This header depends only on the C preprocessor and has no included headers in this chunk. Functional use depends on:

- `dpcs_4_2_3_sh_mask.h` for field shift/mask definitions corresponding to these offsets.
- AMD display register access helpers that understand `reg...` symbols, `_BASE_IDX` values, and ASIC base/segment tables.
- DPCS base definitions supplied by the consumer, such as `DPCS_BASE__INST0_SEG*` near the include site in `dcn316_resource.c`.
- Sibling generated DPCS offset headers for other ASIC revisions (`dpcs_4_2_0_offset.h`, `dpcs_4_2_2_offset.h`, `dpcs_3_1_4_offset.h`, etc.), which expose similar names with revision-specific line placement and possible offset differences.

## Risks And Sharp Edges

- Generated macro names are the ABI between register spec generation and driver resource tables. Renaming or deleting a macro can break compile-time register list construction even if no direct `rg` hit exists for the individual symbol.
- `reg...` direct offsets and `ix...` indirect indices are different address spaces. Using an `ixDPCSSYS_CR0_*` value as a direct MMIO offset, or using a `reg...` offset as a CR index, would access the wrong hardware register.
- Address aliasing is intentional but easy to misread. The DPCSSYS CR address/data names and RDPCSTX CR address/data names share numeric offsets for each instance.
- The bring-up hack at lines 589-595 states that the driver should not need RDPCS registers and aliases pipe2/3/4 to pipe0/pipe1 offsets. Any code relying on those aliases may be hardware-revision-sensitive.
- All `_BASE_IDX` values in this chunk are `2`; consumers must still preserve the companion macros because the register accessor layer may depend on base index metadata even when the value looks uniform.
- Reserved UNIPHY macros expose contiguous numeric offsets with little semantic guidance. Misuse requires cross-checking the register spec or the paired mask header, because this offset header alone does not describe fields.

## Unresolved Cross-Chunk References

- The `dpcssys_cr0_rdpcstxcrind` address block is incomplete at this chunk boundary. Line 2485 stops inside the `RAWLANE3_DIG_RX_CTL` group; lines after this chunk continue with more rawlane3 RX/PCS registers and then additional CR index spaces.
- CR instances beyond `CR0` are not visible in this chunk except for their direct CR address/data windows. Later chunks likely define `ixDPCSSYS_CR1_*`, `ixDPCSSYS_CR2_*`, and related indirect spaces.
- The include guard is opened here but closes much later in the file, outside this chunk.
- Field-level meaning is unresolved in this chunk because shifts and masks live in `dpcs_4_2_3_sh_mask.h`, not in the offset header.
- Whole-file integration cannot be finalized from this chunk alone because later chunks may add additional direct blocks, indirect CR blocks, aliases, or revision-specific comments that affect the complete register surface.


### chunk_34a59f415495_0002 lines 2486-4872

# Chunk Research: chunk_34a59f415495_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h`
Line range: 2486-4872

## Scope

This chunk covers a generated AMD DPCS 4.2.3 register-offset header segment. It contains 2,383 preprocessor constants and no executable C functions, types, structs, macros with parameters, or conditional logic. The constants expose indirect DPCS register offsets under the `ixDPCSSYS_...` naming family for portions of `CR0` and `CR1`.

The slice starts in the tail of a `CR0_RAWLANE3` raw-lane block and ends in the middle of `CR1_RAWAONLANE2`. Only the `CR1` address-block comment is present inside this range (`dpcssys_cr1_rdpcstxcrind`, base address `0x0`); surrounding address-block context for the preceding `CR0` entries and following `CR1` entries is outside this chunk.

## API Surface

The API exported by this chunk is a large set of compile-time numeric constants used by AMD display driver code to address DPCS hardware registers through indirect register access helpers. The public surface is entirely the macro names and their literal offset values.

Major groups in this chunk:

| Lines | Prefix | Count | Offset span | Notes |
| --- | --- | ---: | --- | --- |
| 2486-2497 | `ixDPCSSYS_CR0_RAWLANE3_*` | 12 | `0x33a3`-`0x33c8` | Tail of the CR0 raw lane 3 PCS/RX-control block inherited from the previous chunk. |
| 2498-2579 | `ixDPCSSYS_CR0_RAWAONLANE0_*` | 82 | `0x4000`-`0x4051` | Complete always-on raw lane 0 block for RX adaptation, DFE, signal detect, DCC, firmware config, and TX DCC config. |
| 2580-2661 | `ixDPCSSYS_CR0_RAWAONLANE1_*` | 82 | `0x4100`-`0x4151` | Complete always-on raw lane 1 block with the same register layout as lane 0 plus `0x100` lane stride. |
| 2662-2743 | `ixDPCSSYS_CR0_RAWAONLANE2_*` | 82 | `0x4200`-`0x4251` | Complete always-on raw lane 2 block with the same AON layout. |
| 2744-2825 | `ixDPCSSYS_CR0_RAWAONLANE3_*` | 82 | `0x4300`-`0x4351` | Complete always-on raw lane 3 block with the same AON layout. |
| 2826-2907 | `ixDPCSSYS_CR0_RAWAONLANEX_*` | 82 | `0x7000`-`0x7051` | Broadcast or lane-indexed AON lane-X aliases for the same register set. |
| 2908-3046 | `ixDPCSSYS_CR0_SUPX_*` | 139 | `0x8000`-`0x8096` | CR0 supervisor-X/common PLL, prescaler, level, calibration, and analog override/status offsets. |
| 3047-3249 | `ixDPCSSYS_CR0_LANEX_*` | 203 | `0x9000`-`0x90ff` | CR0 lane-X digital/analog lane, TX, RX, CDR, PCS, power, DCC, and reserved offsets. |
| 3250-3374 | `ixDPCSSYS_CR0_RAWLANEX_*` | 125 | `0xe000`-`0xe0c8` | CR0 raw lane-X PCS, FSM, RX control, ATE, and override offsets. |
| 3379-3517 | `ixDPCSSYS_CR1_SUP_*` | 139 | `0x0000`-`0x0096` | Start of the CR1 indirect address block; mirrors the supervisor/common register layout without the CR0 `X` suffix. |
| 3518-3602 | `ixDPCSSYS_CR1_LANE0_*` | 85 | `0x1000`-`0x10ef` | CR1 lane 0 digital/TX analog offsets; shorter than lane 1/2 because the RX analog tail is absent here. |
| 3603-3805 | `ixDPCSSYS_CR1_LANE1_*` | 203 | `0x1100`-`0x11ff` | Full CR1 lane 1 digital, TX, RX, CDR, PCS, power, DCC, and analog offsets. |
| 3806-4008 | `ixDPCSSYS_CR1_LANE2_*` | 203 | `0x1200`-`0x12ff` | Full CR1 lane 2 block with the same register layout as lane 1 plus `0x100` lane stride. |
| 4009-4093 | `ixDPCSSYS_CR1_LANE3_*` | 85 | `0x1300`-`0x13ef` | CR1 lane 3 digital/TX analog offsets; shorter like lane 0. |
| 4094-4145 | `ixDPCSSYS_CR1_RAWCMN_*` | 52 | `0x2000`-`0x2040` | CR1 raw common PLL, common control, SRAM, firmware ID, AON tuning, power-gating, VREF, and reference range offsets. |
| 4146-4270 | `ixDPCSSYS_CR1_RAWLANE0_*` | 125 | `0x3000`-`0x30c8` | Complete CR1 raw lane 0 PCS/FSM/RX-control/ATE block. |
| 4271-4395 | `ixDPCSSYS_CR1_RAWLANE1_*` | 125 | `0x3100`-`0x31c8` | Complete CR1 raw lane 1 block. |
| 4396-4520 | `ixDPCSSYS_CR1_RAWLANE2_*` | 125 | `0x3200`-`0x32c8` | Complete CR1 raw lane 2 block. |
| 4521-4645 | `ixDPCSSYS_CR1_RAWLANE3_*` | 125 | `0x3300`-`0x33c8` | Complete CR1 raw lane 3 block. |
| 4646-4727 | `ixDPCSSYS_CR1_RAWAONLANE0_*` | 82 | `0x4000`-`0x4051` | Complete CR1 always-on raw lane 0 block. |
| 4728-4809 | `ixDPCSSYS_CR1_RAWAONLANE1_*` | 82 | `0x4100`-`0x4151` | Complete CR1 always-on raw lane 1 block. |
| 4810-4872 | `ixDPCSSYS_CR1_RAWAONLANE2_*` | 63 | `0x4200`-`0x423e` | Partial CR1 always-on raw lane 2 block; remaining entries continue after this chunk. |

## Control Flow

There is no runtime control flow in this chunk. Inclusion of this header makes the constants available to C compilation units after the file-level include guard has admitted the header.

The practical access flow is external: AMD display code includes this offset header, combines these `ixDPCSSYS_*` offsets with matching shift/mask definitions and register-access helpers, and performs indirect reads or writes through the DPCS CR address/data registers defined earlier in the full file. Within this chunk, the only ordering semantics are generated table order and repeated address strides.

## State and Layout Invariants

The chunk mutates no C state. Its important state is the hardware address map encoded in macro names and literal values.

Key layout invariants visible here:

- CR0 AON lane offsets use lane-local base ranges `0x4000`, `0x4100`, `0x4200`, and `0x4300`, with a lane-X alias range at `0x7000`.
- CR1 lane blocks use lane base ranges `0x1000`, `0x1100`, `0x1200`, and `0x1300`. Lanes 1 and 2 expose full `0x..ff` RX/TX analog coverage, while lanes 0 and 3 stop at TX analog reserved offsets ending at `0x..ef`.
- CR1 raw lane blocks use base ranges `0x3000` through `0x3300`, each ending at PCS/ATE offset `0x..c8`.
- CR1 AON lane blocks mirror the CR0 AON lane-local layout beginning at `0x4000`, `0x4100`, and partially `0x4200` in this chunk.
- Common and supervisor blocks provide PLL, prescaler, spread-spectrum, calibration, OCLA, firmware, and analog override/status offsets separate from per-lane blocks.

## Dependencies

- The file-level include guard, copyright/license header, and initial direct register definitions are outside this chunk but govern how this chunk is consumed.
- Consumers depend on AMD display register-access infrastructure in the DRM AMDGPU/DC codebase. In this tree, `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c` includes `dpcs/dpcs_4_2_3_offset.h`.
- These offsets are normally paired with the corresponding bitfield header `dpcs_4_2_3_sh_mask.h`, which defines masks and shifts for the registers named here.
- Neighboring generated versions (`dpcs_4_2_0_offset.h`, `dpcs_4_2_2_offset.h`, `dpcs_3_1_4_offset.h`, and related DPCS headers) provide comparable register maps for other ASIC revisions. Compatibility decisions are made by including the revision-specific header, not by logic in this chunk.
- The chunk relies on the C preprocessor. No compiler symbols, structs, or functions are declared here beyond object-like macros.

## Risks and Edge Cases

- Because this is a hardware register map, incorrect literal values or names can silently route driver reads/writes to the wrong DPCS register. The most important risk is generated-data drift from the ASIC specification rather than local C logic.
- The chunk begins and ends mid-block. A reviewer looking only at these lines cannot verify full block completeness for `CR0_RAWLANE3` or `CR1_RAWAONLANE2`.
- Repeated lane blocks are highly regular, so copy-generation errors can be hard to spot. The visible strides are mostly consistent, but the intentional shorter CR1 lane 0/3 blocks must not be normalized blindly to match lane 1/2.
- `RAWLANEX`, `SUPX`, and `LANEX` names likely represent lane-X or broadcast/indexed access patterns. Callers must use them only where the surrounding DPCS access path expects that alias range.
- These macros have no namespace isolation beyond their long names. Collisions are avoided by generated naming conventions and the file include guard.
- There is no type safety: all offsets are plain integer constants, so misuse with the wrong register block, ASIC revision, or shift/mask header is compile-time invisible.

## Unresolved Cross-Chunk References

- Lines before 2486 contain the start of the `CR0_RAWLANE3` block and the active CR0 address-block comment. This chunk only sees the final 12 offsets for that block.
- Lines after 4872 contain the remainder of `CR1_RAWAONLANE2`, likely followed by `CR1_RAWAONLANE3`, lane-X aliases, and later CR blocks. Completeness of the CR1 AON lane map cannot be confirmed from this chunk alone.
- Earlier file lines define direct `regDPCSSYS_CR*_DPCSSYS_CR_ADDR`, `regDPCSSYS_CR*_DPCSSYS_CR_DATA`, and `_BASE_IDX` constants used to perform the indirect accesses that these `ixDPCSSYS_*` offsets target.
- The corresponding `dpcs_4_2_3_sh_mask.h` bitfield definitions are not in this chunk, so bit-level semantics for each offset remain external.
- Actual call sites and access helper behavior are outside this generated header. This report identifies the compile-time API but cannot prove which offsets are actively used by runtime code.


### chunk_dbd19c7f6310_0003 lines 4873-7259

# Chunk Research: chunk_dbd19c7f6310_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h`
Line range: 4873-7259

## Scope

This chunk is a generated AMD DPCS 4.2.3 register offset header slice. It contains preprocessor constants only: no functions, structs, enums, storage, conditionals, or executable statements.

The range contains 2,383 `#define` entries. All visible symbols are indirect DPCS register offsets using the `ixDPCSSYS_*` naming convention. The chunk begins in the tail of the CR1 raw always-on lane 2 table and ends mid-way through the CR2 `SUPX` supervisor-extension table.

## API Surface

The exported API is macro-only. Each macro maps a generated symbolic register name to a hexadecimal indirect-register offset. Consumers include this header for the DPCS 4.2.3 ASIC register map and pair these offsets with field definitions from `dpcs_4_2_3_sh_mask.h`.

Visible macro groups:

- `ixDPCSSYS_CR1_RAWAONLANE2_*`: tail of raw always-on lane 2 digital calibration, TX DCC, MPLL, signal-detect, firmware, transceiver-mode, and RX/TX DCC configuration offsets.
- `ixDPCSSYS_CR1_RAWAONLANE3_*` and `ixDPCSSYS_CR1_RAWAONLANEX_*`: complete raw always-on lane 3 and generic lane-X tables for AFE/DFE calibration, RX adaptation, slicer controls, common calibration status, override/status, signal detect, firmware configuration, and DCC controls.
- `ixDPCSSYS_CR1_SUPX_*`: CR1 generic supervisor-extension offsets for ID code, reference clock and MPLLA/MPLLB overrides, spread-spectrum controls, ASIC input views, analog prescaler/RTUNE/bandgap/MPLL controls, MPLL power-control status, clock/reset timing, RTUNE state, TX calibration, and analog override/status outputs.
- `ixDPCSSYS_CR1_LANEX_*`: CR1 generic lane-X digital and analog lane offsets, including ASIC lane/TX/RX override inputs and outputs, TX power states and power-up timing, DCC DAC controls, TX clock alignment, LBERT, RX statistics, RX margining, TX analog controls, and RX analog controls.
- `ixDPCSSYS_CR1_RAWLANEX_*`: CR1 raw lane-X PCS/XF offsets for TX/RX override, PCS input/output, TX control words, RX adaptation requests/acks, training sequence status, PCS lane routing, PHY power state, and ATE override/status registers.
- `ixDPCSSYS_CR2_SUP_*`: start of the CR2 supervisor table under `dpcssys_cr2_rdpcstxcrind`, with the same supervisor pattern as CR1 `SUPX` but using the non-extended CR2 offsets beginning at `0x0000`.
- `ixDPCSSYS_CR2_LANE0_*` through `ixDPCSSYS_CR2_LANE3_*`: per-lane CR2 digital/analog lane offsets. Lane 1 and lane 2 expose full TX and RX analog tables in this chunk; lane 0 and lane 3 expose the shorter visible TX-side lane tables before the next lane/group begins.
- `ixDPCSSYS_CR2_RAWCMN_*`: CR2 raw common offsets for common control, MPLLA/MPLLB overrides, lane FSM extension, TX calibration code, SRAM init state, OCLA, supervisor analog override, PCS/FW IDs, AON common RTUNE values, SRAM block config, power-gating override, supervisor override, VREF stats, resistor override, reference range, and miscellaneous common config.
- `ixDPCSSYS_CR2_RAWLANE0_*` through `ixDPCSSYS_CR2_RAWLANE3_*`: CR2 raw per-lane PCS/XF offset tables.
- `ixDPCSSYS_CR2_RAWAONLANE0_*` through `ixDPCSSYS_CR2_RAWAONLANE3_*` and `ixDPCSSYS_CR2_RAWAONLANEX_*`: CR2 raw always-on per-lane and generic lane-X tables mirroring the AFE/DFE/RX-adaptation/DCC pattern.
- `ixDPCSSYS_CR2_SUPX_*`: beginning of CR2 supervisor-extension offsets, visible from `IDCODE_LO` through `BANDGAP_ASIC_IN`.

No duplicate macro names were visible within the requested line range.

## Register Groups And State

Lines 4873-4891 finish `CR1_RAWAONLANE2` at offsets `0x423f`-`0x4251`. This is a boundary tail: the earlier AFE, DFE, RX adaptation, and first DCC calibration entries for lane 2 are before the requested range.

Lines 4892-5055 define complete CR1 raw always-on lane 3 and generic lane-X blocks. The lane 3 table uses offsets `0x4300`-`0x4351`; the generic lane-X table uses `0x7000`-`0x7051`. The two blocks have the same register-name suffixes, allowing code or generated tables to address either a concrete lane or a parameterized lane alias.

Lines 5056-5522 define CR1 supervisor-extension, generic lane-X, and raw lane-X blocks. `CR1_SUPX` runs from `0x8000` through `0x8096`; `CR1_LANEX` runs from `0x9000` through `0x90ff`; `CR1_RAWLANEX` runs from `0xe000` through `0xe0c8`. These macros describe addressable hardware state for PLL control/status, analog calibration, lane override/status, TX/RX lane programming, PCS/XF control, and test/ATE surfaces.

Lines 5525-5526 introduce the visible address block comment `dpcssys_cr2_rdpcstxcrind` with base address `0x0`. Lines 5527-5665 then define `CR2_SUP` offsets `0x0000`-`0x0096`, the non-extended CR2 supervisor register map.

Lines 5666-6241 define CR2 lane offsets. `CR2_LANE0` uses `0x1000`-`0x1054`, `CR2_LANE1` uses `0x1100`-`0x11ff`, `CR2_LANE2` uses `0x1200`-`0x12ff`, and `CR2_LANE3` uses `0x1300`-`0x1354`. The lane tables cover digital ASIC override views, TX power state/timing, DCC DAC control, TX alignment/test, RX status/margining, TX analog controls, and for lanes 1-2, RX analog controls.

Lines 6242-6793 define CR2 raw common and raw lane tables. `CR2_RAWCMN` spans `0x2000`-`0x2040`, while `CR2_RAWLANE0` through `CR2_RAWLANE3` span `0x3000`-`0x30c8`, `0x3100`-`0x31c8`, `0x3200`-`0x32c8`, and `0x3300`-`0x33c8`. These offsets expose common PLL/RTUNE/AON state and per-lane PCS/XF state.

Lines 6794-7203 define CR2 raw always-on lane tables for lanes 0-3 and generic lane-X. Concrete lanes use `0x4000`-`0x4051`, `0x4100`-`0x4151`, `0x4200`-`0x4251`, and `0x4300`-`0x4351`; generic lane-X uses `0x7000`-`0x7051`. The suffix sequence mirrors the CR1 raw always-on lane pattern.

Lines 7204-7259 begin `CR2_SUPX` offsets `0x8000`-`0x8038`, covering ID code, clock/PLL overrides, spread-spectrum controls, ASIC input views, and bandgap ASIC input. The rest of the `CR2_SUPX` analog and status table continues after this chunk.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is the generated register-map order:

1. Finish an already-open CR1 lane table.
2. Emit complete CR1 lane, supervisor-extension, generic lane, and raw lane alias tables.
3. Start the CR2 indirect-register address block.
4. Emit CR2 supervisor, lane, raw common, raw lane, raw always-on lane, and generic lane-X offset tables.
5. Begin the CR2 supervisor-extension table.

Runtime behavior is entirely in consumers that include this header and pass these offsets to AMDGPU display register access helpers.

## Dependencies

Direct include usage found in this repository: `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c` includes both `dpcs/dpcs_4_2_3_offset.h` and `dpcs/dpcs_4_2_3_sh_mask.h`, selecting this DPCS register map for the DCN 3.1.6 resource path.

Other dependencies and invariants:

- Field layouts are external to this chunk and live in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`.
- The header prologue, include guard, and earlier display-decoder register definitions are outside this slice.
- Hardware semantics come from AMD DPCS register definitions. This file gives offsets but not field widths, legal values, reset values, access permissions, side effects, or required programming sequences.
- Macro naming follows generated ASIC conventions. Similar symbols exist in neighboring version headers such as `dpcs_4_2_0_offset.h` and `dpcs_4_2_2_offset.h`; consumers must include the ASIC-matched version.

## Risks And Invariants

- Boundary risk: the first visible line is the middle of `CR1_RAWAONLANE2`, so this chunk does not contain the full lane 2 offset table.
- Boundary risk: the last visible line stops at `ixDPCSSYS_CR2_SUPX_DIG_BANDGAP_ASIC_IN`; immediately following lines continue the same `CR2_SUPX` table with charge-pump ASIC inputs and analog controls.
- Generated-header drift risk: these constants must stay synchronized with `dpcs_4_2_3_sh_mask.h` and the underlying hardware register database. A wrong offset compiles cleanly but can target the wrong indirect register.
- Alias risk: concrete lane tables and `LANEX`/`RAWLANEX`/`RAWAONLANEX` generic tables share many suffixes but different offset bases. Mixing a concrete-lane offset with a generic-lane access path can silently program the wrong target.
- Repetition risk: CR1 and CR2 blocks repeat near-identical suffix sequences with different prefixes and base offsets. Copy/paste or generator mistakes are hard to spot by name alone.
- Access-semantics risk: names include override, status, calibration, firmware, ATE, and reserved registers, but this offset header does not say which are read-only, write-only, self-clearing, timing-sensitive, or reserved for hardware/firmware.
- Width/type risk: all values are untyped preprocessor integer constants. Callers rely on external register helpers to interpret them as indirect-register offsets, not direct MMIO addresses.

## Unresolved Cross-Chunk References

- Previous chunk: the start and most of `CR1_RAWAONLANE2` precede line 4873, including its AFE/DFE/RX-adaptation and early calibration offsets.
- Previous file context: CR1 address-block comments and earlier CR1 concrete lane/common/supervisor tables are outside this range.
- Next chunk: `CR2_SUPX` continues after line 7259 with charge-pump ASIC inputs, analog prescaler/RTUNE/bandgap/MPLL controls, MPLL power-control state, clock/reset timing, RTUNE status, TX calibration, and analog override/status outputs.
- Whole-file context: the final include-guard close and any later CR2/CR3/other DPCS tables are outside this slice.
- Integration context: this chunk cannot identify which driver paths actually read or write each offset, nor the sequencing, polling, lock ordering, or firmware coordination required for these registers.


### chunk_994e379b1d5e_0004 lines 7260-9646

# Chunk Research: chunk_994e379b1d5e_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h`
Line range: 7260-9646

## Scope

This chunk is a generated-style slice of the AMD DPCS 4.2.3 register offset header. It contains preprocessor constants only: 2,383 `#define` lines that map DPCS indirect/indexed register names to hexadecimal offsets. There are no functions, structs, enums, local variables, includes, conditionals, or executable statements in this range.

The exported API surface is entirely macro-based. Each `ixDPCSSYS_*` name is a compile-time register index used by AMDGPU display code when constructing register tables or issuing indirect DPCS register accesses. The only non-`#define` content inside the requested range is the `dpcssys_cr3_rdpcstxcrind` address-block comment at lines 7673-7674.

## APIs And Data Defined

The chunk covers these macro families, in source order:

- `CR2_SUPX` tail, lines 7260-7342, offsets `0x8039-0x8096`: CR2 supervisor aggregate/common-lane tail registers for MPLL A/B charge pump ASIC inputs, analog prescaler, RTUNE, bandgap, MPLL analog controls, MPLL power/timer/calibration, spread-spectrum type, clock/reset power-up timers, RTUNE status/set values, analog override outputs, and analog status.
- `CR2_LANEX`, lines 7343-7545, offsets `0x9000-0x90ff`: CR2 lane template registers covering ASIC override/input/output windows, TX power states and DCC controls, TX clock alignment/LBERT, RX power states, RX VCO calibration, CDR/DPLL, RX adaptation/status counters, MPHY low-speed/PWM controls, analog TX/RX override outputs, AFE/CTLE/slicer/scope controls, status, TX analog controls, RX analog controls, and always-on analog controls.
- `CR2_RAWLANEX`, lines 7546-7670, offsets `0xe000-0xe0c8`: CR2 raw-lane template registers for PCS transfer/override controls, FSM fast calibration/adaptation/status, IRQ status/clear/mask controls, fast data capture controls and data, test/debug controls, OCLA registers, and debug bus controls.
- `CR3_SUP`, lines 7675-7813, offsets `0x0000-0x0096`: CR3 supervisor instance registers for ID code, refclk/MPLL override and ASIC inputs, MPLL SSC and power controls, analog MPLL/RTUNE/BG controls, clock/reset timers, RTUNE state, and analog override/status outputs.
- `CR3_LANE0`, `CR3_LANE1`, `CR3_LANE2`, and `CR3_LANE3`, lines 7814-8389, offsets `0x1000-0x13ef`: per-lane CR3 register blocks. `LANE0` and `LANE3` expose shorter lane subsets, while `LANE1` and `LANE2` include the fuller lane schema through RX analog/always-on controls. Families include ASIC override/input/output, TX power and DCC, RX power/VCO/CDR/DPLL, RX adaptation/status counters, MPHY controls, analog TX/RX overrides, and analog TX/RX/AON control registers.
- `CR3_RAWCMN`, lines 8390-8441, offsets `0x2000-0x2040`: CR3 raw common block registers for common controls, state machine, initialization controls, OCLA, bandgap/bias/PLL calibration, RCAL calibration, TX/RX common controls, and test/debug monitors.
- `CR3_RAWLANE0` through `CR3_RAWLANE3`, lines 8442-8941, offsets `0x3000-0x33c8`: four CR3 raw-lane register blocks with repeated PCS, FSM, IRQ, fast data capture, test/debug, OCLA, and debug bus controls.
- `CR3_RAWAONLANE0` through `CR3_RAWAONLANE3`, lines 8942-9269, offsets `0x4000-0x4351`: always-on raw-lane register blocks for RX AFE adaptation/calibration, AFE status, RX PI/DFE/offset controls, signal detect, DCC comparator, RX power-down, and always-on debug/test controls.
- `CR3_RAWAONLANEX`, lines 9270-9351, offsets `0x7000-0x7051`: template form of the same always-on raw-lane schema.
- `CR3_SUPX`, lines 9352-9490, offsets `0x8000-0x8096`: template form of the CR3 supervisor/common-lane schema.
- `CR3_LANEX` partial, lines 9491-9646, offsets `0x9000-0x90b5`: beginning and middle of the CR3 lane-template schema, through RX analog slicer controls. The remainder of this template continues after the requested range.

## Control Flow

There is no runtime control flow in this chunk. The preprocessor content is also unconditional inside the requested range: there are no `#if`, `#ifdef`, `#include`, or `#undef` directives here.

The only ordering is generated hardware-register-map ordering. Consumer code supplies behavior by expanding these names through DPCS register-list macros and AMD display register helper infrastructure. In DCN 3.1.6 resource code, this header is included with `dpcs_4_2_3_sh_mask.h`; DPCS register list macros feed structures such as link encoder and HPO DP link encoder register tables.

## State And Data Effects

This chunk has no direct state effects. It does not read or write hardware, allocate memory, mutate driver state, take locks, or define storage.

The constants indirectly affect hardware state wherever consumers use them to form DPCS register addresses or indirect register indices:

- Supervisor/common-lane constants select registers for MPLL setup, spread spectrum, RTUNE, clock/reset timing, bandgap, analog override, and analog status paths.
- Lane constants select TX/RX power-state, DCC, clock alignment, LBERT, RX VCO/CDR/DPLL, adaptation, MPHY, and analog control/status registers for individual or template lanes.
- Raw common/lane constants select lower-level PCS/FSM/IRQ/debug/test/OCLA paths used for calibration, adaptation, reset/interrupt handling, and diagnostics.
- Always-on raw-lane constants select AFE/DFE/signal-detect/power/debug controls that may remain relevant across lane power transitions.

If a value is wrong while the macro name still compiles, the failure mode is silent misaddressing of hardware registers rather than a local C type or syntax error.

## Dependencies

Visible and inferred dependencies:

- The file-level include guard, license, earlier address-block comments, and earlier offset definitions are outside this chunk. The header defines only names; it depends on generated ASIC register data for correctness.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h` is the matching shift/mask header included beside this offset header by DCN 3.1.6 display resource code.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c` includes this header and defines `DPCS_BASE__INST0_SEG*` constants. It uses DPCS-related register-list macros such as `DPCS_DCN31_REG_LIST`, `DPCS_DCN31_MASK_SH_LIST`, and `DCN3_1_RDPCSTX_REG_LIST` to populate display link/HPO DP encoder register structures.
- Register helper macros in the display stack combine generated register offsets, base-index/base-segment constants, and shift/mask values. This chunk provides only the indirect/index register constants, not access sequencing or field layout.
- Runtime meaning also depends on hardware documentation and on source files that decide when to program MPLL, RTUNE, TX/RX power, adaptation, calibration, IRQ, debug, and analog override registers.

## Risks And Invariants

- Boundary risk: the chunk starts at line 7260 inside `CR2_SUPX`. The earlier `CR2_SUPX` ID, refclk/MPLL override, SSC, and ASIC input definitions begin before the requested range.
- Boundary risk: the chunk ends at line 9646 inside `CR3_LANEX`. The remaining CR3 lane-template analog status, RX term, MPHY, signal-detect, DCC, TX analog, RX analog, and AON registers continue after the requested range.
- Repeated instance families must stay mechanically aligned. `CR3_LANE0-3`, `CR3_RAWLANE0-3`, `CR3_RAWAONLANE0-3`, and their `LANEX`/`RAWLANEX`/`RAWAONLANEX` templates differ mainly by prefix and base offset. A copy/generation error can route one logical lane's programming to another lane or to the wrong template window.
- Shorter per-lane blocks are visible for `CR3_LANE0` and `CR3_LANE3` in this range, while `CR3_LANE1`, `CR3_LANE2`, and `CR3_LANEX` expose larger schemas. Consumers must not assume each per-lane instance has identical visible coverage solely from this chunk.
- Address spaces are segmented by convention: supervisor/common blocks use low and `0x8000` ranges, regular lanes use `0x1000-0x13ff` and `0x9000`, raw lanes use `0x3000-0x33ff` and `0xe000`, and always-on raw lanes use `0x4000-0x43ff` and `0x7000`. Collapsing or normalizing these constants without preserving the segment semantics would break indirect access.
- Many register names imply write-sensitive behavior: override inputs, power-state controls, reset/IRQ clear registers, calibration controls, DCC DAC/ack/address registers, and debug/OCLA controls. This header does not encode access width, read/write permissions, write-one-to-clear semantics, polling requirements, or required delays.
- The `ixDPCSSYS_*` macro namespace is global after inclusion. Including incompatible ASIC offset headers in the same translation unit could create macro redefinition conflicts or silently select the wrong ASIC family.

## Unresolved Cross-Chunk References

- Earlier `CR2_SUPX` definitions immediately before line 7260 are needed for the complete CR2 supervisor/common-lane register map.
- Later `CR3_LANEX` definitions after line 9646 are needed for the complete CR3 lane-template register map.
- File-level header prologue, include guard opening, initial DPCS address blocks, later DPCS blocks, and final `#endif` are outside this line range.
- Matching field shift/mask definitions are in `dpcs_4_2_3_sh_mask.h`, not this offset chunk.
- The register-list macro definitions that consume these `ixDPCSSYS_*` names are outside this chunk, in display/link encoder header infrastructure and DCN 3.1.6 resource code.
- Actual runtime sequencing for link encoder setup, HPO DP link programming, MPLL/RTUNE calibration, lane power transitions, adaptation, interrupts, and debug capture is resolved by driver C sources and hardware documentation rather than by this generated offset header.


### chunk_c5552db70fa7_0005 lines 9647-11969

# Chunk Research: chunk_c5552db70fa7_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h`
Line range: 9647-11969

## Scope

This chunk is the final slice of the generated AMD DPCS 4.2.3 register offset header. It contains preprocessor data only: 2,316 visible `#define` register-offset macros plus the `dpcssys_cr4_rdpcstxcrind` address-block comments and the file-closing `#endif`. There are no functions, structs, enums, storage definitions, or executable C statements in this range.

The range starts inside the tail of the `CR3` generic lane-X register space, not at a source or hardware block boundary. It then starts and completes the full `CR4` indirect register block (`// addressBlock: dpcssys_cr4_rdpcstxcrind`, base address `0x0`) and closes the include guard at the end of the file.

## APIs And Data Defined

The public API exported by this chunk is the generated macro namespace of DPCS indirect register offsets:

- `ixDPCSSYS_CR3_LANEX_DIG_*` and `ixDPCSSYS_CR3_LANEX_ANA_*` at lines 9647-9693 finish the visible CR3 generic lane-X analog/digital tail. The registers cover RX analog IQ phase/sense/calibration controls, analog status and override outputs, TX DCC/override outputs, analog TX power/ATB/DCC/termination controls, and analog RX clock/CDR/SLC/power/squelch/calibration/ATB measurement controls.
- `ixDPCSSYS_CR3_RAWLANEX_DIG_*` at lines 9694-9818 covers the CR3 raw generic lane-X window from `0xe000` through `0xe0c8`. It includes PCS transfer override/input/output registers, RX adaptation acknowledgement/FOM and equalization controls, phase-2 calibration, FSM timing/status registers, IRQ status/clear/mask registers, PMA transfer registers, TX/RX control/status/OCLA registers, and ATE/master-MPLL related PCS registers.
- The `CR4` address block begins at lines 9821-9823 with `dpcssys_cr4_rdpcstxcrind`, base address `0x0`, and `ixDPCSSYS_CR4_SUP_DIG_IDCODE_LO`.
- `ixDPCSSYS_CR4_SUP_DIG_*` and `ixDPCSSYS_CR4_SUP_ANA_*` at lines 9823-9961 define low common/supervisor offsets from `0x0000` through `0x0096`. These cover ID code, refclk and MPLLA/MPLLB divider/HDMI/SSC/charge-pump overrides, supervisor and level overrides, ASIC input mirrors, bandgap/prescaler/RTUNE analog controls, MPLL analog control/status/timer/calibration registers, SSC generator controls, clock/reset power-up timers, RTUNE configuration/status, and analog override/status outputs.
- `ixDPCSSYS_CR4_LANE0_*` through `ixDPCSSYS_CR4_LANE3_*` at lines 9962-10537 define concrete lane windows from `0x1000` through `0x13ef`. Lanes 1 and 2 are the fullest visible lane windows, including digital ASIC TX/RX overrides, TX power/DCC/lane test controls, RX power/VCO/CDR/adaptation controls, RX stat/match counters, MPHY controls, digital-to-analog override outputs, analog TX controls, and analog RX controls. Lane 0 and lane 3 visible definitions are smaller subsets focused on digital ASIC/TX/RX-stat/TX-analog groups.
- `ixDPCSSYS_CR4_RAWCMN_DIG_*` at lines 10538-10589 defines the raw common digital window at `0x2000-0x2040`. It covers common control, MPLLA/MPLLB overrides and SSC controls, extended lane FSM operation, MPLL state, TX calibration code, SRAM init status, OCLA, supervisor analog override, PCS/FW ID codes, AON common RTUNE values for indexes 0-7, AON power/resource overrides, VREF status, reference range override, and common miscellaneous config.
- `ixDPCSSYS_CR4_RAWLANE0_DIG_*` through `ixDPCSSYS_CR4_RAWLANE3_DIG_*` at lines 10590-11089 define four repeated raw concrete-lane digital windows. Each 125-entry block uses a `0x100` stride from `0x3000` to `0x3300` and mirrors the same PCS transfer, FSM, IRQ, PMA, TX control, RX control, ATE, and master-MPLL register pattern.
- `ixDPCSSYS_CR4_RAWAONLANE0_DIG_*` through `ixDPCSSYS_CR4_RAWAONLANE3_DIG_*` at lines 11090-11417 define four always-on raw lane windows. Each 82-entry block covers RX/TX RTUNE and DCC calibration values, RX adaptation and monitor controls, AFE/DFE/IQ offsets, slicer controls, RX/TX calibration scheduling/status, TX DCC and power-state controls, TX training/LBERT controls, PMA/PCS status, scope/status/debug controls, MPLL bandgap control, signal detect controls, firmware configuration, transceiver mode, RX sigdet config, and TX DCC config.
- `ixDPCSSYS_CR4_RAWAONLANEX_DIG_*` at lines 11418-11499 provides the generic or indexed always-on lane-X counterpart at `0x7000-0x7051`.
- `ixDPCSSYS_CR4_SUPX_DIG_*` and `ixDPCSSYS_CR4_SUPX_ANA_*` at lines 11500-11638 define the supervisor-X/common-X window at `0x8000-0x8096`, structurally matching the low `SUP` block at a higher indexed or aggregate address range.
- `ixDPCSSYS_CR4_LANEX_DIG_*` and `ixDPCSSYS_CR4_LANEX_ANA_*` at lines 11639-11841 define the generic lane-X digital and analog window at `0x9000-0x90ff`, mirroring the concrete lane register families for indexed or broadcast-style access.
- `ixDPCSSYS_CR4_RAWLANEX_DIG_*` at lines 11842-11966 defines the CR4 raw generic lane-X window at `0xe000-0xe0c8`, mirroring the concrete raw-lane PCS/FSM/IRQ/PMA/TX/RX/ATE pattern.

Unlike nearby DPCS offset headers in this repository, this requested DPCS 4.2.3 chunk has no visible `CR3_RAWMEM`, `CR4_RAWMEM`, or local `RDPCSPIPE*_RDPCSPIPE_PHY_CNTL6` definitions in lines 9647-11969. The RDPCSPIPE and RDPCSTX physical-register aliases for this file appear earlier, outside the requested range.

## Control Flow

There is no runtime control flow. The only preprocessor control-flow artifact in the requested range is the final `#endif` at line 11969, which closes the file-level include guard opened before this chunk.

The implicit external flow is generated-register-map usage:

1. AMDGPU/DC code includes this offset header for DPCS 4.2.3 hardware support.
2. Driver register helpers select a DPCS CR instance, concrete lane, lane-X indexed/broadcast window, raw lane, raw AON lane, or common/supervisor window.
3. Consumers combine these `ixDPCSSYS_*` offsets with matching shift/mask macros and MMIO or indirect-register access helpers.
4. Hardware observes reads or writes to the selected DPCS register and changes PHY, PLL, lane, calibration, interrupt, test, or diagnostic state.

The order of macros follows hardware register-map order. It is not a programming sequence and does not imply that callers should write the registers in this order.

## State And Data Effects

This chunk directly mutates no software or hardware state. It does not allocate memory, take locks, perform I/O, or access registers by itself.

The macros are still state-critical data. A consumer write through these offsets may affect DPCS link and PHY behavior, including MPLL/reference clock setup, SSC, RTUNE, bandgap and prescaler control, TX power states, TX DCC and termination controls, RX CDR/VCO/power/adaptation, DFE/AFE/CTLE/slicer tuning, signal detect, IRQ status/clear/mask behavior, PMA/PCS transfer paths, loopback/test modes, firmware calibration knobs, OCLA/debug capture, and AON lane state.

The `LANEX`, `RAWLANEX`, `RAWAONLANEX`, and `SUPX` names indicate generic, indexed, or aggregate access paths. They should not be treated as simple aliases for a single concrete lane or supervisor window unless the surrounding access helper establishes that mapping.

## Dependencies

- The chunk depends on Linux AMDGPU/DC register access infrastructure that understands generated `ix*` offset macros and routes them through the correct indirect DPCS instance.
- Bit-level interpretation depends on the companion DPCS 4.2.3 shift/mask header, expected to be `dpcs_4_2_3_sh_mask.h`, plus hardware programming documentation. This offset header alone does not define bit positions, masks, legal values, reset values, read/write side effects, or write-one-to-clear behavior.
- The register names and offsets depend on AMD's generated hardware register database conventions. Manual changes can compile but still silently target the wrong silicon register.
- The chunk depends on earlier file content for the license, include guard opening, initial direct register aliases, RDPCSPIPE/RDPCSTX aliases, and earlier CR0-CR3 indirect register blocks.
- Cross-version comparison may use adjacent DPCS 4.2.x offset headers, but this file is the local authority for the 4.2.3 map in this source tree.

## Risks And Invariants

- The range begins mid-CR3. Earlier CR3 supervisor, lane, raw common, raw lane, raw AON, supervisor-X, and lane-X definitions are outside the chunk, so merged documentation must not infer full CR3 coverage from this slice alone.
- The range ends at EOF and includes the closing `#endif`. Any edit near the end of this file must preserve the include guard structure.
- Offsets are ABI-like hardware constants. Incorrect values or swapped macro names would compile cleanly but could misprogram PLLs, analog PHY controls, lane power sequencing, interrupt clear/mask state, or diagnostic/test paths.
- Repetition across `LANE*`, `RAWLANE*`, `RAWAONLANE*`, `LANEX`, `RAWLANEX`, `RAWAONLANEX`, `SUP`, and `SUPX` is intentional. The repeated families use different address windows and access semantics and should not be deduplicated by hand.
- Lane symmetry is not uniform in this chunk. Lane 1 and lane 2 expose full RX control/adaptation/analog RX sets in the visible range, while lane 0 and lane 3 visible sections are smaller. This may reflect hardware exposure or generated database choices and should not be normalized by pattern inference.
- Raw-lane and raw-AON-lane windows contain many status, calibration, IRQ, and override registers. Callers must know access semantics from the shift/mask and hardware docs before polling, clearing, or forcing fields.
- Reserved registers and gaps are part of the generated map. Filling gaps or programming reserved offsets from pattern guesses risks undefined hardware behavior.
- There are four concrete `CR4_RAWLANE*` and `CR4_RAWAONLANE*` windows visible here, not six. Consumers or documentation should not assume lane 4/5 existence for this DPCS 4.2.3 block based on other version headers.
- No `RAWMEM` offsets are visible in this chunk. If firmware or diagnostic code expects raw ROM/RAM windows, their presence or absence must be resolved elsewhere rather than inferred from adjacent versions.

## Unresolved Cross-Chunk References

- The include guard opening, file provenance comments, direct `regRDPCSTX*`/`regRDPCSPIPE*` aliases, and early display/DPCS address blocks are before line 9647.
- The missing beginning of the `CR3` `dpcssys_cr3_rdpcstxcrind` block is in earlier chunks; this range only shows the CR3 tail from `CR3_LANEX_DIG_ANA_RX_ANA_IQ_PHASE_ADJUST` onward.
- Most register field meanings require the matching `dpcs_4_2_3_sh_mask.h` file and hardware documentation.
- Driver-side sequencing for PLL setup, link training, lane power-up/down, RX adaptation, DCC/RTUNE calibration, signal detect handling, IRQ handling, loopback/test, and OCLA/debug capture is outside this header.
- The exact runtime meaning of `LANEX`, `RAWLANEX`, `RAWAONLANEX`, and `SUPX` depends on the indirect-register access path used by callers, which is not visible in this generated offset chunk.

