# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_offset.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_7c9afe89b6c2_0001: lines 1-2653
- chunk_a839d12a82f4_0002: lines 2654-5164
- chunk_12881b84c21f_0003: lines 5165-7650
- chunk_a5ae558db2fc_0004: lines 7651-10232
- chunk_6fb4915d50e1_0005: lines 10233-12827
- chunk_a0cb81038956_0006: lines 12828-15195

## Synthesized Findings

### chunk_7c9afe89b6c2_0001 lines 1-2653

# Chunk Research: chunk_7c9afe89b6c2_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_offset.h`
Line range: 1-2653

## Scope and Role

This chunk is the opening 2653 lines of the AMD DCN 3.1.5 ASIC register offset header. It is generated-style hardware map data, not executable driver logic. The visible API surface is a large set of preprocessor constants named `reg*_BASE_IDX` and `reg*`, where each register has an offset value and a companion base-index selector used by AMDGPU display register access macros.

The range starts with the MIT license header and include guard `_dcn_3_1_5_OFFSET_HEADER`, then defines offsets for early DC display blocks: DCCG clock generation, DMU/DMCU/DMCUB control, display writeback, MMHUBBUB/VGA/memory-client paths, HDA/Azalia audio, DCHUBBUB arbitration/VM/return path, and the beginning of HUBP instance 0 and instance 1. The chunk ends mid-block inside `dce_dc_dcbubp1_dispdec_hubpreq_dispdec`, immediately after `regHUBPREQ1_DCSURF_FLIP_CONTROL2_BASE_IDX`; subsequent `HUBPREQ1` registers continue at line 2654.

## Visible APIs and Data Surface

- Include guard: `_dcn_3_1_5_OFFSET_HEADER`.
- Register offset macros: each `#define regNAME 0xNNNN` exposes the register's address offset within the address space selected by its companion base index.
- Base-index macros: each `#define regNAME_BASE_IDX N` identifies the register base table slot. Visible values are mostly `2`, with important early DCCG entries at `1`, and a few VGA memory page registers at `0`.
- Address-block comments document hardware grouping and base-address metadata. They are comments only, but they are useful for generated-table audits and for mapping macros back to IP blocks.
- The visible chunk contains repeated per-instance families. Examples include `DC_PERFMON0` through `DC_PERFMON7`, `AZF0STREAM0` through `AZF0STREAM15`, `AZF0ENDPOINT0` through `AZF0ENDPOINT7`, `AZF0INPUTENDPOINT0` through `AZF0INPUTENDPOINT7`, and the start of replicated `HUBP0`/`HUBP1` families.

Major address-block families visible in this chunk:

- `dce_dc_dccg_*`: display clock-generation controls, DTOs, pixel-rate controls, resync controls, clock gating, soft reset, audio DTO, and DCCG perfmon blocks.
- `dce_dc_dmu_*`: DMCU firmware/RAM/interrupt/mailbox registers, RBBMIF timeout/status, DMU interrupt destinations, misc clock/power registers, domain power-gating state, and DMCUB memory-region, mailbox, interrupt, scratch, timer, wake, and security controls.
- `dce_dc_wb0_*`: display writeback top-level controls, flow control, CRC, overflow/soft reset/debug, writeback color-processing/gamut-remap/output gamma LUT state, and writeback perfmon registers.
- `dce_dc_mmhubbub_*`: legacy VGA/VGAIF, MCIF writeback buffers, warmup, watermark, memory power, clock/reset, and MMHUBBUB perfmon state.
- `dce_dc_hda_*`: Azalia controller, codec root, misc clock, perfmon, stream index/data pairs, endpoint index/data pairs, and input endpoint index/data pairs.
- `dce_dc_dchubbubl_*`: DCHUBBUB arbitration watermarks, self-refresh and DRAM clock-change watermarks A-D, host VM, timeout, global timer, surface checks, VTG controls, SDPIF address aperture/security/power state, return-path DCC/CRC/DET/compbuf state, VM request contexts 0-15, and DCHUBBUB perfmon.
- `dce_dc_dcbubp0_*` and beginning of `dce_dc_dcbubp1_*`: HUBP surface configuration, viewport dimensions, request sizing, clock/debug windows, HUBPREQ surface addresses and meta addresses, VM/TTU/prefetch/blank/flip/nominal timing, HUBPRET read-line controls, cursor/DMDATA state, and HUBP perfmon.

## Control Flow

There is no runtime control flow in this chunk. The compiler sees a sequence of macro definitions guarded by a single include guard. Operationally, the flow is external:

1. DCN 3.1.5 display code includes this offset header, usually along with the matching shift/mask header.
2. Register-list macros or typed register tables refer to `reg...` names and `reg..._BASE_IDX` names.
3. AMDGPU register-access helpers combine the base-index table, offset macro, instance mapping, and bitfield masks to read or write MMIO registers.

The ordering inside the file follows hardware address blocks and repeated instance families. That order matters for maintainability and generated diffs, but not for C control flow.

## State and Invariants

- The file carries hardware address state as preprocessor constants. It owns no C storage and creates no symbols by itself.
- Each register offset should be paired with exactly one `_BASE_IDX` macro in the same visible family. Consumers commonly assume both names exist.
- Repeated blocks preserve consistent suffix structure. For example, each visible `DC_PERFMONn` block exposes the same counter/control/value register pattern; each visible Azalia stream or endpoint exposes an index/data pair.
- Base-index values are part of the address contract. Changing an offset without changing the base index, or vice versa, can redirect MMIO operations to the wrong hardware block.
- Some visible macros intentionally alias the same numeric offset, especially VGA legacy register names such as `CRTC8_IDX`/`CRTC8_DATA`, `ATTR*`, `GEN*`, `SEQ8_*`, `DAC_*`, and `GRPH8_*`. These represent legacy indexed I/O semantics and should not be deduplicated mechanically.
- The chunk is incomplete relative to the full 15195-line header. Whole-file conclusions about all DCN 3.1.5 blocks require later chunks.

## Dependencies

- Primary consumers are AMDGPU display driver sources under `drivers/gpu/drm/amd/display`, especially DCN 3.1.5 register tables that include `asic_reg/dcn/dcn_3_1_5_offset.h`.
- The sibling header `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h` likely supplies field shift and mask macros for the same register names. This chunk only supplies offsets and base indexes.
- Register access depends on AMDGPU/DC register helper macros that interpret `regNAME` and `regNAME_BASE_IDX`; those helpers are outside this header.
- Correctness depends on the ASIC register specification or generated source used to create this header. The comments name the hardware address blocks but do not validate offsets.
- The include guard prevents duplicate macro definition within one translation unit, but this header still must be coordinated with other DCN version headers to avoid accidentally mixing register maps for different ASICs.

## Risks and Edge Cases

