# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_9e68a4c47972_0001: lines 1-2474
- chunk_df4c7835df74_0002: lines 2475-4861
- chunk_85a17d98ccc8_0003: lines 4862-7248
- chunk_2d0c646dd16a_0004: lines 7249-9635
- chunk_057ec675a980_0005: lines 9636-11973

## Synthesized Findings

### chunk_9e68a4c47972_0001 lines 1-2474

# Chunk Research: chunk_9e68a4c47972_0001

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h`
Line range: 1-2474

## Scope

This chunk is the first 2474 lines of the DPCS 4.2.0 register offset header. It contains the AMD copyright/license block, the opening include guard `_dpcs_4_2_0_OFFSET_HEADER`, and 2376 preprocessor constants. There is no executable C code, function body, type definition, or runtime branch in this range.

The constants split into two main address spaces:

- `reg*` MMIO offsets paired with `reg*_BASE_IDX` segment selectors. In this chunk there are 549 direct register offset macros and 549 matching base-index macros, all using base index `2`.
- `ixDPCSSYS_CR0_*` indirect CR offsets for the DPCS CR0 internal address map. In this chunk there are 1277 `ix*` constants, starting at `ixDPCSSYS_CR0_SUP_DIG_IDCODE_LO` and ending at `ixDPCSSYS_CR0_RAWAONLANE0_DIG_RX_PHSADJ_LIN`.

## APIs And Macro Surface

This file exposes compile-time register-address names, not functions. The API is the naming convention consumed by display-core register-list macros:

- `regDPCSSYS_CR{0..4}_DPCSSYS_CR_ADDR` and `regDPCSSYS_CR{0..4}_DPCSSYS_CR_DATA` expose the indirect CR address/data ports for five DPCS instances.
- `regPWRSEQ{0..1}_*` exposes panel power sequencing, GPIO power sequencing, and backlight PWM registers.
- `regRDPCSTX{0..4}_*` exposes five replicated RDPCS transmitter blocks, including control, clock, interrupt, PLL update, CR address/data, SRAM, scratch/spare, PHY control, PHY fuse, DP-alt-mode, debug, and override registers.
- `regDC_*`, `regDCIO_*`, `regUNIPHY*_*`, `regDC_GPIO_*`, `regPHY_AUX_CNTL`, and `regAUXI2C_PAD_ALL_PWR_OK` expose DCIO common, GPIO/DDC/HPD/AUX, pinstrap, soft-reset, and UNIPHY reserved/control offsets.
- `ixDPCSSYS_CR0_*` exposes the internal CR0 indirect map: supervisor digital and analog registers, MPLLA/MPLLB and SSC controls, RTUNE status/configuration, per-lane digital/analog TX/RX controls for lanes 0-3, raw common registers, raw lane registers, interrupt/status/override controls, and the beginning of always-on raw lane registers.

The major address blocks in this chunk are:

- Lines 26-65: five `dpcssys_dpcssys_cr{0..4}_dispdec` address/data port blocks.
- Lines 66-133: two `dpcssys_pwrseq{0..1}_dispdec_pwrseq_dispdec` panel/backlight power sequence blocks.
- Lines 134-563: five `dpcssys_dpcs0_rdpcstx{0..4}_dispdec` RDPCS transmitter MMIO blocks.
- Lines 564-609: `dpcssys_dcio_dcio_dispdec` common DCIO block.
- Lines 610-715: `dpcssys_dcio_dcio_chip_dispdec` chip-level GPIO/DDC/HPD/AUX block.
- Lines 716-1195: four `dpcssys_dcio_dcio_uniphy{1..4}_dispdec` reserved UNIPHY macro-control ranges.
- Lines 1196-2474: start of `dpcssys_cr0_rdpcstxcrind`, the CR0 indirect DPCS PHY map.

## Control Flow

There is no runtime control flow in this chunk. Its compile-time flow is:

1. The include guard begins at lines 21-22.
2. The compiler/preprocessor imports constant macros into the including translation unit.
3. Consumer macros concatenate names such as `reg ## block ## id ## _ ## reg_name` and `reg ## block ## id ## _ ## reg_name ## _BASE_IDX` to build register-table initializers.
4. Runtime display code later uses those initialized addresses through the DC register helper layer, not by executing anything in this header.

The visible direct include site is `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c`, which includes this header together with `dpcs_4_2_0_sh_mask.h`. That resource file defines helper macros such as `SR`, `SRI`, and `SRII` that add `BASE(reg*_BASE_IDX)` to `reg*` offsets and then place the final addresses into static register tables.

## State And Hardware Surface

All state represented here is external hardware state. The header does not allocate storage and does not mutate driver state. It names hardware registers that control or observe:

- DPCS CR indirect access: per-instance CR address/data windows at `0x2934/0x2935`, `0x2a0c/0x2a0d`, `0x2ae4/0x2ae5`, `0x2bbc/0x2bbd`, and `0x2c94/0x2c95`.
- Panel and backlight power sequencing: GPIO enable/control/mask/output, panel power sequence control/state/delays/reference dividers, PWM control/period/lock, and spare registers for two power-sequencer instances.
- RDPCS transmitter state: FIFO control, clocks, interrupt masks, PLL update data, indirect PHY CR access, SRAM control, scratch/spare registers, PHY control registers `0..17`, fuse registers, DP alt mode control/disable/ack paths, debug config, and PLL update override address/data.
- DCIO common state: generic registers, reference clock control, UNIPHY link/channel crossbar control for A-E, write-command delay, pinstraps, intercept state, PWM frame-start selection, genlock/swaplock pad control, and soft reset.
- DCIO chip GPIO/AUX state: generic GPIO, DDC1-DDC5, DDCVGA, genlock, HPD, PWRSEQ GPIO enables, pad strength, AUX controls, RX enable, pull-up enable, and AUX/I2C pad power.
- CR0 internal PHY state: MPLLA/MPLLB controls, supervisor analog controls, RTUNE calibration/status, lane TX/RX override and ASIC path registers, TX and RX power control, CDR/VCO calibration, RX adaptation, status counters, analog TX/RX control and measurement registers, raw common registers, raw lane FSM/IRQ/PMA/PCS controls, and always-on lane calibration registers.

