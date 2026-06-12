# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_fbbf11a5d38f_0001: lines 1-2471
- chunk_4305f774c370_0002: lines 2472-4858
- chunk_6bcee5f37ef8_0003: lines 4859-7245
- chunk_34371592d8b7_0004: lines 7246-9632
- chunk_0c4b9e03f952_0005: lines 9633-11957

## Synthesized Findings

### chunk_fbbf11a5d38f_0001 lines 1-2471

# Chunk Research: chunk_fbbf11a5d38f_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h`
Line range: 1-2471

## Scope

This chunk is the opening slice of the generated DPCS 4.2.2 register-offset header. It contains the MIT license, opens the `_dpcs_4_2_2_OFFSET_HEADER` include guard, and defines preprocessor constants for DPCS display PHY/control registers. The range is data-only C preprocessor content: it has no functions, structs, enums, inline code, or runtime statements.

The visible address blocks start with direct MMIO-style `reg*` offsets for DPCSSYS CR address/data windows, panel power sequencing, RDPCSTX instances 0-4, DCIO common/chip GPIO, and UNIPHY reserved control ranges. At line 1193 the file switches to indirect `ix*` control-register offsets for `dpcssys_cr0_rdpcstxcrind`; the chunk then covers CR0 supervisor, lane, raw common, raw lane, IRQ, PMA/PCS, and the beginning of raw always-on lane registers. The chunk ends mid-block after `ixDPCSSYS_CR0_RAWAONLANE0_DIG_RX_PHSADJ_LIN`; the next raw AON lane offsets continue outside this requested range.

## APIs And Data Defined

- The exported API surface is a large set of generated macros. Lines 1-2471 contain 2,386 `#define` directives: 1 include-guard macro, 1,108 `reg*` symbols, 1,277 `ix*` symbols, and 554 `*_BASE_IDX` companion symbols.
- `reg<name>` macros define direct register offsets, while `reg<name>_BASE_IDX` selects the generated base segment used by token-pasting register-table macros. In this chunk all visible `*_BASE_IDX` values are `2`.
- `ix<name>` macros define indirect CR indexes, not direct MMIO addresses. They have no `*_BASE_IDX` companion in this range because consumers access them through CR address/data windows such as `regRDPCSTX0_RDPCS_TX_CR_ADDR` and `regRDPCSTX0_RDPCS_TX_CR_DATA`.
- The first five DPCSSYS CR address/data aliases map CR0-CR4 to the same offsets used by each RDPCSTX instance's `RDPCS_TX_CR_ADDR` and `RDPCS_TX_CR_DATA`.
- `PWRSEQ0` and `PWRSEQ1` define panel/backlight GPIO and timing registers: enable/control/mask/value registers, panel power-sequence control/state/delays/reference dividers, PWM control/period/lock, and spare registers.
- `RDPCSTX0` through `RDPCSTX4` each expose the same visible direct-register pattern: top-level control, clock, interrupt control, PLL update data/override address/data, CR address/data, SRAM control, scratch/spare, debug config, PHY control 0-17, PHY fuses, RX load value, DMCU DPALT control registers, DPALT control, and `RDPCS_CNTL3`.
- DCIO common/chip coverage includes generic control, DCIO/ref-clock control, UNIPHY A-E link and channel crossbar controls, write-command delay, pinstraps, intercept state, BL PWM frame-start display select, GSL genlock/swaplock pad controls, soft reset, GPIO masks/A/EN/Y for generic/DDC/HPD/genlock/power-sequence pins, pad strength, AUX control, TX/RX enable, and miscellaneous spare registers.
- UNIPHY instance ranges visible for `DCIO_UNIPHY1` through `DCIO_UNIPHY4` define sequential `UNIPHY_MACRO_CNTL_RESERVED0` through `RESERVED57` offsets for each instance. These names are opaque generated placeholders; their semantics require the matching mask/header or hardware register database.
- CR0 indirect indexes begin with supervisor digital/analog MPLL, SSC, RTUNE, bandgap, power, calibration, and override/status registers. They then enumerate per-lane digital/analog register groups for lanes 0-3 and raw common/raw lane groups with PCS, FSM, IRQ, PMA, TX/RX control, and ATE-related offsets.

## Control Flow

There is no executable control flow in this chunk. It participates in control flow indirectly through macro expansion in AMD display resource setup:

1. `dcn315_resource.c` includes this header with `dpcs_4_2_2_sh_mask.h`.
2. Register-list macros such as `DPCS_DCN31_REG_LIST(id)` and `DCN3_1_RDPCSTX_REG_LIST(id)` token-paste instance names into `regRDPCSTX<id>_*` macros and their `*_BASE_IDX` partners.
3. Resource helper macros such as `SRI`, `SRII`, and `SR` add `BASE(reg..._BASE_IDX)` to the offset and populate register tables for link encoders and HPO DP link encoder state.
4. Runtime display code then uses those populated addresses with register read/write/update helpers.

The `ixDPCSSYS_CR0_*` values follow a different access path: software writes an indirect index through a CR address register and reads or writes data through the paired CR data register. The exact helper path is outside this chunk, but the visible address/data-window macros establish that contract.

## State And Data Effects

- The chunk has no mutable software state and performs no reads or writes by itself.
- Its constants become compile-time inputs for hardware MMIO and indirect PHY/PCS register access.
- Hardware state reachable through visible direct `reg*` consumers includes panel/backlight power sequencing, DDC/AUX/HPD/power GPIOs, UNIPHY link/crossbar setup, DCIO clock/reset/pinstrap state, RDPCSTX clock/control/interrupt/debug state, DisplayPort lane PHY controls, PLL update plumbing, fuses, DPALT controls, and CR address/data windows.
- Hardware state represented by visible `ix*` indexes includes MPLL/SSC/RTUNE calibration, lane TX/RX override and status, RX adaptation/DFE/CTLE/VCO calibration, lane IRQ mask/clear/state, PCS/PMA transfer controls, FSM debug/status, ATE overrides, and the beginning of always-on lane calibration/status registers.
- Numeric offsets and base-index selectors are the key state contract. A wrong offset can still compile but direct later register operations to the wrong display PHY or support register.

## Dependencies

