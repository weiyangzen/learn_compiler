# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_offset.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_7968d19d3e43_0001: lines 1-2406
- chunk_d594692023e6_0002: lines 2407-4793
- chunk_7dc07584b8b0_0003: lines 4794-7215

## Synthesized Findings

### chunk_7968d19d3e43_0001 lines 1-2406

# Chunk Research: chunk_7968d19d3e43_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_offset.h`
Line range: 1-2406

## Scope

This chunk is the opening slice of the generated DPCS 3.1.4 register-offset header. It contains the AMD MIT-style license, opens the `_dpcs_3_1_4_OFFSET_HEADER` include guard, and defines indirect DPCS register offsets for the `dpcssys_cr0_rdpcstxcrind` address block plus the beginning of `dpcssys_cr1_rdpcstxcrind`.

The range is data-only C preprocessor content. It contains no structs, enums, functions, inline helpers, executable statements, `mm*` macros, `reg*` macros, or `*_BASE_IDX` macros. The visible public surface is 2,371 `ixDPCSSYS_*` offset constants, plus the include-guard define. `CR0` contributes 2,062 indirect offsets; `CR1` contributes the first 309 offsets before the chunk ends mid-`CR1_LANE1` register family.

## APIs And Data Defined

- The exported macro API is a flat list of constants named `ixDPCSSYS_<CR_INSTANCE>_<BLOCK>_<REGISTER>` with 16-bit-looking hexadecimal offsets into an indirect DPCS register space.
- The first address block is documented as `dpcssys_cr0_rdpcstxcrind` with base address `0x0`. It starts at `ixDPCSSYS_CR0_SUP_DIG_IDCODE_LO 0x0000` and runs through `ixDPCSSYS_CR0_RAWLANEX_DIG_PCS_XF_TX_OVRD_IN_2 0xe0c8`.
- The second visible address block is `dpcssys_cr1_rdpcstxcrind`, also with base address `0x0`. It starts at `ixDPCSSYS_CR1_SUP_DIG_IDCODE_LO 0x0000` and is still in `CR1_LANE1` when the chunk stops at `ixDPCSSYS_CR1_LANE1_DIG_RX_STAT_SMPL_CNT1 0x1186`.
- `CR0` defines supervisor/common PHY controls: `SUP_DIG` and `SUP_ANA` for ID codes, reference clock overrides, MPLLA/MPLLB dividers, HDMI clock overrides, spread-spectrum settings, power-control status/timers, RTUNE, bandgap, analog status, and override outputs.
- `CR0` defines physical lane groups. `LANE0` and `LANE3` are smaller TX-oriented lane slices, while `LANE1`, `LANE2`, and generic `LANEX` include the fuller RX path: RX power states, VCO calibration, CDR/DPLL controls, adaptation controls/status, RX slicer/DFE offsets, MPHY low-speed controls, analog RX/TX controls, and test/measurement registers.
- `CR0_RAWCMN` exposes shared raw-common controls for MPLL override/bandwidth/SSC, lane FSM extension, SRAM initialization, PCS/FW IDs, AON RTUNE values for lanes 0-7, power-gating overrides, VREF stats, resistor override, and common misc configuration.
- `CR0_RAWLANE0` through `CR0_RAWLANE3` and generic `CR0_RAWLANEX` repeat a PCS/PMA lane register pattern with offsets spaced by `0x100` for concrete lanes and `0xe000` for the generic lane template. These include PCS TX/RX override and PCS input/output registers, RX adaptation ACK/FOM and TX pre/main/post direction registers, FSM calibration/status registers, IRQ/status/clear/mask registers, PMA bridge registers, TX/RX control registers, ATE overrides, and OCLA hooks.
- `CR0_RAWAONLANE0` through `CR0_RAWAONLANE3` and generic `CR0_RAWAONLANEX` repeat an always-on lane pattern for AFE/CTLE/DFE offsets, RX phase adjustment, MPLL coarse tune/disable, adaptation done/status, slicer controls, calibration codes, signal detect controls, DCC calibration, firmware config, lane mode override/input, and TX DCC config.
- `CR0_SUPX`, `CR0_LANEX`, `CR0_RAWLANEX`, and `CR0_RAWAONLANEX` appear to be generic/template address ranges for supervisor and lane programming. They mirror concrete supervisor/lane families at high offsets such as `0x8000`, `0x9000`, `0xe000`, and `0x7000`.
- `CR1` repeats the same early structure as `CR0`: supervisor digital/analog controls, then `LANE0`, then the start of the fuller `LANE1` register family.