The repeated RDPCSTX MMIO blocks follow a consistent instance stride in the decoded register addresses:

- RDPCSTX0 starts around `0x2930`.
- RDPCSTX1 starts around `0x2a08`.
- RDPCSTX2 starts around `0x2ae0`.
- RDPCSTX3 starts around `0x2bb8`.
- RDPCSTX4 starts around `0x2c90`.

The CR0 `ix*` address map has a different structure: supervisor registers occupy low offsets, lane-local regions are arranged around `0x1000`, `0x1100`, `0x1200`, and `0x1300`, raw common starts around `0x2000`, raw lane regions start around `0x3000`, `0x3100`, `0x3200`, and `0x3300`, and always-on raw lane registers begin at `0x4000`.

## Dependencies

Primary dependencies visible from this chunk:

- The include guard must be closed later in the file, outside this chunk.
- Field shifts and masks are not defined in this offset range; they are supplied by the paired `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h` and by local display headers that use `LE_SF(...)`.
- `dcn31_resource.c` includes this offset header and uses `BASE(reg*_BASE_IDX) + reg*` through `SR`, `SRI`, and `SRII`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/dio/dcn31/dcn31_dio_link_encoder.h` defines `DPCS_DCN31_REG_LIST(id)`, which consumes many `regRDPCSTX{id}_*` names from this chunk through `SRI(...)`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/hpo/dcn31/dcn31_hpo_dp_link_encoder.h` defines `DCN3_1_RDPCSTX_REG_LIST(id)`, which consumes `regRDPCSTX{id}_RDPCSTX_PHY_CNTL6`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/dio/dcn20/dcn20_link_encoder.h` defines `UNIPHY_DCN2_REG_LIST(id)`, which consumes UNIPHY-style register names; this chunk provides some DCIO/UNIPHY offsets, while other required names may come from other generated headers.

The header is also included by nearby DCN31-family resource files in the repository, including DCN314, DCN315, and DCN316 resource code. The macro namespace is therefore shared across multiple ASIC resource initializers, not only one translation unit.

## Risks

- Register offset drift is high impact. These constants are hardware ABI values; an incorrect offset can silently target the wrong MMIO register and break link training, PHY control, AUX/DDC/HPD behavior, power sequencing, or DP alt-mode handling.
- The `BASE_IDX` pairing is part of the address calculation contract. All direct registers in this chunk use base index `2`; changing either the offset or the base index independently would corrupt generated register-table addresses.
- The file relies on token-paste naming conventions. A small rename, missing instance number, or mismatch between `regRDPCSTX{id}_...` and consumer macros such as `SRI(..., RDPCSTX, id)` produces compile-time failures or, worse, use of an unintended macro if a similarly named alias exists.
- Some address values intentionally overlap across address-block views. For example, DPCSSYS CR address/data ports share numeric offsets with RDPCS TX CR address/data windows for the corresponding instance, and UNIPHY reserved ranges overlap the same decoded address region as RDPCSTX instance ranges. These are likely different generated names for related hardware views, but automated deduplication or naive "duplicate offset" cleanup would be unsafe.
- The chunk starts the include guard but does not contain the closing `#endif`; syntax balance depends on later chunks.
- The CR-indirect `ix*` values are not MMIO addresses by themselves. Treating them like `reg*` values would bypass the required CR address/data access path.
- The chunk ends in the middle of the CR0 indirect map, so any analysis of the full CR0/CR1/CR2/CR3/CR4 indirect register families is incomplete here.

## Unresolved Cross-Chunk References

- The closing include guard and trailing compatibility/alias definitions are outside this chunk.
- Later lines of `dpcs_4_2_0_offset.h` likely continue the CR0 indirect map after `ixDPCSSYS_CR0_RAWAONLANE0_DIG_RX_PHSADJ_LIN`, then define additional CR instance maps or aliases. Those are not visible here.
- The paired shift/mask definitions in `dpcs_4_2_0_sh_mask.h` are needed to understand bit-level semantics for fields such as `RDPCS_PHY_DPALT_DP4`, `RDPCS_PHY_DPALT_DISABLE`, `RDPCS_TX_FIFO_*`, PLL settings, lane request/ack/reset fields, and interrupt masks.
- Consumer behavior for indirect CR access is outside this chunk. The `ixDPCSSYS_CR0_*` constants require code that writes CR address ports and reads/writes CR data ports; that access sequence is not defined here.
- Some consumer macros referenced by resource files require register names not present in this line range, such as `regRDPCSPIPE*` and some DIG/SYMCLK names. Those must be resolved in later chunks of this file or other included generated offset headers.


### chunk_df4c7835df74_0002 lines 2475-4861

# Chunk Research: chunk_df4c7835df74_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h`
Line range: 2475-4861

## Overview

This chunk is a generated AMDGPU Display Core register-offset header fragment for DPCS 4.2.0. It contains preprocessor constants only: `#define` names mapped to hexadecimal register or indirect-register offsets. There are no functions, structs, enums, executable statements, or conditional preprocessor branches in the visible range.

The range starts inside the `DPCSSYS_CR0_RAWAONLANE0` indirect register set and continues through the rest of the `dpcssys_cr0_rdpcstxcrind` block, the `dpcssys_cr1_rdpcstxcrind` block header, and most of the early CR1 lane/register families. It ends at the first macro of `DPCSSYS_CR1_RAWAONLANE3`, so both ends of the chunk are split across neighboring chunks.

## APIs

The exported interface is a large set of C preprocessor macros consumed by AMD display driver register-list code. Macro names use the generated `ixDPCSSYS_*` form and expand to numeric offsets, for example:

- `ixDPCSSYS_CR0_RAWAONLANE0_DIG_RX_PHSADJ_MAP` at line 2475 expands to `0x400a`.
- `ixDPCSSYS_CR0_SUPX_DIG_IDCODE_LO` at line 2875 expands to `0x8000`.
- `ixDPCSSYS_CR1_SUP_DIG_IDCODE_LO` at line 3348 expands to `0x0000`.
- `ixDPCSSYS_CR1_RAWAONLANE2_DIG_TX_DCC_CONFIG` at line 4860 expands to `0x4251`.
- `ixDPCSSYS_CR1_RAWAONLANE3_DIG_AFE_ATT_IDAC_OFST` at line 4861 expands to `0x4300`.