- Direct visible consumer: `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn315/dcn315_resource.c` includes `dpcs/dpcs_4_2_2_offset.h` and `dpcs/dpcs_4_2_2_sh_mask.h`.
- `dcn315_resource.c` defines `DPCS_BASE__INST0_SEG0` through `DPCS_BASE__INST0_SEG5` and matching `DCN_BASE__INST0_SEG*` values. Its generic `BASE()` macro expands through `DCN_BASE__INST0_SEG*`; for this platform the visible DCN and DPCS segment values match, so `BASE(2) + reg...` still resolves against the intended segment.
- `sources/linux/drivers/gpu/drm/amd/display/dc/dio/dcn31/dcn31_dio_link_encoder.h` defines `DPCS_DCN31_REG_LIST(id)` and `DPCS_DCN31_MASK_SH_LIST(mask_sh)`, which consume visible `RDPCSTX` direct offsets and the matching field masks/shifts.
- `sources/linux/drivers/gpu/drm/amd/display/dc/hpo/dcn31/dcn31_hpo_dp_link_encoder.h` defines `DCN3_1_RDPCSTX_REG_LIST(id)`, which consumes `RDPCSTX_PHY_CNTL6` offsets for RDPCSTX instances 0-4.
- The matching field-definition dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`; this chunk only supplies offsets and base selectors, not bit shifts or masks.
- Neighbor DPCS offset headers for other ASIC revisions are comparison points, but this file is the DPCS 4.2.2 contract selected by DCN 3.1.5 resource setup.

## Risks And Invariants

- Numeric fidelity is the primary invariant. Generated offsets, indexes, and instance numbering must not be hand-edited without hardware-register-source validation.
- Every visible direct `reg*` offset in this chunk, except the include-guard macro and `ix*` indirect indexes, is expected to remain paired with a visible `reg*_BASE_IDX` macro. Token-pasting consumers rely on exact names and suffixes.
- Duplicate numeric values are intentional in several places. CR address/data aliases share offsets with RDPCSTX CR address/data registers, and UNIPHY reserved ranges overlap RDPCSTX instance offsets because they are different generated symbolic views over related address windows.
- `ix*` values are not absolute MMIO offsets. Treating them like `reg*` direct offsets would target invalid addresses; they must be used with the corresponding CR address/data indirect access mechanism.
- Instance prefixes are semantically significant. Confusing `RDPCSTX0` through `RDPCSTX4`, `DCIO_UNIPHY1` through `DCIO_UNIPHY4`, CR0 lane numbers, raw lane numbers, or raw AON lane groups can compile while programming the wrong PHY lane or link block.
- The file is an incomplete header within this chunk: the include guard is opened here and the closing `#endif` is much later in the full file.
- The chunk terminates inside `dpcssys_cr0_rdpcstxcrind`, so validators must not assume the final visible CR0 raw-AON-lane group is complete.

## Unresolved Cross-Chunk References

- Lines after 2471 continue `ixDPCSSYS_CR0_RAWAONLANE0_*` starting with `DIG_RX_PHSADJ_MAP`, then the rest of CR0 raw AON lane and subsequent address blocks.
- Later chunks are needed to see CR1-CR4 indirect register maps, any additional DPCS/DPIO/DIG/HPO direct-offset regions, and the final include-guard close.
- Field meanings and legal values for all visible registers require `dpcs_4_2_2_sh_mask.h` and the consuming driver code; this offset chunk alone does not define bit-level semantics.
- The hardware register generator or source database that explains reserved UNIPHY names, CR-index gaps, duplicate offsets, and lane-layout asymmetries is not present in this chunk.
- Runtime sequences for panel power, link encoder setup, HPO DP link programming, PHY calibration, and indirect CR access are implemented outside this header; this chunk only supplies address/index constants.


### chunk_4305f774c370_0002 lines 2472-4858

# Chunk Research: chunk_4305f774c370_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h`
Line range: 2472-4858

## Scope

This chunk is a middle slice of the generated DPCS 4.2.2 register-offset header. It contains C preprocessor `#define` constants for indexed DPCS PHY/register offsets, not executable code. The range starts inside the `CR0_RAWAONLANE0` all-on lane register block at `ixDPCSSYS_CR0_RAWAONLANE0_DIG_RX_PHSADJ_MAP 0x400a`, continues through the end of several CR0 blocks, transitions into CR1 supervisor/lane/raw blocks, and ends one macro into the `CR1_RAWAONLANE3` block at `ixDPCSSYS_CR1_RAWAONLANE3_DIG_AFE_ATT_IDAC_OFST 0x4300`.

The visible content is part of the public macro surface exposed by this header to DCN 3.1.5 display resource code. It has no structs, functions, enums, inline helpers, branches, loops, or runtime statements. The chunk includes 2,383 `#define` lines, all with hexadecimal numeric values.

## APIs And Data Defined

The API surface is a set of `ixDPCSSYS_*` constants. These names encode DPCS instance, register sub-block, lane or pseudo-lane, digital/analog register group, and register name. Consumers use them as compile-time offsets for indexed DPCS register access through the DPCS CR address/data aperture defined elsewhere in this same header.

Major visible groups are:

- `CR0_RAWAONLANE0` through `CR0_RAWAONLANE3` and `CR0_RAWAONLANEX`: all-on lane digital registers for RX adaptation, DFE offsets, slicer control, MPLL status/control, signal-detect calibration, DCC calibration, firmware MM/adaptation/calibration config, lane transceiver mode, and TX DCC config. The lane-specific blocks use offsets `0x4000`-style through `0x4351`; the generic `LANEX` block uses `0x7000`-`0x7051`. This chunk starts after the first ten `RAWAONLANE0` entries, so that block is incomplete in this chunk.
- `CR0_SUPX_DIG` and `CR0_SUPX_ANA`: supervisor/common pseudo-instance registers covering ID code, MPLL override/status, common state, SRAM/init signals, OCLA, power/override signals, AON common RTUNE values, background/VREF/reserved analog controls, RTUNE config/status, and analog override outputs. The visible offsets run in the `0x8000`, `0x8040`, and `0x8080` ranges.
- `CR0_LANEX_DIG` and `CR0_LANEX_ANA`: generic CR0 lane registers for ASIC/override inputs and outputs, TX/RX power control, TX DCC DAC controls, RX VCO calibration, RX alignment/LBERT/CDR/DPLL/adaptation controls, RX status counters, analog TX/RX override outputs, and analog TX/RX measurement/reserved controls. These occupy `0x9000`-`0x90ff`.
- `CR0_RAWMEM_DIG`: two raw memory aliases, `ROM_CMN0_B0_R0 0xa000` and `RAM_CMN0_B0_R0 0xc000`.
- `CR0_RAWLANEX_DIG`: generic raw lane PCS/PMA/ATE/TX/RX control registers from `0xe000` through `0xe0c8`, including PCS transform overrides, PMA transform overrides, TX/RX FSM/control/status, OCLA hooks, and ATE override registers.
- `CR1_SUP_DIG` and `CR1_SUP_ANA`: CR1 supervisor/common registers with the same shape as CR0 supervisor but based at `0x0000`, `0x0040`, and `0x0080`.
- `CR1_LANE0` through `CR1_LANE3`: CR1 lane digital and analog register blocks. Lanes 1 and 2 contain full 171-line digital blocks plus 32-line analog blocks. Lanes 0 and 3 contain shorter visible digital/analog subsets in this chunk, centered on ASIC/TX controls, RX status counters, and TX analog registers.
- `CR1_RAWCMN_DIG`: raw common CR1 registers at `0x2000`-`0x2040`, including common control, MPLLA/MPLLB override controls, lane FSM extension, SRAM init, OCLA, PCS/FW ID codes, AON common RTUNE arrays, power-gating/resistance/reference overrides, and misc config.
- `CR1_RAWLANE0` through `CR1_RAWLANE3`: raw per-lane PCS/PMA/TX/RX control registers using the same `0x3000`-style shape per lane, with stride offsets through `0x33c8`.
- `CR1_RAWAONLANE0` through `CR1_RAWAONLANE2`: full all-on raw lane digital blocks for CR1 at `0x4000`-`0x4251`.
- `CR1_RAWAONLANE3`: only the first visible define, `AFE_ATT_IDAC_OFST 0x4300`, appears before the requested range ends.