- Manual edits are high risk because these constants directly drive MMIO addresses. A one-hex-digit offset error can silently program the wrong display register.
- The file is too regular for normal code review to catch many mistakes. Validation usually needs generated-source comparison, hardware documentation, or runtime register smoke tests.
- Numeric aliases are not necessarily bugs. Legacy VGA and indexed register windows can expose several semantic names at the same offset.
- Repeated instance families are easy to misalign. `HUBP0` and `HUBP1` visible offsets follow similar structure but with different bases; copying one instance to another without generated backing can create a consistent-looking but wrong map.
- The boundary at line 2653 splits `HUBPREQ1`. A report or tool that treats this chunk as a complete block will miss later `HUBPREQ1` in-use, earliest-in-use, TTU, VM, timing, memory-power, and related registers beginning after the chunk.
- Because the visible file is a header of macros, consumers can compile even when a macro value is wrong. Most errors become runtime display, power, audio, VM fault, or hang symptoms rather than compile-time failures.

## Unresolved Cross-Chunk References

- Lines after 2653 continue the `dce_dc_dcbubp1_dispdec_hubpreq_dispdec` address block, starting with `regHUBPREQ1_DCSURF_SURFACE_FLIP_INTERRUPT`.
- Later chunks are needed for the rest of HUBP1, additional HUBP/cursor/perfmon instances, OPP/OPTC/DSC/DPP/MPC and other display engine blocks, and the closing `#endif` for the include guard.
- Whole-file pairing checks between every `reg...` macro and every `_BASE_IDX` macro require all chunks.
- Whole-file DCN 3.1.5 integration requires correlating this offset header with the matching shift/mask header and the display driver register-list initializers that consume these macros.


### chunk_a839d12a82f4_0002 lines 2654-5164

# Chunk Research: chunk_a839d12a82f4_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_offset.h`
Line range: 2654-5164

## Scope

This chunk is a middle slice of the generated DCN 3.1.5 register offset header. It contains preprocessor `#define` constants for AMD display hardware register offsets and their `*_BASE_IDX` selectors. There are no functions, structs, typedefs, includes, conditionals, or executable statements in the requested range.

The range is not a standalone logical section. It starts inside the `HUBPREQ1` address block whose block comment and earlier address registers are above line 2654, and it ends inside the `CM2` color-module gamma-correction register list with the matching `_BASE_IDX` for the final visible register on line 5165, outside this chunk.

An in-range count found 2,395 `#define` lines: 1,198 register offset macros and 1,197 `*_BASE_IDX` macros. The off-by-one is caused by the chunk ending after `regCM2_CM_GAMCOR_RAMB_REGION_10_11` but before `regCM2_CM_GAMCOR_RAMB_REGION_10_11_BASE_IDX`.

## APIs And Data Defined

The chunk exports compile-time register-address symbols named `reg...` plus companion `reg..._BASE_IDX` symbols. Consumers use these as hardware ABI constants rather than callable APIs. Each register macro gives a register offset such as `0x07bf`, while the base-index macro selects the `DCE_BASE.instance[0].segment[...]` entry used to form the final MMIO address.

Visible hardware blocks include:

- Tail of `HUBPREQ1`: flip interrupt, surface in-use/earliest-in-use, TTU QoS, VM aperture/TLB, blanking, prefetch, vblank, flip, nominal, delivery, cursor, destination delta, and memory power status/control registers.
- `HUBPRET1`, `CURSOR0_1`, and `DC_PERFMON8`: read-line/interrupt/status registers, cursor surface/position/DMDATA registers, and perf counter registers for HUBP instance 1.
- Full `HUBP2`, `HUBPREQ2`, `HUBPRET2`, `CURSOR0_2`, and `DC_PERFMON9` groups.
- Full `HUBP3`, `HUBPREQ3`, `HUBPRET3`, `CURSOR0_3`, and `DC_PERFMON10` groups.
- DPP instance 0 blocks: `CNVC_CFG0`, `CNVC_CUR0`, `DSCL0`, `CM0`, `DPP_TOP0`, and `DC_PERFMON11`.
- DPP instance 1 blocks: `CNVC_CFG1`, `CNVC_CUR1`, `DSCL1`, `CM1`, `DPP_TOP1`, and `DC_PERFMON12`.
- DPP instance 2 begins with `CNVC_CFG2`, `CNVC_CUR2`, `DSCL2`, and the first part of `CM2`; the `CM2` block continues after this chunk.

The offset values are monotonically grouped by generated address-block order, but there are intentional gaps. Examples include skipped offsets between surface flip control and flip interrupt, VM aperture and TLB, memory-power controls and later vblank/flip parameter registers, and block-to-block padding.

## Control Flow

There is no runtime control flow in this chunk. Its behavior is entirely through C preprocessing: macro names are substituted into register-list initializers and MMIO helper expressions in other source files.

The operational control flow is external. In DCN315 resource setup, `dcn315_resource.c` includes this header and `dcn_3_1_5_sh_mask.h`, then builds register tables such as `dpp_regs[]` from `DPP_REG_LIST_DCN30(id)` and `hubp_regs[]` from `HUBP_REG_LIST_DCN30(id)`. Runtime driver code later reads or writes the selected registers through helpers such as `dm_read_reg_soc15`, `dm_write_reg_soc15`, `generic_reg_update_soc15`, and `generic_reg_set_soc15`.

## State And Data Effects

This chunk declares no mutable C state and performs no I/O. The only direct effect is compile-time symbol availability.

The indirect hardware state effects are significant: when a consumer references these macros, they determine which MMIO register is accessed for surface addresses, tiling/viewport state, HUBP request scheduling, VM/TLB controls, cursor state, scaling, color conversion, gamma/blending LUTs, DPP memory power controls, DPP top-level control, and display performance counters.

Every visible `*_BASE_IDX` in this chunk has value `2`. In this driver family that feeds the SOC15 address calculation as `reg + DCE_BASE.instance[0].segment[reg##_BASE_IDX] + inst_offset`. If an offset or base index is wrong, the driver can access the wrong hardware register even if the field mask and shift are correct.

## Dependencies

- File-level header guard and licensing context are outside this chunk at the top of `dcn_3_1_5_offset.h`.
- Field placement depends on the paired generated header `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`. For example, in-range names such as `HUBP2_DCSURF_SURFACE_CONFIG`, `HUBPREQ3_DCN_TTU_QOS_WM`, `DSCL1_SCL_MODE`, and `CM2_CM_GAMCOR_RAMB_REGION_10_11` have corresponding shift/mask macros there.
- DCN315 integration includes this header from `dmub/src/dmub_dcn315.c`, `dc/irq/dcn315/irq_service_dcn315.c`, `dc/gpio/dcn315/hw_factory_dcn315.c`, `dc/gpio/dcn315/hw_translate_dcn315.c`, and `dc/resource/dcn315/dcn315_resource.c`.
- `dcn315_resource.c` combines these offset macros with display block register-list macros, notably `HUBP_REG_LIST_DCN30(id)` from `dc/hubp/dcn30/dcn30_hubp.h` and `DPP_REG_LIST_DCN30(id)` plus `DPP_REG_LIST_SH_MASK_DCN30(...)` from `dc/dpp/dcn30/dcn30_dpp.h`.
- SOC15 address calculation depends on `DCE_BASE` and helpers in `dc/dm_services.h`; this chunk provides the `reg...` and `reg..._BASE_IDX` operands expected by those helpers.
- Many offsets match sibling ASIC headers such as DCN 3.1.2, 3.1.6, 3.2.x, and 3.5.x, indicating the generated register database is shared across closely related IP versions. That similarity is useful for comparison but should not be treated as authoritative over this DCN 3.1.5 file.

