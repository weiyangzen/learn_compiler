# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_offset.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_87d6143bfd4c_0001: lines 1-2703
- chunk_a16899c339aa_0002: lines 2704-5279
- chunk_d4db17e543cd_0003: lines 5280-7855
- chunk_074827f05553_0004: lines 7856-10399
- chunk_57746940138c_0005: lines 10400-12986
- chunk_9a32b8426a9e_0006: lines 12987-15245

## Synthesized Findings

### chunk_87d6143bfd4c_0001 lines 1-2703

# Chunk Research: chunk_87d6143bfd4c_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_offset.h`
Line range: 1-2703

## Scope

This chunk is the opening slice of the generated DCN 3.1.4 register-offset header. It contains the AMD MIT-style license, opens the `_dcn_3_1_4_OFFSET_HEADER` include guard, and defines C preprocessor constants for DCN 3.1.4 display-core register offsets plus companion `*_BASE_IDX` segment selectors.

The range is data-only preprocessor content. It contains no structs, enums, functions, inline helpers, or executable statements. Visible address blocks cover HDA/Azalia indexed and display-space registers, legacy VGA indexed/data aliases, DCCG clocking, DCCG/DC/DMU performance monitors, DMU/DMCU/DMCUB control and interrupts, MMHUBBUB/MCIF/writeback/VGA interface registers, and the beginning of the Azalia controller display-space block. The chunk ends at `regAZALIA_INPUT_CRC1_CONTROL1_BASE_IDX` inside `dce_dc_hda_azf0controller_dispdec`; the rest of that controller block is outside this requested range.

## APIs And Data Defined

- The public API surface is a large set of `#define` constants named mostly with `reg` or `ix` prefixes.
- `reg<REGISTER>` macros describe display register offsets or generated offset values used by MMIO address construction, for example `regDCCG_AUDIO_DTO0_PHASE`, `regDMCUB_CNTL`, `regMCIF_WB0_MCIF_WB_BUF_1_ADDR_Y`, and `regAZALIA_AUDIO_DTO`.
- `reg<REGISTER>_BASE_IDX` macros select the generated base segment used by address-construction macros. In this range the visible base-index values are `0`, `1`, and `2`; most DCCG/DMU/MMHUBBUB/HDA display-space registers use base index `2`, legacy VGA display-space registers use base index `1`, and early controller/page aliases use base index `0`.
- `ix<REGISTER>` macros define indexed-register IDs for VGA, Azalia codec verbs/responses, stream-index windows, endpoint-index windows, sink info, descriptors, and CRC result windows. These indexed macros do not have `*_BASE_IDX` companions because they are offsets within an indirect index/data aperture rather than direct display-space MMIO addresses.
- Lines 1-2703 contain 2,337 `#define` directives: 633 visible `*_BASE_IDX` macros, 1,703 visible register/index constants, and the include-guard macro.
- Several names intentionally share numeric values. Examples include HDA CORB/RIRB status/control/size aliases, immediate-command data/index views, and legacy VGA aliases such as `regCRTC8_IDX`/`regCRTC8_DATA`, `regATTRDW`/`regATTRX`/`regATTRDR`, and `regGENMO_WT`/`regGENS0`/`regGENENB`.

Major visible register families include:

- HDA/Azalia controller and codec index spaces: CORB/RIRB pointers and DMA addresses, immediate command/response windows, sink description fields, input/output CRC result channels, stream latency counters, output endpoint registers 0-7, input endpoint registers 0-7, descriptor entries, root codec parameters, and F2 codec endpoint/input-endpoint controls.
- Legacy VGA and MMHUBBUB VGA access: sequencer, CRTC, graphics, attribute indexed registers, VGA memory page registers, render/sequencer/mode/memory controls, DAC/index/data aliases, per-display VGA controls, VGA source selection, and VGA interface split/control registers.
- DCCG clocking: PHY PLL pixel-rate resync controls, DP/DTB/DSC/DPP/HDMI DTO phase/modulo/parameter registers, DISPCLK/DPPCLK/DPREFCLK/SOCCLK/SYMCLK gate controls, VSYNC latch/counter registers, audio DTO source/phase/module registers, soft reset, and Dentist DISPCLK control.
- DC and DCCG performance monitors: `regDC_PERFMON0_*`, `regDC_PERFMON1_*`, `regDC_PERFMON2_*`, `regDC_PERFMON3_*`, and `regDC_PERFMON4_*` with repeated counter-control/state/value shapes.
- DMU/DMCU/DMCUB: power-gating domain controls, DMCU firmware/RAM access, interrupt status/mask/select registers, master/slave communication registers, secure RBBMIF, RBBMIF timeout/status registers, DMCUB memory regions, inbox/outbox, GPINT, scratch, timer, diagnostic, and fault-address/status registers.
- Interrupt routing: GPU timer snapshot positions, `regDISP_INTERRUPT_STATUS` continuation registers through `CONTINUE25`, and destination registers for DCCG, DMU, DCPG, MMHUBBUB, WB, DCHUB, DPP, MPC, OPP, OPTC/OTG, DIG/DIO/DCIO, HPD, AZ, AUX, DSC, and HPO.
- MMHUBBUB/MCIF/writeback: MCIF writeback buffer manager and buffer-address/size/watermark registers for WB0, outstanding counters, MMHUBBUB memory power/clock/reset/status controls, warmup/client-unit registers, VGAIF controls, and MMHUBBUB performance monitor 3.
- HDA display-space stream/endpoint aperture registers: stream index/data pairs for streams 0-7, endpoint index/data pairs for output endpoints 0-7, `regAZ_CLOCK_CNTL`, Azalia performance monitor 4, and the first part of the Azalia controller block.

## Control Flow

There is no runtime control flow in this chunk. It is a generated register map consumed by C code through macro expansion.

The typical consuming flow is:

1. A DCN 3.1.4 implementation file includes `dcn_3_1_4_offset.h` and the matching `dcn_3_1_4_sh_mask.h`.
2. Register-list macros paste symbolic register names into `reg<name>` and `reg<name>_BASE_IDX`.
3. Helper macros combine the selected base segment with the offset, commonly as `BASE(reg<name>_BASE_IDX) + reg<name>`.
4. The computed addresses are stored in register tables or used by MMIO read/write/update helpers.

This chunk affects runtime behavior indirectly. Incorrect constants can route display initialization, clock programming, interrupt handling, DMUB/DMCUB service access, memory hub setup, writeback, VGA compatibility paths, or Azalia audio programming to the wrong hardware register.

## State And Data Effects

- The chunk has no mutable C state and performs no reads or writes by itself.
- Its constants are compile-time data used to derive hardware MMIO or indirect-index addresses.
- Hardware state reached through consumers includes DCCG clocks and DTOs, DMU/DMCU/DMCUB firmware/control paths, interrupt status and destinations, MMHUBBUB memory and writeback state, VGA compatibility state, HDA/Azalia audio stream/endpoint/controller state, and DC performance counters.
- `*_BASE_IDX` values are part of the address contract. The same numeric offset can target a different hardware segment if paired with a different base index.
- The `ix*` values are state only when paired with the correct index/data aperture; using an endpoint index constant with a stream or controller aperture would address the wrong indirect register.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn314/dcn314_resource.c` includes this header with `dcn_3_1_4_sh_mask.h` and defines `BASE(seg)` from DCN segment constants before expanding register-list macros such as `SR`, `SRI`, and `SRII`.
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn314.c` includes this header and builds DMUB register addresses with `REG_OFFSET_EXP(reg_name) (BASE(reg##reg_name##_BASE_IDX) + reg##reg_name)`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn314/irq_service_dcn314.c` includes this header and uses `SRI`/`SRI_DMUB` macro expansion to populate interrupt enable/ack register addresses.
- `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn314/dcn314_smu.c` uses the same token-paste address construction pattern for generated register names in the DCN314 clock/SMU path.
- The matching field-definition dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`; this offset header does not define bit shifts or masks.
- Absolute address construction depends on generated base segment macros such as `DCN_BASE__INST0_SEG*` in each consumer and helper macros from AMD display register infrastructure.