The chunk deliberately repeats many register names across CR0/CR1 and lane instances with different prefixes and strided numeric offsets. Within a given lane family, offsets generally advance by `0x100` per lane: for example CR1 raw lane blocks begin at `0x3000`, `0x3100`, `0x3200`, and `0x3300`, while CR1 raw all-on lane blocks begin at `0x4000`, `0x4100`, `0x4200`, and then continue into `0x4300` in the next chunk.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time behavior is macro substitution by the C preprocessor.

The implied consuming flow is:

1. `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn315/dcn315_resource.c` includes `dpcs/dpcs_4_2_2_offset.h` with the matching `dpcs/dpcs_4_2_2_sh_mask.h`.
2. Resource and register-table macros paste or reference DPCS register names to obtain `ixDPCSSYS_*` indexed offsets.
3. Display code uses the DPCS CR address/data registers and DPCS base segment data to read or write the selected PHY/register index.
4. Hardware state changes happen in those consumers, not in this header.

Bad values in this chunk would affect control flow indirectly by causing later read/write helpers to target the wrong DPCS indexed register. Since many blocks are stride-generated and similarly named, copy or generator mistakes could compile cleanly while programming the wrong lane, common block, MPLL, RX adaptation, TX DCC, OCLA, or ATE control.

## State And Data Effects

This chunk has no mutable software state. It defines compile-time numeric constants that represent hardware register offsets.

The hardware state represented by these offsets includes:

- RX adaptation and equalization state: ATT/VGA/CTLE, DFE taps, slicer controls, adaptation done/status, FOM, IQ phase adjust, and calibration codes.
- PLL and common analog state: MPLLA/MPLLB override, bandwidth, SSC, PMIX, BG, RTUNE, VREF, RCAL, SRAM init, and common power/resistance/reference override signals.
- Lane TX/RX state: power-state timing, TX DCC DAC controls, RX VCO/CDR/DPLL controls, link BERT hooks, RX status counters, and ASIC override in/out paths.
- Diagnostic/test state: OCLA, ATE override registers, PCS/PMA transform override registers, firmware ID/config registers, raw memory aliases, and statistics/status registers.

The constants are part of the ABI between generated register headers and the AMD display driver source. Their observable effect occurs only when consumers use them to calculate indexed MMIO accesses.

## Dependencies

- The header is included by `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn315/dcn315_resource.c`, which is the visible DCN 3.1.5 resource consumer for this ASIC register map.
- The paired field definition header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`; this offset chunk alone does not define bit masks or shifts.
- Earlier lines in the same file define the DPCS CR address/data aperture macros such as `regDPCSSYS_CR*_DPCSSYS_CR_ADDR`, `regDPCSSYS_CR*_DPCSSYS_CR_DATA`, and their `*_BASE_IDX` segment selectors. Those are needed to understand how `ixDPCSSYS_*` offsets become actual hardware operations.
- Closely related generated headers such as `dpcs_4_2_0_offset.h`, `dpcs_4_2_3_offset.h`, and `dpcs_3_1_4_offset.h` expose similar symbols and values. They are useful for comparison, but this file remains the DPCS 4.2.2 contract for the including DCN 3.1.5 code.
- Runtime access depends on AMD display register helpers and generated register-table macros outside this chunk. This header only contributes constants.

## Risks And Invariants

- Exact generated-map fidelity is the primary invariant. A one-digit offset error can redirect an indexed register access to a different PHY register without creating a compiler error.
- Prefixes are semantically important. `CR0` versus `CR1`, `LANE2` versus `RAWLANE2`, and `RAWAONLANE2` versus `RAWAONLANE3` are distinct address spaces even when suffix names match.
- Repetition and striding are intentional. The many duplicated suffixes across lanes and instances should not be deduplicated or renamed; token-pasting users may require the exact macro spellings.
- The chunk starts and ends mid-logical-block. `CR0_RAWAONLANE0` is missing its first entries from the previous chunk, and `CR1_RAWAONLANE3` continues after this range. Chunk-local completeness checks must account for those boundaries.
- Some lane blocks in the visible range are shorter than others, especially `CR1_LANE0` and `CR1_LANE3`, because their omitted portions are outside this chunk or not generated in the same shape as full lane blocks. A report or validator should distinguish actual missing macros from range boundaries.
- Offset aliases and gaps can be intentional in generated hardware maps. Sequential numeric checks should allow holes such as control/status subranges and reserved spaces.
- Since these are preprocessor macros, changing a name may break compilation wherever the symbol is referenced, while changing a value may compile but change hardware behavior.

## Unresolved Cross-Chunk References

- Lines before 2472 contain the include guard, DPCS CR aperture definitions, CR0 supervisor/common/lane/raw lane blocks, and the first part of `CR0_RAWAONLANE0`. The missing `RAWAONLANE0` entries before `RX_PHSADJ_MAP` are needed for a complete CR0 all-on lane map.
- Lines after 4858 contain the rest of `CR1_RAWAONLANE3`, later CR instances, file-local special-case RDPCSPIPE defines, and the closing `#endif`.
- The matching `dpcs_4_2_2_sh_mask.h` field masks are outside this chunk, so bit-level semantics for each offset cannot be verified here.
- The generated source database for DPCS 4.2.2 is not visible in this chunk. The reason for any gaps, aliases, pseudo-lane `LANEX`/`SUPX` blocks, and instance-specific omissions must be confirmed against the generator or full-file merged report.
- Actual call sites that read/write these indexed registers are outside this chunk. This report can identify exported offsets and likely hardware domains, but not which registers are programmed during boot, link training, power management, or diagnostics.