## Risks And Invariants

- Register offsets are hardware ABI. Any manual edit to a hex value, prefix, instance number, or base index can silently redirect MMIO operations.
- The `reg` prefix matters for direct users of `dm_read_reg_soc15`/`dm_write_reg_soc15`; other macros may paste `mm` prefixes in related generated headers, so prefix conventions must match each consumer macro family.
- The instance suffixes encode hardware block instances. `HUBP2`/`HUBPREQ2`/`CURSOR0_2` and `CM2`/`DSCL2` are distinct from the otherwise similar instance 0/1/3 definitions.
- Repeated blocks are not safe to bulk-edit by pattern alone. Offsets differ by instance and block, perfmon base ranges are separate from functional block base ranges, and DPP color-module tables are long enough that truncation or duplication errors are easy.
- The chunk boundary splits a register/base-index pair at the end. A chunk-local parser that requires pairs would incorrectly report `regCM2_CM_GAMCOR_RAMB_REGION_10_11` as missing its base index unless it reads line 5165.
- The beginning is also mid-block: the `HUBPREQ1` address-block comment and earlier address/pitch/meta-surface registers are outside the requested range. This chunk cannot by itself describe the whole `HUBPREQ1` register table.
- Generated spelling and naming, including names like `GAMCOR_RAMA/RAMB`, `BLNDGAM`, `DMDATA`, `TTU`, and chroma-suffixed `_C` registers, should be preserved exactly because downstream macros paste these tokens.

## Unresolved Cross-Chunk References

- Lines before 2654 contain the start of `HUBPREQ1`, including the address-block comment, base address, pitch, VMID, surface address, meta-surface address, surface control, and flip-control definitions.
- Line 5165 and following complete the visible `CM2_CM_GAMCOR_RAMB_REGION_10_11` pair, finish the remaining `CM2` `GAMCOR_RAMB` regions, and continue into `CM2_BLNDGAM` and later DPP2/DPP3 blocks.
- The final file-level `#endif` and any later register families are outside this chunk, so file completeness cannot be validated from this range alone.
- Field semantics for each offset require the companion `dcn_3_1_5_sh_mask.h` entries and the display driver code that chooses register values. This chunk only provides addresses, not bit layouts or programming sequences.
- The upstream generator or register database that produced this table is not present in the chunk, so the source of truth for whether gaps and repeated instance layouts are intentional remains outside this local view.


### chunk_12881b84c21f_0003 lines 5165-7650

# Chunk Research: chunk_12881b84c21f_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_offset.h`  
Line range: 5165-7650

## Scope

This chunk is a generated AMD DCN 3.1.5 register-offset header slice. It contains only C preprocessor `#define` constants: register offset macros named `reg...` and companion `reg..._BASE_IDX` macros. There are no functions, structs, enums, executable statements, or local data objects.

The range contains 2,402 `#define` lines: 1,201 register-offset macros and 1,201 matching `_BASE_IDX` macros. The slice starts inside the prior `dce_dc_dpp2_dispdec_cm_dispdec` block at `regCM2_CM_GAMCOR_RAMB_REGION_10_11_BASE_IDX`, covers the tail of DPP2 color-management offsets, complete DPP2 top/perfmon blocks, a broad DPP3 block set, the beginning and main body of MPC compositor/output-color/RMU blocks, and then enters ABM0 backlight/histogram offsets. It ends at `regABM0_DC_ABM1_HG_RESULT_7`, so the ABM0 histogram result list continues in the next chunk.

## APIs and Macro Surface

The public API surface is the generated macro namespace consumed by AMDGPU display code and register-table initializers. Each hardware register gets two compile-time constants:

- `reg<block>_<register>`: the register offset, such as `regCM3_CM_CONTROL 0x1161` or `regMPC_RMU1_3DLUT_DATA 0x06fb`.
- `reg<block>_<register>_BASE_IDX`: the base-index selector used by AMD register access infrastructure. DPP/DPP-CM/DPP-perfmon definitions in this chunk use base index `2`; MPC and ABM0 definitions use base index `3`.

Address-block comments visible in the chunk define the generated grouping:

- Lines 5165-5483 continue `dce_dc_dpp2_dispdec_cm_dispdec` from the preceding chunk, covering the tail of `CM2` gamma-correction RAMB regions, blend gamma (`BLNDGAM`) LUT/RAMA/RAMB controls, HDR multiplier, CM memory power control/status, dealpha, coefficient format, shaper LUT/RAMA/RAMB controls, 3D LUT access/output normalization, and test-debug offsets.
- `dce_dc_dpp2_dispdec_dpp_top_dispdec` at lines 5484-5497 defines `DPP_TOP2` top-level DPP control, required space, debug, counter, and host read control offsets.
- `dce_dc_dpp2_dispdec_dpp_dcperfmon_dc_perfmon_dispdec` at lines 5500-5519 defines `DC_PERFMON13` counter control/state/current/high/low offsets.
- `dce_dc_dpp3_dispdec_cnvc_cfg_dispdec`, `cnvc_cur`, `dscl`, `cm`, `dpp_top`, and DPP perfmon blocks at lines 5522-6211 define DPP3 conversion, cursor, scaler, color-management, top-level, and `DC_PERFMON14` offsets.
- `dce_dc_mpc_mpcc0_dispdec` through `dce_dc_mpc_mpcc3_dispdec` at lines 6214-6339 define four MPCC compositor instances. Each instance exposes top/bottom selection, OPP id, control, alpha multiplier, background color, top/bottom gain, memory power control, mux status, idle/busy/disabled/data-error status, and status offsets.
- `dce_dc_mpc_mpc_cfg_dispdec` at lines 6342-6411 defines global MPC clock/reset/control/debug/CRC/GSL/out-mux/DWB-mux offsets.
- `dce_dc_mpc_mpc_dcperfmon_dc_perfmon_dispdec` at lines 6414-6433 defines `DC_PERFMON15` offsets.
- `dce_dc_mpc_mpcc_ogam0_dispdec` through `dce_dc_mpc_mpcc_ogam3_dispdec` at lines 6436-7153 define four repeated MPCC output-gamma/gamut-remap instances. Each instance includes OGAM mode/LUT access, RAMA/RAMB piecewise-region controls, and MPC gamut-remap matrix coefficient offsets.
- `dce_dc_mpc_mpc_ocsc_dispdec` at lines 7156-7299 defines MPC output muxes, output denormalization controls for outputs 0-3, output CSC coefficient format/mode, A/B bank CSC coefficient registers, and OCSC test/debug offsets.
- `dce_dc_mpc_mpc_rmu_dispdec` at lines 7302-7563 defines RMU control/memory power plus RMU0 and RMU1 shaper and 3D LUT programming offsets.
- `dce_dc_opp_abm0_dispdec` starts at lines 7566-7650 and defines ABM0 PWM/backlight level controls, ABM1 adaptive contrast/histogram/luma-stat controls, histogram bin shift indexes, and the first seven histogram result offsets.