## Risks And Invariants

- Numeric fidelity is the central invariant. Changing a single offset or base index can silently redirect MMIO access while preserving compilation.
- Offset macros and `*_BASE_IDX` macros must stay paired for token-pasting consumers. This requested chunk ends after a complete pair for `regAZALIA_INPUT_CRC1_CONTROL1`, but it cuts the larger `dce_dc_hda_azf0controller_dispdec` address block in the middle.
- `regGENENB` is a visible legacy VGA alias without a visible `regGENENB_BASE_IDX` partner in this chunk; validators must treat it as a generated exception rather than assuming every `reg*` alias has a base-index macro.
- Duplicate numeric offsets are not automatically errors. Many HDA and VGA symbols are semantic aliases for different views of the same command/status, indexed/data, or compatibility register.
- Instance prefixes encode hardware topology. Confusing stream, endpoint, input-endpoint, perfmon, writeback, or controller instance numbers can compile but program the wrong unit.
- `reg*` and `ix*` namespaces must not be mixed. `reg*` values are used with direct MMIO base segments, while `ix*` values are indirect register indices.
- The include guard opens in this chunk and closes much later in the full file, so lines 1-2703 are not a standalone complete header.
- Manual edits are high risk because this is generated hardware-contract data. Regeneration from the authoritative register database is safer than hand edits unless a downstream patch documents a precise hardware correction.

## Unresolved Cross-Chunk References

- The remainder of `dcn_3_1_4_offset.h` after line 2703 contains the rest of `dce_dc_hda_azf0controller_dispdec`, including later input/output CRC result controls, wall-clock/FIFO/stream/controller registers, additional display blocks, and the closing `#endif`.
- Field-level meanings for all visible registers require `dcn_3_1_4_sh_mask.h`, which is outside this chunk.
- Absolute MMIO addresses require the consumer-specific `DCN_BASE__INST0_SEG*` definitions and `BASE(...)` macro context.
- Runtime behavior is implemented outside this header in DCN314 resource, DMUB, IRQ, clock/SMU, DCCG, DMCUB, MMHUBBUB/writeback, audio, and VGA paths; this chunk only supplies register-address inputs.
- The generator source or hardware register database that explains gaps, aliases, base-index choices, and block ordering is not visible in this chunk.


### chunk_a16899c339aa_0002 lines 2704-5279

# Chunk Research: chunk_a16899c339aa_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_offset.h`  
Line range: 2704-5279

## Scope And Role

This chunk is part of the generated DCN 3.1.4 register offset header for AMD display hardware. It contains preprocessor-only register address definitions and paired `_BASE_IDX` definitions. There are no C functions, structs, executable statements, or runtime branches in this range.

The line range starts in the middle of the Azalia HDA controller/audio register group, covers the Azalia F0 codec root, stream 8-15, and input endpoint 0-7 ranges, then covers DCHUBBUB/VM request offsets, HUBP/HUBPREQ/HUBPRET/cursor/perfmon offsets for instances 0-3, and most DPP0 top/converter/cursor/scaler/color-management offsets. It ends at the beginning of DPP1 top offsets after `regDPP_TOP1_DPP_CRC_VAL_R_G_BASE_IDX`.

The visible API is the macro namespace exported by this header. DCN 3.1.4 display code includes this file and uses macros of the form `reg<REGISTER>` and `reg<REGISTER>_BASE_IDX` to build per-block register tables.

## APIs And Macro Surface

Each register offset appears as a pair:

- `#define regNAME 0x....` provides the register offset within the ASIC register map.
- `#define regNAME_BASE_IDX N` selects the base segment used by local register-list macros.

In this chunk, all visible `_BASE_IDX` values are `2`, except the chunk begins with register offset values from the preceding Azalia block and therefore a naive minimum-value scan sees `2` from `_BASE_IDX` definitions. The register offsets in this range run from the continued Azalia register `regAZALIA_INPUT_CRC1_CONTROL2` at `0x03e0` through `regDPP_TOP1_DPP_CRC_VAL_R_G` at `0x0e32`.

Major exported macro families in this chunk include:

- Azalia audio/HDA continuation: input CRC1, CRC0/CRC1 controls/results, memory power control/status.
- Azalia F0 codec root and audio topology: vendor/device ID, revision, channel count, resync FIFO, function parameters, power/reset/control responses, audio port connectivity, GTC group offsets, and stream/index/data register pairs for streams 8-15.
- Azalia F0 input endpoints 0-7: `AZALIA_F0_CODEC_INPUT_ENDPOINT_INDEX` and `DATA` register pairs.
- DCHUBBUB SDPIF, return path, hubbub, DC perfmon 5, and VMRQ/VM context registers.
- HUBP instances 0-3: surface configuration, flip/control, viewport, blanking, deadline, clock/state, VMID, request/status, cursor, HUBPRET, and perfmon register groups.
- DPP0: DPP top, CNVC config/current cursor, DSCL scaler, and CM color-management register families including gamut remap, output CSC, degamma, regamma, bias/scale, HDR multiplier, shaper LUT, 3D LUT, memory power, and debug registers.
- DPP0 perfmon 10 and the first DPP1 top registers: control, soft reset, and CRC value R/G.

The address-block comments identify hardware blocks and instance bases. Notable block boundaries visible here are `dce_dc_hda_azf0root_dispdec`, `dce_dc_dchubbubl_hubbub_*`, `dce_dc_dcbubp{0,1,2,3}_dispdec_*`, `dce_dc_dpp0_dispdec_*`, and the opening of `dce_dc_dpp1_dispdec_dpp_top_dispdec`.

## Control Flow

There is no executable control flow in the chunk. The only sequencing is textual and matters to the preprocessor:

- The chunk starts mid-block before the `dce_dc_hda_azf0root_dispdec` address-block comment. Earlier Azalia controller definitions are outside this range.
- Register offset and `_BASE_IDX` macros are emitted in adjacent pairs, which lets register-list macros concatenate names such as `reg ## reg_name` and `reg ## reg_name ## _BASE_IDX`.
- Repeated hardware instances are expanded as separate names, such as `HUBP0_*` through `HUBP3_*`, `HUBPREQ0_*` through `HUBPREQ3_*`, `CURSOR0_0_*` through `CURSOR0_3_*`, and `DC_PERFMON6` through `DC_PERFMON9`.
- The chunk ends before the DPP1 CNVC, DSCL, CM, and later DPP1-related register families are defined. Consumers that instantiate `DPP_REG_LIST_DCN30(1)` depend on later lines for the rest of the DPP1 macro set.

At compile time, including C files expand these macros into numeric initializer values. In `dcn314_resource.c`, helper macros such as `SR(reg_name)` and `SRI(reg_name, block, id)` calculate final addresses as `BASE(reg..._BASE_IDX) + reg...`. `dmub_dcn314.c` similarly uses `REG_OFFSET_EXP(reg_name)` to initialize DMUB register tables.