### chunk_6bcee5f37ef8_0003 lines 4859-7245

# Chunk Research: chunk_6bcee5f37ef8_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h`
Line range: 4859-7245

## Scope

This chunk is part of a generated AMD DPCS 4.2.2 register offset header. It contains preprocessor offset constants only: no C functions, structs, enums, storage, executable branches, or inline helpers.

The visible API surface is 2,383 `#define` macros named with the `ixDPCSSYS_...` convention. Each macro maps one DPCS indirect register symbolic name to a hexadecimal register index within a DPCS address block. The range starts mid-table at `ixDPCSSYS_CR1_RAWAONLANE3_DIG_AFE_CTLE_IDAC_OFST` and ends mid-table at `ixDPCSSYS_CR2_SUPX_ANA_MPLLA_CTR2`.

## API Surface

The chunk exports register-address macros for two DPCS controller regions:

- CR1 residual groups from the earlier `dpcssys_cr1_rdpcstxcrind` address block: `CR1_RAWAONLANE3`, `CR1_RAWAONLANEX`, `CR1_SUPX`, `CR1_LANEX`, `CR1_RAWMEM`, and `CR1_RAWLANEX`.
- CR2 groups beginning at the visible `// addressBlock: dpcssys_cr2_rdpcstxcrind` comment: `CR2_SUP`, `CR2_LANE0` through `CR2_LANE3`, `CR2_RAWCMN`, `CR2_RAWLANE0` through `CR2_RAWLANE3`, `CR2_RAWAONLANE0` through `CR2_RAWAONLANE3`, `CR2_RAWAONLANEX`, and the beginning of `CR2_SUPX`.

Representative offset ranges visible in this chunk:

- `CR1_RAWAONLANE3`: lines 4859-4939, offsets `0x4301`-`0x4351`.
- `CR1_RAWAONLANEX`: lines 4940-5021, offsets `0x7000`-`0x7051`.
- `CR1_SUPX`: lines 5022-5160, offsets `0x8000`-`0x8096`.
- `CR1_LANEX`: lines 5161-5363, offsets `0x9000`-`0x90ff`.
- `CR1_RAWMEM`: lines 5364-5365, offsets `0xa000` and `0xc000`.
- `CR1_RAWLANEX`: lines 5366-5490, offsets `0xe000`-`0xe0c8`.
- `CR2_SUP`: lines 5495-5633, offsets `0x0000`-`0x0096`.
- `CR2_LANE0`/`LANE3`: compact per-lane tables, each 85 macros ending at `ANA_TX_RESERVED4`.
- `CR2_LANE1`/`LANE2`: full per-lane tables, each 203 macros ending at `ANA_RX_RESERVED1`.
- `CR2_RAWCMN`: lines 6210-6261, offsets `0x2000`-`0x2040`.
- `CR2_RAWLANE*`: four 125-macro raw lane tables, offsets `0x3000`-`0x33c8`.
- `CR2_RAWAONLANE*` and `CR2_RAWAONLANEX`: five 82-macro always-on raw lane tables, offsets `0x4000`-`0x7051`.
- `CR2_SUPX`: lines 7172-7245, offsets `0x8000`-`0x804d`, truncated before the rest of its supervisor analog table.

These are address constants only. Field shifts and masks for the same register names are expected in the paired `dpcs_4_2_2_sh_mask.h` header.

## Register Groups And State

The CR1 always-on lane section exposes analog-front-end and receiver adaptation offsets for raw lane 3 and the generic lane-X instance. The names cover AFE attenuation/CTLE IDAC offsets, RX adaptation IQ/FOM, DFE phase/data/error/bypass offsets, reference levels, phase-adjust tables, MPLLA/MPLLB coarse tuning, adaptation result registers, signal-detect controls, DCC calibration codes, TX DCC bank access, firmware calibration/adaptation configuration, transceiver-mode override/input registers, and TX DCC configuration.

The CR1 `SUPX` group mirrors the supervisor control/status space at the high `0x8000` range. It includes ID code, reference-clock overrides, MPLLA/MPLLB divider and HDMI clock overrides, PLL override words, spread-spectrum peak/step values, charge-pump overrides, supervisor and prescaler overrides, ASIC input observation registers, analog prescaler/RTUNE/bandgap controls, MPLLA/MPLLB analog control/ATB/reserved registers, MPLL power-control status/configuration, clock/reset timing, RTUNE status and counters, TX calibration code, and analog override output views.

The CR1 `LANEX` group defines a generic lane register table at offsets `0x9000`-`0x90ff`. It spans ASIC lane/TX/RX override registers, TX power-state and timing registers, TX DCC and clock-alignment controls, LBERT controls, RX statistic counters and masks, TX/RX analog override inputs/outputs, TX driver controls, TX power-state analog tables, TX impedance/VREG/PLL tuning, RX CDR/PLL/PI/DFE/VGA/CTLE/slicer/DTB/eye-scan/term/calibration controls, RX equalization adaptation control, and RX ATB/reserved entries.

The CR1 raw-memory and raw-lane-X section exposes only two raw memory anchors, `DIG_ROM_CMN0_B0_R0` and `DIG_RAM_CMN0_B0_R0`, followed by raw PCS/XF lane offsets. The raw lane table covers PCS TX/RX override/input/output paths, raw TX control and LBERT-style controls, RX/TX status, PCS/XF interface registers, rate-change and pipe-control registers, PCS status and event flags, training/bypass state, message/request/ack registers, debug bus controls, firmware and standby controls, and a second TX override word.

The CR2 address block begins at line 5493. Its `SUP` group repeats the same supervisor pattern at low offsets `0x0000`-`0x0096`, while `SUPX` begins again at high offsets `0x8000` and is only partly visible in this chunk. The CR2 supervisor state covers PLL/reference-clock control, ASIC input observation, analog controls, MPLL power and lock state, RTUNE state, timing counters, and analog override outputs.