Visible macro families and ranges:

- `CR0_RAWAONLANE0`: lines 2475-2546, 72 visible macros, offsets `0x400a`-`0x4051`; this is a suffix of the full lane-0 always-on raw lane set.
- `CR0_RAWAONLANE1`, `CR0_RAWAONLANE2`, `CR0_RAWAONLANE3`: lines 2547-2792, each 82 macros, offsets `0x4100`-`0x4351`.
- `CR0_RAWAONLANEX`: lines 2793-2874, 82 macros, offsets `0x7000`-`0x7051`; this is the indexed/generic always-on lane view.
- `CR0_SUPX`: lines 2875-3013, 139 macros, offsets `0x8000`-`0x8096`; this covers common/supervisor digital and analog PHY controls.
- `CR0_LANEX`: lines 3014-3216, 203 macros, offsets `0x9000`-`0x90ff`; this covers generic lane digital PCS, FSM, IRQ, PMA, TX/RX control, and memory/register windows.
- `CR0_RAWMEM`: lines 3217-3218, 2 macros, offsets `0xa000` and `0xc000`; these expose raw memory slices.
- `CR0_RAWLANEX`: lines 3219-3343, 125 macros, offsets `0xe000`-`0xe0c8`; this is another raw generic lane view with PCS, FSM, IRQ, PMA, and TX/RX controls.
- `CR1_SUP`: lines 3348-3486, 139 macros, offsets `0x0000`-`0x0096`, after the `// addressBlock: dpcssys_cr1_rdpcstxcrind` comment.
- `CR1_LANE0` and `CR1_LANE3`: lines 3487-3571 and 3978-4062, each 85 macros, offsets `0x1000`-`0x10ef` and `0x1300`-`0x13ef`.
- `CR1_LANE1` and `CR1_LANE2`: lines 3572-3977, each 203 macros, offsets `0x1100`-`0x12ff`.
- `CR1_RAWCMN`: lines 4063-4114, 52 macros, offsets `0x2000`-`0x2040`.
- `CR1_RAWLANE0` through `CR1_RAWLANE3`: lines 4115-4614, each 125 macros, offsets `0x3000`-`0x33c8`.
- `CR1_RAWAONLANE0` through `CR1_RAWAONLANE2`: lines 4615-4860, each 82 macros, offsets `0x4000`-`0x4251`.
- `CR1_RAWAONLANE3`: line 4861 only in this chunk, offset `0x4300`; the rest of the family is in the next chunk.

The chunk does not define `_BASE_IDX` macros for these `ix*` constants. Those base-indexed MMIO macros appear elsewhere in the same header for `reg*` definitions, while the `ix*` names here are indirect-address values.

## Control Flow

There is no runtime control flow. The only ordering is textual declaration order, which mirrors hardware register-map layout:

1. The chunk resumes a sequential CR0 always-on lane table at offset `0x400a`.
2. It emits repeated per-lane register families whose offsets advance by lane-sized strides, typically `0x100` between lane instances.
3. It transitions from CR0 generic/supervisor/raw lane definitions to a new CR1 address block at lines 3346-3347.
4. It emits CR1 supervisor, lane, raw-common, raw-lane, and always-on raw-lane definitions.
5. It stops after the first CR1 lane-3 always-on definition.

Any executable behavior is in consumers that use these macros to populate register tables or issue indirect register accesses. This fragment itself only supplies compile-time constants.

## State

The state represented here is hardware-addressing metadata, not C storage. Each macro binds one symbolic register name to an integer offset used by the display driver.

Important state characteristics:

- Offsets are local to DPCS indirect address spaces, not ordinary memory variables.
- `CR0_*` and `CR1_*` prefixes distinguish DPCS transmitter/controller instances or address blocks.
- `LANE0`-`LANE3` name families expose per-lane register aliases.
- `LANEX` and `RAW*X` name families expose generic/indexed lane views used when code addresses a selected lane rather than a fixed numbered lane.
- `SUP`/`SUPX` and `RAWCMN` families expose common PHY state such as ID code, reference clocks, MPLL A/B controls, spread-spectrum fields, bandgap/RTUNE/RCAL controls, power sequencing, calibration, and analog monitor/override fields.
- Lane families include link/PHY state categories visible from macro names: PCS controls, adaptive equalization, decision feedback equalizer data, slicer controls, signal detect calibration, transmit DCC controls, FSM fast-path status/control, IRQ status/clear/mask registers, PMA override inputs/outputs, TX control, RX control, and OCLA/debug hooks.
- Some offset ranges are sparse. For example `CR0_SUPX` has gaps around the digital/analog boundary, and `CR0_LANEX` reaches `0x90ff` with gaps between functional sub-blocks. Consumers must use the defined constants rather than assuming every numeric offset is valid.

## Dependencies

This chunk depends on the rest of `dpcs_4_2_0_offset.h` for its include guard, license header, earlier CR0 definitions, later CR1/CR2/CR3/CR4 definitions, and related top-level MMIO address/data register constants. Lines 2475-4861 are not a standalone header.

The companion bitfield header `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h` supplies shift and mask macros for the same DPCS 4.2.0 register map. Offset macros here identify registers; field macros in the companion header identify bit positions and masks inside those registers.

In this tree, `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c` includes both `dpcs/dpcs_4_2_0_offset.h` and `dpcs/dpcs_4_2_0_sh_mask.h`. That resource file builds link-encoder and HPO DP link-encoder register tables through macros such as `DPCS_DCN31_REG_LIST(id)` and `DCN3_1_RDPCSTX_REG_LIST(id)`, defined in `dcn31_dio_link_encoder.h` and `dcn31_hpo_dp_link_encoder.h`.

Nearby sibling generated maps, including `dpcs_4_2_2_offset.h`, `dpcs_4_2_3_offset.h`, and `dpcs_3_1_4_offset.h`, contain equivalent macro names and offsets for related ASIC register versions. Those files are useful for comparison but are not directly included by this chunk.

## Risks