## Control Flow

There is no runtime control flow in this chunk. These macros are compile-time constants used by token-pasting register-list and bitfield macros in AMD display code.

The implied consuming flow is:

1. DCN 3.1.4 display resource code includes `dpcs_3_1_4_offset.h` and the matching `dpcs_3_1_4_sh_mask.h`.
2. Link-encoder/resource macros paste symbolic DPCS register names into offset macro names.
3. Direct `reg*`/`mm*` DPCS macros elsewhere in this same header provide MMIO access-register addresses, while the `ix*` constants in this chunk identify the indirect register address values written through those indexed access paths.
4. Driver code writes an indirect DPCS address, reads or writes the paired indirect DPCS data register, and uses the matching shift/mask constants to update fields.

The chunk therefore affects control flow indirectly. A wrong indirect offset can make later link training, PHY power sequencing, PLL programming, adaptation, calibration, or debug/status polling operate on the wrong DPCS internal register.

## State And Data Effects

- The chunk has no mutable state and performs no reads or writes by itself.
- Its constants describe hardware state addresses for DisplayPort/PHY-related DPCS blocks. Consumers can use them to affect reference clock selection, MPLLA/MPLLB programming, HDMI/divider paths, spread-spectrum behavior, bandgap and RTUNE setup, lane power states, TX equalization/termination, RX CDR/DPLL/VCO calibration, adaptation state, MPHY controls, signal detect, DCC calibration, and interrupt status/clear/mask state.
- Repeated lane families encode a strong addressing invariant: concrete raw lanes are mostly offset by `0x100`, while generic template ranges use high offsets. Code that computes or compares lane offsets must preserve these generated relationships.
- `CR0` and `CR1` share offset values within their own indirect spaces. For example both start their supervisor block at `0x0000`; the CR instance selector, not the numeric offset alone, distinguishes the target hardware block.
- The include guard opens in this chunk but closes far later in the full file, so this range is not a standalone compilable header.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn314/dcn314_resource.c` directly includes this header and the matching `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`.
- `dcn314_resource.c` builds link-encoder and HPO DP link-encoder register tables using DPCS macros, including `DPCS_DCN31_MASK_SH_LIST` and `DCN3_1_RDPCSTX_REG_LIST`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/dio/dcn31/dcn31_dio_link_encoder.h` supplies the DPCS mask/shift list shape used by the resource file.
- `sources/linux/drivers/gpu/drm/amd/display/dc/hpo/dcn31/dcn31_hpo_dp_link_encoder.h` supplies `DCN3_1_RDPCSTX_REG_LIST(id)`, which references RDPCSTX direct-register names whose `reg*` offsets are defined later in this same header, outside this chunk.
- The matching `dpcs_3_1_4_sh_mask.h` gives field-level shifts and masks for many names mirrored here. This offset chunk alone does not define bit positions or legal field values.
- Neighbor DPCS headers such as `dpcs_3_0_0_offset.h`, `dpcs_3_0_3_offset.h`, and `dpcs_4_2_2_offset.h` show related naming conventions, but this file is the DCN 3.1.4 ASIC contract and should not be mechanically substituted with another version.

## Risks And Invariants