The CR2 lane groups expose per-lane digital and analog state. `LANE0` and `LANE3` are shorter slices that stop at TX analog reserved registers, while `LANE1` and `LANE2` include the full RX analog region through `ANA_RX_RESERVED1`. This asymmetry is visible in the generated offsets and may reflect hardware lane capability/layout rather than source editing.

The CR2 raw common, raw lane, and raw always-on lane groups are generated tables for lower-level PCS/common and analog-front-end paths. They repeat the same register motifs for each lane number, with base offsets changing by lane (`0x3000`, `0x3100`, `0x3200`, `0x3300` for raw lanes and `0x4000`, `0x4100`, `0x4200`, `0x4300` for raw always-on lanes). `RAWAONLANEX` provides the generic high-offset lane-X form at `0x7000`-`0x7051`.

## Control Flow

There is no runtime control flow in this chunk. The only sequencing is generator order:

1. Continue the CR1 register offset tables already opened before this chunk.
2. Emit complete CR1 lane-X/raw-memory/raw-lane-X ranges.
3. Start the visible CR2 `dpcssys_cr2_rdpcstxcrind` address block.
4. Emit CR2 supervisor, lane, raw common, raw lane, raw always-on lane, and partial supervisor-X ranges.

Runtime behavior is entirely external. Driver code will use these offset macros with DPCS register access helpers and with shift/mask macros from the paired mask header when performing reads, writes, and read-modify-write operations.

## Dependencies

- The chunk depends on the enclosing header prologue, include guard, and generated-file metadata outside this line range.
- Field-level interpretation depends on `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`; this offset header alone does not expose bit positions, masks, access widths, reset values, or valid enumerations.
- Consumers must include the ASIC-matched 4.2.2 headers. Similar names exist in `dpcs_4_2_0_offset.h`, `dpcs_4_2_3_offset.h`, and older DPCS headers, but cross-version compatibility cannot be assumed without checking the full generated tables.
- Hardware semantics come from AMD DPCS/DCIO register specifications. Names such as `MPLL_LOCK`, `FSM_STATE`, `RTUNE_DONE`, `PSTATE`, `RX_ADAPT_DONE`, and `TX_DCC_*` imply stateful hardware behavior, but this chunk does not define polling rules, side effects, or timing units.

## Risks

- Boundary risk: line 4859 starts after `ixDPCSSYS_CR1_RAWAONLANE3_DIG_AFE_ATT_IDAC_OFST` on line 4858. A chunk-only consumer sees lane 3 always-on offsets beginning at `0x4301`, not the true first offset `0x4300`.
- Boundary risk: line 7245 ends at `ixDPCSSYS_CR2_SUPX_ANA_MPLLA_CTR2`; `CR2_SUPX_ANA_MPLLA_CTR3` and the rest of the CR2 SUPX analog/supervisor table continue after this chunk.
- Duplicate numeric offsets are intentional across different CR instances and lane-generic groups. For example CR1 and CR2 raw always-on lane 3 both use offsets in the `0x4300` range under different macro prefixes. Code that strips the CR/lane prefix could create collisions.
- Generated-header drift risk: these offsets must remain synchronized with the paired shift/mask header and the ASIC register spec. Incorrect offsets compile cleanly but can direct register writes to the wrong hardware state.
- Lane-layout risk: CR2 `LANE0` and `LANE3` contain fewer visible offsets than `LANE1` and `LANE2`. Downstream code should not assume every lane table has the same terminal register or count.
- Reserved-register risk: many `*_RESERVED*` offsets are exposed. Their presence preserves layout but does not mean software may safely write arbitrary values to them.
- Semantic risk: this file names register addresses but not access permissions. Status-like registers, override inputs, firmware controls, calibration controls, and self-clearing or timing-sensitive registers require external driver/spec context.

## Unresolved Cross-Chunk References

- Previous chunk: the CR1 address block and the beginning of `CR1_RAWAONLANE3` are outside this slice. In particular, `ixDPCSSYS_CR1_RAWAONLANE3_DIG_AFE_ATT_IDAC_OFST` at offset `0x4300` is immediately before the requested range.
- Next chunk: `CR2_SUPX` continues with `ixDPCSSYS_CR2_SUPX_ANA_MPLLA_CTR3`, additional MPLLA/MPLLB analog controls, MPLL power-control/status registers, RTUNE/clock-reset registers, and later file content.
- Whole-file context: include guard, copyright/generation comments, earlier DCIO/CR0/CR1 offsets, and final epilogue are outside this chunk.
- Integration context: no call sites are visible here, so the report cannot determine which macros are used by AMD DRM display code, which are read-only versus writable, or which require ordered programming sequences.


### chunk_34371592d8b7_0004 lines 7246-9632

# Chunk Research: chunk_34371592d8b7_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h`
Line range: 7246-9632

## Scope

This chunk is a generated-style slice of the AMD DPCS 4.2.2 register offset header. It exports DPCS indirect-register address constants for CR2 and CR3 DisplayPort/PHY register windows. There are no functions, structs, enums, storage objects, executable statements, include directives, or local preprocessor conditionals in this line range.

The range contains 2,383 visible `#define` lines. All visible exports are `ixDPCSSYS_*` indirect-address offsets; no matching `_BASE_IDX` macros appear in this chunk because these are not direct `reg*`/`mm*` SOC register aliases. The chunk starts mid-CR2 support/broadcast analog sequence at `ixDPCSSYS_CR2_SUPX_ANA_MPLLA_CTR3` and stops at the first CR3 generic-lane analog TX measurement register, before the rest of CR3 `LANEX_ANA` and `RAWLANEX` continues.

## APIs And Data Defined

The API surface is a macro namespace consumed by AMDGPU display/DPCS register access code:

- `ixDPCSSYS_CR2_*`: tail of the CR2 indirect register map, covering support/broadcast PLL, generic lane, raw memory, and generic raw-lane offsets.
- `ixDPCSSYS_CR3_*`: beginning and most of the CR3 indirect register map, covering supervisor/common, addressed lanes 0-3, raw common, raw per-lane, always-on per-lane, always-on generic lane, support/broadcast supervisor, and generic lane offsets.
- Numeric values are 16-bit-style indirect offsets such as `0x804e`, `0x9000`, `0xe0c8`, not physical MMIO offsets by themselves.

Major visible register families:

- Lines 7246-7310 finish the CR2 `SUPX` supervisor/broadcast region at `0x804e-0x8096`: MPLLA/MPLLB analog control tails, MPLL digital power-control/status/timer/calibration registers, SSC spread-type controls, bandgap/ref clock power-up timing, RTUNE configuration/status, and analog override/status outputs.
- Lines 7311-7513 define CR2 `LANEX` generic-lane digital and analog windows at `0x9000-0x90ff`: ASIC override/input/output registers, TX/RX power states and timers, DCC controls, RX VCO/CDR/adaptation/status machinery, MPHY controls, analog TX/RX override/status registers, signal-detect overrides, TX DCC override outputs, and analog TX/RX controls.
- Lines 7514-7640 define CR2 `RAWMEM` and `RAWLANEX` windows: raw common ROM/RAM offsets at `0xa000`/`0xc000`, then generic raw-lane PCS transfer, FSM, IRQ, PMA transfer, TX control, RX control, and ATE/master-MPLL loop offsets through `0xe0c8`.
- Lines 7643-7783 start the `dpcssys_cr3_rdpcstxcrind` address block and define CR3 supervisor/common offsets at `0x0000-0x0096`: ID code, refclk and MPLLA/MPLLB overrides, SSC parameters, ASIC inputs, analog bandgap/prescaler/RTUNE/MPLL controls, MPLL power-control/status/timer/calibration, analog DAC outputs, and analog override/status outputs.
- Lines 7784-8359 define CR3 addressed-lane windows. Lanes 0 and 3 expose smaller subsets focused on ASIC, TX power, RX power/VCO, RX status, MPHY, and analog TX entries; lanes 1 and 2 expose fuller digital and analog lane maps through RX analog controls. Address windows use `0x1000`, `0x1100`, `0x1200`, and `0x1300` families.
- Lines 8360-8411 define CR3 `RAWCMN` common raw digital offsets at `0x2000-0x2040`, including common control, fast flags, clock status, MPLL disable/clock control, initialization done flags, bandgap/RTUNE outputs, and always-on common configuration.
- Lines 8412-8911 define CR3 `RAWLANE0` through `RAWLANE3`; each 125-entry raw lane window covers PCS transfer input/output, FSM calibration/adaptation/status registers, IRQ status/clear/mask controls, PMA transfer registers, TX/RX control registers, ATE overrides, and master-MPLL loop control.
- Lines 8912-9321 define CR3 `RAWAONLANE0` through `RAWAONLANE3` and `RAWAONLANEX`; each always-on lane window has an 82-entry pattern for AFE/CTLE/DFE calibration offsets, RX adaptation state, slicer controls, MPLL coarse tune/status, signal detect, vref/DCC calibration, firmware config, transceiver mode, RX signal-detect config, and TX DCC config.
- Lines 9322-9460 define CR3 `SUPX`, the generic or broadcast counterpart to the CR3 supervisor region at `0x8000-0x8096`.
- Lines 9461-9632 define the beginning of CR3 `LANEX`, the generic or broadcast counterpart to the addressed lane windows at `0x9000-0x90e0`.

## Control Flow

There is no runtime control flow. The file content in this range is static preprocessor data emitted in register-map order.

The only ordering semantics are structural:

1. Finish CR2 broadcast/support and generic-lane regions that began before this chunk.
2. Start a new CR3 indirect address block at line 7643.
3. Define CR3 concrete lane and raw lane instances before the `LANEX`/`RAWLANEX` generic forms.
4. Stop mid-CR3 generic-lane analog family at line 9632.

Runtime sequencing, polling, interrupt clearing, calibration ordering, and lock rules are all in consumers that include this header and in the matching field-mask definitions, not in this offset-only chunk.

## State And Data Effects

This chunk has no direct state effects. It does not read or write hardware, allocate memory, mutate driver objects, take locks, or emit code.

The constants indirectly affect hardware state when consumer code uses them with DPCS indirect read/write helpers. Incorrect offsets here could redirect writes or reads for:

- MPLL, SSC, refclk, bandgap, RTUNE, and analog override programming in CR2/CR3 supervisor regions.
- TX/RX lane power-state transitions, power-up timing, DCC controls, clock alignment, and LBERT/test controls.
- RX VCO/CDR calibration, DPLL bounds, adaptation, DFE taps, slicer levels, and status counters.
- Raw-lane PCS/PMA transfer interfaces, FSM fast-calibration controls, and IRQ status/clear/mask registers.
- Always-on lane signal detect, vref/DCC calibration, firmware state, and transceiver mode controls.
- Generic `SUPX`, `LANEX`, `RAWLANEX`, and `RAWAONLANEX` broadcast-style or lane-independent access paths that may affect more than one lane depending on consumer-side addressing rules.

Because the macros are offsets only, bit-level write semantics such as status-only fields, write-one-to-clear bits, reserved bits, and field widths must be resolved from the matching shift/mask header and hardware documentation.

## Dependencies

Visible and inferred dependencies:

- The file-level include guard, license, direct `regDPCSSYS_CR*_DPCSSYS_CR_ADDR/DATA` aliases, and earlier address blocks are outside this chunk but define the larger header context.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h` is the expected matching field shift/mask header for DPCS 4.2.2 registers. This chunk alone does not describe bit positions or masks.
- AMDGPU display and DPCS code depends on the `ixDPCSSYS_*` naming convention for indirect DPCS register access, typically paired with separate address/data register programming for the selected CR instance.
- SOC/display register helpers and ASIC-specific resource tables supply the physical base routing and instance selection. These `ix*` values are not enough to issue MMIO accesses without that surrounding access path.
- Adjacent DPCS revision headers, such as `dpcs_4_2_0_offset.h` and other `dpcs_*_offset.h` files, are related generated maps. Consumers must include the revision that matches the target ASIC.
- Hardware register database generation is an external source of truth. Local source inspection can describe names and patterns but cannot prove that a numeric offset is correct for silicon.

## Risks And Invariants

- Boundary risk: line 7246 starts in the middle of `CR2_SUPX_ANA_MPLLA_*`; `MPLLA_MISC`, `MPLLA_OVRD`, `MPLLA_ATB`, and `MPLLA_CTR1/2` are immediately before the chunk.
- Boundary risk: line 9632 is only the first CR3 `LANEX_ANA_*` register. The remaining `LANEX_ANA` RX/TX analog registers and CR3 `RAWLANEX` definitions follow after this chunk.
- The CR3 block is highly repetitive across `LANE0`-`LANE3`, `RAWLANE0`-`RAWLANE3`, and `RAWAONLANE0`-`RAWAONLANE3`. Generation mistakes are hard to spot because many names differ only by lane number and offsets mostly follow regular `0x100` strides.
- Lanes 0 and 3 expose smaller addressed-lane subsets than lanes 1 and 2 in this chunk. That asymmetry should not be normalized by hand without checking neighboring chunks and the generated register database.
- `SUP` versus `SUPX`, `LANE*` versus `LANEX`, `RAWLANE*` versus `RAWLANEX`, and `RAWAONLANE*` versus `RAWAONLANEX` are distinct namespaces with similar suffixes. Consumer code must choose addressed-instance or generic/broadcast forms deliberately.
- `RAW*`, `AON`, and `ANA` names imply low-level PHY and always-on hardware controls. Incorrect offsets can break link training, lane calibration, power sequencing, signal detection, or interrupt handling in ways that may be platform-specific and difficult to diagnose.
- Macro namespace is global after inclusion. Including incompatible DPCS revision offset headers in the same translation unit can create duplicate definitions or accidental use of offsets for the wrong hardware generation.
- Since there are no `_BASE_IDX` constants in this range, any tool expecting offset/base pairs must treat `ix*` indirect offsets differently from physical `reg*` or `mm*` register definitions.

## Unresolved Cross-Chunk References

- The CR2 address-block comment and the beginning of the CR2 register map are before this range.
- The first visible CR2 macro is not a family boundary; the earlier `CR2_SUPX_DIG` and `CR2_SUPX_ANA_MPLLA` entries determine the complete supervisor/broadcast context.
- The CR3 `regDPCSSYS_CR3_DPCSSYS_CR_ADDR` and `regDPCSSYS_CR3_DPCSSYS_CR_DATA` direct access aliases appear near the top of the file, outside this chunk.
- The CR3 `LANEX_ANA` family continues after line 9632 with additional TX, RX, raw memory, and raw generic-lane definitions.
- The file-level closing `#endif` is outside this chunk.
- Field-level meanings and safe read/write sequences require the matching `dpcs_4_2_2_sh_mask.h` header, AMDGPU display/DPCS consumer code, and hardware documentation.


### chunk_0c4b9e03f952_0005 lines 9633-11957

# Chunk Research: chunk_0c4b9e03f952_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h`
Line range: 9633-11957

## Scope

This chunk is the final slice of the generated AMD DPCS 4.2.2 register offset header. It contains preprocessor constants only: no functions, structs, enums, storage, or executable C statements. The public surface is a set of `#define` macros mapping generated register names to fixed hexadecimal register offsets or base-index values.

The range starts in the middle of the `ixDPCSSYS_CR3_*` indirect-register block, at `ixDPCSSYS_CR3_LANEX_ANA_TX_PWR_OVRD`. It then completes the `CR3` `LANEX_ANA`, `RAWMEM`, and `RAWLANEX_DIG` tail. Lines 9793-11940 contain the complete `// addressBlock: dpcssys_cr4_rdpcstxcrind` block, followed by the local `regRDPCSPIPE*_RDPCSPIPE_PHY_CNTL6` compatibility aliases and the closing `#endif` for the header.

## APIs And Data Defined

- Defines 2,314 macros in this line range: 158 `ixDPCSSYS_CR3_*` offsets, 2,146 `ixDPCSSYS_CR4_*` offsets, and 10 `regRDPCSPIPE*_RDPCSPIPE_PHY_CNTL6*` macros.
- The visible `CR3` tail covers:
  - `CR3_LANEX_ANA_*` analog TX/RX offsets from `0x90e1` through `0x90ff`, including TX power override, ATB/debug taps, TX DCC DAC/control, TX termination controls, RX clock/CDR/SLC/power/squelch/calibration, and RX ATB measurement controls.
  - `CR3_RAWMEM_DIG_ROM_CMN0_B0_R0` and `CR3_RAWMEM_DIG_RAM_CMN0_B0_R0` at `0xa000` and `0xc000`.
  - `CR3_RAWLANEX_DIG_*` offsets from `0xe000` through `0xe0c8`, covering raw lane PCS transfer registers, FSM timing/status, IRQ control and clear registers, PMA transfer registers, TX/RX control registers, and ATE/loopback-related PCS registers.
- The `CR4` address block begins at line 9793 and declares offsets for the `dpcssys_cr4_rdpcstxcrind` indirect register space with base address `0x0`.
- `CR4_SUP_DIG_*` and `CR4_SUP_ANA_*` cover supervisor/common controls at low offsets, including ID code, reference clock overrides, MPLLA/MPLLB divider/HDMI/SSC/charge-pump overrides, ASIC inputs, bandgap, prescaler, RTUNE, MPLL control/status/power timing, SSC generator, clock/reset timing, and analog override/status outputs.
- `CR4_LANE0_*` through `CR4_LANE3_*` define per-lane digital and analog offsets. Lane 1 and lane 2 include the full digital and TX/RX analog register sets; this chunk's lane 0 and lane 3 sections include the digital set and only the TX analog tail visible for those lanes. These groups cover ASIC lane/TX/RX override inputs and outputs, TX power-state and DCC controls, RX stats/matchers, MPHY controls, digital-to-analog override outputs, analog TX controls, and, where present, analog RX controls.
- `CR4_RAWCMN_DIG_*` defines raw common digital offsets for common control, MPLLA/MPLLB override and bandwidth/SSC controls, extended lane FSM operation, MPLL state, TX calibration code, SRAM init status, OCLA, supervisor analog override, PCS/FW ID codes, AON RTUNE values for RX/TXDN/TXUP indexes 0-7, power/resource overrides, VREF status, reference range override, and miscellaneous common configuration.
- `CR4_RAWLANE0_DIG_*` through `CR4_RAWLANE5_DIG_*` define repeated raw-lane register windows at `0x3000`, `0x3100`, `0x3200`, `0x3300`, `0x3400`, and `0x3500`. Each raw lane exposes PCS TX/RX override/input/output registers, RX adaptation acknowledgement/FOM, TX cursor direction registers, lane number, ATE overrides, RX equalization and phase-2 calibration controls, FSM timing/status, IRQ status/clear/mask registers, PMA transfer registers, TX/RX control and OCLA/status registers, and ATE/master-MPLL/loopback-related PCS offsets.
- `CR4_RAWAONLANE0_DIG_*` through `CR4_RAWAONLANE5_DIG_*` define always-on raw-lane offsets around `0x5000`-`0x5551`, including RX/TX RTUNE set/stat fields, RX/TX DCC calibration code, RX adaptation power-on, adaptive monitor configuration, AFE/DFE IQ threshold and adaptation controls, RX/TX calibration scheduling/status, TX DCC configuration/status, TX power state controls, TX training/LBERT controls, TX/RX PMA/PCS status, and scope/status/debug controls.
- `CR4_RAWAONLANEX_DIG_*` defines the lane-X always-on aggregate window around `0x7000`-`0x7051`, mirroring the raw AON lane register families for indexed or broadcast-style access.
- `CR4_SUPX_DIG_*` and `CR4_SUPX_ANA_*` define supervisor-X common digital and analog windows at `0x8000`-`0x8096`, structurally matching the low `SUP` block but at the X-addressed range.
- `CR4_LANEX_DIG_*`, `CR4_LANEX_ANA_*`, `CR4_RAWMEM_*`, and `CR4_RAWLANEX_DIG_*` define indexed lane-X digital/analog, raw memory, and raw-lane-X offsets at `0x9000`-`0xe0c8`, mirroring the per-lane and raw-lane families for indirect indexed access.
- The final `regRDPCSPIPE*_RDPCSPIPE_PHY_CNTL6` macros map logical pipe instances 0, 2, and 4 to offset `0x2d73`, logical pipe instances 1 and 3 to `0x2e4b`, and set all five `_BASE_IDX` values to `2`.