## State And Data

The chunk encodes static hardware register-map data. It does not own mutable state, but it directly affects the static register tables compiled into the DCN 3.1.4 display driver.

Important data patterns:

- Register offsets are small hex constants representing per-block MMIO offsets.
- `_BASE_IDX` constants select segment index `2` for this chunk's DCN display register space. In the DCN 3.1.4 users observed in this repository, segment 2 maps to `DCN_BASE__INST0_SEG2`, commonly defined as `0x000034C0` in resource/IRQ code.
- Hardware instance spacing is represented by separate offsets rather than runtime arithmetic in this header. For example HUBP instances appear at different offset ranges: HUBP0 around `0x05e5`, HUBP1 around `0x06c1`, HUBP2 around `0x079d`, and HUBP3 around `0x0879`.
- HUBP request groups are dense and repeated across instances, while DPP0 CM contains a large LUT/register table surface, especially degamma/regamma/shaper RAM A/B region definitions and 3D LUT data/control offsets.

Because this is generated register data, the correctness contract is exact symbol spelling plus exact numeric constants. A one-token macro-name or address error can silently point a display block at the wrong MMIO register.

## Dependencies

Direct consumers visible in the repository include:

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn314/dcn314_resource.c`, which includes this header together with `dcn_3_1_4_sh_mask.h` and builds register arrays for audio, DPP, HUBP, HUBBUB, hardware sequencing, and related DCN resources.
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn314.c`, which includes this header and expands selected offsets into `dmub_srv_dcn314_regs`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn314/irq_service_dcn314.c`, which includes this header with the matching shift/mask file for DCN 3.1.4 interrupt service setup.

The macro values depend on base-segment definitions supplied by the includers, such as `DCN_BASE__INST0_SEG2`. They also depend on matching field definitions in `dcn_3_1_4_sh_mask.h`; offset macros identify registers while shift/mask macros identify bitfields inside those registers.

The register names are consumed indirectly through shared register-list macros from DCN display code, for example DPP, HUBP, HUBBUB, audio, and hardware-sequencer register lists. Those lists rely on exact macro naming conventions and on each register having both the offset macro and its `_BASE_IDX` companion.

## Risks And Edge Cases

- The chunk starts mid-Azalia block. Any per-file analysis must combine this with the previous chunk to describe the full HDA/Azalia controller coverage and to identify the address-block header for the first visible `AZALIA_INPUT_CRC1_*` and `AZALIA_CRC*` definitions.
- The chunk ends mid-DPP1 block. The visible DPP1 macros are only the first three DPP top registers, so DPP1 completeness must be resolved in the next chunk.
- Generated register headers are brittle to manual edits. Changing only `regNAME` or only `regNAME_BASE_IDX` breaks final address calculation in consumers that combine both macros.
- All visible `_BASE_IDX` values are `2`; if an includer defines segment 2 incorrectly, every register in this chunk resolves to the wrong absolute address while still compiling cleanly.
- Repeated instance blocks are easy to misalign. HUBP/HUBPREQ/HUBPRET/CURSOR instance suffixes encode hardware identity in the macro name, so copy-paste or generator errors can route instance 1-3 operations to instance 0 or to the wrong block.
- The DPP0 CM section exposes many indexed LUT/data registers. Offset mistakes in `*_LUT_INDEX`, `*_LUT_DATA`, RAM A/B region, and 3D LUT controls may produce color-management failures that are hard to diagnose from compile-time checks.
- Adjacent DCN versions carry similar symbol names with `reg` or older `mm` prefixes and sometimes different offsets or field sets. Cross-version reuse without the matching offset and shift/mask header can compile but program incompatible hardware addresses or fields.
- There are no local static assertions or validation checks in this header. Detection of bad data depends on build failures from missing macros, runtime hardware behavior, or external generator/regmap validation.

## Unresolved Cross-Chunk References

- Earlier lines define the file guard, licensing, initial Azalia controller/root endpoint groups, and the beginning of the Azalia block continued at line 2704.
- The address-block context for `regAZALIA_INPUT_CRC1_CONTROL2` through `regAZALIA_MEM_PWR_STATUS` is before this chunk.
- Later lines complete the DPP1 register families and likely continue with additional DPP/OPP/OTG/MPC/ODM or related DCN 3.1.4 blocks needed for full resource initialization.
- The matching bitfield definitions in `dcn_3_1_4_sh_mask.h` are outside this chunk and are required to interpret register contents.
- The source generator or upstream ASIC register database is not visible here. If constants are suspected to be wrong, the authoritative fix likely belongs in generated input data rather than in this header by hand.
- Full behavioral impact requires the consuming register-list macro definitions and constructors outside this chunk, especially `DPP_REG_LIST_DCN30`, `HUBP_REG_LIST_DCN30`, `HUBBUB_REG_LIST_DCN31`, audio register lists, and DMUB register-list macros.


### chunk_d4db17e543cd_0003 lines 5280-7855

# Chunk Research: chunk_d4db17e543cd_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_offset.h`
Line range: 5280-7855

## Scope

This chunk is a generated-style AMD DCN 3.1.4 register offset header slice. It contains preprocessor constants only: no functions, structs, enums, storage, includes, loops, or branches. The practical API is a set of `reg...` register-offset macros and matching `reg..._BASE_IDX` macros consumed by AMD display register table initializers and register access helpers.

The chunk contains 2,384 `#define` entries: 1,192 register offset macros and 1,192 matching base-index macros. Every visible `_BASE_IDX` value in this range is `2`, so the line range is mapping display/OPP/OPTC registers into the same base index namespace while the hex literals identify the per-register offset.

The range starts inside `dce_dc_dpp1_dispdec_dpp_top_dispdec`, covers the rest of DPP1 plus complete DPP2 and DPP3 register-offset groups, then covers OPP/FMT/DPG/OPP pipe groups for instances 0-3, OPP top/DSCRM/perfmon groups, ODM0-ODM3, and the beginning of OTG0 timing registers.

## APIs And Register Surfaces

The exported API pattern is:

- `reg<block>_<REGISTER>`: numeric register offset, such as `0x0e3a` or `0x1b2a`.
- `reg<block>_<REGISTER>_BASE_IDX`: register base selector, consistently `2` in this chunk.

Major surfaces in this chunk:

- DPP1 tail at lines 5280-5285: the chunk begins after the DPP1 top block has already started. It includes `regDPP_TOP1_DPP_CRC_VAL_B_A`, `regDPP_TOP1_DPP_CRC_CTRL`, and `regDPP_TOP1_HOST_READ_CONTROL`.
- DPP1 CNVC/DSCL/CM/perfmon at lines 5288-5961:
  - `CNVC_CFG1` defines surface pixel format, format control, floating-point conversion bias/scale, color keyer registers, alpha LUT, pre-dealpha, pre-CSC matrix coefficients for two banks, coefficient format, pre-degamma, and pre-realpha.
  - `CNVC_CUR1` defines cursor0 control, two cursor colors, and cursor floating-point scale/bias.
  - `DSCL1` defines scaler coefficient RAM access, scaler mode/tap/2-tap controls, manual replication, horizontal and vertical luma/chroma scale ratios and init values, black color, update/autocal, overscan, OTG blanking inputs, recout/MPC sizing, line-buffer format/memory/v-counter state, DSCL memory power, and OBUF control/power.
  - `CM1` defines post-CSC, gamut remap, bias, gamma correction LUTs and RAM A/B regions, blending gamma LUTs and RAM A/B regions, HDR multiplier, memory power, dealpha, coefficient format, shaper LUT/RAM regions, 3D LUT registers, and CM debug index/data.
  - `DC_PERFMON11` defines the DPP1 display perf counter control/state/value registers.