- A single wrong hexadecimal value can direct low-level display code to the wrong PHY register. Because these constants represent hardware-facing offsets, mistakes can cause link-training, signal-detect, calibration, interrupt, or power-state failures that are hard to diagnose from C control flow alone.
- The repeated lane patterns invite copy/paste or generator drift. Many names differ only by `CR0`/`CR1`, `LANE0`/`LANE1`, or `RAW`/`RAWAON`; accidental prefix substitution would still compile.
- Offset reuse is intentional across separate address spaces. For example CR0 and CR1 always-on lane families both use offsets such as `0x4000`-`0x4251`; treating offsets as globally unique would be incorrect.
- The chunk boundary hides the first ten `CR0_RAWAONLANE0` definitions before line 2475 and hides the rest of `CR1_RAWAONLANE3` after line 4861. Any count or completeness check limited to this chunk will falsely report incomplete lane tables.
- Consumers must pair these offset macros with the correct indirect-address/data access path and companion masks. Using a register name with the wrong DPCS block, wrong lane table, or wrong mask header can compile but address the wrong hardware field.
- Generated headers are usually synchronized with ASIC register databases. Manual edits risk diverging from the authoritative hardware description and from sibling offset/mask files.

## Unresolved Cross-Chunk References

- Lines 2465-2474, outside this chunk, contain the start of `CR0_RAWAONLANE0` (`0x4000`-`0x4009`). This chunk begins at `RX_PHSADJ_MAP`, so the complete lane-0 always-on register sequence requires the previous chunk.
- Lines after 4861 contain the remainder of `CR1_RAWAONLANE3`, starting with `AFE_CTLE_IDAC_OFST` at `0x4301`. This chunk only includes its first macro.
- The earlier part of the header defines the include guard and the MMIO `regDPCSSYS_CR*_DPCSSYS_CR_ADDR/DATA` access registers that likely frame how these `ix*` indirect offsets are reached.
- Later chunks likely continue the same generated pattern for `CR1_RAWAONLANE3`, `CR1_RAWAONLANEX`, additional CR1 common/raw blocks, and later DPCS instances (`CR2`, `CR3`, `CR4`).
- Field-level interpretation is unresolved in this chunk; it requires matching symbols in `dpcs_4_2_0_sh_mask.h`.


### chunk_85a17d98ccc8_0003 lines 4862-7248

# Chunk Research: chunk_85a17d98ccc8_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h`
Line range: 4862-7248

## Scope

This chunk is a generated-style AMD DPCS 4.2.0 register-offset header slice. It contains preprocessor `#define` constants only, plus the `dpcssys_cr2_rdpcstxcrind` address-block comment at lines 5496-5497. There are no C functions, structs, enums, inline helpers, or executable statements in the requested range.

The exported symbols are indirect register offsets named with the `ixDPCSSYS_*` prefix. They map DPCS CR block/lane register names to numeric offsets used by display driver code through the DPCS CR address/data aperture defined earlier in the file, such as `regDPCSSYS_CR1_DPCSSYS_CR_ADDR`, `regDPCSSYS_CR1_DPCSSYS_CR_DATA`, `regDPCSSYS_CR2_DPCSSYS_CR_ADDR`, and `regDPCSSYS_CR2_DPCSSYS_CR_DATA`.

The chunk spans the tail of the CR1 indirect-address namespace and the first part of the CR2 indirect-address namespace:

- CR1 RAWAON lane 3, RAWAON lane X, SUPX, LANEX, RAWMEM, and RAWLANEX offsets.
- CR2 SUP, lane 0-3, RAWCMN, RAWLANE0-3, RAWAONLANE0-3, RAWAONLANEX, and the beginning of SUPX offsets.

## APIs And Data Surface

The API exposed by this chunk is a large set of macro constants. Consumers include this header and use the macro value as the indirect CR offset to read or write hardware registers. The macro names encode the hardware hierarchy:

- `ixDPCSSYS_CR1_*` and `ixDPCSSYS_CR2_*` select the DPCS CR instance.
- `SUP`, `SUPX`, `LANE0` through `LANE3`, `LANEX`, `RAWCMN`, `RAWLANE*`, `RAWAONLANE*`, and `RAWMEM` select sub-blocks.
- `DIG` and `ANA` distinguish digital and analog register regions.
- The remaining suffix names the hardware register, for example power-control, override, adaptation, calibration, status, interrupt, DCC, MPLL, SSC, RTUNE, PMA/PCS transfer, or AON lane register functions.

Important families and address ranges visible in this chunk:

- Lines 4862-4942: `ixDPCSSYS_CR1_RAWAONLANE3_DIG_*`, `0x4301..0x4351`. This starts one line after `ixDPCSSYS_CR1_RAWAONLANE3_DIG_AFE_ATT_IDAC_OFST` at line 4861, so the lane 3 RAWAON family is incomplete inside this chunk.
- Lines 4943-5024: `ixDPCSSYS_CR1_RAWAONLANEX_DIG_*`, `0x7000..0x7051`.
- Lines 5025-5163: `ixDPCSSYS_CR1_SUPX_*`, with digital ID/clock/MPLL/SSC/override/ASIC-in registers at `0x8000..0x803c`, analog support/MPLL registers at `0x8040..0x805f`, and later digital MPLL power/RTUNE/analog override outputs at `0x8061..0x8096`.
- Lines 5164-5366: `ixDPCSSYS_CR1_LANEX_*`, including 171 digital lane registers at `0x9000..0x90c4` and 32 analog lane registers at `0x90e0..0x90ff`.
- Lines 5367-5368: `ixDPCSSYS_CR1_RAWMEM_DIG_ROM_CMN0_B0_R0` and `ixDPCSSYS_CR1_RAWMEM_DIG_RAM_CMN0_B0_R0`, at `0xa000` and `0xc000`.
- Lines 5369-5493: `ixDPCSSYS_CR1_RAWLANEX_DIG_*`, `0xe000..0xe0c8`.
- Lines 5498-5636: `ixDPCSSYS_CR2_SUP_*`, with digital support registers at `0x0000..0x003c`, analog support/MPLL registers at `0x0040..0x005f`, and additional digital MPLL/RTUNE/analog override output registers at `0x0061..0x0096`.
- Lines 5637-6212: `ixDPCSSYS_CR2_LANE0_*` through `ixDPCSSYS_CR2_LANE3_*`. Lane 1 and lane 2 have full 203-entry lane blocks (`DIG 0x1100..0x11c4` / `ANA 0x11e0..0x11ff`, and `DIG 0x1200..0x12c4` / `ANA 0x12e0..0x12ff`). Lane 0 and lane 3 expose shorter 85-entry visible blocks (`DIG 0x1000..0x10c4` plus `ANA 0x10e0..0x10ef`, and `DIG 0x1300..0x13c4` plus `ANA 0x13e0..0x13ef`).
- Lines 6213-6264: `ixDPCSSYS_CR2_RAWCMN_DIG_*`, `0x2000..0x2040`.
- Lines 6265-6764: `ixDPCSSYS_CR2_RAWLANE0_DIG_*` through `ixDPCSSYS_CR2_RAWLANE3_DIG_*`, each with 125 digital RAWLANE offsets at `0x3000..0x30c8`, `0x3100..0x31c8`, `0x3200..0x32c8`, and `0x3300..0x33c8`.
- Lines 6765-7174: `ixDPCSSYS_CR2_RAWAONLANE0_DIG_*` through `ixDPCSSYS_CR2_RAWAONLANE3_DIG_*`, plus `ixDPCSSYS_CR2_RAWAONLANEX_DIG_*`, each with 82 offsets covering AFE, RX adaptation, DFE, slicer, MPLL, signal detect, calibration, DCC, firmware, and transceiver mode controls. Address ranges are `0x4000..0x4051`, `0x4100..0x4151`, `0x4200..0x4251`, `0x4300..0x4351`, and `0x7000..0x7051`.
- Lines 7175-7248: first 74 `ixDPCSSYS_CR2_SUPX_*` offsets, ending mid-family at `ixDPCSSYS_CR2_SUPX_ANA_MPLLA_CTR2` (`0x804d`).

## Control Flow

There is no runtime control flow in this chunk. The C preprocessor substitutes literal numeric offsets wherever these macros are referenced. Any actual sequencing, synchronization, polling, or read-modify-write behavior lives in consumer driver code outside this header.

The implicit access pattern is still important:

1. Driver code selects the correct CR instance, such as CR1 or CR2.
2. Driver code writes an `ixDPCSSYS_*` offset to that instance's indirect address register.
3. Driver code reads or writes the associated data register.

This chunk therefore supplies the address vocabulary for hardware access but does not enforce ordering, locking, barriers, timeout policy, or field-level masking.

## State

The chunk defines no mutable software state. Its only state-like content is the static mapping from symbolic register names to hardware offsets.

The values are organized into repeated hardware windows. CR2 lane instances use predictable base ranges (`0x1000`, `0x1100`, `0x1200`, `0x1300` for logical lanes; `0x3000` through `0x3300` for RAW lanes; `0x4000` through `0x4300` for RAW AON lanes), while generic `LANEX`, `RAWLANEX`, and `SUPX` windows use high alias ranges such as `0x7000`, `0x8000`, `0x9000`, and `0xe000`. Those values are hardware ABI data and should be treated as fixed constants, not derived dynamically unless a generator or authoritative register database is used.

Several ranges contain sparse offsets. Examples include gaps between support digital and analog regions, MPLL/SSC groups, RTUNE groups, and lane TX/RX subgroups. These gaps appear intentional and should not be compacted or filled by hand.

## Dependencies

This chunk depends on the surrounding header for:

- The include guard `_dpcs_4_2_0_OFFSET_HEADER`.
- The direct MMIO aperture definitions for each DPCS CR instance.
- The address-block context comments that identify CR1 and CR2 indirect namespaces.
- Adjacent chunks that contain the beginning and continuation of split register families.

External dependencies are indirect. Consumer code in the AMD DRM display stack must include the matching ASIC register headers and use the correct register access helpers for the chip generation. The macro names here are not self-validating; correctness depends on pairing this `dpcs_4_2_0_offset.h` file with matching mask/shift headers and the corresponding DPCS 4.2.0 hardware block.

The `rg` scan outside this file mostly found matching macro names in sibling DPCS version headers, not direct uses in C code within the searched AMD GPU tree slice. That suggests these generated offset headers are versioned register databases consumed through include indirection, generated tables, or code paths outside the narrow symbol names searched.

## Risks

The main risk is hardware address integrity. A wrong numeric offset can target the wrong indirect register and cause display link, PHY, lane calibration, power sequencing, or signal-detection failures. The names include sensitive blocks such as MPLL, DCC, RX adaptation, DFE, PMA/PCS bridge, interrupt control, and analog override/status registers.

The macro families are highly repetitive. Copy/paste or generator drift can produce errors that are hard to notice in review because adjacent CR instances and lane instances often share identical suffixes with only the prefix and base offset changed.

The chunk has non-standalone family boundaries:

- The first visible define omits the `0x4300` CR1 RAWAON lane 3 entry from line 4861.
- The CR2 SUPX analog MPLLA block continues at line 7249 with `ixDPCSSYS_CR2_SUPX_ANA_MPLLA_CTR3`, so this chunk ends before that family is complete.

Lane symmetry is also easy to misread. Within this range, CR2 `LANE1` and `LANE2` expose larger analog suffix sets ending in `RX_RESERVED1`, while CR2 `LANE0` and `LANE3` visible analog ranges stop at `TX_RESERVED4`. That may reflect real hardware lane capabilities or adjacent chunk placement, but consumers should not infer all lane families have identical symbol counts without checking the full file.

Because these are preprocessor macros rather than typed constants, there is no compiler-level protection against using a CR1 offset with a CR2 aperture, using a raw-lane offset where a logical-lane offset is expected, or writing to a status/read-only register. The suffix names communicate intent, but enforcement must come from higher-level driver code.

## Unresolved Cross-Chunk References