- Exact generated-register-map fidelity is the main invariant. Changing any offset value can silently redirect indirect PHY programming to a different internal register.
- Macro names are part of the API. Token-pasting users depend on prefixes such as `ixDPCSSYS_CR0_`, instance numbers, lane numbers, and suffixes such as `_OVRD_IN`, `_ASIC_IN`, `_STAT`, `_IRQ_CLR`, and `_BASE`-like variants staying exact.
- `CR0`, `CR1`, and later `CR2` reuse many numeric offsets. Duplicate offset values across CR instances are expected and must not be treated as collisions without the instance prefix.
- Gaps in offset sequences are expected. Examples include supervisor gaps around `0x0023`, MPLL power-control gaps, lane gaps between TX/RX/ANA subgroups, and calibration/status ranges. A dense-range checker would produce false positives.
- Generic `X` ranges such as `LANEX`, `RAWLANEX`, `RAWAONLANEX`, and `SUPX` are intentional generated templates, not accidental duplicates of concrete lanes.
- The visible chunk ends inside `CR1_LANE1_DIG_RX_STAT`. A chunk-local completeness check would falsely report the `CR1_LANE1` family as truncated unless it accounts for the next chunk.
- The direct MMIO `reg*` offsets for RDPCSTX and DPCSSYS indexed access registers are not visible in this range. Consumers usually need both the direct register access path and the indirect `ix*` offsets.
- Manual edits to generated headers are high risk because the matching shift/mask header and resource-table macros must remain in sync with these names.

## Unresolved Cross-Chunk References

- Lines after 2406 continue `CR1_LANE1` beginning with `ixDPCSSYS_CR1_LANE1_DIG_RX_STAT_STAT_CNT_0 0x1187`, then define the rest of `CR1`, all of `CR2`, direct `reg*` DPCS/DCIO/UNIPHY/RDPCSTX/RDPCSPIPE/PWRSEQ display-decode offsets, and the closing `#endif`.
- The full `dpcssys_cr1_rdpcstxcrind` and `dpcssys_cr2_rdpcstxcrind` blocks are outside this chunk, so CR instance symmetry cannot be verified from this slice alone.
- Direct access macros such as `regRDPCSTX0_RDPCSTX_PHY_CNTL6` are outside this chunk but are used by resource code that also depends on DPCS field masks.
- Field-level behavior is unresolved here and must be read from `dpcs_3_1_4_sh_mask.h`.
- The generated source database or script that produced these offsets is not visible, so the reasons for specific gaps, generic-template ranges, and lane-specific omissions remain external to this chunk.


### chunk_d594692023e6_0002 lines 2407-4793

# Chunk Research: chunk_d594692023e6_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_offset.h`
Line range: 2407-4793

## Scope

This chunk is a middle slice of the generated AMD DPCS 3.1.4 register-offset header. It contains preprocessor constants for DPCSSYS CR1 and CR2 register offsets used by DCN 3.1.4 display PHY code.

The range is data-only C preprocessor content. It defines no functions, structs, enums, inline helpers, storage objects, or executable statements. The visible API surface is 2,383 `#define` constants whose names encode DPCS register blocks and whose values encode indirect register offsets.

The chunk starts inside the CR1 lane 1 register list at `ixDPCSSYS_CR1_LANE1_DIG_RX_STAT_STAT_CNT_0` and ends inside the CR2 lane 3 receive-statistics list at `ixDPCSSYS_CR2_LANE3_DIG_RX_STAT_STAT_CNT_2`.

## APIs And Data Defined

- Macro pattern: `ixDPCSSYS_<CR instance>_<lane/common/sup block>_<DIG/ANA>_<register_name>`.
- Macro values are integer register offsets, formatted as 16-bit hex constants such as `0x1187`, `0x2000`, `0x9000`, and `0xe0c8`.
- CR1 content accounts for 1,753 visible macros. It covers the tail of `CR1_LANE1`, full or large lane groups for `CR1_LANE2`, `CR1_LANE3`, `CR1_LANEX`, raw common and raw lane blocks, always-on raw lane blocks, and the `CR1_SUPX` supervisor-like alias block.
- CR2 content accounts for 630 visible macros. It begins at the `dpcssys_cr2_rdpcstxcrind` address block and covers `CR2_SUP`, `CR2_LANE0`, `CR2_LANE1`, `CR2_LANE2`, and the opening part of `CR2_LANE3`.
- Lane digital offset families include ASIC override/input/output registers, TX power-control state and timing registers, DCC DAC/bank controls, TX clock alignment, LBERT controls, RX power/VCO calibration/CDR/DPLL/adaptation/statistics groups, MPHY RX controls, and digital-to-analog override/status registers.
- Lane analog offset families include TX override measurement, TX power override, alternate bus, ATB measurement, DCC DAC/control, termination code/control, TX override clock, TX misc/reserved registers, and for full RX-capable lanes, RX clock/CDR/slicer/power/squelch/calibration/ATB measurement registers.
- CR1 raw common offsets cover common control, MPLLA/MPLLB override and SSC control, lane FSM extension, MPLL state, TX calibration, SRAM init, OCLA, common AON RTUNE values for lanes 0-7, common SRAM/power/supervisor/resistance/reference/misc controls, and firmware/PCS ID-code registers.
- CR1 raw lane offsets cover per-lane PCS transfer interfaces (`PCS_XF_*`), RX adaptation handshakes and FOM, TX pre/main/post direction registers, lane numbering, ATE override, RX EQ override, FSM override/status/calibration/adaptation controls, lane reset/protocol controls, power controls, LBERT/BIST/PRBS/debug/status registers, and late ATE override extensions.
- CR1 raw always-on lane offsets cover AFE/CTLE/DFE offsets, RX IQ/phase/slicer/adaptation status, MPLL tune and disable state, common calibration status, LOS/signal-detect controls, RX override outputs, RX DCC calibration codes, TX DCC bank/control/status, and related lane statistics.
- `LANEX`, `RAWLANEX`, `RAWAONLANEX`, and `SUPX` groups are aggregate or indexed aliases with distinct offset ranges (`0x9000`, `0xe000`, `0x7000`, and `0x8000` respectively), not duplicates of the numbered lane symbols.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is generated textual ordering by address block and offset.