- DPP2 at lines 5964-6653: complete top/CNVC/DSCL/CM/perfmon groups for DPP instance 2. The register schema mirrors the visible complete DPP1 groups but uses `DPP_TOP2`, `CNVC_CFG2`, `CNVC_CUR2`, `DSCL2`, `CM2`, and `DC_PERFMON12` names with offsets starting at the DPP2 base address comments.
- DPP3 at lines 6656-7345: complete top/CNVC/DSCL/CM/perfmon groups for DPP instance 3. The schema mirrors DPP2 with `DPP_TOP3`, `CNVC_CFG3`, `CNVC_CUR3`, `DSCL3`, `CM3`, and `DC_PERFMON13`.
- OPP instance blocks at lines 7348-7673:
  - `FMT0`-`FMT3` expose clamp component registers, dynamic expansion control, format control, bit-depth/dither seeds, clamp control, side-by-side stereo control, 420 memory control, and 422 control.
  - `DPG0`-`DPG3` expose display pattern generator control, ramp control, dimensions, RGB/YUV color values, offset segment, and status.
  - `OPPBUF0`-`OPPBUF3` expose OPP buffer control and 3D parameter registers.
  - `OPP_PIPE0`-`OPP_PIPE3` expose one pipe-control register per instance.
  - `OPP_PIPE_CRC0`-`OPP_PIPE_CRC3` expose CRC control, CRC mask, and three CRC result registers per instance.
- OPP shared blocks at lines 7676-7727:
  - `OPP_TOP` has clock and ABM control offsets.
  - `DSCRM0`-`DSCRM3` provide DSC forward configuration offsets with base addresses stepping by `0x4`.
  - `DC_PERFMON14` defines OPP-level display perf counter control/state/value registers.
- OPTC ODM blocks at lines 7730-7807: `ODM0`-`ODM3` expose OPTC input global control, data source select, data format control, bytes per pixel, width control, input clock control, memory config, and input spare register. The address-block comments show base addresses `0x0`, `0x40`, `0x80`, and `0xc0`.
- OTG0 start at lines 7810-7855: begins the OTG0 timing generator group with horizontal/vertical totals, blanking, sync A, timing control, variable total min/max/mid/control, v-total/vsync nominal interrupt status, trigger A/B controls and manual triggers, force-count-now, flow control, and stereo force-next-eye.

## Control Flow

There is no executable control flow in this header chunk. Runtime sequencing is external and inferred from register grouping:

- DPP setup code can program surface conversion (`CNVC`), scaling (`DSCL`), and color management (`CM`) before feeding OPP/OPTC blocks.
- Color pipeline programming has implicit ordering requirements outside this file: coefficient format and matrix registers must match the mode registers that enable pre-CSC, post-CSC, gamut remap, gamma correction, blending gamma, shaper LUTs, and 3D LUTs.
- LUT-style groups imply indexed access flows: software writes an index/control register, then reads or writes data registers for gamma/shaper/3D LUT contents.
- Scaler programming similarly depends on setting coefficient RAM tap select/data, ratios, initial phases, output sizes, and update controls in a coherent order.
- OPP/FMT/DPG/CRC groups are per-instance and normally follow DPP output selection in display pipe bring-up; CRC control/result registers are read after enabling or sampling the corresponding pipe CRC logic.
- ODM and OTG0 registers are timing/output-composition oriented. Runtime code outside the header decides how ODM data sources, input widths, and OTG timing are programmed for single-pipe, ODM-combine, variable refresh, stereo, trigger, or interrupt flows.

## State Model

The macros are stateless compile-time constants, but they describe mutable hardware state:

- DPP state: pixel format, conversion scales/biases, color keying, cursor colors, scaler ratios/phases, line-buffer configuration, DSCL/OBUF memory power, color matrices, LUT contents, 3D LUT contents, shaper state, HDR multiplier, CM memory power, and debug address/data.
- Perfmon state: `DC_PERFMON11`, `DC_PERFMON12`, `DC_PERFMON13`, and `DC_PERFMON14` describe counter control, counter state, current value, and high/low counter output registers for DPP1-3 and OPP-level monitoring.
- OPP state: output formatter clamp/dither/bit-depth behavior, display pattern generator test state, OPP buffer parameters, pipe control, and CRC masks/results.
- DSCRM state: DSC stream forwarding selection/configuration for instances 0-3.
- ODM state: OPTC input routing, format, width, clock, and memory settings.
- OTG0 state: timing totals, sync/blank positions, v-total control/status, trigger state, forced count sampling, flow control, and stereo eye selection.

All state lives in the GPU display hardware. This header fixes the numeric offsets that compiled driver code will use to address that hardware.

## Dependencies

- Companion field metadata lives in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`; this offset header provides addresses, while the shift/mask header provides bitfield positions and masks.
- DCN 3.1.4 DMUB code includes this file directly: `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn314.c` includes `dcn/dcn_3_1_4_offset.h` and `dcn/dcn_3_1_4_sh_mask.h`.
- DCN 3.1.4 display code under `sources/linux/drivers/gpu/drm/amd/display/dc/.../dcn314/` consumes the generated register namespace through register-list macros and hardware block constructors. Those consumers rely on exact macro spelling and on the offset/header pair staying synchronized.
- The `_BASE_IDX` values depend on AMD display register access helpers that combine a base index with a register offset. This chunk does not define those helpers.
- The address-block comments encode hardware block instance bases (`0x5ac`, `0xb58`, `0x1104`, OPP bases `0x0`/`0x168`/`0x2d0`/`0x438`, ODM bases `0x0`/`0x40`/`0x80`/`0xc0`), but the actual base-address table is outside this chunk.

## Risks And Maintenance Notes

- Generated-header ABI risk is high. A changed hex literal can silently redirect MMIO access while the code still compiles.
- Macro names are part of a token-concatenation API. Renaming, spelling cleanup, or changing instance numbers in names such as `regCM2_CM_3DLUT_DATA` or `regOPP_PIPE_CRC3_OPP_PIPE_CRC_RESULT2` would break register-list macros or select the wrong hardware block.
- The chunk starts mid-DPP_TOP1 and ends mid-OTG0. Treating either edge block as complete would misrepresent the file.
- Repeated DPP2/DPP3 and OPP0-OPP3 schemas are copy-sensitive. A single offset copied from the wrong instance would be difficult to detect without generated-register comparison or hardware testing.
- Intentional offset gaps exist, for example around formatter and OPP buffer groups. Consumers and validators should not infer dense register ranges from adjacent macro names.
- LUT and indexed-register groups have hidden sequencing requirements not represented by offsets alone. Correctness depends on external code using the matching shift/mask definitions and programming order.
- All visible `_BASE_IDX` values are `2`; if a future generated header changes base-index partitioning, consumers that assume a uniform base index for these blocks would need review.

## Unresolved Cross-Chunk References

- The `dce_dc_dpp1_dispdec_dpp_top_dispdec` block starts before line 5280. `DPP_CONTROL`, `DPP_SOFT_RESET`, and the first DPP1 CRC value register are outside this chunk.
- DPP0 and the earlier part of DPP1 are outside this range, so whole-file context is required to compare all DPP instances and confirm whether DPP0/DPP1/DPP2/DPP3 schemas are fully symmetric.
- OTG0 continues after line 7855 with OTG control, interlace, readback, status, counters, snapshot, stereo, and later timing-generator registers. This chunk only covers the beginning of OTG0.
- OPTC/OTG instances beyond ODM0-ODM3 and the rest of timing-generator/output blocks are outside this chunk.
- Bitfield semantics for every register named here are unresolved in this offset-only chunk and must be read from `dcn_3_1_4_sh_mask.h` or downstream hardware block code.
- Runtime users that decide programming order, locking, power gating, blanking constraints, CRC sampling, perfmon selection, and ODM/OTG topology are outside this header.


### chunk_074827f05553_0004 lines 7856-10399

# Chunk Research: chunk_074827f05553_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_offset.h`
Line range: 7856-10399