- The CR1 RAWAON lane 3 family begins at line 4861, one line before this chunk, with `ixDPCSSYS_CR1_RAWAONLANE3_DIG_AFE_ATT_IDAC_OFST`.
- The enclosing CR1 address-block comment and earlier CR1 lane/RAWAON lane families are before this chunk.
- The CR2 address block starts in this chunk at lines 5496-5497, but direct CR2 aperture registers are defined much earlier in the file.
- The CR2 SUPX family continues after line 7248 through additional analog MPLLA/MPLLB, MPLL power, SSC, clock/reset, RTUNE, and analog override output offsets.
- Field masks, shifts, reset values, and access permissions are not present in this offset header slice and must be resolved from companion generated headers or hardware documentation.
- Actual read/write call sites, locking, polling, and sequencing rules are outside this chunk.


### chunk_2d0c646dd16a_0004 lines 7249-9635

# Chunk Research: chunk_2d0c646dd16a_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h`
Line range: 7249-9635

## Scope

This chunk is a generated-style slice of the DPCS 4.2.0 register offset header. It defines indexed DPCS register offset macros under the `ixDPCSSYS_*` namespace. There are no functions, structs, enums, storage definitions, preprocessor conditionals, or executable statements in this range.

The requested range spans 2,387 physical lines and contains 2,383 `#define` entries. Four visible non-define lines are blank/comment boundary lines around the transition from the CR2 block into the CR3 block. The chunk begins in the middle of the CR2 `SUPX` register family and ends in the CR3 `LANEX` analog/DIG analog register family.

## APIs And Data Defined

The API exported by this chunk is a flat set of preprocessor constants:

- `ixDPCSSYS_CR2_*`: DPCS CR2 indirect/register-map offsets. This chunk contains 395 visible CR2 macros.
- `ixDPCSSYS_CR3_*`: DPCS CR3 indirect/register-map offsets. This chunk contains 1,988 visible CR3 macros.

Major CR2 families visible in this range:

- Partial `CR2_SUPX` tail, covering MPLLA/MPLLB analog controls, MPLL power-control/status/timing/calibration registers, spread-spectrum type, clock/reset power-up timings, RTUNE configuration/status, and digital-to-analog override/status outputs.
- `CR2_LANEX` aggregate lane aliases, covering ASIC override/input/output registers, TX/RX power states and power-up timing, TX DCC DAC controls, TX clock alignment and LBERT, RX VCO calibration, CDR/DPLL controls, RX adaptation controls/status, RX statistics, MPHY controls, digital analog override/status registers, and analog TX/RX lane controls.
- `CR2_RAWMEM` ROM/RAM entries at `0xa000` and `0xc000`.
- `CR2_RAWLANEX` raw lane aliases, covering PCS transfer/ATE/PMD/FIFO/BIST controls, FSM status/control, IRQ mask/status/ack, PMA control, TX/RX diagnostics, and loopback/test controls.

Major CR3 families visible in this range:

- `CR3_SUP`, starting at line 7648 after the `addressBlock: dpcssys_cr3_rdpcstxcrind` comment. This block starts at base address `0x0` and covers IDCODE, refclk override, MPLLA/MPLLB override/ASIC inputs, prescaler/supervisor/lane-level controls, analog prescaler/RTUNE/bandgap/switch/MPLL controls, MPLL power-control/status/timing/calibration, clock/reset power-up timing, RTUNE status/configuration, and digital analog override/status outputs.
- Per-lane `CR3_LANE0` through `CR3_LANE3` blocks. The even-numbered visible lane shapes differ by lane: lanes 1 and 2 include the fuller RX/adaptation/statistics/MPHY/analog RX set, while lanes 0 and 3 have shorter visible RX and analog coverage in this slice. TX power, TX DCC, TX clock alignment, and LBERT definitions are present for all four lanes.
- `CR3_RAWCMN`, covering common raw controls for MPLL, supervisor analog overrides, PCS raw ID, firmware IDs, SRAM init status, OCLA, and AON common RTUNE/resistance/vref/power-gating values.
- `CR3_RAWLANE0` through `CR3_RAWLANE3`, each with raw PCS/FSM/IRQ/PMA/TX/RX register offsets in a regular lane-strided layout.
- `CR3_RAWAONLANE0` through `CR3_RAWAONLANE3` and `CR3_RAWAONLANEX`, covering always-on lane AFE, RX, DFE, MPLL, fast coefficient/calibration, ADPT, TXRX, stats, CAL, TX, SIGDET, firmware, and lane-common control/status offsets.
- `CR3_SUPX`, a high-address alias of the CR3 supervisor/common space beginning at `0x8000`, mirroring the non-X supervisor naming with `SUPX` prefixes and including MPLL/clock/RTUNE/analog override sections.
- `CR3_LANEX` aggregate lane aliases from `0x9000` through the chunk end, covering ASIC, TX, RX, MPHY, and digital analog override/status registers, ending at `ixDPCSSYS_CR3_LANEX_ANA_TX_OVRD_MEAS`.

Offset values are numeric constants only. This header slice does not define field masks, shifts, access types, reset values, or register sequencing rules.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is the generated register-map order:

1. Continue the already-open `CR2_SUPX` block at `ixDPCSSYS_CR2_SUPX_ANA_MPLLA_CTR3`.
2. Define CR2 `SUPX`, `LANEX`, `RAWMEM`, and `RAWLANEX` offsets.
3. Start the CR3 address block at line 7646 and define CR3 `SUP`, lane, raw common, raw lane, raw AON lane, `SUPX`, and `LANEX` offsets.
4. Stop at the first CR3 `LANEX` analog TX measurement macro.

Runtime control flow is entirely in consumers that include this header and pass these offsets to AMDGPU register access helpers.

## State And Data Effects

This chunk has no direct state effects. It does not allocate memory, mutate driver state, acquire locks, read hardware, or write hardware.

The macros indirectly affect hardware state when used by DPCS/DPCSSYS programming code. The covered registers touch PLLs, spread-spectrum clocking, clock/reset timers, RTUNE, TX/RX lane power states, TX DCC calibration, RX VCO/CDR/DPLL/adaptation, LBERT, MPHY, PCS/FSM/IRQ/PMA raw controls, raw always-on lane calibration and firmware/status paths, and analog override/status surfaces. Wrong constants in this chunk would point register accessors at incorrect offsets within the DPCS indirect address space.

## Dependencies

Visible and inferred dependencies:

- `dpcs_4_2_0_sh_mask.h` is the matching shift/mask companion for field-level definitions. This offset chunk only supplies register addresses.
- AMDGPU display/DCN code that includes DPCS 4.2.0 register headers depends on the `ixDPCSSYS_*` macro names to program DPCS/DPCSSYS hardware through indirect register accessors.
- The file-level include guard, license, and broader generated-header context are outside this chunk but required for safe inclusion in C translation units.
- Hardware register database generation is an external dependency. Source inspection alone cannot prove that a constant matches ASIC documentation or silicon behavior.
- Consumers must combine the correct CR instance (`CR2` versus `CR3`), scope (`SUP`, `SUPX`, `LANE<n>`, `LANEX`, `RAW*`), and matching mask/shift definitions. The namespace encodes those distinctions but does not enforce them.

## Risks And Invariants

- Boundary risk: line 7249 starts at `ixDPCSSYS_CR2_SUPX_ANA_MPLLA_CTR3`; earlier `CR2_SUPX` IDCODE, refclk, MPLLA/MPLLB override, ASIC input, bandgap, and earlier MPLLA analog controls are before this chunk.
- Boundary risk: line 9635 ends at `ixDPCSSYS_CR3_LANEX_ANA_TX_OVRD_MEAS`; additional CR3 `LANEX` analog TX/RX or later register families may follow in the next chunk.
- The CR2 and CR3 blocks reuse many suffixes with different prefixes and sometimes different base ranges. Accidentally substituting `CR2_*` for `CR3_*`, or `SUP*` for `LANE*`/`LANEX*`, would compile but target a different register-map region.
- The generated layout is highly repetitive. Lane instance offsets generally follow predictable strides such as `CR3_LANE1` at `0x11xx`, `CR3_LANE2` at `0x12xx`, raw lanes at `0x30xx` through `0x33xx`, and raw AON lanes at `0x40xx` through `0x43xx`. Copy/generation errors are hard to spot by name alone.
- Aggregate `LANEX` and `RAW*LANEX` aliases sit at separate high ranges (`0x90xx`, `0xe0xx`, `0x70xx`) and are not interchangeable with concrete lane instance registers.
- Many registers are overrides, status, calibration, firmware ID, IRQ, and power/clock controls. Incorrect offsets can break link bring-up, PLL lock, RX adaptation, calibration, interrupt handling, lane power transitions, or diagnostic/test paths.
- Reserved macros are present in analog blocks. Their names expose reserved offsets but not safe access semantics; consumers should not infer writability from the presence of a macro.
- Because these are preprocessor symbols, namespace collisions with other ASIC-family offset headers are possible if incompatible generated headers are included into the same translation unit.

## Unresolved Cross-Chunk References

- The start of the `CR2_SUPX` block is before this chunk, including the address-block comment for CR2 and early `SUPX` supervisor/digital/analog definitions.
- The file prologue, include guard, and any includes or comments explaining generation are outside this range.
- The continuation after `ixDPCSSYS_CR3_LANEX_ANA_TX_OVRD_MEAS` is outside this chunk, so the complete trailing CR3 `LANEX`/later-family coverage cannot be confirmed here.
- Field meanings, masks, shifts, access permissions, reset values, polling requirements, and write sequencing require the matching shift/mask header, consumer code, and hardware documentation.
- This chunk alone cannot identify which call sites consume each macro or which registers are safe for normal driver programming versus diagnostics, bring-up, or firmware-controlled flows.


### chunk_057ec675a980_0005 lines 9636-11973

# Chunk Research: chunk_057ec675a980_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h`
Line range: 9636-11973

## Scope

This chunk is the final large slice of the DPCS 4.2.0 register offset header. It is generated-style preprocessor data for AMD display PHY/DPCS register addressing. There are no functions, structs, enums, storage objects, or executable statements in this range.

The chunk contains 2,326 visible `#define` lines: 2,304 `ixDPCSSYS_*` indirect-register offset macros, 12 `RDPCSPIPE*_RDPCSPIPE_PHY_CNTL6` field shift/mask macros, and 10 `regRDPCSPIPE*_RDPCSPIPE_PHY_CNTL6` physical register aliases or `_BASE_IDX` values. It closes the file with `#endif` at line 11973.

## APIs And Data Defined

The main API exported by this range is a macro namespace of DPCS indirect register offsets:

- `ixDPCSSYS_CR3_*`: the tail of the CR3 `LANEX`, `RAWMEM`, and `RAWLANEX` address space.
- `ixDPCSSYS_CR4_*`: the full `dpcssys_cr4_rdpcstxcrind` address block beginning at line 9796 with base address `0x0`.
- `RDPCSPIPE{0,1}_RDPCSPIPE_PHY_CNTL6__*_{SHIFT,MASK}`: bit-field metadata for `RDPCS_PHY_DPALT_DP4`, `RDPCS_PHY_DPALT_DISABLE`, and `RDPCS_PHY_DPALT_DISABLE_ACK`.
- `regRDPCSPIPE{0..4}_RDPCSPIPE_PHY_CNTL6` and `_BASE_IDX`: physical-register offsets for `RDPCSPIPE_PHY_CNTL6`, with a local note that only two RDPCSPIPE instances really exist.

Major register families and ranges visible in this chunk:

- Lines 9636-9793 finish CR3 generic-lane analog and raw-lane tables: `CR3_LANEX_ANA_*` at `0x90e1-0x90ff`, `CR3_RAWMEM_*` at `0xa000/0xc000`, and `CR3_RAWLANEX_DIG_*` at `0xe000-0xe0c8`.
- Lines 9798-9936 define `CR4_SUP` supervisor/common registers at `0x0000-0x0096`, including ID code, refclk/MPLL overrides, SSC controls, ASIC inputs, analog bandgap/prescaler/RTUNE/MPLL controls, MPLL power control/status/timers/calibration, and analog override outputs.
- Lines 9937-10512 define `CR4_LANE0` through `CR4_LANE3` addressed lane windows at `0x1000-0x13ef`. Lanes 1 and 2 are complete through RX analog registers, while lanes 0 and 3 are smaller visible subsets focused on ASIC/TX/RX-stat/analog TX entries.
- Lines 10513-10564 define `CR4_RAWCMN_DIG_*` common raw registers at `0x2000-0x2040`, including common control, fast flags, clock status, MPLL disable, clock control, init-done flags, bandgap/RTUNE outputs, and AON common configuration.
- Lines 10565-11064 define `CR4_RAWLANE0` through `CR4_RAWLANE3` raw per-lane digital register windows. Each lane has the same 125-entry pattern at stride `0x100`, covering PCS transfer, FSM, IRQ control, PMA transfer, TX/RX control, ATE override, and master MPLL loop registers.
- Lines 11065-11474 define `CR4_RAWAONLANE0` through `CR4_RAWAONLANE3` and `CR4_RAWAONLANEX` always-on lane windows. Each 82-entry block covers AFE/CTLE/DFE calibration offsets, RX adaptation state, slicer control, MPLL coarse tune/status, signal detect, vref/DCC calibration, firmware config, transceiver mode, RX sigdet config, and TX DCC config.
- Lines 11475-11613 define `CR4_SUPX` at `0x8000-0x8096`, a generic or broadcast-style counterpart to `CR4_SUP`.
- Lines 11614-11816 define `CR4_LANEX` at `0x9000-0x90ff`, a generic or broadcast-style counterpart to the per-lane `CR4_LANE*` windows.
- Lines 11817-11943 define `CR4_RAWMEM` and `CR4_RAWLANEX`, with raw memory offsets at `0xa000/0xc000` and generic raw-lane digital offsets at `0xe000-0xe0c8`.

## Control Flow

There is no runtime control flow in this chunk. There are also no preprocessor conditionals inside the requested range except the final `#endif` closing the file-level include guard.

The ordering is register-map order: finish CR3, start and complete the CR4 address block, define per-lane and generic-lane windows, then append RDPCSPIPE field and physical-register aliases. Runtime sequencing, polling, and register write/read control flow live in the AMDGPU display/DPCS consumers that include this header.

## State And Data Effects

This chunk has no direct state effects. It does not read or write hardware, allocate memory, take locks, or mutate driver state.

The constants indirectly control hardware state when consumers use them with AMDGPU register access helpers. Wrong values in this range would redirect DPCS programming for MPLL/reference clock setup, TX/RX power and calibration, CDR/VCO control, RX adaptation and DFE state, interrupt status/clear/masking, signal detect, PMA/PCS transfer, raw memory access, always-on lane status, and DP alternate-mode PHY control.

The `RDPCSPIPE_PHY_CNTL6` field macros define three bits: `DPALT_DP4` at bit 16, `DPALT_DISABLE` at bit 17, and `DPALT_DISABLE_ACK` at bit 18. The register aliases map apparent pipes 0, 2, and 4 to offset `0x2d73`, and apparent pipes 1 and 3 to offset `0x2e4b`, all with base index `2`.

## Dependencies

Visible and inferred dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h` is the matching shift/mask header for DPCS 4.2.0 register fields not defined in this offset chunk.
- AMDGPU display code and generated register access macros depend on the `ixDPCSSYS_*` naming convention to address indirect DPCS registers.
- SOC15 or display register helpers supply the actual base address routing for `regRDPCSPIPE*_RDPCSPIPE_PHY_CNTL6_BASE_IDX 2`; this header only provides offsets and base-index constants.
- Adjacent DPCS version headers, including `dpcs_4_2_2_offset.h` and `dpcs_4_2_3_offset.h`, are related generated register maps and may share consumer patterns while representing different hardware revisions.
- Hardware register database generation is an external dependency. Local source alone cannot prove that each offset matches silicon documentation.

## Risks And Invariants

- Boundary risk: the chunk starts mid-family with `CR3_LANEX_ANA_TX_PWR_OVRD` at line 9636. Earlier CR3 `LANEX` analog and raw-lane definitions are in prior chunks.
- Boundary risk: the file-level include guard start, license, and earlier address blocks are outside this range; only the closing `#endif` is visible at line 11973.
- The `CR4_LANE*`, `CR4_RAWLANE*`, `CR4_RAWAONLANE*`, `CR4_LANEX`, `CR4_RAWLANEX`, and `CR4_RAWAONLANEX` families are highly repetitive. Generation or copy errors are difficult to spot because offsets mostly differ by regular `0x100` or broadcast-window strides.
- Some addressed lane windows are not symmetrical in this chunk: lane 1 and lane 2 contain fuller RX power/VCO/CDR/adaptation/analog RX coverage, while lane 0 and lane 3 visible portions omit many corresponding entries. This may reflect generation data, hardware exposure, or chunk-boundary/file-context decisions and should not be normalized by hand.
- `CR4_SUP` and `CR4_SUPX` are near-duplicates at different address windows. Consumers must choose the correct instance or broadcast/generic form.
- The RDPCSPIPE section is explicitly marked as a hack because only two RDPCSPIPE instances exist, while aliases are provided for pipes 0 through 4. Code that assumes all five are independent could write the same two underlying registers repeatedly.
- `_SHIFT` and `_MASK` values for `RDPCSPIPE_PHY_CNTL6` must stay synchronized with the real register layout. These field macros live in an offset header rather than only in the matching sh/mask header, so duplicate-definition assumptions should be checked before adding new field metadata.
- Macro namespace is global after inclusion. Mixing incompatible ASIC-family DPCS offset headers in one translation unit risks duplicate macro definitions or accidental use of offsets for the wrong hardware revision.

## Unresolved Cross-Chunk References

- Earlier chunks contain the start of `dpcs_4_2_0_offset.h`, the include guard opening, and the earlier CR0-CR3 register blocks that contextualize the CR3 tail visible here.
- The first visible CR3 line is not a block boundary; the preceding `CR3_LANEX_ANA_*` definitions are before line 9636.
- Bit-level meanings for most `ixDPCSSYS_*` registers require the matching `dpcs_4_2_0_sh_mask.h` file and hardware documentation.
- Consumer-side access patterns, sequencing requirements, polling loops, and lock ordering are outside this header and must be resolved in AMDGPU display/DPCS driver code.
- The RDPCSPIPE alias hack likely depends on caller-side pipe-to-instance mapping rules that are not visible in this chunk.