The typical consuming flow is indirect:

1. DCN 3.1.4 resource code includes this offset header and the companion DPCS shift/mask header.
2. Register access tables or token-pasting MMIO helper macros refer to `ixDPCSSYS_*` names for the register address portion of a hardware access.
3. The matching `DPCSSYS_*__FIELD__SHIFT` and `_MASK` constants from `dpcs_3_1_4_sh_mask.h` provide bitfield layout for the same register names.
4. Caller code performs the actual read, write, poll, or read-modify-write operation through AMD display register helpers; this header only supplies compile-time offsets.

Because of that structure, this chunk influences behavior only by binding symbolic register names to the intended DPCS indirect offsets. A wrong constant can redirect otherwise-correct MMIO helper code to a different lane, common block, or analog/PHY control register.

## State And Data Effects

- The chunk itself has no mutable state and performs no hardware I/O.
- Its constants describe hardware state addressability for DPCS CR1 and CR2 PHY blocks.
- CR1 lane state represented here includes lane 1 RX statistics/analog tail registers, full lane 2 TX/RX control and adaptation state, lane 3 TX-oriented and RX-stat subset state, lane alias `LANEX`, raw lane PCS/FSM/debug state, raw always-on analog/adaptation state, and supervisor/MPLL/RTUNE state.
- CR2 state represented here includes supervisor/MPLL/RTUNE state plus lane 0, lane 1, lane 2, and partial lane 3 register offsets. Lane 0 and lane 3 expose reduced TX and RX-stat/TX-analog subsets in this chunk, while lanes 1 and 2 expose fuller TX/RX power, calibration, adaptation, statistics, and analog RX/TX sets.
- Repeated offset patterns are intentional. Numbered lanes generally advance by `0x100` within an instance, while CR1 aggregate aliases use higher ranges such as `0x7000`, `0x8000`, `0x9000`, and `0xe000`.
- The same numeric offsets appear under CR1 and CR2 because each CR instance is a separate address block. The prefix is part of the API contract and cannot be ignored.

## Dependencies