## Scope

This chunk is a generated-style slice of the DCN 3.1.4 register offset header. It defines preprocessor constants only: register offset macros named `reg*` and matching `reg*_BASE_IDX` macros. There are no functions, structs, enums, storage objects, conditionals, or executable statements in this range.

The range contains 2,392 `#define` lines: 1,196 register offsets and 1,196 matching base-index entries. Every visible `_BASE_IDX` value is `2`, so all registers in this slice are routed through the same SOC15 register base segment expected by the DCN display code.

The chunk begins in the middle of `dce_dc_optc_otg0_dispdec`, covers complete OTG1-OTG3 timing-generator blocks, OPTC/DIO/AUX/link support blocks, full DIG0-DIG2 and DP0-DP2 families, then enters DIG3 and the beginning of DP3. It ends inside `dce_dc_dio_dp3_dispdec` after `regDP3_DP_DPHY_8B10B_CNTL_BASE_IDX`.

## APIs And Data Defined

The public API of this chunk is the macro namespace consumed by AMD display register tables:

- `reg<REGISTER>` gives the register offset value, for example `regOTG1_OTG_H_TOTAL` or `regDP2_DP_LINK_CNTL`.
- `reg<REGISTER>_BASE_IDX` gives the associated base index; all visible entries are `2`.

Major register families visible in this range:

- Partial `OTG0` tail: line 7856 starts at `regOTG0_OTG_CONTROL` and continues through status, count, interrupt, CRC, static-screen, global sync, global update, DRR, DSC start, pipe update, and spare registers.
- Complete `OTG1`, `OTG2`, and `OTG3` blocks: horizontal/vertical timing, trigger controls, flow/stereo controls, interlace, status counters, snapshots, update locks, master enable, vertical interrupts, CRC windows/results, global-synchronization controls, vstartup/vupdate/vready parameters, DRR controls, DTO constants, request control, DSC start position, and pipe update status. The instance offset pattern is regular: `OTG1` begins at `0x1baa`, `OTG2` at `0x1c2a`, and `OTG3` at `0x1caa`.
- OPTC miscellaneous/perfmon support: `GSL_SOURCE_SELECT`, `OPTC_CLOCK_CONTROL`, ODM memory power control/status, a misc spare register, and `DC_PERFMON15` counter/control/value registers.
- DIO I2C and misc globals: DC I2C control/arbitration/interrupt/status, DDC1-DDC5 hardware status/speed/setup, I2C transactions/data, EDID detect/read-request interrupt, DIO scratch registers, ALPM wake status, DIO memory power and clock controls, DIG soft reset, HDMI RX-status timer, generic interrupt message/clear, and link A-F controls.
- HPD0-HPD4 blocks: hotplug interrupt status/control, HPD control, fast-train control, and toggle filter control for five connectors.
- DIO perfmon: `DC_PERFMON16` control/state/value registers.
- DP AUX0-AUX4 blocks: AUX control, software control/status/data, arbitration/interrupt control, LS status/data, DPHY TX/RX controls/status, GTC sync controls/status, and PHY wake control.
- VPG0-VPG3 blocks: generic packet access/data, GSP frame/immediate update controls, generic status, memory power, ISRC access/data, and MPEG info registers.
- AFMT0-AFMT3 blocks: VBI/audio packet controls, audio info, IEC 60958 channel-status words, audio CRC control/result, ramp controls, AFMT status, infoframe control, interrupt status, audio source control, and AFMT memory power.
- DME0-DME3 blocks: DME control and memory control.
- DIG0-DIG3 blocks: front-end control, output CRC, clock/test/random patterns, FIFO controls, HDMI metadata/audio/ACR/VBI/infoframe/generic-packet controls, HDMI GCP/DB controls, AFMT hookup, back-end enable/control, TMDS controls, version, and force-disable. DIG3 is complete in this chunk.
- DP0-DP2 complete blocks and partial DP3 start: link control, pixel format, MSA colorimetry/misc/VBID/timing parameters, video stream control, DP DPHY training/symbol/scrambler/CRC/fast-training controls, secondary packet controls, audio M/N and readback, MST/MSE rate and slot-allocation controls/status, HBR2 pattern controls, DPIA spare, MSO and DSC controls, metadata transmission, ALPM and AUX-less ALPM controls, and GSP controls/status.

## Control Flow

There is no runtime control flow. The preprocessor content is also linear: no `#if`, `#ifdef`, macro computation, or include nesting appears in this requested range.

The ordering follows generated hardware address-block order:

1. Finish the `OTG0` block started before the chunk.
2. Define `OTG1`, `OTG2`, and `OTG3`.
3. Define OPTC misc/perfmon, DIO I2C/misc, HPD0-HPD4, DIO perfmon, and AUX0-AUX4 support registers.
4. Repeat VPG/AFMT/DME/DIG/DP groups for DIG/DP instances 0, 1, and 2.
5. Define VPG3/AFMT3/DME3/DIG3 and begin DP3.

Actual sequencing, polling, locking, and error handling live in consumers that include this header and use these constants with register access helpers.

## State And Data Effects

This chunk has no direct state effects. It does not read or write MMIO, allocate memory, mutate driver structures, take locks, or emit code.

The constants indirectly affect hardware state when included by DCN 3.1.4 code. Wrong offsets or base indices in this range would affect:

- Timing-generator programming for OTG0-OTG3, including display timing, vblank/vsync interrupts, CRC capture, update locking, global sync, DRR, and DSC start positions.
- AUX/I2C/HPD paths used for connector discovery, EDID/DDC, DisplayPort AUX transactions, hotplug interrupts, and PHY wake behavior.
- DIG HDMI/TMDS/AFMT/VPG packet generation and audio metadata for instances 0-3.
- DisplayPort link training, stream setup, MSA programming, secondary data packets, MST/MSE allocation, DSC/MSO, ALPM, and AUX-less ALPM for DP0-DP3.
- DIO global state such as scratch registers, memory/clock/power control, soft reset, link controls, generic interrupts, and perf counters.

## Dependencies