## Control Flow

There is no runtime control flow in this header chunk. Its effective flow is declarative and follows generated hardware register address ordering. Downstream control flow is created when AMDGPU display code selects this ASIC header and passes the macros through register read/write/update helpers.

The ordering still matters as hardware documentation:

- The DPP2 tail finishes a color-management programming sequence: gamma correction RAMB region descriptors are followed by blend gamma setup, CM memory power controls, shaper LUT setup, and 3D LUT access/output normalization. Driver color-management paths need these offsets as a coherent bank even though this chunk starts mid-bank.
- DPP3 is laid out in pipeline order: CNVC surface format and color-key/alpha controls, cursor controls, scaler taps/viewport/recout/filter controls, CM gamma/shaper/3D LUT controls, top-level DPP control, and perfmon counters.
- MPC compositor blocks are emitted as repeated MPCC instances, followed by global MPC configuration, perfmon, output gamma, output CSC, and RMU. This mirrors how composition state is assembled: per-plane MPCC state feeds global output routing, gamma/CSC/color remap, and RMU LUT processing.
- ABM0 starts with backlight PWM target/current/final/minimum duty-cycle controls and then ABM1 contrast/histogram/luma-stat registers. The chunk ends while enumerating histogram result registers, so result-consumption code needs following offsets from the next chunk.

## State and Data Semantics

The macros describe hardware-visible MMIO register locations, not C-managed state. The underlying state categories visible in this chunk are:

- DPP2/DPP3 color-management state: gamma correction, blend gamma, shaper LUTs, 3D LUTs, gamut remap, HDR multiplier, dealpha, coefficient format, bias/scale controls, and CM memory power status.
- DPP3 pixel conversion and cursor state: surface pixel format, alpha/keying controls, realpha, cursor control/position/hot spot/scale-bias state.
- DPP3 scaler state: scaler coefficient RAM selection/tap data, viewport sizing/start, recout and manual recout controls, scale ratios, initial phase, filter controls, mode, debug, power, and memory power control.
- DPP top/performance state: DPP control/debug/counter/host-read registers and `DC_PERFMON13`/`DC_PERFMON14` counter state/value registers.
- MPCC composition state: per-instance top/bottom source selection, OPP routing, alpha multiplication, background color, gain, memory power, mux status, and status flags.
- MPC global state: clock gating, soft reset, CRC selection/results, GSL controls, output muxing, and DWB muxing.
- MPCC OGAM and gamut state: output gamma LUT index/data/control, RAMA/RAMB segmented region programming, gamut-remap matrix mode/format and A/B coefficient banks for MPCC OGAM0-3.
- MPC output CSC state: output muxes, denormalization, output CSC coefficient format, per-output CSC mode, and A/B coefficient banks for outputs 0-3.
- RMU color-processing state: RMU mux/memory controls, two RMU shaper LUTs with RAMA/RAMB segmented regions, and RMU0/RMU1 3D LUT mode/index/data/read-write/output-normalization/output-offset registers.
- ABM0 backlight/adaptive brightness state: BL1 PWM ambient/user/target/current/final/minimum duty-cycle values, ABM control/update/lock registers, ABM1 ACE slope/threshold/misc controls, luma statistics, sample rates, histogram bin shift indexes, and early histogram result registers.

The numeric offset values are hardware ABI. Names repeat across instances with different offsets: for example MPCC0-3 use `0x0000`, `0x0020`, `0x0040`, and `0x0060` ranges, while MPCC_OGAM0-3 use `0x0100`, `0x0180`, `0x0200`, and `0x0280` ranges. Consumers must preserve both the instance suffix and base index when selecting registers.

## Dependencies

This header depends on the generated AMD display register model used under `drivers/gpu/drm/amd/include/asic_reg`. It is not meaningful as a standalone API; it is selected alongside matching DCN 3.1.5 shift/mask headers and AMDGPU display register-access helpers.

Primary dependencies visible from the chunk are:

- Matching field-definition headers, especially `dcn_3_1_5_sh_mask.h`, for bit positions and masks corresponding to these offsets.
- AMDGPU display code that constructs register tables for DPP, MPCC/MPC, OPP/ABM, color management, scaler, perfmon, and backlight features.
- Generated address-block metadata encoded in comments such as `dce_dc_dpp3_dispdec_cm_dispdec`, `dce_dc_mpc_mpc_rmu_dispdec`, and `dce_dc_opp_abm0_dispdec`.
- Hardware instance conventions: DPP2/DPP3 and `DC_PERFMON13/14` use base index `2`, while MPC, MPCC, RMU, and ABM0 use base index `3`.
- Adjacent chunks for complete logical register banks, since this range begins inside a DPP2 CM block and ends inside an ABM0 histogram block.

## Risks and Edge Cases

- The chunk starts with only `_BASE_IDX` for `regCM2_CM_GAMCOR_RAMB_REGION_10_11`; its offset macro is before line 5165. Tools that expect every offset and base-index pair to be fully contained in the range must account for this boundary split.
- The chunk ends with `regABM0_DC_ABM1_HG_RESULT_7` without the matching `_BASE_IDX` and without later histogram result registers. The following chunk is required to complete ABM0 result offsets.
- The file is generated-style hardware ABI. Manual edits to offset values, base indices, or instance suffixes can silently direct MMIO operations to the wrong block.
- Many blocks are structurally repeated. Copy/paste or table-generation mistakes can compile cleanly while mixing DPP2 vs DPP3, MPCC0-3, OGAM0-3, RMU0/RMU1, or output CSC0-3 offsets.
- Base index changes are semantic. Reusing a register offset with the wrong `_BASE_IDX` can access an unintended register aperture even if the numeric offset looks correct.
- Color pipelines have paired RAMA/RAMB tables and A/B coefficient banks. Treating one bank as complete, or deduplicating similar names, can break double-buffered LUT or matrix programming.
- Sparse offsets are present. For example `CM2_CM_MEM_PWR_STATUS` jumps from `0x10a8` to `0x10a9`, then `CM2_CM_DEALPHA` is `0x10ab`; ABM0 jumps from `0x0e8c` to `0x0e8e`. Consumers should not infer every intermediate offset exists.
- Perfmon IDs are instance-specific: `DC_PERFMON13` and `14` are DPP perfmons, while `DC_PERFMON15` belongs to the MPC perfmon block. Shared helper code must preserve the owning block when mapping counters.

## Unresolved Cross-Chunk References

- The preceding chunk is required for the beginning of `dce_dc_dpp2_dispdec_cm_dispdec`, including the offset for `regCM2_CM_GAMCOR_RAMB_REGION_10_11` and earlier CM2 gamma-correction state.
- The next chunk is required to finish `dce_dc_opp_abm0_dispdec`, beginning with the `_BASE_IDX` for `regABM0_DC_ABM1_HG_RESULT_7` and continuing the rest of ABM0 histogram/backlight registers.
- Runtime users of these macros are outside this header slice. The merged research should connect these offsets to AMDGPU DC register table construction, color-management programming, scaler setup, MPC/MPCC composition, RMU programming, perfmon access, and ABM/backlight control paths.
- Matching shift/mask definitions are not in this file. Field semantics such as bit widths, enable bits, and status meanings require the sibling `*_sh_mask.h` chunks.
- Sibling DCN version headers are needed to determine whether any offset layout here is unique to DCN 3.1.5 or inherited from nearby DCN 3.1.x/DCN 3.2.x register maps.