- Direct known local includer: `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn314/dcn314_resource.c`, which includes both `dpcs/dpcs_3_1_4_offset.h` and `dpcs/dpcs_3_1_4_sh_mask.h`.
- Required companion header: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`, which defines the field shifts and masks for the register names whose offsets are listed here.
- This file is protected by the `_dpcs_3_1_4_OFFSET_HEADER` include guard declared near the file prologue outside this chunk.
- Runtime users depend on AMD display register access helpers and DCN 3.1.4 resource tables outside this chunk. Those helpers are expected to combine generated offset symbols with generated shift/mask symbols.
- The authoritative source for these values is external generated ASIC register data. This header should be treated as generated hardware contract data, not hand-authored logic.

## Risks And Invariants

- Offset fidelity is the main invariant. A single wrong hex value can point reads or writes at the wrong PHY lane, wrong CR instance, or wrong analog/common register.
- Prefix fidelity is also critical. `CR1_*` and `CR2_*` symbols can share the same numeric offset while targeting separate address blocks.
- Lane numbering and alias groups must remain distinct. `LANE2`, `LANEX`, `RAWLANE2`, `RAWLANEX`, `RAWAONLANE2`, and `RAWAONLANEX` are separate hardware views even when their register-name suffixes are similar.
- Some lane groups are visibly asymmetric. For example, CR2 lane 0 and lane 3 expose fewer RX-related offsets than CR2 lanes 1 and 2 in this range. Consumers should not infer that every lane has the full lane 1 or lane 2 register surface.
- Gaps in numeric ranges are meaningful generated omissions, not missing C syntax. Examples include jumps from TX controls to RX statistics or analog blocks where registers are absent for a lane variant.
- Manual edits are high risk because downstream code usually refers to these names through macro expansion. Renaming, reordering, or changing a value can break compilation or silently alter hardware access.

## Unresolved Cross-Chunk References

- Lines before 2407 contain the start of the `CR1_LANE1` register family, including the earlier RX adaptation and RX statistics offsets leading up to `0x1186`.
- The CR1 address-block comment and file prologue are outside this chunk, so the complete CR1 block declaration must be read from earlier lines.
- Lines after 4793 continue `CR2_LANE3_DIG_RX_STAT_*` with `STAT_CNT_3` through `STAT_STOP`, then CR2 lane 3 analog TX offsets and later CR2 raw common/lane families.
- The requested slice includes the transition into `dpcssys_cr2_rdpcstxcrind`, but not the end of the CR2 address block or the file closing include guard.
- Exact runtime programming sequences for these DPCS offsets are outside this chunk. This report identifies the visible compile-time API and likely MMIO dependency path, but not every caller-side register operation.


### chunk_7dc07584b8b0_0003 lines 4794-7215

# Chunk Research: chunk_7dc07584b8b0_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_offset.h`
Line range: 4794-7215

## Scope and Role

This chunk is the tail of the AMD DPCS 3.1.4 offset header. It contains generated-style C preprocessor constants only: symbolic register-offset macros for the CR2 PHY/register-indirect namespace and display-decoded `reg*` offsets for DCIO, RDPCS TX, DPCSSYS CR, UNIPHY reserved macro-control ranges, and panel power sequencing.

The requested range starts mid-family at the end of `ixDPCSSYS_CR2_LANE3` receive-stat/analog-transmit offsets and ends at the file's `#endif`. Earlier line ranges define preceding CR0/CR1 and early CR2 register families; this slice completes CR2 raw/common/lane mappings and then exposes display-decoded register aliases with `_BASE_IDX` metadata.

## Visible API Surface