Visible and inferred dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h` supplies the shift/mask definitions paired with these offsets.
- DCN 3.1.4 consumers include this header with the matching shift/mask header, including `display/dc/resource/dcn314/dcn314_resource.c`, `display/dc/irq/dcn314/irq_service_dcn314.c`, and `display/dmub/src/dmub_dcn314.c`.
- AMD display register helper macros and register-list tables depend on the `reg` prefix plus `_BASE_IDX` pairing to build descriptors for SOC15 MMIO access.
- SOC15 display IP base definitions provide the base address selected by base index `2`; this file contributes only per-register offsets.
- Register field semantics, access permissions, side effects, and timing requirements are external to this offset header and must be read from the matching `*_sh_mask.h`, consumer code, and hardware documentation.

## Risks And Invariants

- The `reg<name>` and `reg<name>_BASE_IDX` one-to-one pairing is a critical generated-header invariant. The visible range preserves that count, but two hardware blocks cross chunk boundaries.
- All visible `_BASE_IDX` values are `2`. A single inconsistent base index would make otherwise correct offsets access the wrong MMIO base segment.
- The chunk starts mid-block. Earlier `OTG0` timing registers, including horizontal/vertical totals and trigger setup, are outside this range, while later OTG0 control/status registers are inside.
- The chunk ends mid-block. DP3 offset definitions after `DP_DPHY_8B10B_CNTL` are outside this range, so a local-only view misses the rest of DP3 secondary-packet, MST/MSE, DSC/MSO, ALPM, and status surface.
- Repetition creates copy/generation risk. OTG, AUX, HPD, VPG, AFMT, DME, DIG, and DP instances differ mostly by instance number and offset stride; small errors can compile cleanly but program the wrong hardware register.
- Several registers are global or shared rather than per-pipe, especially DIO misc, I2C, perfmon, and soft-reset/link-control registers. Incorrect offsets there can affect multiple display paths.
- Some registers are status, interrupt, reset, or training controls. Misuse by consumers can cause missed hotplug events, stuck AUX/I2C transactions, failed link training, corrupted audio/infoframes, broken DRR/CRC behavior, or display blanking.
- This offset header must remain synchronized with `dcn_3_1_4_sh_mask.h` and with the resource/IRQ/DMUB tables that choose which register instances exist on DCN 3.1.4 hardware.
- The macro namespace is global after inclusion. Including incompatible ASIC-family offset headers in one translation unit can cause macro redefinition conflicts or accidental use of offsets from the wrong ASIC generation.

## Unresolved Cross-Chunk References

- The start of `dce_dc_optc_otg0_dispdec` is before this range. Lines 7856-8019 only cover the latter part of OTG0.
- The preceding chunk is needed to map the complete OTG0 timing/control surface and to compare OTG0 against the complete OTG1-OTG3 blocks.
- The remainder of `dce_dc_dio_dp3_dispdec` follows this range. This chunk only includes `DP3` from `regDP3_DP_LINK_CNTL` through `regDP3_DP_DPHY_8B10B_CNTL_BASE_IDX`.
- Later chunks are needed for complete DP3, any later DIG/DP instances, and the file-level tail including the final include guard closure.
- Bit-level meanings for every visible register remain unresolved from this offset-only slice; they require the matching `dcn_3_1_4_sh_mask.h`.
- Runtime programming order, required delays, polling loops, and locking are not visible here and must be resolved in DCN 3.1.4 resource, IRQ, link, GPIO/AUX/I2C, and DMUB code.


### chunk_57746940138c_0005 lines 10400-12986

# Chunk Research: chunk_57746940138c_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_offset.h`
Line range: 10400-12986

## Scope

This chunk is a generated AMD DCN 3.1.4 register offset header segment. It contains preprocessor constants, not executable C. The exported API is the `reg...` register-address macro plus its paired `reg..._BASE_IDX` macro for each visible hardware register.

The range starts inside the `dce_dc_dio_dp3_dispdec` block at `regDP3_DP_DPHY_PRBS_CNTL` and ends inside the `dce_dc_hpo_dp_sym32_enc2_dispdec` block at `regDP_SYM32_ENC2_DP_SYM32_ENC_VID_MSA8`. Within the requested lines there are 1190 register-offset macros and 1189 visible base-index macros; all visible base-index values are `2`. The one count mismatch is caused by the chunk ending before `regDP_SYM32_ENC2_DP_SYM32_ENC_VID_MSA8_BASE_IDX` on line 12987.

## Exported API Surface

- `regDP3_*` exposes the tail of DP link 3 register offsets: DPHY PRBS/scrambler/CRC/fast-training controls, secondary data packet controls, audio M/N timestamping, MST MSE controls, MSA timing, MSO, DSC, metadata transmission, ALPM, GSP, AUX-less ALPM, and related status/spare registers.
- `regVPG4_*`, `regAFMT4_*`, `regDME4_*`, `regDIG4_*`, and `regDP4_*` expose the DIG/DP instance 4 path: video packet generator, audio formatter, display metadata engine, HDMI/TMDS/DIG frontend/backend registers, and DP link/stream/DPHY/security/MST/MSA/ALPM registers.
- `regDC_*`, `regDCIO_*`, `regUNIPHY[A-E]_*`, `regPHY*`, `regAUXI2C_*`, and `regINTERCEPT_*` expose DCIO global, chip-level GPIO, reset, power, clock, interrupt, PHY, AUX/I2C, and UNIPHY macro reserved-control address surfaces.
- `regPWRSEQ0_*` and `regPWRSEQ1_*` expose two panel power-sequencer blocks: GPIO power sequencing, BLON/VARY/VDD/VDDIO controls, LP/HPD/AUX controls, I2C slave controls, reset, control/status/debug, and spare registers.
- `regDSC_TOP[0-3]_*`, `regDSCCIF[0-3]_*`, `regDSCC[0-3]_*`, and `regDC_PERFMON17` through `regDC_PERFMON20` expose four DSC engines with top-level control/debug, command interface config, DSCC rate/format/PPS/CRC/debug/memory controls, and per-DSC perfmon registers.
- `regDWB_*` and `regDC_PERFMON21_*` expose writeback 0 top-level controls, debug, capture, scaler/timing, backpressure, warmup, clock, memory control, perfmon, and a large DWB color-processing block with HDR multiplier coefficients, gamut remap matrix coefficients, degamma/OGAM LUT controls/data, and indexed RAM region registers.
- `regDCHVM_*` exposes a small host virtual-memory/IOMMU block: control, memory power, request-cache invalidation, debug, and RIOMMU status registers.
- `regDP_STREAM_ENC[0-2]_*`, `regAPG[0-2]_*`, `regDME[5-7]_*`, `regVPG[5-7]_*`, `regDP_SYM32_ENC[0-2]_*`, `regDP_LINK_ENC[0-1]_*`, and `regDP_DPHY_SYM32[0-1]_*` expose high-performance output DP stream/link path instances. Stream encoders cover clock/input/audio/FIFO/spare controls; APG covers audio packet generation and CRC/status/memory power; DME/VPG cover metadata and generic packets; SYM32 encoder blocks cover video MSA/pixel/SDP/CRC/memory controls; DPHY SYM32 blocks cover VC rate/SAT/test-pattern/error/CRC controls.

## Control Flow And Structure

There is no runtime control flow in this header. The effective structure is a linear register map generated by address block:

- Lines 10400-10524 continue `dce_dc_dio_dp3_dispdec`, which began before this chunk.
- Lines 10526-10878 cover DIG/DP instance 4 satellite blocks and main DP4 register offsets.
- Lines 10880-11512 cover DCIO global/chip/UNIPHY register blocks.
- Lines 11514-11580 cover power sequencer instances 0 and 1.
- Lines 11582-12108 repeat DSC instance blocks 0 through 3, each followed by a dedicated perfmon block.
- Lines 12110-12358 cover writeback 0 top, perfmon, and DWB color-processing registers.
- Lines 12360-12374 cover DCHVM.
- Lines 12376-12956 cover HPO DP stream/link instances 0, 1, and the beginning of instance 2.
- Lines 12958-12986 begin HPO DP SYM32 encoder 2 and stop in its video MSA register sequence.