## Control Flow

There is no runtime control flow in this chunk. The header is a compile-time hardware-register map.

The implicit external flow is:

1. AMDGPU/DC code includes this offset header for DPCS 4.2.2 ASIC support.
2. Register access helpers select a concrete DPCS instance, lane, raw lane, lane-X index, or RDPCSPIPE logical instance.
3. Code combines these offset macros with companion base-index macros, shift/mask headers, and MMIO/indirect-register accessors.
4. Hardware observes reads or writes to the selected DPCS register and changes PHY/link, PLL, lane, calibration, IRQ, status, or diagnostic state.

The ordering of macros in this chunk is generated map ordering, not an executable sequence. Similar families repeat across concrete lanes and lane-X aggregate windows, but call sites decide which address family to use.

## State And Data Effects

- The chunk itself mutates no software state and allocates no memory.
- The macros are ABI-like data for hardware programming. Any consumer write using these offsets can affect DPCS PHY state, including PLL configuration, link-lane power state, TX/RX overrides, analog tuning, DCC/RTUNE calibration, interrupt status, loopback/test behavior, and raw diagnostic registers.
- Offset values are dense within many register families but intentionally contain gaps. Examples include `SUP_DIG` gaps around low common controls and raw-lane windows that jump between PCS, FSM, IRQ, PMA, TX control, RX control, and ATE subranges.
- The `LANEX` and `RAWLANEX` names represent indexed or aggregate access patterns and should not be treated as simple aliases for a fixed concrete lane without checking the surrounding access path.
- The RDPCSPIPE tail intentionally aliases five logical pipe names onto two physical offsets, according to the visible comment that RDPCSPIPE has only two instances.

## Dependencies

- Depends on Linux AMDGPU/DC register access infrastructure that interprets `reg*`, `ix*`, and `_BASE_IDX` macros for direct or indirect register reads/writes.
- Depends on companion `dpcs_4_2_2_sh_mask.h` bitfield definitions for fields inside these offset registers. This offset file alone cannot describe bit positions, masks, legal values, reset values, or write semantics.
- Depends on generated AMD hardware register database conventions. Macro names encode the block, instance, sub-block, register name, and addressing style; call sites rely on the generated names remaining stable.
- Depends on the wider file for earlier address blocks and for the include guard opened before this range.
- Cross-version users may compare nearby DPCS 4.2.0 and 4.2.3 offset headers, but this chunk should remain authoritative for DPCS 4.2.2 unless the hardware database is regenerated.

## Risks And Invariants

- Manual edits are high risk. Wrong offsets compile cleanly but can silently target the wrong hardware register.
- The chunk starts mid-`CR3`; merged documentation must include earlier chunks to reconstruct the full `dpcssys_cr3_rdpcstxcrind` map.
- Per-lane repetition is intentional. Apparent duplicates across `LANE*`, `RAWLANE*`, `RAWAONLANE*`, `LANEX`, `RAWLANEX`, and `RAWAONLANEX` should not be deduplicated by hand because different access paths and address windows may be required by hardware.
- Reserved register names and undocumented gaps should remain untouched. Using reserved offsets or filling gaps from pattern inference can program undefined hardware space.
- Analog, PLL, DCC, RTUNE, EQ, termination, power-state, and calibration offsets are electrically sensitive. Bad consumers can break link training, power sequencing, calibration convergence, or signal integrity.
- IRQ status, clear, and mask offsets are behaviorally sensitive. Callers must know whether the underlying register uses write-one-to-clear, read-clear, mask-enable, or mask-disable semantics from the bitfield docs and hardware programming guide.
- The RDPCSPIPE alias hack is a known invariant and risk: logical pipes 2-4 reuse offsets for the only two physical instances. The visible TODO says this should be verified for DCN315, so downstream code should not assume this mapping is universally valid across future display IP revisions.
- The closing `#endif` is part of this line range. Any generated or manual edit above it must preserve the header guard structure.

## Unresolved Cross-Chunk References

- Lines before 9633 contain the beginning and most of the `CR3` block, including the missing `ixDPCSSYS_CR3_LANEX_ANA_TX_OVRD_MEAS` at `0x90e0` and all earlier `CR3` supervisor, concrete-lane, raw common, raw lane, raw AON, supervisor-X, and lane-X definitions.
- The include guard opening and file provenance comments are outside this chunk, so the exact guard macro name and generation metadata are resolved by earlier lines.
- Companion shift/mask definitions are outside this file. They are required to map these offsets to individual bitfields and to understand field widths, reserved bits, reset values, and access side effects.
- Driver call sites are outside this chunk. The exact programming sequences for PLL setup, lane power-up, link training, DCC calibration, RX adaptation, AON tuning, IRQ handling, loopback, and diagnostic reads must be resolved in AMDGPU/DC source files.
- The RDPCSPIPE TODO at lines 11943-11944 leaves an explicit cross-version validation question for DCN315 or related IP: whether two physical RDPCSPIPE instances still justify the logical 0/2/4 and 1/3 alias mapping in DPCS 4.2.2.