- `ixDPCSSYS_CR2_LANE3_*` tail offsets cover lane 3 RX statistic counters/control, match controls, stat stop, digital-to-analog TX override outputs, analog TX override/power/measurement registers, term-code controls, DCC DAC registers, ATB registers, and reserved TX registers. The chunk begins at `STAT_CNT_3`, so earlier lane 3 register definitions are outside this slice.
- `ixDPCSSYS_CR2_RAWCMN_*` offsets define the CR2 raw common block from `0x2000` through `0x2040`. Visible groups include common control, MPLLA/MPLLB override and spread-spectrum controls, lane FSM operation extension, MPLL state control, TX calibration code, SRAM init done, OCLA, support analog override, PCS/raw and firmware ID codes, AON common RTUNE RX/TXDN/TXUP values 0-7, AON common SRAM block config, power-gating/support/resistance override inputs/outputs, VREF stats, reference-range override, and miscellaneous config.
- `ixDPCSSYS_CR2_RAWLANE0` through `RAWLANE3` each expose a repeated 125-register digital raw lane map. The repeated set includes PCS transfer TX/RX override inputs/outputs, PCS inputs/outputs, RX adaptation ACK/FOM, TX pre/main/post direction, lane number, reserved slots, ATE override, RX EQ and phase calibration controls, FSM override/status/fast calibration/adaptation registers, IRQ request/clear/mask registers, AUX/ATE/test hooks, RX/TX status and override registers, and late PCS/ATE overrides.
- `ixDPCSSYS_CR2_RAWAONLANE0` through `RAWAONLANE3` each expose an 82-register always-on analog lane map. The repeated set includes AFE attenuation and reference controls, RX power/override, CDR controls/status, DFE tap/gain/rate controls, PI offset and loopback controls, RX status/lock/ALT bus/ATB measurement registers, TX override/power/ATB/DCC/term/equalization registers, and TX DCC configuration.
- `ixDPCSSYS_CR2_RAWAONLANEX` and `ixDPCSSYS_CR2_RAWLANEX` provide lane-X/broadcast-style versions of the always-on and raw lane maps, using high address ranges `0x7000+` and `0xe000+`.
- `ixDPCSSYS_CR2_SUPX_*` defines a shared/broadcast support block with ID code, reference-clock overrides, MPLLA/MPLLB divider/HDMI/SSC/charge-pump overrides, ASIC input mirrors, lane override inputs, AON common tuning and power/resistance/reference controls, AFE/DFE shared controls, regulator/PLL controls, reference and ATB controls, and analog override outputs.
- `ixDPCSSYS_CR2_LANEX_*` defines a shared/broadcast lane-X register group, covering ASIC lane/TX/RX override/mirror registers, TX power-state and DCC controls, RX stat/match controls, analog TX override/status registers, lane analog TX/RX controls, AFE attenuation/reference, RX power/override, CDR, DFE, PI, loopback, ATB, and RX measurement/status offsets.
- `regDC_*`, `regDCIO_*`, `regUNIPHY*`, `regINTERCEPT_STATE`, `regPHY_AUX_CNTL`, and `regAUXI2C_PAD_ALL_PWR_OK` expose display-decoded DCIO/chip offsets. These include generic DC registers, DCIO clock/ref-clock/write-command delay/soft reset, UNIPHYA-C link and channel crossbar controls, UNIPHYD/E channel crossbar controls, pin straps, intercept state, backlight PWM frame-start display select, GSL genlock/swaplock pad controls, GPIO generic/DDC/AUX/DDC power controls, DDC pad control, PHY AUX control, and AUX/I2C pad power-ok status.
- `regRDPCSTX0`, `regRDPCSTX1`, and `regRDPCSTX2` each expose the same 80 macro definitions: register offset plus `_BASE_IDX` for RDPCS TX control, clock, interrupt, PLL update data, CR address/data, SRAM control, scratch/spare, CNTL2, DMCU DPALT block/control registers, PHY control 0-17, PHY fuse 0-3, PHY RX load value, CNTL3, and PLL update address/data override registers.
- `regDPCSSYS_CR0`, `regDPCSSYS_CR1`, and `regDPCSSYS_CR2` expose display-decoded CR indirect address/data register aliases. Each maps `DPCSSYS_CR_ADDR` and `DPCSSYS_CR_DATA` to the corresponding RDPCS TX CR address/data offsets for that instance.
- `regRDPCSPIPE0_RDPCSPIPE_PHY_CNTL6` and `regRDPCSPIPE1_RDPCSPIPE_PHY_CNTL6` expose one pipe PHY control register each, with matching `_BASE_IDX`.
- `regDCIO_UNIPHY1` through `regDCIO_UNIPHY4` expose repeated `UNIPHY_MACRO_CNTL_RESERVED0` through `RESERVED57` offset pairs. `dpcssys_dcio_dcio_uniphy0_dispdec` is named in comments but has no visible macros in this chunk.
- `regPWRSEQ0_*` and `regPWRSEQ1_*` expose panel/backlight power-sequencer register offsets plus `_BASE_IDX`: GPIO enable/control/mask/data, panel power-sequence control/state/delay/reference-divider registers, backlight PWM control/period/group lock registers, and spare registers.

## Control Flow

There is no executable control flow in this chunk. Including code consumes these macros as compile-time constants when issuing MMIO or indirect register reads/writes.

The implied access flows are hardware sequences, not C logic:

1. CR2 raw/common/lane macros are used as offsets into the DPCS CR-indirect address/data path.
2. `regDPCSSYS_CR{0,1,2}_DPCSSYS_CR_ADDR` and `*_DATA` provide display-decoded aliases for the indirect CR address/data registers.
3. RDPCS TX consumers configure TX control, clocks, PLL-update, CR access, SRAM, PHY control, fuses, DPALT, and override registers per instance.
4. DCIO/GPIO/AUX/DDC/UNIPHY/PWRSEQ consumers use the `reg*` display-decoded offsets with `_BASE_IDX 2` in the normal AMD display register-access helper path.

## State Model

- All state is hardware register state. This header does not allocate storage, define structs, or implement functions.
- `ixDPCSSYS_CR2_*` names are indirect-register offsets, not display-decoded MMIO register names.
- `reg*` names are display-decoded register offsets and most are immediately paired with `<name>_BASE_IDX` constants. In this range, visible `_BASE_IDX` values are consistently `2`.
- Repetition is a central state-model feature:
  - CR2 raw digital lane maps repeat across lane 0, 1, 2, 3, and lane-X.
  - CR2 always-on analog lane maps repeat across AON lane 0, 1, 2, 3, and AON lane-X.
  - RDPCS TX maps repeat across TX0, TX1, and TX2.
  - UNIPHY reserved macro-control blocks repeat across UNIPHY1-4.
  - PWRSEQ maps repeat across PWRSEQ0 and PWRSEQ1.
- Address ranges encode instance spacing. Examples visible in this slice include raw lanes at `0x3000`, `0x3100`, `0x3200`, `0x3300`, lane-X at `0xe000`, AON lanes at `0x4000` through `0x4300`, AON lane-X at `0x7000`, and support/lane-X groups at `0x8000`/`0x9000`.

## Dependencies

- Depends on normal C preprocessor inclusion and the include guard opened earlier in the file; this chunk closes it with `#endif` at line 7215.
- Consumers depend on AMDGPU display register helper conventions that distinguish `ix...` indirect offsets from `reg...` display-decoded offsets and use matching `_BASE_IDX` macros.
- Bitfield interpretation is not in this file. Callers need companion shift/mask headers, hardware tables, or driver register programming code to know which bits inside each offset are meaningful.
- The register names imply dependencies on display hardware blocks: DPCS CR2 PHY/PCS, RDPCS TX, DCIO GPIO/DDC/AUX, UNIPHY, panel power sequencing, and backlight PWM.

## Risks and Edge Cases

- The chunk begins in the middle of `ixDPCSSYS_CR2_LANE3_DIG_RX_STAT_*`; any generated report or parser treating this range as a complete lane 3 family would miss earlier lane 3 offsets.
- The `dpcssys_dcio_dcio_uniphy0_dispdec` address block comment is visible but empty in this range. A block-aware parser must tolerate address-block comments with no following macros before the next block.
- Many repeated families differ only by instance number and address base. Manual edits would be high risk: a one-digit instance/address mismatch can silently direct register access to the wrong lane, TX, UNIPHY, or power sequencer.
- `regDPCSSYS_CR*_DPCSSYS_CR_ADDR/DATA` aliases share offsets with the corresponding `regRDPCSTX*_RDPCS_TX_CR_ADDR/DATA` definitions. This is intentional aliasing, but duplicate-offset validators must account for it.
- `regDCIO_UNIPHY*_UNIPHY_MACRO_CNTL_RESERVED*` names provide no semantic bit meaning. Any driver logic using these registers needs external documentation or companion masks before changing values safely.
- All visible `reg*` `_BASE_IDX` values are `2`; generated access code that assumes another base index would address the wrong register space.
- The final line is `#endif`, so adding generated text after this chunk without preserving guard structure would break or leak definitions.

## Unresolved Cross-Chunk References

- The first visible macros are the tail of a lane 3 RX-stat/analog-TX group; earlier `ixDPCSSYS_CR2_LANE3_*` definitions are in the preceding chunk.
- Companion bitfield definitions for these offsets are outside this file, likely in a related `*_sh_mask.h` header.
- CR0 and CR1 indirect offset families are mostly defined before this chunk; this range only includes CR0/CR1 display-decoded CR address/data aliases and CR2-heavy raw/broadcast groups.
- Any code-level consumers of these macros are outside this header, so this chunk alone cannot determine which offsets are actively used, write-only, read-only, reserved, or firmware-owned.