### chunk_a5ae558db2fc_0004 lines 7651-10232

# Chunk Research: chunk_a5ae558db2fc_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_offset.h`
Line range: 7651-10232

## Scope

This chunk is a generated AMD DCN 3.1.5 register-offset header segment. It contains only preprocessor register offset definitions and matching `_BASE_IDX` definitions; there are no C functions, structs, enums, executable statements, includes, or conditional compilation blocks in the requested range.

The range begins in the middle of the `ABM0` block at `regABM0_DC_ABM1_HG_RESULT_7_BASE_IDX` and ends in the middle of the `DIG2` block at `regDIG2_HDMI_ACR_32_1`. Within the chunk there are 2,386 `#define` lines: 1,193 register address macros and 1,193 paired base-index macros.

## APIs And Exports

The exported surface is the macro namespace used by AMD display code to address hardware registers through generated register lists and access helpers.

- Every hardware register macro follows the form `reg<block>_<register_name>` and maps to a hexadecimal register offset.
- Every register has a paired `reg<block>_<register_name>_BASE_IDX` macro. In this chunk the ABM registers use base index `3`; OPP, OPTC, DIO, DP, DIG, HPD, perfmon, and related display output registers use base index `2`.
- The chunk covers repeated instance families for output/post-processing and display I/O blocks: `ABM0` tail, complete `ABM1` through `ABM3`, `DPG0` through `DPG3`, `FMT0` through `FMT3`, `OPPBUF0` through `OPPBUF3`, `OPP_PIPE0` through `OPP_PIPE3`, `ODM0` through `ODM3`, `OTG0` through `OTG3`, `HPD0` through `HPD4`, `DP0` through `DP2`, complete `DIG0` and `DIG1`, and a partial `DIG2` block.
- These macros are not callable APIs, but they are compile-time constants that become part of the register-access ABI between AMD DC driver code and the DCN 3.1.5 register map.

## Register Families In This Chunk

- `ABM0` tail, lines 7651-7687: final histogram result and backlight master-lock definitions for adaptive backlight management instance 0. The chunk starts after the corresponding address block header and after earlier `ABM0` definitions.
- `ABM1`, lines 7690-7811, base address `0x104`: ambient/user/target/current backlight PWM levels, ABM control, IPCSC coefficient selection, ACE offset/slope and thresholds, luma statistics, histogram shift indices, histogram results 1-24, and backlight master lock.
- `ABM2`, lines 7814-7935, base address `0x208`: same ABM register pattern as `ABM1`, with offsets shifted to the ABM2 instance range.
- `ABM3`, lines 7938-8059, base address `0x30c`: same ABM register pattern as `ABM1` and `ABM2`, shifted to the ABM3 instance range.
- `DPG0` through `DPG3`, lines 8062-8079, 8144-8161, 8226-8243, and 8308-8325: display pipeline generator control, status, and test/debug color pattern registers.
- `FMT0` through `FMT3`, lines 8082-8109, 8164-8191, 8246-8273, and 8328-8355: formatter clamp, dynamic expansion, bit depth, CRC, debug, 420/422, and control registers.
- `OPPBUF0` through `OPPBUF3`, lines 8112-8121, 8194-8203, 8276-8285, and 8358-8367: output pixel processor buffer control and status registers.
- `OPP_PIPE0` through `OPP_PIPE3` and CRC blocks, lines 8124-8141, 8206-8223, 8288-8305, and 8370-8387: OPP pipe control and output CRC controls/results for four output processor instances.
- `DSCRM0` through `DSCRM2`, lines 8390-8405: DSC forward configuration registers.
- OPP top/misc, lines 8408-8413: `OPP_PIPE_CONTROL`, OPP power control, debug bits, and ABM control.
- DC perfmon blocks, lines 8416-8435 and 9384-9403: `DC_PERFMON16` and `DC_PERFMON17` counter/control high/low registers.
- `ODM0` through `ODM3`, lines 8438-8515: OPTC input global control, start/end, memory power, CRTC selection, and spare registers for four output data merger instances.
- `OTG0` through `OTG3`, lines 8518-9363: timing generator definitions for four instances. Each instance includes horizontal/vertical totals, blanking and sync controls, trigger controls, forced counts, static screen/event controls, clock controls, vertical update controls, global swap locks, stereo controls, double-buffer status, CRC controls/results, state machines, vertical-count interrupt controls, 3D structure, test pattern controls, dithering, DMCU events, watchdog, and spare registers.
- OPTC misc, lines 9366-9381: DWB/GSL/OPTC/ODM source select, clock/memory power, and misc spare registers.
- `HPD0` through `HPD4`, lines 9406-9473: hot-plug-detect interrupt status/control, RX interrupt timer, and toggle filter controls.
- `DP0`, `DP1`, and `DP2`, lines 9476-9633, 9744-9901, and 10012-10169: DisplayPort link, pixel format, MSA, stream control, DPHY controls, training patterns, CRC, secondary packet/audio metadata, MSE/SAT/MST-related status, DSC, ALPM, GSP packet controls, and DB status.
- `DIG0` and `DIG1`, lines 9636-9741 and 9904-10009: digital front-end/output CRC/test-pattern registers, HDMI metadata/control/status/audio/ACR/VBI/infoframe/generic packet controls, audio clock regeneration registers, AFMT, DIG back-end controls, TMDS controls, and force-disable control.
- `DIG2` partial, lines 10172-10232: digital front-end and HDMI packet/control definitions through `regDIG2_HDMI_ACR_32_1`. The rest of the `DIG2` HDMI/AFMT/TMDS block is outside this chunk.

## Control Flow

There is no runtime control flow. The file participates in compile-time symbol expansion only. Downstream AMD display code includes this header, combines these constants with field-mask and field-shift headers, and passes the resulting addresses to register read/write macros or generated register tables.

The logical "flow" visible in the data is sequential hardware block enumeration:

1. Finish ABM instance 0.
2. Emit full ABM instances 1-3.
3. Emit OPP/formatter/output-buffer/CRC blocks for instances 0-3.
4. Emit shared OPP/OPTC/perfmon/misc registers.
5. Emit timing generator instances 0-3.
6. Emit hot-plug detect instances 0-4.
7. Emit DisplayPort and digital encoder register groups for links 0-2, with the final digital encoder group truncated by the chunk boundary.

## State

The chunk defines hardware state locations rather than software-owned state. The main state categories are:

- Backlight and ABM state: PWM levels, ABM target/current/final duty cycle, ACE coefficients, luma statistics, histogram-gathering result registers, and master locks.
- Output processing state: formatter clamp/depth/CRC controls, OPP buffer status, pipe control, DSC routing, and OPP top-level power/debug controls.
- Timing generator state: horizontal/vertical timing parameters, vertical-total min/max/mid/control, trigger generation, frame counters, update locks, CRC state, global swap locks, stereo timing, test pattern generator state, dithering, watchdog, and DMCU event controls.
- Link and encoder state: HPD interrupt/filter state, DP link/video/DPHY/training/secondary packet/DSC/GSP state, and DIG/HDMI/TMDS/AFMT packet state.