Consumers use these constants through generated/register-list macros and low-level register helpers. The normal pattern is to pair this file with `dcn_3_1_4_sh_mask.h`: this header supplies register offsets and base-index selectors, while the shift/mask header supplies bitfield positions and masks.

## State And Invariants

- Each complete visible register entry is represented by a register offset macro and a `_BASE_IDX` macro. The chunk boundary splits that invariant for the final `regDP_SYM32_ENC2_DP_SYM32_ENC_VID_MSA8` entry.
- All visible `_BASE_IDX` values are `2`, indicating that this slice maps display/DC register addresses into the same generated base-index domain.
- Address blocks identify hardware subunits and their base addresses in comments. The numeric macro values are the offsets consumed by register access code, not storage variables.
- Repeated instances should remain structurally aligned: DP3/DP4 legacy DIO paths, DSC0-DSC3, PWRSEQ0/1, HPO stream encoders 0-2, APG0-2, VPG5-7, DME5-7, and SYM32 encoder 0/1/partial 2 expose parallel register sets with instance-specific prefixes.
- Stateful hardware exposed by these offsets includes link training and CRC status, DP secondary-data/audio metadata packet state, panel power sequence state, DSC encode/config/debug state, perfmon counter state, DWB capture and color LUT state, VM/IOMMU status, and HPO DP stream/link packet/audio/CRC state.

## Dependencies And Integration

- The file is guarded by `_dcn_3_1_4_OFFSET_HEADER` and is part of the generated ASIC register contract for DCN 3.1.4.
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn314.c` includes both `dcn/dcn_3_1_4_offset.h` and `dcn/dcn_3_1_4_sh_mask.h`, so these macros are available to DMUB DCN 3.1.4 register programming paths.
- Correct use depends on exact token names. Higher-level AMD display code commonly builds register tables by token pasting `reg` prefixes, instance ids, and register names; renaming or deleting a macro can break compilation or table initialization.
- Field-level behavior is external to this file. Bit definitions, enumerated values, write-one-to-clear behavior, sequencing rules, and status interpretation must be taken from `dcn_3_1_4_sh_mask.h`, display implementation code, and hardware documentation.
- The generated offsets must stay synchronized with the same ASIC register database that produced the shift/mask header. Offset/header skew can compile while directing otherwise-correct field updates to the wrong register.

## Risks

- Boundary risk: this chunk starts after the DP3 block header and early DP3 link/MSA/DPHY registers, and it ends before the `_BASE_IDX` for `regDP_SYM32_ENC2_DP_SYM32_ENC_VID_MSA8` plus the rest of SYM32 encoder 2.
- Generated-header drift risk: manual edits or regeneration from a mismatched register database can silently corrupt hardware programming because these values are hardware ABI constants.
- Instance-copy risk: many blocks are repeated with only the instance number changed. A bad generated offset in one DSC, PWRSEQ, APG, VPG, DME, HPO, or UNIPHY instance could be hard to spot by review.
- Register-pairing risk: callers often assume every `reg...` macro has an adjacent `reg..._BASE_IDX` macro. Whole-file consumers are fine, but chunk-local analysis cannot validate the final visible pair because its base-index line is outside the requested range.
- Sequencing risk: this header names registers for state machines such as DP link training, panel power sequencing, DSC, writeback capture, perfmon, DCHVM invalidation/status, audio packet generation, and HPO DP PHY/SYM32 CRC/test controls. Correct ordering, polling, and acknowledge semantics are not visible here.
- Naming/API risk: generated identifiers are the API. Even cosmetic changes to prefixes like `regDP_DPHY_SYM321_*`, `regDC_PERFMON21_*`, or `regDWB_OGAM_RAMB_REGION_*` would break token-pasted consumers.

## Unresolved Cross-Chunk References

- Previous chunk: the `dce_dc_dio_dp3_dispdec` address-block comment, base address `0xc00`, and early DP3 registers from `regDP3_DP_LINK_CNTL` through `regDP3_DP_DPHY_8B10B_CNTL` precede line 10400.
- Previous chunk: the end of DIG3 immediately precedes the DP3 block and is needed to compare the legacy DIG/DP instance 3 shape with the DIG4/DP4 shape visible here.
- Next chunk: `regDP_SYM32_ENC2_DP_SYM32_ENC_VID_MSA8_BASE_IDX` is on line 12987, immediately after this range.
- Next chunk: the rest of `dce_dc_hpo_dp_sym32_enc2_dispdec` continues with HBLANK, SDP/GSP, audio, metadata packet, video MSA/VBID/stream/panel replay, CRC, memory power, and spare registers.
- Next chunk: HPO DP stream/link/DPHY/SYM32 instances after encoder 2, including stream encoder 3 and later blocks, are needed for a complete HPO instance inventory.
- Whole-file merge: this chunk should be reconciled with `dcn_3_1_4_sh_mask.h` and the consuming DCN 3.1.4 register-list code to confirm every offset used by generated tables has a matching field definition and expected instance mapping.


### chunk_9a32b8426a9e_0006 lines 12987-15245

# Chunk Research: chunk_9a32b8426a9e_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_offset.h`
Line range: 12987-15245

## Scope

This chunk is the final slice of the generated DCN 3.1.4 register-offset header. It contains preprocessor `#define` constants for memory-mapped display register offsets and each register's `_BASE_IDX`, not executable C logic. Consumers use these macros through AMDGPU display register helper tables and MMIO access helpers rather than calling APIs defined here.

The range starts inside the `dce_dc_hpo_dp_sym32_enc2_dispdec` address block: line 12987 is only `regDP_SYM32_ENC2_DP_SYM32_ENC_VID_MSA8_BASE_IDX`, whose matching offset macro is in the previous chunk. The range ends at the file's `#endif` on line 15245.

## APIs And Data Defined

The API surface is a generated register-name namespace. Each visible register normally appears as a pair:

- `reg<block>_<register>`: register offset value.
- `reg<block>_<register>_BASE_IDX`: base-index selector used by the AMD display register access layer.

This chunk contains 2,131 `#define reg...` lines: 1 orphan `_BASE_IDX` from the previous block, 1,065 offset macros, and 1,066 base-index macros. Base indices are split between `2` for the HPO DP/HDMI stream encoder area at the beginning of the chunk and `3` for MPC, ABM, DPIA, and HDA/Azalia areas later in the chunk.

Address-block coverage in this chunk:

- Tail of HPO DP SYM32 encoder 2: remaining video MSA, HBLANK, SDP/GSP, audio SDP, metadata packet, stream/VBID/panel replay, CRC, memory-power, and spare registers.
- HPO DP stream encoder 3: clock, input mux, audio control, FIFO status controls, and spare registers.
- APG3, DME8, and VPG8 for HPO DP stream encoder 3: audio packet generator controls/status/CRC/memory power, data-mute engine controls, and generic packet/ISRC/MPEG video packet generator registers.
- HPO DP SYM32 encoder 3: full encoder control, FIFO, double-buffering, pixel format, MSA registers, HBLANK, SDP/GSP packet controls, audio SDP, metadata packet, MSA/VBID/stream/panel replay, CRC, memory-power, and spare registers.
- MPC MPCC0 through MPCC3: top/bottom source selection, OPP assignment, control/state-machine controls, update-lock selection, top/bottom gain, background color, memory power, and status registers.
- MPC MPCC output-gamma blocks `MPCC_OGAM0` through `MPCC_OGAM3`: OGAM controls, LUT index/data/control, RAM A/B start/end/offset/region registers, and gamut remap coefficient/mode registers.
- MPC CFG/OCSC/RMU/perfmon blocks: global clock/reset/CRC/perfmon state, DPP pending status, VUPDATE lock sets, DWB mux, output mux/denorm/clamp, output CSC coefficients for outputs 0-3, RMU mux/control, shaper LUTs, 3D LUT RAM A/B controls, and MPC perfmon counters.
- HPO HDMI stream encoder 0 AFMT, VPG, and DME: HDMI audio formatter info-frame, audio packet, CRC, channel/status, debug, generic-packet, ISRC/MPEG, memory-power, and data-mute engine registers.
- HPO top and DP stream mapper: top-level enable, reset, clock, version, stream-to-link mapper control/status, and stream mux controls.
- HPO perfmon block: HPO clock/performance monitor counter controls, high/low counters, event controls, and test debug/index/data registers.
- OPP ABM0 through ABM3: backlight PWM user/ambient/target/current/final/minimum duty registers, ABM control and lock registers, ACE coefficients/thresholds, histogram/local statistics sampling and results, and master lock.
- DPIA MU RBBMIF: timeout control, timeout disable, and status registers.
- HDA/Azalia controller 1, endpoint 1, and input endpoint 1: CORB/RIRB pointers, controls, status/size, immediate command/response windows, DMA position base, and endpoint immediate-command index/data aliases.

## Control Flow

There is no runtime control flow in this header. The only ordering is the generated register-address layout grouped by `// addressBlock` comments.

Runtime control flow is in consumers that include this header, notably DCN 3.1.4 DMUB, IRQ, DIO stream encoder, resource, and hardware-sequencer code. Those consumers place these `reg...` offset macros into register tables, then call helper macros such as `REG_READ`, `REG_WRITE`, `REG_GET`, `REG_SET`, and `REG_UPDATE`. The helpers combine an offset macro with its `_BASE_IDX` and, when field access is needed, with masks/shifts from `dcn_3_1_4_sh_mask.h`.

The visible register families imply several consumer paths:

- HPO DP/HDMI stream setup programs stream encoders, APG/VPG/DME packet paths, stream mapping, and HPO clocks.
- MPC composition paths program MPCC source selection, blend/gain/background state, output muxes, color-space conversion, output gamma, RMU, 3D LUT, CRC, and perfmon state.
- ABM/backlight paths program OPP adaptive backlight management and read histogram/local-statistics results.
- Audio paths program HDA/Azalia CORB/RIRB and immediate command windows.
- DPIA paths inspect or configure RBBMIF timeout behavior.

## State And Data Effects

This header owns no storage and mutates no software state. Its constants describe hardware register locations. Incorrect values would affect MMIO access in consuming code.

Important state represented by this chunk includes:

- HPO stream state: DP/HDMI stream encoder clocks, input muxes, video MSA, VBID/stream controls, packet generators, panel replay controls, CRC/status, and memory power.
- MPC composition state: MPCC routing between DPP inputs and OPP outputs, per-MPCC blending gains and background colors, MPC output routing, denorm/clamp/CSC, gamma/3D LUT/RMU, CRC, update-lock sets, and perfmon counters.
- ABM/backlight state: PWM duty levels, ambient/user/target/current ABM levels, ACE coefficients, histogram bins/results, local statistics counters, and lock/update state.
- Audio control state: APG/AFMT packet generation, HDA CORB/RIRB DMA rings, immediate command/response registers, and endpoint data/index windows.
- Error/status state: CRC result/status registers, perfmon counters, DPIA RBBMIF timeout status, MPC pending status, MPCC status, APG/VPG status, and HDA command/status registers.

Several names intentionally alias the same offset. For example, Azalia controller 1 defines multiple logical CORB/RIRB and immediate-command names at shared offsets, reflecting different fields within the same hardware register. The header provides offsets only; the companion shift/mask header determines which bits belong to each logical field.

## Dependencies

- `dcn_3_1_4_sh_mask.h` supplies the field-level `__SHIFT` and `_MASK` constants that make these offsets usable for bitfield operations.
- DCN 3.1.4 display code includes this file directly from modules such as `display/dmub/src/dmub_dcn314.c`, `display/dc/irq/dcn314/irq_service_dcn314.c`, and `display/dc/resource/dcn314/dcn314_resource.c`.
- DIO stream encoder code under `display/dc/dio/dcn314/`, MPC code under `display/dc/mpc/`, ABM/OPP code, DMUB service code, IRQ service code, and resource construction tables depend on these macro names matching expected register table layouts.
- The generated naming convention depends on helper macros such as `SR`, `SRI`, `SRII`, `SF`, and `REG_FIELD_LIST` patterns used throughout the AMD display driver.
- Hardware semantics for field values, side effects, status-clear behavior, and valid programming sequences are not documented in this offset header; they come from the ASIC spec, the companion sh/mask header, and consuming driver code.

## Risks And Invariants

- Boundary risk: the chunk begins with an orphan base-index macro for a register whose offset macro is in the previous chunk. Any per-file merged report or parser must combine chunks to reconstruct the complete `DP_SYM32_ENC2` register pair.
- Include-guard risk: this chunk contains the file-ending `#endif`. The matching `#ifndef`/`#define` header guard is at the beginning of the file, outside this range.
- Offset/base pairing is the key invariant. Every complete register macro in this chunk should have a matching `_BASE_IDX`; losing either side breaks table-based MMIO access.
- Base-index selection is part of the ABI to the register helper layer. Mixing HPO base index `2` with later base index `3`, or reusing these offsets with another ASIC generation, can address the wrong MMIO aperture.
- Aliased offsets are intentional for packed hardware registers, especially HDA/Azalia CORB/RIRB/immediate-command registers. Tools must not assume same-offset macros are duplicate mistakes.
- Repeated per-instance blocks rely on stride-like regularity: MPCC instances, OGAM instances, ABM instances, and output CSC groups have strongly patterned offsets. A single generated offset drift can route display planes, color transforms, or backlight controls to the wrong instance.
- Status/ack/control registers can have write side effects in consuming code. This offset header does not distinguish read-only, write-one-to-clear, lock, or destructive control bits.
- Dense color pipeline tables are positional. OGAM, RMU, 3D LUT, shaper LUT, and CSC coefficient registers must remain aligned with the corresponding field masks and table initializers or color output can be wrong without compile-time failure.

## Unresolved Cross-Chunk References

- The beginning of `dce_dc_hpo_dp_sym32_enc2_dispdec`, including the offset macro paired with line 12987, is in the previous chunk.
- Earlier instances of the same generated families are outside this chunk, including DP stream encoders/APG/DME/VPG blocks before instance 3, HDMI stream encoder blocks beyond or before instance 0, and other display-controller blocks in the first 12,986 lines.
- The companion `dcn_3_1_4_sh_mask.h` is required to resolve field widths, shifts, and masks for all offsets listed here.
- Consuming register table definitions and programming sequences are outside this chunk, so the exact runtime order for programming HPO, MPC, ABM, DPIA, and HDA registers is not visible here.
- ASIC-level definitions of enumerated field values, reset values, access permissions, and write side effects are not visible in this generated offset table.