The numeric base indices indicate which register aperture/base table downstream accessors should use. A mismatch between a register offset and its `_BASE_IDX` would route reads/writes to the wrong register space.

## Dependencies

- This header depends on the larger generated DCN 3.1.5 ASIC register ecosystem. Adjacent generated headers typically provide masks and shifts for the same register names.
- Consumers are expected to use AMD GPU display register-access helpers that understand the `reg...` and `..._BASE_IDX` convention.
- The address block comments encode generated metadata such as `dce_dc_opp_abm1_dispdec` and base addresses, but the comments are not parsed by C compilation.
- The definitions rely on preprocessor global namespace uniqueness. The repeated instance patterns are disambiguated by instance suffixes such as `ABM1`, `OTG2`, `DP0`, and `DIG1`.

## Risks

- Generated-header drift is the primary risk. Hand-editing a single offset or base index can silently misprogram display hardware.
- The chunk boundaries split hardware blocks. `ABM0` is partial at the start, and `DIG2` is partial at the end; a report or validator that treats this chunk as a complete block would miss registers from adjacent chunks.
- Repeated instance blocks are highly regular but not interchangeable. Copy/paste or generator errors in one instance can be hard to detect by inspection because names and offsets differ only by instance and offset stride.
- Register names encode semantics, but field meanings are not present here. Correct use requires cross-reference to mask/shift headers and the AMD display code that sequences writes.
- Macros expose raw constants without type safety. Incorrect pairing of a `reg...` macro with an unrelated field mask can compile successfully.

## Unresolved Cross-Chunk References

- Lines before 7651 contain the start of the `ABM0` address block and earlier `ABM0` PWM/ACE/luma/histogram definitions. This chunk only sees `ABM0` histogram result 7 base index through result 24 and master lock.
- Lines after 10232 contain the rest of `DIG2`, including the paired base index for `regDIG2_HDMI_ACR_32_1` and later HDMI/AFMT/TMDS/DIG back-end definitions.
- Whole-file consumers need other chunks for DCCG, HUBP/DPP/MPC/DSC or other DCN 3.1.5 blocks that are not visible in this range.
- Field-level interpretation requires matching mask/shift generated headers for `dcn_3_1_5`, which are not included in this chunk.


### chunk_6fb4915d50e1_0005 lines 10233-12827

# Chunk Research: chunk_6fb4915d50e1_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_offset.h`
Line range: 10233-12827

## Scope

This chunk is a middle slice of the generated DCN 3.1.5 register-offset header. It is data-only C preprocessor content: no functions, structs, enums, inline helpers, or executable statements are defined here.

The range starts inside `dce_dc_dio_dig2_dispdec`, at the companion `regDIG2_HDMI_ACR_32_1_BASE_IDX` macro for an offset defined on the previous source line. It then covers DIO DisplayPort/DIG encoder blocks, AFMT/DME/VPG packet blocks, AUX/I2C/GPIO-style DIO blocks, DCIO/UNIPHY PHY blocks, power sequencer blocks, DSC encoder blocks, and the beginning of HPO HDMI stream encoder 0. It ends after the first macro pair in `dce_dc_hpo_hdmi_stream_enc0_vpg_vpg_dispdec`, before the rest of the `regVPG5_*` VPG register group.

## APIs And Data Defined

- The public API surface is a generated set of `#define` constants named with the `reg` prefix.
- Offset macros such as `regDP3_DP_LINK_CNTL`, `regDIG3_DIG_FE_CNTL`, `regDCIO_UNIPHY0_UNIPHY_PLL_FBDIV`, and `regDSCC0_DSCC_CONTROL` provide register offset values.
- Companion macros ending in `_BASE_IDX` select the base segment used by display register-address macros.
- The requested range contains 2,379 `reg*` defines: 1,189 offset macros and 1,190 visible `_BASE_IDX` macros. The one extra `_BASE_IDX` is expected because line 10233 is the base-index partner for `regDIG2_HDMI_ACR_32_1`, whose offset is on line 10232 outside the chunk.
- Most macros in this chunk use base index `2`; the 36 HPO HDMI/AFMT/DME/VPG macros at the end use base index `3`.

Major visible register families:

- `regDIG2_*` tail: HDMI ACR/status, AFMT control, digital backend enable/control, TMDS control/generation, version, and force-disable macros for DIG2.
- `regDP3_*` and `regDP4_*`: DisplayPort link, pixel format, MSA/colorimetry/timing, video stream control, DPHY training/scrambling/CRC, secondary-data packet/audio timing, MSE/MST, MSO, DSC control, debug/audio/HDCP/FEC/status blocks.
- `regDIG3_*` and `regDIG4_*`: frontend/backend DIG control, HDMI audio/infoframe/generic-packet/ACR/TMDS controls, HDCP/authentication, link-training, key/debug, and force-disable/version registers.
- `regAFMT0_*` through `regAFMT5_*`: audio format packet controls, audio info, IEC 60958 channel status, audio CRC/ramp/status/source controls, infoframe controls, and memory power controls.
- `regDME0_*` through `regDME5_*`: data-mapping engine control and memory-control registers.
- `regVPG0_*` through `regVPG5_*`: video packet generator generic-packet access/data, frame-update/immediate-update controls, status, memory power, ISRC access/data, and MPEG info registers. `VPG5` is only partially present.
- `regAUX0_*` through `regAUX4_*`: AUX control, arbitration, software/hardware data and reply registers, defer/status/interrupt/update/retry controls, and DPHY/TX controls.
- `regDCI2C_*`, `regDCIO_*`, `regDIO_*`, `regAUXI2C_*`, and related DIO/DCIO macros: I2C arbitration, setup/speed, masks, GPIO masks/polarity/enable/data, HPD/AUX masks, DCIO scratch, PHY AUX controls, and PHY clock/status controls.
- `regDCIO_UNIPHY0_*` through `regDCIO_UNIPHY4_*`: repeated UNIPHY link, power, PLL, lane, training, test, TX control/status, spare, and debug registers.
- `regPWRSEQ0_*` and `regPWRSEQ1_*`: panel power sequencer control, timing, debug, backlight, status, and memory-power registers.
- `regDSCC0_*` through `regDSCC2_*`, `regDSCCIF*_*`, and `regDSC_TOP*_*`: DSC compressor control, picture parameters, RC/PPS configuration, memory power, error counters, rate buffer fullness, DSCCIF config, and top/debug controls.
- `regDC_PERFMON20_*` through `regDC_PERFMON22_*` and neighboring perfmon blocks: repeated counter control, state, current value, high/low counter, and perfmon control registers.
- `regHPO_TOP_*` and `regDP_STREAM_MAPPER_CONTROL*`: HPO clock/hardware control and stream-mapper controls.

## Control Flow

There is no runtime control flow in this chunk. The macros affect execution only when included by DCN 3.1.5 implementation files and expanded into register tables or MMIO helper calls.

The typical consuming flow is:

1. A DCN 3.1.5 source file includes `dcn_3_1_5_offset.h` plus the matching shift/mask header.
2. Register-list macros paste a symbolic register name into `reg<name>` and `reg<name>_BASE_IDX`.
3. Address helpers combine `DCE_BASE.instance[0].segment[...]` or `BASE(...)` with the offset macro.
4. The computed address is stored in a hardware register table or used by read/write/update helpers.

Because of that flow, a wrong macro in this chunk can redirect display initialization or runtime programming to the wrong MMIO register even though this file contains no executable code itself.

## State And Data Effects

- This chunk has no mutable program state and performs no reads or writes.
- Its constants are compile-time data used to derive hardware MMIO addresses.
- Consuming code may use these addresses to configure DP/HDMI stream encoders, audio/infoframe packets, AUX/I2C transactions, GPIO/HPD routing, PHY/UNIPHY lanes and PLLs, panel power sequencing, DSC compression, HPO stream mapping, and DC performance counters.
- `_BASE_IDX` values are semantically part of the address. The same offset with the wrong base index can target a different register aperture.
- Repeated instance blocks encode hardware topology by naming convention and base address: DP/DIG instances 3 and 4, AFMT/DME/VPG instances 0-5, AUX instances 0-4, UNIPHY instances 0-4, PWRSEQ instances 0-1, and DSC instances 0-2.

## Dependencies

- Direct include users in this tree include:
  - `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn315.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn315/irq_service_dcn315.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn315/hw_factory_dcn315.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn315/hw_translate_dcn315.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn315/dcn315_resource.c`
- Field-level interpretation depends on the matching generated mask/shift header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`.
- Absolute address construction depends on generated base segment definitions such as `DCE_BASE__INST0_SEG*`, `BASE(...)`, and `DCE_BASE.instance[0].segment[...]`.
- Runtime access depends on AMD display MMIO helpers such as `dm_read_reg_func`, `dm_write_reg_func`, `generic_reg_update_ex`, and local register-table initialization macros.
- Neighbor offset headers such as `dcn_3_1_4_offset.h`, `dcn_3_2_0_offset.h`, and other DCN variants provide related maps, but this file remains the ASIC-specific contract for DCN 3.1.5.

## Risks And Invariants

- Numeric offsets and `_BASE_IDX` values must match the generated ASIC register map exactly. Small edits can compile cleanly while breaking hardware programming.
- Macro names are part of a token-pasting API. Renaming, changing instance numbers, or changing suffix order can break consumers that never mention the full macro name literally.
- Offset/base-index pairing is an invariant, but this chunk intentionally begins and ends at partial block boundaries. Chunk-local pairing checks must account for the missing preceding `regDIG2_HDMI_ACR_32_1` line and the later `regVPG5_*` lines.
- Repeated blocks must remain instance-correct. For example, DP3/DIG3 use base address `0xc00`, DP4/DIG4 use `0x1000`, AFMT/DME/VPG blocks are strided by encoder instance, and UNIPHY blocks are strided from base addresses `0x0` through `0xd80`.
- Base index changes are as risky as offset changes. The transition near the end from base index `2` to HPO base index `3` is deliberate and should not be normalized away.
- Gaps in numeric offsets, duplicate-looking patterns, and repeated perfmon/control shapes are expected in generated hardware headers and should not be treated as dead code or accidental duplication without checking the source register database.

## Unresolved Cross-Chunk References

- The source line before this chunk defines `regDIG2_HDMI_ACR_32_1`; only its `_BASE_IDX` partner appears here.
- The rest of the `dce_dc_hpo_hdmi_stream_enc0_vpg_vpg_dispdec` block after line 12827 defines the remaining `regVPG5_*` packet/status/memory/ISRC/MPEG macros.
- The next address blocks after this chunk introduce HPO DP stream encoder and APG registers, which are needed to understand the full HPO stream-encoder path.
- Field meanings, bit masks, and legal values are outside this chunk in the matching `dcn_3_1_5_sh_mask.h` header and hardware register documentation.
- The generator/source database that explains address gaps, instance counts, and base-index selection is not visible in this chunk.
- The runtime code paths that program these registers are outside this range, primarily in DCN 3.1.5 resource, IRQ, GPIO, DMUB, DIO/DCIO, AUX, link encoder, DSC, HPO, and audio/packet code.


### chunk_a0cb81038956_0006 lines 12828-15195

# Chunk Research: chunk_a0cb81038956_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_offset.h`
Line range: 12828-15195

## Scope

This chunk is the final slice of the generated DCN 3.1.5 register-offset header. It continues from a prior HPO HDMI VPG5 block, then defines the HPO DisplayPort stream/link/PHY register map, DCHVM registers, HDA/Azalia controller and stream registers, VGA/Azalia indexed-register constants, and closes the `_dcn_3_1_5_OFFSET_HEADER` include guard at line 15195.

The content is data-only C preprocessor API: no functions, structs, enums, inline helpers, or executable statements appear in this range. The visible register constants use two conventions:

- `reg...` constants for direct MMIO offsets, generally paired with `reg..._BASE_IDX`.
- `ix...` constants for indexed-register offsets, generally not paired with `BASE_IDX` because an index/data access path supplies the containing register window.

This chunk contains 2,037 `#define` lines. Of those, 968 are `reg...` direct-register definitions and 1,069 are `ix...` indexed-register definitions. There are 484 visible `*_BASE_IDX` macros: 378 use base index `2` for display-core/HPO/DCHVM blocks and 106 use base index `3` for HDA/Azalia direct MMIO blocks.

## APIs And Data Defined

The exported API is a large set of symbolic register-offset macros consumed by AMD display and DMUB code through generated register-list/token-pasting macros.

Major direct-register families visible in this chunk:

- Tail of `regVPG5_*` from the previous chunk: generic packet data/status, GSP update controls, memory power, ISRC, and MPEG info registers at offsets `0x0932` through `0x093a` with base index `3`.
- HPO DP stream encoder instances 0-3: `regDP_STREAM_ENC{0..3}_DP_STREAM_ENC_*` clock control, input mux, audio control, clock-ramp FIFO status/control, and spare registers.
- APG instances 0-3: `regAPG{0..3}_APG_*` control, debug generator, packet control, audio CRC control/result, status, memory power, and spare registers.
- DME instances 6-9: `regDME{6..9}_DME_CONTROL` and `regDME{6..9}_DME_MEMORY_CONTROL`.
- VPG instances 6-9: `regVPG{6..9}_VPG_*` generic packet, GSP update, status, memory power, ISRC, and MPEG info registers.
- DP 32-symbol stream encoder instances 0-3: `regDP_SYM32_ENC{0..3}_DP_SYM32_ENC_*` controls for video FIFO, MSA, pixel format, hblank, GSP sideband packet controls, audio SDP, metadata packet control, VBID, panel replay, video CRC, memory power, and spare registers.
- HPO DP link/PHY blocks: `regDP_LINK_ENC{0..1}_*` and `regDP_DPHY_SYM32{0..1}_*` for link encoder clock/spare registers, DPHY status/control, SAT/VC rate controls, training-pattern PRBS/custom patterns, error status, symbol override, and CRC status/count registers.
- DCHVM: `regDCHVM_CTRL0`, `regDCHVM_CTRL1`, `regDCHVM_CLK_CTRL`, `regDCHVM_MEM_CTRL`, `regDCHVM_RIOMMU_CTRL0`, and `regDCHVM_RIOMMU_STAT0`.
- HDA/Azalia direct MMIO: CORB/RIRB command and response ring registers, immediate command/response interfaces, DMA position base registers, Azalia endpoint/root immediate command aliases, and `regAZSTREAM{0..7}_OUTPUT_STREAM_DESCRIPTOR_*` registers.

Major indexed-register families visible in this chunk:

- VGA indexed spaces: `ixSEQ*`, `ixCRTC*`, `ixGRPH*`, and `ixATTR*` constants for sequencer, CRT controller, graphics, and attribute indexed registers.
- Generic Azalia endpoint codec registers: `ixAZALIA_F0_CODEC_*`, descriptor registers such as `ixAUDIO_DESCRIPTOR*`, sink info registers such as `ixSINK_DESCRIPTION*`, input CRC and CRC result register groups, input endpoint codec controls, and root codec controls.
- Azalia stream indexed blocks 0-15: `ixAZF0STREAM{0..15}_AZALIA_FIFO_SIZE_CONTROL`, latency counter control, worst-case latency, cumulative latency, and cumulative request counters.
- Azalia output endpoint indexed blocks 0-7: `ixAZF0ENDPOINT{0..7}_AZALIA_F0_CODEC_*` converter, pin, audio descriptor, sink info, hotplug, LPIB, format-change, wireless-display, remote-keepalive, and audio status/interrupt registers.
- Azalia input endpoint indexed blocks 0-7: `ixAZF0INPUTENDPOINT{0..7}_AZALIA_F0_CODEC_INPUT_*` converter, input pin, unsolicited response, input pin sense, multichannel, HBR, channel allocation, hotplug, configuration default, LPIB, input status, and infoframe registers.

Several macro names intentionally share the same numeric offset where hardware exposes multiple named fields through one register address. Examples include CORB read/write pointer aliases, CORB control/status/size at `0x4b7013`, RIRB write pointer/interrupt count at `0x4b7016`, RIRB control/status/size at `0x4b7017`, stream FIFO size/format pairs, and immediate command interface data/index aliases.

## Control Flow

There is no runtime control flow in this chunk. It affects execution only through compile-time constants used by register access code.

The normal consuming flow is:

1. A DCN 3.1.5 implementation file includes this header and the matching `dcn_3_1_5_sh_mask.h`.
2. Register-list macros paste symbolic register names into `reg<name>`/`reg<name>_BASE_IDX` or use `ix<name>` for indexed spaces.
3. Direct MMIO helpers combine `reg...` offsets with the selected base segment from `*_BASE_IDX`.
4. Indexed-register helpers write an index register and read or write the data register using the `ix...` value.

For the visible families, this indirectly drives HPO DP stream programming, sideband/audio packet generation, link training/test pattern setup, DCHVM/RIOMMU state, HDA command rings, Azalia stream descriptors, endpoint codec state, and VGA/Azalia indexed accesses.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants represent hardware address metadata.

State affected by consumers includes:

- HPO DP stream encoder state: input muxing, audio enable/control, MSA fields, VBID, stream enable, panel replay, sideband packet controls, and CRC capture.
- Packet/audio generator state: APG, VPG, DME, ISRC/MPEG info, GSP frame/immediate update controls, and memory-power controls.
- Link/PHY state: DP link encoder clock control, DPHY VC/SAT rate state, training pattern data, symbol override, error status, and CRC diagnostics.
- DCHVM and RIOMMU state for display virtualization or memory isolation paths.
- HDA/Azalia controller state: CORB/RIRB DMA rings, immediate command/response flow, DMA position base, stream descriptor buffers, stream formats, LPIB tracking, and endpoint codec controls.
- VGA/Azalia indexed state behind index/data register windows.

For direct MMIO definitions, the `*_BASE_IDX` value is part of the address contract. An otherwise correct offset paired with base index `2` instead of `3`, or vice versa, can target a different register aperture.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn315.c` includes `dcn/dcn_3_1_5_offset.h` together with `dcn/dcn_3_1_5_sh_mask.h` to build DCN315 DMUB register tables.
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn315/irq_service_dcn315.c` includes this offset header and the matching mask header for DCN315 interrupt register definitions.
- The matching field mask/shift definitions live in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`; this chunk cannot describe bit-level semantics by itself.
- Absolute direct-register addresses depend on AMD display base-address macros or structures used by generated register tables. This header provides offsets and base segment indexes, not the final mapped virtual address.
- Indexed `ix...` macros depend on indexed-access helpers and the correct endpoint/stream selector state. The numeric `ix` offset alone is not enough to identify an absolute MMIO address.
- Neighbor ASIC headers, especially other `dcn_3_1_*_offset.h` variants, likely share generated naming patterns but remain separate hardware contracts.

## Risks And Invariants

- Register-map fidelity is the central invariant. Editing a numeric offset or `BASE_IDX` can silently redirect MMIO to the wrong display or audio register.
- Macro names are part of the API. Token-pasting consumers require exact prefixes, instance numbers, and suffix spelling.
- The first lines are a continuation of the VPG5 block whose `addressBlock` comment and first macros are outside this range. Chunk-local validation must not infer that VPG5 is fully represented here.
- Direct and indexed namespaces differ. Treating `ix...` constants as direct `reg...` offsets, or expecting `ix..._BASE_IDX` pairs, would be wrong.
- Duplicate numeric offsets are often intentional aliases for packed registers or index/data views. Duplicate-value checks need block-specific awareness.
- HPO stream, APG, DME, VPG, and DP_SYM32 blocks are repeated instance patterns. Copy/paste or generator mistakes that keep the right shape but wrong instance number or stride would compile and still program the wrong block.
- Base index split is important: display/HPO/DCHVM direct blocks use base index `2`, while Azalia direct MMIO blocks in this chunk use base index `3`.
- Endpoint indexed blocks 0-7 and stream indexed blocks 0-15 have highly regular definitions. A missing or shifted register in one instance can be hard to spot manually because most surrounding lines still look correct.
- The chunk closes the include guard. Any later generated content would be excluded unless inserted before line 15195.

## Unresolved Cross-Chunk References

- Lines before 12828 contain the start of the VPG5 block, including its address-block comment and earlier `regVPG5_VPG_GENERIC_PACKET_ACCESS_CTRL` macro pair.
- The opening license and include guard are in earlier chunks; this range only sees the final `#endif`.
- Field-level meanings, masks, and shifts are in `dcn_3_1_5_sh_mask.h`, outside this chunk.
- The code that instantiates register tables and performs MMIO/indexed reads and writes is outside this chunk, mainly in DCN315 DMUB, IRQ, display resource, stream encoder, link encoder, audio, and low-level register helper code.
- The generated source database for DCN 3.1.5 register offsets is not visible here, so gaps in numeric offsets, aliasing, and block ordering can be reported but not independently justified from this chunk alone.

