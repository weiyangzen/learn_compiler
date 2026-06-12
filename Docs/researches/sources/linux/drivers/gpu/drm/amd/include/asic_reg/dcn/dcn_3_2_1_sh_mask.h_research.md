# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_b558fb1dedaa_0001: lines 1-2372
- chunk_af186878e4bc_0002: lines 2373-4915
- chunk_3130edd01877_0003: lines 4916-7585
- chunk_fbe652535185_0004: lines 7586-10085
- chunk_38f68505229e_0005: lines 10086-12641
- chunk_8b6852a0b235_0006: lines 12642-15204
- chunk_e1ffd12791c5_0007: lines 15205-17719
- chunk_ecfdfe8ebc7f_0008: lines 17720-20177
- chunk_db4234af7961_0009: lines 20178-22686
- chunk_1fa356789f11_0010: lines 22687-25270
- chunk_f113ae47e9ab_0011: lines 25271-27736
- chunk_1934f58b95b7_0012: lines 27737-30157
- chunk_fe1006df0996_0013: lines 30158-32555
- chunk_ccc1892d9d87_0014: lines 32556-34953
- chunk_f7b45350b6cd_0015: lines 34954-37364
- chunk_ccf93675cc6f_0016: lines 37365-39705
- chunk_b915c823bc93_0017: lines 39706-42229
- chunk_48acff6953e0_0018: lines 42230-44689
- chunk_c836a279be0d_0019: lines 44690-47086
- chunk_bed547c8b30b_0020: lines 47087-49653
- chunk_61dc909c46f7_0021: lines 49654-52102
- chunk_4329b6bcb594_0022: lines 52103-54473
- chunk_d323ba39364f_0023: lines 54474-56598

## Synthesized Findings

### chunk_b558fb1dedaa_0001 lines 1-2372

# Chunk Research: chunk_b558fb1dedaa_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_sh_mask.h`
Line range: 1-2372

## Scope

This chunk is the opening section of the generated AMD DCN 3.2.1 register shift/mask header. It contains the AMD license, the file include guard `_dcn_3_2_1_SH_MASK_HEADER`, and generated `#define` constants for hardware register fields. There are no C functions, structs, enums, variables, inline helpers, includes, or executable statements in this range.

The visible range contains 2,173 `#define` lines: 1 include-guard define, 1,094 `__SHIFT` field-position macros, and 1,078 `_MASK` field-mask macros. The field macros cover 164 visible register names. The chunk starts at the beginning of the file and ends in the middle of the `OTG2_INTERRUPT_DEST` register group, so the last register is incomplete in this chunk.

## APIs And Data Defined

The exported API is a preprocessor macro namespace consumed by AMDGPU display register helper code:

- `REGISTER__FIELD__SHIFT` gives the low-bit position of `FIELD` inside a hardware register.
- `REGISTER__FIELD_MASK` gives the bit mask for that same field.
- Register comments such as `//DENTIST_DISPCLK_CNTL` and address-block comments group the generated constants by hardware block.

Major register domains in this chunk:

- `dce_dc_dccg_dccg_dfs_dispdec`: starts with `DENTIST_DISPCLK_CNTL`, defining DISPCLK and DPPCLK divider/change handshake fields.
- `dce_dc_dccg_dccg_dispdec`: the largest part of the chunk, covering DCCG clock control and gating. Visible groups include PHY PLL pixel-clock resync controls for PHY A-E, DP/DTB/DSC/DPP/audio DTO phase/modulo controls, DP stream and HDMI stream clock selection/enables, DPREFCLK/REFCLK/DISPCLK/SOCCLK/DPPCLK clock-gate turn-on/off delay fields, DCCG gate-disable registers, GTC and DS DTO controls, DTBCLK pixel-rate controls, OTG pixel-rate controls for OTG0-OTG3, DCCG soft reset, VSYNC counter/latch controls, symbol clock controls, and DMCUB clock source selection.
- `dce_dc_dmu_rbbmif_dispdec`: RBBM interface timeout, status, interrupt status, timeout-disable, and status-flag fields. These include timeout client bitmaps, timeout address/op/status/ack fields, and invalid-access flags.
- `dce_dc_dmu_ihc_dispdec`: display interrupt and interrupt-destination surfaces. Visible groups include GPU timer start-position fields for V update/startup/ready/flip/V update no lock/flip away, `DISP_INTERRUPT_STATUS` plus `CONTINUE` through `CONTINUE25`, and destination routing registers for DCCG, DMU, DCPG, MMHUBBUB, WB, DCHUB, MPC, OPTC, and OTG0-OTG2.

Several visible register patterns are repeated by instance:

- `PHYPLL[A-E]_PIXCLK_RESYNC_CNTL` repeats resync enable, deep-color DTO status/control, and pixel-clock enable fields.
- `OTG[0-3]_PIXEL_RATE_CNTL`, `DP_DTO[0-3]_*`, `DPPCLK[0-3]_DTO_PARAM`, `DTBCLK_DTO[0-3]_*`, and `DCCG_VSYNC_OTG[0-5]_LATCH_VALUE` expose per-pipe/per-clock-instance field maps.
- `DISP_INTERRUPT_STATUS_CONTINUE*` maps a long interrupt status chain, with bit 31 used as a continue indicator in many groups.
- `*_INTERRUPT_DEST` groups route display interrupts to destinations on a per-source basis.

## Control Flow

There is no runtime control flow in this chunk. It has no branches, loops, macro functions, conditional compilation blocks, or include-order logic beyond the header guard.

The only ordering is generated register-map order:

1. License and include guard.
2. DCCG DFS display-clock divider and change status fields.
3. DCCG display clock, reference clock, DTO, stream clock, gate-disable, soft-reset, and VSYNC counter/latch fields.
4. RBBMIF timeout/status/interrupt fields.
5. DMU IHC GPU timer, interrupt status chain, and interrupt destination fields.
6. Start of the `OTG2_INTERRUPT_DEST` destination field group.

Runtime sequencing, polling, interrupt acknowledgment, clock programming, and MMIO read/modify/write behavior are implemented in AMDGPU/DCN consumer code that includes this header together with the companion offset header.

## State And Data Effects

This chunk has no direct software or hardware side effects. It does not read or write MMIO, allocate memory, mutate driver state, acquire locks, or emit code by itself.

The constants indirectly describe hardware state that consumers can read or write:

- Clock divider/change state for DISPCLK and DPPCLK.
- Pixel clock and stream clock routing/enables for PHY PLLs, DP streams, HDMI stream clock, symbol clocks, DTBCLK, DSCCLK, DPPCLK, and audio DTOs.
- Clock-gating disable bits and clock-gate timing delays for many DCCG-managed clock roots.
- DCCG soft-reset bits for clock domains and DTO paths.
- GPU timer start positions and VSYNC counter/latch controls used by display timing and interrupt logic.
- RBBMIF timeout status, timeout-disable masks, invalid access flags, and timeout interrupt acknowledgment fields.
- Display interrupt status bits and destination-routing bits for DCCG, DMU/DMCUB, DCPG, MMHUBBUB, WB, DCHUB/HUBP, MPC, OPTC, and OTG interrupt sources.

Incorrect masks or shifts would usually compile successfully if macro names still exist, but consumers could program the wrong bit, fail to detect or clear a hardware event, misroute an interrupt, gate an active clock, or poll the wrong status field.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_offset.h` supplies the matching register address/base macros. This `_sh_mask` header only supplies field layout.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn321/dcn321_resource.c` includes both `dcn_3_2_1_offset.h` and this file. In that consumer, generated shift/mask names are expanded into structures such as `dccg_shift` and `dccg_mask` through list macros like `DCCG_MASK_SH_LIST_DCN32(__SHIFT)` and `DCCG_MASK_SH_LIST_DCN32(_MASK)`.
- AMD display register helper conventions in `reg_helper.h` and related DCN object headers depend on token-pasting register and field names into the exact `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` spellings used here.
- Higher-level DCN 3.2/3.2.1 code supplies semantic sequencing for clock programming, DTO setup, interrupt handling, RBBMIF timeout handling, and power/clock gating. The legal values, reset values, access types, write-one-to-clear behavior, and timing requirements are not encoded in this header.
- The source appears generated from AMD register metadata. The generator or hardware register database is the authoritative dependency for bulk correctness and regeneration.

## Risks And Invariants

- The generated invariant is that each field should have a matching `__SHIFT` and `_MASK` macro with compatible bit position and width. This chunk's counts are unbalanced because the line range ends inside `OTG2_INTERRUPT_DEST`.
- Macro spelling is part of the API. Fields whose hardware names contain `MASK`, `STATUS`, `ACK`, `DEST`, or `CONTINUE` produce names that can look redundant but must be used exactly.
- Many clock-control groups use repeated instance suffixes and near-identical field names. Copying a `DP_DTO`, `DPPCLK`, `DTBCLK`, `OTG`, `PHYPLL`, or `SYMCLK` macro from the wrong instance would silently target a different clock path.
- Gate-disable and soft-reset fields are high risk because a wrong bit can disable an active display clock, hold a block in reset, or prevent clock-gating power behavior.
- DTO phase/modulo and divider fields are dense multi-bit values. Callers must apply both the mask and shift and must validate values elsewhere; these macros do not enforce range or unit semantics.
- Interrupt status, destination, mask, clear, and acknowledgment concepts are close in name but semantically different. Confusing status bits with destination bits or timeout ACK fields can leave interrupts stuck, route them incorrectly, or clear/report the wrong event.
- `DISP_INTERRUPT_STATUS_CONTINUE*` groups form a chained status surface. Missing a continue bit or using a field from the wrong continuation register can hide later interrupt sources.
- Full-width fields such as DTO increment/modulo, GPU timer read, and latch values use `0xFFFFFFFFL`; callers must know whether writes are legal and whether values are latched, sticky, or read-only from hardware documentation or consumer code.
- Local edits to this generated header are fragile. Manual changes may be overwritten by regeneration and are hard to review because most errors are single-bit constants.

## Unresolved Cross-Chunk References

- `OTG2_INTERRUPT_DEST` starts at line 2352 and is incomplete at this chunk boundary. Lines 2373 and later contain the remaining masks for the fields whose shifts are visible here, and following chunks continue with `OTG3_INTERRUPT_DEST`.
- The file-level `#endif` for `_dcn_3_2_1_SH_MASK_HEADER` is outside this chunk, so this range alone does not show the complete guarded header.
- Register offsets and base-index definitions for all names in this chunk are outside this source file in the companion offset header.
- Active use sites for many field macros are outside this chunk in DCN/DCCG, resource, interrupt, clock-manager, and register-helper code.
- Access semantics such as read-only, write-one-to-clear, sticky status, reset value, reserved-bit preservation, and required clock/interrupt sequencing are not visible in this generated shift/mask slice.


### chunk_af186878e4bc_0002 lines 2373-4915

# Chunk Research: chunk_af186878e4bc_0002

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_sh_mask.h`
Line range: 2373-4915

## Scope

This chunk is a generated-style AMD DCN 3.2.1 register shift/mask header slice. It contains preprocessor constants only: `#define` entries for register bit-field `__SHIFT` values and matching `_MASK` values. There are no C functions, structs, enums, inline helpers, or runtime statements in this range.

The chunk starts in the middle of `OTG2_INTERRUPT_DEST` mask definitions and ends in the middle of `MMHUBBUB_WARMUP_CONTROL_STATUS` definitions.

## APIs and Register Surfaces

The API exposed by this chunk is the macro namespace consumed by AMDGPU DC/DCN register access helpers. Each register field generally appears as:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Major register groups visible in this chunk:

- OTG interrupt routing: tail of `OTG2_INTERRUPT_DEST`, then complete `OTG3_INTERRUPT_DEST`, `OTG4_INTERRUPT_DEST`, and `OTG5_INTERRUPT_DEST` fields for CPU SS, DRR timing, V update, snapshot, forced count/sync, triggers, vertical interrupts, vstartup/vready/vsync, no-lock update, and DRR v-total reach destinations.
- Display output interrupt routing: `DIG_INTERRUPT_DEST`, `I2C_DDC_HPD_INTERRUPT_DEST`, `DIO_INTERRUPT_DEST`, `DCIO_INTERRUPT_DEST`, `HPD_INTERRUPT_DEST`, `AZ_INTERRUPT_DEST`, `AUX_INTERRUPT_DEST`, `DSC_INTERRUPT_DEST`, and `HPO_INTERRUPT_DEST`.
- DMU miscellaneous and power gating blocks: `CC_DC_PIPE_DIS`, `DMU_CLK_CNTL`, `DMCUB_SMU_INTERRUPT_CNTL`, `SMU_INTERRUPT_CONTROL`, `DMU_MISC_ALLOW_DS_FORCE`, `DOMAIN{0,1,2,3,16,17,18,19}_PG_CONFIG`, `DOMAIN*_PG_STATUS`, `DCPG_INTERRUPT_STATUS`, `DCPG_INTERRUPT_STATUS_2`, `DCPG_INTERRUPT_CONTROL_1`, `DCPG_INTERRUPT_CONTROL_3`, and `DC_IP_REQUEST_CNTL`.
- DMCUB memory, interrupt, mailbox, timer, scratch, control, and fault registers: region offsets/top addresses for regions 0, 1, 2, 4, 5, 6, 7 and region 3 CW0-CW7 windows; `DMCUB_INTERRUPT_ENABLE`, `ACK`, `STATUS`, `TYPE`, external interrupt status/context/ack, fetch/write/undefined-address fault addresses, security and memory controls, inbox/outbox base/size/read/write pointers, timer triggers/window/current, scratch0-scratch23, GPINT datain/dataout registers, processor ID, and low-power/memory power controls.
- DWB top and color pipeline registers: DWB clock/memory power, frame capture mode and flow controls, source/window sizes, update and CRC controls, output control, backpressure, host read, overflow status/counter, soft reset, HDR multiplier, gamut remap mode/format/matrices, OGAM control/LUT, RAM A and RAM B start/end/offset/region programming.
- VGA and legacy MMHUBBUB VGA registers: VGA page addresses, render/sequencer/mode/surface/memory/HDP/cache controls, D1-D6 VGA controls, status/interrupt clear/status/control, main/test/QOS/source select, CRTC/SEQ/GRPH/DAC indexed I/O style registers, and related `GEN*`/`ATTR*` aliases.
- MCIF and MCIF writeback blocks: `MCIF_CONTROL`, write-combine and outstanding counters, `MCIF_WB_BUFMGR_*`, buffer pitch, per-buffer status/status2 for buffers 1-4, Y/C low and high addresses, resolution, VCE lock/slice controls, pstate/SCLK/self-refresh/QOS/security controls, buffer luma/chroma size, arbitration, test debug, watermark, VMID, and minimum TTO fields.
- MMHUBBUB warmup start: `MMHUBBUB_WARMUP_CONFIG` and the first fields of `MMHUBBUB_WARMUP_CONTROL_STATUS`.

## Control Flow

There is no executable control flow. The only ordering is textual grouping by hardware address block comments and register comments. Runtime behavior is introduced by downstream C code that includes this header and passes these macros to register read/modify/write helpers.

Important implicit flow for consumers:

- A consumer selects a register field macro pair.
- It shifts a value by the `__SHIFT` macro and masks it with the `_MASK` macro, usually through AMD register helper macros.
- Hardware side effects depend on the target register, not on this header. Interrupt ACK bits, status bits, lock bits, power-gating controls, and buffer manager fields are all potentially side-effectful when written by register access code elsewhere.

## State Model

This chunk describes hardware state layout, not software-owned state.

- Interrupt destination and enable/status/ack fields model routing and lifecycle state for display, DMCUB, HPD, AUX, audio, DSC, DIO/DCIO, and power-gating interrupts.
- DMU and DCPG fields model display power-gating requests, status, interrupt masks, and force/deep-sleep controls.
- DMCUB fields model firmware memory windows, mailbox rings, scratch registers, interrupt classification, fault addresses, security controls, and processor/control state.
- DWB and OGAM fields model writeback capture state, color conversion/gamut/OGAM LUT programming, CRC/overflow state, output format, and frame capture geometry.
- VGA fields model legacy VGA aperture, indexed register access, render/mode/cache/interrupt/status controls, and per-pipe VGA enables.
- MCIF writeback fields model buffer manager ownership/locks, active buffer status, overflow/new-content flags, memory addresses, sizes, resolutions, arbitration, watermark, pstate, security, and VMID controls.
- MMHUBBUB warmup fields begin modeling warmup QOS/AWID and warmup control/status bits.

## Dependencies

Direct dependencies are preprocessor-level only:

- This header depends on inclusion by AMDGPU/DCN code that knows the register addresses from companion `*_offset.h` headers and register access helper macros.
- The naming convention must remain synchronized with generated register lists and with code using macros such as `REG_FIELD`, `REG_SET`, `REG_UPDATE`, or table initializers that concatenate register and field names.
- Field meanings depend on AMD DCN 3.2.1 hardware documentation and matching generated headers for offsets/defaults. This chunk alone supplies only bit positions and masks.

Visible address block comments indicate the hardware blocks covered here:

- `dce_dc_dmu_dmu_misc_dispdec`
- `dce_dc_dmu_dc_pg_dispdec`
- `dce_dc_dmu_dmcub_dispdec`
- `dce_dc_wb0_dispdec_dwb_top_dispdec`
- `dce_dc_wb0_dispdec_dwbcp_dispdec`
- `dce_dc_mmhubbub_vga_dispdec`
- `dce_dc_mmhubbub_vgaif_dispdec`
- `dce_dc_mmhubbub_mcif_wb0_dispdec`
- `dce_dc_mmhubbub_mmhubbub_dispdec`

## Risks and Edge Cases

- The chunk begins after the `OTG2_INTERRUPT_DEST` `__SHIFT` definitions, so local analysis of OTG2 is incomplete unless the previous chunk is merged.
- The chunk ends before all `MMHUBBUB_WARMUP_CONTROL_STATUS` fields and following warmup/MMHUBBUB registers are visible, so warmup control reporting is incomplete in this chunk.
- Generated macro names are long and highly regular; manual edits can silently break token-concatenation users even when the numeric mask remains plausible.
- Some names include repeated `MASK` tokens, such as fields named `*_MASK` producing macros like `MCIF_WB_WATERMARK__MCIF_WB_CLI_WATERMARK_MASK_MASK`; these are expected from field naming but are easy to misread as generator mistakes.
- Several registers expose write-one/ack/status-looking fields (`*_ACK`, `*_STATUS`, interrupt controls, overflow/status clear, VCE locks). Incorrect downstream use of masks can acknowledge or alter hardware state unexpectedly.
- Address fields are split into low/high registers and may represent wider physical addresses. Consumers must combine them with the corresponding offset/address register semantics from other chunks and offset headers.
- Repeated per-instance groups for OTG3-5, DWB OGAM RAM A/B regions, VGA D1-D6 controls, MCIF WB buffers 1-4, and DMCUB CW0-CW7 windows invite copy/paste or index mapping errors in tables.

## Unresolved Cross-Chunk References

- `OTG2_INTERRUPT_DEST` is partial here. Its earlier `__SHIFT` definitions and the register comment start before line 2373.
- `OTG0_INTERRUPT_DEST`, `OTG1_INTERRUPT_DEST`, and the start of `OTG2_INTERRUPT_DEST` are outside this chunk but are likely needed to understand full OTG interrupt destination coverage.
- `MMHUBBUB_WARMUP_CONTROL_STATUS` continues after line 4915 with its remaining masks, and subsequent warmup/MMHUBBUB register definitions are outside this chunk.
- Register addresses, reset values, and any instance tables are not in this `*_sh_mask.h` slice. They must be resolved from companion generated headers and AMDGPU DCN source that includes this file.
- Runtime semantics for DMCUB inbox/outbox, interrupt ACK/status behavior, DWB buffer manager ownership, VGA legacy access, and MCIF writeback watermarks are implemented in other source files and cannot be determined from this macro-only chunk alone.


### chunk_3130edd01877_0003 lines 4916-7585

# Chunk Research: chunk_3130edd01877_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_sh_mask.h`
Line range: 4916-7585

## Scope

This chunk is a generated register field header for AMD DCN 3.2.1 display hardware. It contains C preprocessor constants only: `*_SHIFT` bit offsets and `*_MASK` bit masks for memory hub, HDA/Azalia audio, DCHUBBUB, VM request, HUBP0, HUBPREQ0, and the beginning of HUBPRET0 fields. There are no functions, structs, enums, inline helpers, or runtime statements in this line range.

The chunk contains 2053 visible `#define` entries. It starts in the middle of the `MMHUBBUB_WARMUP_CONTROL_STATUS` register, after that register's shift definitions, and ends in the middle of `HUBPRET0_HUBPRET_READ_LINE_STATUS`, before the rest of that register's shifts and masks.

## APIs Defined In This Chunk

The API surface is the macro namespace consumed by AMDGPU display code through register read/modify/write helpers. Each register field normally appears as two macros:

- `<REGISTER>__<FIELD>__SHIFT` gives the right-shift amount for packing or unpacking a field.
- `<REGISTER>__<FIELD>_MASK` gives the already-positioned bit mask for that field.

Major register groups visible in this chunk:

- MMHUBBUB and WBIF tail: warmup base/high/region, min TTO, SOCCLK deep sleep mode, SMU watermark change controls, WBIF0 misc/status counters, VGA split, MMHUBBUB memory power, clock gating, soft reset, DMU error status, client unit IDs, and warmup VMID. The first five visible lines are mask-only macros for `MMHUBBUB_WARMUP_CONTROL_STATUS`.
- `dce_dc_hda_azf0controller_dispdec`: Azalia controller clock gating, audio DTO, SOCCLK deep sleep exit controls, DMA snoop/isochronous controls, RIRB/DP/CORB controls, cyclic buffer position/sync, global and stream payload capabilities, CRC controls/results for input and output paths, and Azalia memory power control/status.
- `dce_dc_hda_azf0root_dispdec`: codec root vendor/device and revision IDs, channel count, resync FIFO, function parameters, power state, reset, subsystem ID response bytes, converter synchronization, audio port connectivity overrides, and GTC group offsets.
- `dce_dc_hda_az_misc_dispdec`: Azalia clock gate/test clock controls.
- `dce_dc_hda_azf0stream0_dispdec` through `azf0stream15`: repeated indirect stream register access macros, with `AZALIA_STREAM_REG_INDEX`, `AZALIA_STREAM_REG_WRITE_EN`, and `AZALIA_STREAM_REG_DATA`.
- `dce_dc_hda_azf0endpoint0_dispdec` through `endpoint7`, and `azf0inputendpoint0` through `inputendpoint7`: repeated endpoint and input-endpoint indirect register index/data macros.
- `dce_dc_dchubbubl_hubbub_dispdec`: DCHUBBUB arbitration, QoS, DRAM self-refresh and p-state force controls, user retraining, watermark sets A-D, MALL controls, timeout enable, global timer, surface checker addresses, VTG0-VTG3 controls, soft reset, clock and DCFCLK controls, performance measurement, vline snapshot, status/error clear fields, timeout interrupt controls, and `FMON_CTRL`.
- `dce_dc_dchubbubl_hubbub_sdpif_dispdec`: SDPIF status/configuration, VM request physical bits, force-I/O status capture, FB/AGP/HBM aperture registers, per-pipe security/noalloc settings for surface, dmetadata, DCC metadata, cursor, and GPUVM, request rate limit, and SDPIF memory power control/status.
- `dce_dc_dchubbubl_hubbub_ret_path_dispdec`: return path memory power, DCHUBBUB CRC selection/results, DCC statistic counters, compbuf and DET sizing, memory power mode/status, compbuf reserved space, and debug DET depth.
- `dce_dc_dchubbubl_hubbub_vmrq_if_dispdec`: VM context 0-15 page-table depth/block-size controls, page-table base/start/end high/low words, default fault address and attributes, fault control/status, and fault address capture.
- `dce_dc_dcbubp0_dispdec_hubp_dispdec`: HUBP0 surface pixel format, rotation/mirror/alpha, address and tiling config, primary/secondary luma/chroma viewport start/dimensions, request size, HUBP control/status/underflow/timeout fields, HUBP clock gating/status, VM page config, MALL config/status, and DCFCLK/DPPCLK measurement windows.
- `dce_dc_dcbubp0_dispdec_hubpreq_dispdec`: HUBPREQ0 pitch, VMID, primary/secondary surface and meta surface addresses for luma/chroma, surface security/DCC controls, flip controls and flip interrupt status/clear/mask fields, in-use and earliest-in-use addresses, expansion mode, TTU/QoS controls, VM aperture and L1 TLB controls, blank/prefetch/destination timing, vblank/flip/nominal delivery parameters, cursor settings, request memory power, p-state force, and HUBPREQ status registers.
- `dce_dc_dcbubp0_dispdec_hubpret_dispdec`: beginning of HUBPRET0 return-side controls, including DET buffer base/crossbar selection, DMROB/PIXCDC memory power, read-line controls, read-line interrupt control/status/clear/mask fields, and read-line value. `HUBPRET0_HUBPRET_READ_LINE_STATUS` is incomplete in this chunk.

## Control Flow

There is no direct control flow. The only ordering is declarative:

- Register comments identify the hardware register whose fields follow.
- Address-block comments identify the generated hardware block namespace.
- For each field, users are expected to combine `SHIFT` and `MASK` macros with external register helpers to pack, extract, set, clear, or poll register bits.

Runtime control flow is in consumers outside this file, for example display initialization, watermark programming, VM setup, hub request programming, flip handling, interrupt servicing, clock gating, soft reset, and debug/status polling.

## State And Data Effects

This chunk does not mutate state by itself. It defines constants that authorize external code to mutate or inspect MMIO state. The affected hardware state includes:

- MMHUBBUB/WBIF warmup, watermark, client ID, memory power, clock gate, and reset state.
- Azalia audio DMA, codec, stream, endpoint, CRC, clock, and memory power state.
- DCHUBBUB arbitration watermarks, p-state/self-refresh permissions, MALL use, timeout/error state, CRC/DCC statistic capture, compbuf/DET allocation, and memory power state.
- Display VM aperture, page table, context, fault, and force-I/O status state.
- HUBP0 and HUBPREQ0 surface format/address/pitch/viewport, tiling, VMID, DCC/TMZ, flip, prefetch, TTU/QoS, cursor, p-state, and status state.
- HUBPRET0 read-line interrupt and return-path formatting/power state.

Several macros name write-one-to-clear or write-request style fields, such as `*_CLEAR`, `*_ACK`, `*_REQUEST`, `*_REQ`, `*_SOFT_RESET`, `*_FORCE`, and `*_DIS`. Consumer code must treat those as control side effects rather than ordinary persistent configuration bits.

## Dependencies

This chunk depends on the surrounding generated register header organization:

- Register address macros are not in this chunk; these are field shift/mask definitions only. Consumers need the corresponding `dcn_3_2_1_offset.h` or related generated address headers to identify MMIO offsets.
- Higher-level AMDGPU/DC register helper macros and functions outside this file perform actual masked read/modify/write operations.
- Semantic interpretation of enumerated bit values is outside this chunk. For example, fields such as pixel format, tiling `SW_MODE`, VM page-table depth, MALL mode, p-state change type, security level, and memory power mode expose bit ranges but not the value-to-meaning tables.
- The repeated stream/endpoint/input-endpoint blocks depend on external indexed-register access sequencing: write/select an index field, optionally set a write-enable bit, then access the data register.
- The VM and surface-address macros depend on external address alignment and high/low split rules. This chunk exposes low 32-bit masks and high 4/16/21/24/30-bit masks but not unit scaling.

## Risks And Invariants

- The chunk boundary splits `MMHUBBUB_WARMUP_CONTROL_STATUS`. Its `*_SHIFT` macros are immediately before line 4916, while only masks are visible here. A merged report or consumer audit should join the preceding chunk for this register.
- The chunk boundary also splits `HUBPRET0_HUBPRET_READ_LINE_STATUS`. Only `PIPE_READ_VBLANK` and `PIPE_READ_LINE0_INSIDE` shift macros are visible here; later shift fields and all masks are after line 7585.
- Mask/shift pairs are generated data. A typo, dropped suffix, or stale generated value would cause wrong bit packing and could silently corrupt MMIO programming. The visible pairs mostly follow the invariant that each mask equals the field width shifted by the corresponding shift value.
- Many status/control registers combine enable, status, clear, and mask fields in one word. Read/modify/write users must avoid unintentionally writing clear or acknowledge bits while updating enable fields.
- Address registers are split across low/high words. Consumers must preserve alignment and pair updates correctly, especially for surface, meta surface, page-table, default fault, aperture, AGP, HBM, and force-I/O address fields.
- HUBPREQ0 surface and flip fields are tightly coupled with HUBP0 format/tiling/viewport fields. Programming one group without matching the other can create fetch faults, underflow, stale flip state, or incorrect display composition.
- VM context and fault-control fields expose interrupt enable/clear/status and range/PRQ fault disable bits. Incorrect configuration can hide VM faults or create repeated fault interrupts.
- Power and clock gate fields for MMHUBBUB, Azalia, DCHUBBUB, SDPIF, return path, compbuf, DET, HUBPREQ, and HUBPRET must be coordinated with block activity/status bits. Forcing power down or gating clocks while requests are outstanding risks hangs or timeouts.
- Watermark and p-state fields appear in repeated A-D sets plus change-request/status controls. Consumer code must keep the selected set and request protocol synchronized with the current display configuration.
- Repeated numbered register families are easy to index incorrectly. Stream blocks run 0-15; endpoint and input-endpoint blocks run 0-7; VM contexts run 0-15; surface checkers and VTG controls run 0-3.

## Unresolved Cross-Chunk References

- The start of `MMHUBBUB_WARMUP_CONTROL_STATUS` is outside this chunk, including its register comment and all shift definitions.
- The end of `HUBPRET0_HUBPRET_READ_LINE_STATUS` is outside this chunk, including remaining shift definitions and masks.
- The surrounding file contains additional DCN register families before and after this range, including likely sibling HUBP/HUBPREQ/HUBPRET/CURSOR instances not covered here.
- Register offsets, block base addresses, generated include guards, and any aliases or instance replication macros are outside this line range.
- Runtime users in AMDGPU display code are outside this chunk; this report identifies the constants available here but does not prove which paths program each field.
- Hardware value enumerations and programming sequences are not documented in these macros and require the relevant DCN register specification or consumer code.


### chunk_fbe652535185_0004 lines 7586-10085

# Chunk Research: chunk_fbe652535185_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_sh_mask.h`
Line range: 7586-10085

## Scope

This chunk is a generated-style slice of the DCN 3.2.1 register shift/mask header. It is data-only C preprocessor content: no functions, structs, enums, storage, inline helpers, conditionals, or executable statements appear in the requested range.

The range contains 2,112 `#define` lines: 1,055 `__SHIFT` macros and 1,057 `_MASK` macros. The two-extra mask count is caused by chunk boundaries: line 7586 starts after two `HUBPRET0_HUBPRET_READ_LINE_STATUS` shift definitions that belong to masks still visible in this chunk, and line 10085 ends at a complete `HUBPREQ3_PREFETCH_SETTINGS` register before the next register starts.

The visible address blocks cover the tail of `HUBPRET0`, complete cursor and HUBP/HUBPREQ/HUBPRET groups for pipes 1 and 2, the start of pipe 3 HUBP/HUBPREQ groups, and complete cursor groups for cursor instances 0, 1, and 2.

## APIs And Data Defined

The public API surface is the macro namespace consumed by AMD display register helpers:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit position for a field inside a hardware register.
- `<REGISTER>__<FIELD>_MASK` gives the bit mask for that field.
- Register names are instance-qualified, for example `HUBP1_DCHUBP_CNTL`, `HUBPREQ2_DCSURF_FLIP_CONTROL`, `HUBPRET1_HUBPRET_INTERRUPT`, and `CURSOR0_2_CURSOR_CONTROL`.

Major visible register families:

- Tail of `HUBPRET0_HUBPRET_READ_LINE_STATUS`: read-vblank/read-line status bits for pipe 0, but only part of the register definition is inside this chunk.
- `CURSOR0_0`, `CURSOR0_1`, and `CURSOR0_2`: cursor enable/mode/pitch/lines-per-chunk, surface address high/low, size, position, hot spot, stereo offsets, destination offset, cursor memory power state, DMDATA address/control/QoS/status, and software DMDATA payload controls.
- `HUBP1`, `HUBP2`, and `HUBP3`: surface format/address/tiling configuration, primary/secondary luma and chroma viewport geometry, request-size configuration, blank/reset/underflow/timeout/VTG control, clock-gating status/control, VM page configuration, MALL selection/sub-viewport configuration, DCFCLK/DPPCLK measurement windows, and MALL status bits.
- `HUBPREQ1` and `HUBPREQ2`: surface pitch, VMID, primary/secondary luma/chroma surface and metadata addresses, TMZ/DCC controls, flip controls and flip interrupts, in-use and earliest-in-use address readbacks, expansion modes, TTU/QoS controls, VM aperture/TLB controls, prefetch/vblank/flip/nominal delivery timing parameters, cursor delivery settings, memory power controls/status, UCLK p-state force bits, and request-status registers.
- `HUBPRET1` and `HUBPRET2`: DET buffer/crossbar control, memory power controls/status, read-line control windows, read-line interrupt bits, read-line values, and read-line status bits.
- Start of `HUBPREQ3`: this chunk includes surface pitch/address/control, flip/in-use/TTU/VM controls, blank offsets, destination timing, and `HUBPREQ3_PREFETCH_SETTINGS`; later prefetch/chunk timing registers are outside this range.

The instance groups are highly regular. For example, `HUBPREQ1_*` and `HUBPREQ2_*` expose the same field layout for equivalent register names, and cursor instances `CURSOR0_0`, `CURSOR0_1`, and `CURSOR0_2` use the same register/field shape.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is the generated register-map order:

1. Finish an already-open `HUBPRET0_HUBPRET_READ_LINE_STATUS` register.
2. Define cursor0 for pipe 0.
3. Define HUBP, HUBPREQ, HUBPRET, and cursor0 blocks for pipe 1.
4. Define HUBP, HUBPREQ, HUBPRET, and cursor0 blocks for pipe 2.
5. Start HUBP and HUBPREQ blocks for pipe 3.

Runtime control flow lives in consumers that include this header and the matching offset header, build register tables, and then issue `REG_READ`, `REG_WRITE`, `REG_UPDATE`, `REG_GET`, or `REG_WAIT` operations against the selected pipe instance.

## State And Data Effects

This chunk has no direct state effects. It does not read or write hardware, allocate memory, mutate driver objects, or take locks.

The constants indirectly determine how later code mutates display hardware state. Fields in this range affect cursor programming, DM data delivery, HUBP blanking/reset/underflow state, surface geometry and tiling, memory request sizing, VM/TLB behavior, DCC/TMZ metadata behavior, flip/pending/interrupt handling, TTU and QoS timing, prefetch/vblank/flip delivery timing, MALL usage, memory power management, UCLK p-state forcing, and read-line/vblank interrupt/status reporting.

Because this is the shift/mask half of the register contract, it must stay synchronized with `dcn_3_2_1_offset.h`. A correct mask paired with a wrong register offset, or a correct offset paired with a wrong mask, can still program unrelated bits in the display pipeline.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn321/dcn321_resource.c` includes both `dcn/dcn_3_2_1_offset.h` and this `dcn/dcn_3_2_1_sh_mask.h`.
- Register-table construction in DCN resource code uses token-pasting macros such as `SR`, `SRI`, and `BASE(...)` to combine offset macros with base addresses. This chunk supplies only field shifts and masks, not offsets.
- HUBP register and field list macros live in shared HUBP headers such as `sources/linux/drivers/gpu/drm/amd/display/dc/hubp/dcn10/dcn10_hubp.h`, `dcn20_hubp.h`, and `dcn32_hubp.h`. They use `HUBP_SF(<register>, <field>, mask_sh)` style token pasting that depends on the exact names defined here.
- HUBP runtime code in `sources/linux/drivers/gpu/drm/amd/display/dc/hubp/` consumes these fields through register helpers for blanking, underflow clear/status, VTG selection, flip programming, cursor programming, MALL handling, and read-line waits.
- DMUB command structures reference some cursor field names, especially `CURSOR0_0_*`, for firmware-facing cursor state serialization.
- The authoritative source for numeric shifts/masks is external generated ASIC register metadata; this file alone does not prove silicon-level correctness.

## Risks And Invariants

- The core invariant is exact `__SHIFT`/`_MASK` pairing for each field. Consumers rely on these names through token pasting; a rename or suffix mismatch can break compilation, while a numeric mismatch can silently corrupt register programming.
- Boundary risk: line 7586 begins inside `HUBPRET0_HUBPRET_READ_LINE_STATUS`. The `PIPE_READ_VBLANK__SHIFT` and `PIPE_READ_LINE0_INSIDE__SHIFT` macros are immediately before the requested range, while their masks are visible here.
- Boundary risk: line 10085 ends before `HUBPREQ3_PREFETCH_SETTINGS_C` and the rest of the `HUBPREQ3` timing block, so pipe 3 is only partially described in this chunk.
- Pipe instance repetition is an important generated-header invariant. `HUBP1/2/3`, `HUBPREQ1/2/3`, `HUBPRET1/2`, and `CURSOR0_0/1/2` names differ mostly by instance number; copy or generation errors can compile but target the wrong field layout.
- Many fields are status, clear, pending, or interrupt-control bits, such as underflow clear/status, flip interrupt clear/status, DMDATA fault/underflow clear, and read-line interrupt bits. Treating read-only/status fields as writable, or clear bits as persistent state, would be a consumer-side bug not visible from the macro names alone.
- Several fields control memory power, clock gating, MALL behavior, VM/TLB access, and UCLK p-state forcing. Incorrect masks in these areas could produce hangs, underflows, memory faults, or display corruption rather than simple feature failure.
- Address and metadata fields use split low/high registers and sometimes VMID bits in the high register. Width mistakes can truncate addresses or smear VMID bits into address fields.
- Luma/chroma suffixes (`_C`) and primary/secondary surface/meta names are easy to confuse. The chunk itself cannot validate that higher-level format logic selects the correct luma/chroma fields.

## Unresolved Cross-Chunk References

- The start of `HUBPRET0_HUBPRET_READ_LINE_STATUS` is before this chunk, including two shift macros needed to fully pair with visible masks.
- The rest of `HUBPREQ3` follows this chunk, starting with `HUBPREQ3_PREFETCH_SETTINGS_C` and continuing into vblank, flip, nominal, per-line delivery, cursor, memory-power, p-state, and status registers.
- `HUBPRET3`, `CURSOR0_3`, and later pipe instances are outside this range.
- The file-level license, include guard, earlier register groups, later register groups, and final `#endif` are outside this chunk.
- The matching `dcn_3_2_1_offset.h` offsets and all absolute MMIO base-address calculations are outside this chunk.
- Actual sequencing requirements for flip updates, MALL transitions, VM/TLB programming, underflow clearing, DMDATA submission, cursor updates, and read-line interrupt waits are implemented in consumer driver code and hardware documentation, not in this macro-only slice.


### chunk_38f68505229e_0005 lines 10086-12641

# Chunk Research: chunk_38f68505229e_0005

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_sh_mask.h`
Line range: 10086-12641

## Scope

This chunk is part of a generated AMD DCN 3.2.1 ASIC register shift/mask header. It defines C preprocessor constants for register bitfield positions (`__SHIFT`) and bit masks (`_MASK`) used by DRM display code when programming DCN hardware registers. There are no functions, structs, runtime branches, or executable statements in this range; the "API" surface is the macro namespace consumed by register access helpers elsewhere in the driver.

The range starts inside the `HUBPREQ3` block at `HUBPREQ3_PREFETCH_SETTINGS_C` and ends inside the `CM1_CM_GAMCOR_RAMB_REGION_*` table at `CM1_CM_GAMCOR_RAMB_REGION_28_29`, so both edges depend on adjacent chunks for complete logical register groups.

## Register/API Surface

- `HUBPREQ3_*` fields cover the tail of HUBP request timing and status programming for pipe/index 3: chroma prefetch ratio, vblank/flip/nominal PTE and meta timing, per-line delivery timing, cursor request settings, reference-to-pixel frequency conversion, DRQ limits, HUBPREQ memory power controls/status, UCLK p-state forcing, and HUBPREQ status registers.
- `HUBPRET3_*` fields cover HUBP return path control for pipe/index 3: DET buffer size and pixel chunk size, DET buffer power control/status, read line controls/positions, interrupt enables/status/clear/ack fields, read line values, and pending line status.
- `CURSOR0_3_*` fields cover cursor fetch/display metadata for pipe/index 3: cursor enable/mode/pitch/TMZ/lines-per-chunk, 48-bit surface address split into low/high registers, size/position/hot spot, stereo offsets, destination X offset, cursor memory power state, and `DMDATA` address/control/QoS/status/software-data fields.
- `CNVC_CFG0_*` and `CNVC_CFG1_*` fields define per-DPP converter configuration for DPP instances 0 and 1: surface pixel format, alpha plane enable, format expansion/conversion/bypass/crossbar controls, FP bias/scale per RGB channel, color key ranges, alpha 2-bit LUT entries, pre-dealpha/realpha, pre-CSC mode and coefficient registers, coefficient format, and pre-degamma mode/select.
- `CNVC_CUR0_*` and `CNVC_CUR1_*` fields define cursor color conversion controls for DPP instances 0 and 1: enable, expansion, pixel inversion, ROM mode, cursor mode, pixel alpha modulation, update pending status, color slots, and cursor FP scale/bias.
- `DSCL0_*` and `DSCL1_*` fields define scaler, line buffer, and output buffer controls for DPP instances 0 and 1: scaler coefficient RAM addressing/data, scaler mode and taps, 2-tap hardcode/sharpness controls, manual replicate factors, horizontal/vertical luma and chroma scale ratios/init values, black color, update/autocal, overscan, OTG blanking, recout/MPC dimensions, line-buffer format/memory/vertical counters, DSCL memory power controls/status, and OBUF controls/power.
- `CM0_*` and `CM1_*` fields define color-management controls for DPP instances 0 and 1: CM bypass/update, post-CSC mode and matrices, gamut remap mode and matrices, color bias, gamma correction control/LUT indexing/data/control, RAMA/RAMB piecewise-linear gamma region start/end/slope/base/offset/region tables, HDR multiplier coefficient, GAMCOR memory power, dealpha, coefficient format, and CM debug index/write-enable for CM0. The CM1 portion is incomplete in this chunk.
- `DPP_TOP0_*` fields define DPP top-level control for instance 0: DPP clock enable/gating controls, fine grain clock-gating repeat disable, test clock select, soft resets for CNVC/DSCL/CM/OBUF, CRC value/control fields, and host read rate control.

All macros follow the generated naming scheme:

- `<REGISTER>__<FIELD>__SHIFT` gives the least-significant bit position for a field.
- `<REGISTER>__<FIELD>_MASK` gives the full register mask as a long integer literal with an `L` suffix.

## Control Flow

There is no runtime control flow in this chunk. The ordering is generated by hardware address blocks and register names:

1. Finish the `HUBPREQ3` request-programming block.
2. Define `HUBPRET3` return-path register fields.
3. Define `CURSOR0_3` cursor/DMDATA register fields.
4. Define DPP0 blocks in sequence: `CNVC_CFG0`, `CNVC_CUR0`, `DSCL0`, `CM0`, then `DPP_TOP0`.
5. Begin DPP1 blocks in the same pattern: `CNVC_CFG1`, `CNVC_CUR1`, `DSCL1`, and part of `CM1`.

Driver control flow using these definitions is external: register programming helpers will combine values with these masks/shifts and write or read MMIO registers declared in companion register-offset headers.

## State Represented

The macros expose bit-level state for DCN display-pipe hardware, including:

- Memory-request scheduling state for prefetch, vblank, flip, nominal PTE/meta requests, VM requests, per-line delivery, DRQ limits, and UCLK p-state permission/status.
- Memory power state and force/disable controls for HUBPREQ, HUBPRET DET buffer, cursor ROB, DSCL LUT/LB groups, OBUF, and CM GAMCOR memories.
- Cursor state, including enabled mode, address, dimensions, position, hot spot, stereo offsets, TMZ bit, destination offset, and dynamic metadata transfer status.
- Converter and scaler state, including pixel format, alpha behavior, CSC matrices, degamma, color keying, coefficient RAM contents/selectors, scale ratios, initial phases, overscan, recout/MPC dimensions, line-buffer allocation, and output-buffer behavior.
- Color-management state, especially post-CSC/gamut matrices and large RAMA/RAMB gamma correction region definitions for DPP0 and DPP1.
- DPP0 top-level state for clock gating, resets, CRC generation/source selection, and host read throttling.

## Dependencies

- This header depends on companion register address/offset definitions for the same ASIC generation; these macros only describe bit positions and masks, not MMIO addresses.
- Consumers depend on the exact generated names matching register list structs and field-access helpers in AMD DC code, such as macros that pair `REG_FIELD`, mask, and shift entries for a given DCN version.
- The DPP0 and DPP1 macro families are structurally duplicated. Any code generation or parser consuming this chunk should preserve the numeric instance suffixes (`0`, `1`, `3`) because they encode hardware block instances, not array indices created in this file.
- Bit masks are 32-bit register masks with `L` suffixes. Consumers that infer widths should treat them as hardware-defined fields, not signed arithmetic values.

## Risks

- Manual edits are high risk because a one-bit shift/mask error can silently corrupt hardware programming for display timing, cursor fetches, scaling, color conversion, gamma correction, or power management.
- The chunk is repetitive and generated; deduplication by text similarity could accidentally collapse instance-specific namespaces such as `CNVC_CFG0` vs `CNVC_CFG1`, `DSCL0` vs `DSCL1`, or `CM0` vs `CM1`.
- Some register groups include pending/current/status bits next to writable configuration fields, for example update-pending, current-mode, interrupt status, memory power status, and CRC pending fields. Callers must know read/write semantics from hardware documentation or higher-level driver code; this header alone does not encode access type.
- Large gamma correction region tables (`CM*_CM_GAMCOR_RAM[A|B]_REGION_*`) have consistent field layouts. Off-by-one generation or parsing errors in region pair numbering would be hard to detect by local inspection because the masks are intentionally repeated.
- Power-control fields often use adjacent force/disable/state bits with similar names. Incorrect use can affect display block memory power gating and may interact with clock-gating or reset programming in other blocks.

## Unresolved Cross-Chunk References

- The `HUBPREQ3` block begins before this chunk. Earlier fields such as `HUBPREQ3_DCN_VM_MX_L1_TLB_CNTL`, blank offsets, destination dimensions, and luma prefetch settings are outside this range and are needed for a complete `HUBPREQ3` register-family summary.
- The `HUBPRET3`, `CURSOR0_3`, DPP0, and early DPP1 blocks appear complete within this range as visible address-block sections, but their register addresses are not present in this `_sh_mask` file segment.
- The `CM1` block continues after line 12641. This chunk ends after the `CM1_CM_GAMCOR_RAMB_REGION_28_29` shift/mask definitions; subsequent `CM1_CM_GAMCOR_RAMB_REGION_30_31`, `CM1_CM_GAMCOR_RAMB_REGION_32_33`, HDR multiplier, memory power, dealpha, coefficient format, debug, and any following DPP top-level fields are outside this chunk.
- Broader use sites that map these macros into register lists, initialize DPP/HUBP/CURSOR blocks, or perform read-modify-write sequences are outside this header chunk and must be researched in driver implementation files or companion generated headers.


### chunk_8b6852a0b235_0006 lines 12642-15204

# Chunk Research: chunk_8b6852a0b235_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_sh_mask.h`
Line range: 12642-15204

## Scope

This chunk is a generated AMD DCN 3.2.1 register shift/mask header segment. It contains no functions, structs, runtime branches, or storage definitions. Its API surface is a dense set of preprocessor constants named as:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

The constants describe bit positions and masks for display hardware registers. The containing header is protected by `_dcn_3_2_1_SH_MASK_HEADER` and is included by `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn321/dcn321_resource.c` together with the matching offset header.

## Exported Register Macro Surface

The line range starts in the middle of the `CM1_CM_GAMCOR_RAMB_REGION_28_29` field list, then finishes the remaining visible DPP1 color-management tail:

- `CM1_CM_GAMCOR_RAMB_REGION_28_29`, `30_31`, `32_33`: gamma-correction RAMB region LUT offset and segment-count fields.
- `CM1_CM_HDR_MULT_COEF`: HDR multiplier coefficient field.
- `CM1_CM_MEM_PWR_CTRL` and `CM1_CM_MEM_PWR_STATUS`: gamma-correction memory power force/disable/state fields.
- `CM1_CM_DEALPHA`: color-management dealpha enable/blend fields.
- `CM1_CM_COEF_FORMAT`: bias, post-CSC, and gamut-remap coefficient format fields.

The next address block is `dce_dc_dpp1_dispdec_dpp_top_dispdec`, exposing DPP top-level control for pipe/index 1:

- `DPP_TOP1_DPP_CONTROL`: DPP clock enable, multiple clock-gating disables, fine-grain clock-gating repeat disable, and test clock select.
- `DPP_TOP1_DPP_SOFT_RESET`: soft reset bits for CNVC, DSCL, CM, and OBUF.
- `DPP_TOP1_DPP_CRC_VAL_R_G`, `DPP_TOP1_DPP_CRC_VAL_B_A`, `DPP_TOP1_DPP_CRC_CTRL`: DPP CRC capture values and CRC control/source/pixel-format fields.
- `DPP_TOP1_HOST_READ_CONTROL`: host read rate control.

The chunk then defines DPP2 blocks:

- `dce_dc_dpp2_dispdec_cnvc_cfg_dispdec`: surface pixel format, format conversion, FP bias/scale per RGB component, color keyer thresholds, alpha 2-bit LUT, pre-dealpha, pre-CSC mode and matrix coefficients, alternate pre-CSC `B` matrix coefficients, coefficient format, pre-degamma, and pre-realpha.
- `dce_dc_dpp2_dispdec_cnvc_cur_dispdec`: cursor0 enable/mode/update, cursor colors, and cursor FP scale/bias.
- `dce_dc_dpp2_dispdec_dscl_dispdec`: scaler coefficient RAM selection/data, scaler modes and taps, two-tap controls, manual replicate controls, luma/chroma horizontal and vertical scale ratios and initial phases, black color, scaler update pending, autocal, overscan, OTG blanking, recout/MPC sizes, line-buffer data/memory/counter fields, DSCL memory power controls/status, OBUF control, and OBUF memory power control.
- `dce_dc_dpp2_dispdec_cm_dispdec`: color management control, post-CSC and gamut-remap modes/matrices including alternate `B` matrices, bias fields, GAMCOR control, LUT index/data/control, RAMA and RAMB gamma-correction endpoint/slope/base/offset fields, RAMA/RAMB region descriptors for regions 0 through 33, HDR multiplier, GAMCOR memory power, dealpha, and coefficient format.
- `dce_dc_dpp2_dispdec_dpp_top_dispdec`: DPP2 top-level clock/reset/CRC/host-read fields, matching the DPP1 pattern.

The same CNVC, cursor, DSCL, CM, and DPP_TOP families are repeated for DPP3:

- `CNVC_CFG3_*` and `CNVC_CUR3_*` mirror the DPP2 converter and cursor fields.
- `DSCL3_*` mirrors the DPP2 scaler, line-buffer, OBUF, and memory power fields.
- `CM3_*` mirrors the DPP2 color-management and GAMCOR RAMA/RAMB fields.
- `DPP_TOP3_*` mirrors the DPP1/DPP2 top-level clock, reset, CRC, and host-read fields.

The final visible family enters MPC MPCC definitions:

- `dce_dc_mpc_mpcc0_dispdec`: `MPCC0_MPCC_TOP_SEL`, `BOT_SEL`, `OPP_ID`, blending control, stereo/multiplex control, update-lock selection, top/bottom gains, movable color-management location, background RGB/YCrCb components, MPCC output-gamma memory power control, and idle/busy/disabled status.
- `dce_dc_mpc_mpcc1_dispdec`: same MPCC register fields for MPCC1.
- `dce_dc_mpc_mpcc2_dispdec`: only starts in this chunk with `MPCC2_MPCC_TOP_SEL__MPCC_TOP_SEL__SHIFT`; the corresponding mask and the rest of MPCC2 continue after the chunk.

## Control Flow

There is no executable control flow in this chunk. Compile-time use is indirect:

1. The header provides constants.
2. DCN resource and block implementation files include the ASIC offset and shift/mask headers.
3. Driver helper macros such as `FN(reg_name, field_name)`, `REG_SET`, `REG_UPDATE`, and related register-access wrappers combine a register offset with these `__SHIFT` and `_MASK` constants to encode writes and decode reads.

The logical hardware sequencing implied by the macro groups is visible even though not implemented here: DPP top registers gate/reset blocks; CNVC config controls input format conversion; DSCL config controls scaling and line-buffer state; CM/GAMCOR controls color transforms and gamma LUTs; MPCC controls composition/blending after DPP output.

## State Model

This chunk does not allocate software state. It describes hardware state fields packed into 32-bit registers:

- Single-bit flags such as enable, bypass, update-pending, memory-disable, and reset bits.
- Small enumerations or selectors such as pixel format, CSC/gamut/gamma modes, coefficient RAM select, CRC source, cursor mode, MPCC mode, OPP id, and update-lock select.
- Numeric fixed-width values such as coefficients, LUT indices/data, scale ratios, phase initial values, overscan extents, sizes, background colors, gains, alpha, and memory partition counts.
- Status fields such as current modes, memory power states, line-buffer counters, update lock status, CRC pending/current values, and MPCC idle/busy/disabled.

Most field widths are evident from masks: many component coefficients are 16-bit or 18/19-bit fields, scale ratios use 27-bit masks, recout/MPC dimensions use 13 or 14 bits, and region descriptors pack two gamma regions per register with LUT offset bits at positions 0 and 16 and segment-count bits at positions 12 and 28.

## Dependencies

- The matching register address macros are expected in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_offset.h`; this chunk only supplies bit layouts.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn321/dcn321_resource.c` includes this header, so DCN 3.2.1 resource construction can bind DC display blocks to ASIC-specific register layouts.
- Downstream DPP, DSCL, CM, MPC, and hardware-sequencer code depends on exact token names generated here. The naming convention connects block instances (`CNVC_CFG2`, `DSCL3`, `MPCC1`, etc.) to generic driver macros via preprocessor token pasting.
- The values are hardware ABI data. They must match the silicon register specification and the sibling `dcn_3_2_1_offset.h` register addresses.

## Risks

- Because this is generated register metadata, a wrong shift or mask can silently program the wrong hardware bits. The highest-risk fields are packed multi-field registers such as gamma region descriptors, memory power controls, CRC control, DPP clock gating, and MPCC blending controls.
- The chunk contains repeated instance families. Copy-generation drift between instance 2 and instance 3, or between MPCC0 and MPCC1, would be hard to spot by code review and could produce per-pipe-only failures.
- The line range begins and ends inside larger macro families. Any manual analysis or merge that treats the chunk as a complete file section can miss dependencies on preceding `CM1` definitions and following `MPCC2` definitions.
- `_MASK` constants use `L`-suffixed integer literals, including high-bit masks such as `0x80000000L` and full-width masks elsewhere in the header. Consumers should continue to use the existing unsigned/register helper patterns to avoid signedness surprises on unusual build configurations.
- These macros carry no type checking. Field width, signed coefficient interpretation, enum validity, and update sequencing are enforced only by the code that uses them and by hardware behavior.

## Unresolved Cross-Chunk References

- Lines before 12642 define the start of `CM1_CM_GAMCOR_RAMB_REGION_28_29` and earlier CM1 GAMCOR RAMB/RAMA region fields. This chunk only sees the tail of region 28/29 plus regions 30/31 and 32/33.
- Lines after 15204 continue the MPCC2 register family. This chunk includes only `MPCC2_MPCC_TOP_SEL__MPCC_TOP_SEL__SHIFT`, not its mask or the rest of MPCC2 control/status fields.
- Whole-file consumers are not visible in this header chunk beyond the include relationship; actual call sites that program CNVC/DSCL/CM/MPCC registers are in display driver implementation files and should be correlated in other source-file research.
- Register semantic ranges and enumerated meanings are not defined here. They require AMD hardware register documentation or driver-side enum/value usage in adjacent implementation files.


### chunk_e1ffd12791c5_0007 lines 15205-17719

# Chunk Research: chunk_e1ffd12791c5_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_sh_mask.h`
Line range: 15205-17719

## Scope

This chunk is a generated AMD DCN 3.2.1 ASIC register shift/mask header section. It contains preprocessor constants only, with no C functions, structs, statements, or runtime branches. The visible range defines 2083 `#define` entries for MPC/MPCC display-compositor register fields: each register field generally has a `__SHIFT` bit position and a `_MASK` bit mask constant.

The chunk starts inside the `MPCC2` register block and ends inside the `MPCC_OGAM3` gamut-remap block, so both edges rely on adjacent chunks for complete register coverage.

## API Surface

The exported API is the macro namespace consumed by AMD display register helpers:

- `MPCC2_*` macros, starting at line 15205 with the `MPCC2_MPCC_TOP_SEL__MPCC_TOP_SEL_MASK` tail from a register that began before this chunk, then covering `MPCC_BOT_SEL`, `MPCC_OPP_ID`, `MPCC_CONTROL`, stereo-multiplex control, update-lock selection, top/bottom gains, movable color-management location, background color channels, OGAM memory power control, and MPCC status through line 15288.
- A complete `MPCC3` block at lines 15290-15375 for the same compositor-pipe fields as `MPCC2`, including control, alpha/gain modes, update lock, background color, memory power, and status masks.
- The `dce_dc_mpc_mpc_cfg_dispdec` block at lines 15378-15569 covering global MPC clock control, soft reset bits for MPCC/SFR/SFT units, CRC control and results, bypass background colors, host-read control, DPP pending status, miscellaneous pending status, four VUPDATE lock-set register groups, and `MPC_DWB0_MUX`.
- Four per-instance MPCC output gamma/gamut blocks named `MPCC_OGAM0` through `MPCC_OGAM3`. Instances 0, 1, and 2 are complete within this chunk; instance 3 is partial.
- `MPCC_OGAM[0-3]_MPCC_OGAM_CONTROL`, `LUT_INDEX`, `LUT_DATA`, and `LUT_CONTROL` fields provide control/status bits for output gamma LUT mode, RAM selection, PWL disable, host/debug access, color selection, and config mode.
- `MPCC_OGAM[0-3]_MPCC_OGAM_RAMA_*` and `RAMB_*` macros define packed fields for double-buffered output gamma piecewise-linear RAMs: per-channel start point, start segment, start slope, start base, end base, end value, end slope, per-channel offsets, and region descriptors from `0_1` through `32_33`.
- `MPCC_OGAM[0-3]_MPCC_GAMUT_REMAP_*` and `MPC_GAMUT_REMAP_Cij_Ckl_[AB]` macros define coefficient-format, mode/current-mode, and packed 16-bit coefficient fields for the A/B gamut-remap matrices.

All macro values are literal bit positions and masks such as `0x0`, `0x10`, `0x000001FFL`, `0x70000000L`, and `0xFFFF0000L`. No helper macros are defined in this chunk.

## Control Flow

There is no runtime control flow. The only "flow" is compile-time token substitution:

- Resource code includes `dcn/dcn_3_2_1_sh_mask.h` alongside the matching offset header.
- Register-list macros in DCN resource headers use names such as `SRII(MPCC_OGAM_CONTROL, MPCC_OGAM, inst)` to form instance-specific register names.
- Register helper macros such as `FN(reg_name, field)` concatenate `reg_name##__##field` and depend on the generated `__SHIFT`/`_MASK` names from this header.
- Runtime register writes elsewhere call helpers such as `REG_SET`, `REG_SET_2`, and related macros, which pass these shifts and masks into generic register access functions.

Because this chunk is purely declarative, errors here affect downstream register programming indirectly through compiled constants rather than through local branches.

## State Model

The macros describe hardware state fields, not software-owned mutable state:

- `MPCC2` and `MPCC3` fields model compositor-pipe selection, blending, alpha/gain, stereo muxing, update-lock state, background color, memory power state, and status flags.
- MPC global fields model clock gating/test clock selection, soft reset bits, CRC capture routing/results, pending-update indicators, VUPDATE lock routing/current values, and DWB mux selection.
- `MPCC_OGAM0` through `MPCC_OGAM3` model per-compositor output gamma and gamut-remap state. The RAM A/B duplication implies double-buffered LUT programming, while `*_CURRENT` fields expose active hardware-selected state.
- Region fields pack two PWL regions per register. For each pair, lower bits carry one LUT offset/segment count and upper bits carry the next region's offset/segment count.
- Gamut-remap coefficient registers pack two 16-bit coefficients per 32-bit register, with separate A and B coefficient banks.

## Dependencies

Visible dependencies are name-contract dependencies rather than include-time C symbols:

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn321/dcn321_resource.c` includes this header and the matching `dcn_3_2_1_offset.h` header.
- `dcn321_resource.c` defines address-expansion helpers such as `SRI` and `SRII`; these concatenate generated offset names with register names and fill resource register structures.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn32/dcn32_resource.h` defines `MPC_COMMON_REG_LIST_DCN1_0_RI`, `MPC_REG_LIST_DCN3_0_RI`, and `MPC_REG_LIST_DCN3_2_RI`, which reference many register names present in this chunk.
- `sources/linux/drivers/gpu/drm/amd/display/dc/inc/reg_helper.h` defines `FN(reg_name, field)` and `REG_SET*` helpers that expect each `reg__field` token to resolve to a shift/mask pair.
- Enum headers such as `soc21_enum.h` provide semantic values for some OGAM modes, LUT selections, read-color selections, and segment counts; this chunk provides only bit layout, not those value meanings.

## Risks

- Generated-name integrity is critical. A typo in any register or field macro breaks token-pasting users at compile time or, worse, can bind a field to an incorrect mask if the spelling still resolves to another generated constant.
- Bitfield drift between this `sh_mask` header and the matching offset/header generation would misprogram DCN 3.2.1 hardware. The same names appear across nearby DCN versions, so copy-generation mistakes may be hard to notice in review.
- The chunk boundary is not semantically aligned: it begins after a `MPCC2_MPCC_TOP_SEL` shift definition from the previous chunk and ends before the final `MPCC_OGAM3_MPC_GAMUT_REMAP_C33_C34_B` mask definitions in the next chunk.
- Repetitive RAMA/RAMB region macros increase maintenance risk. Each region pair follows a strict offset/count packing pattern; one wrong region number or mask could corrupt only a subset of the OGAM LUT.
- Some `MPC_REG_LIST_DCN3_0_RI` users appear to reference only selected OGAM region registers (`REGION_0_1` and `REGION_32_33`) while this header defines all intermediate regions. Other color-management paths may use the full set through separate lists; that usage is outside this chunk.

## Unresolved Cross-Chunk References

- The complete `MPCC2_MPCC_TOP_SEL` definition begins before line 15205. This chunk only sees the mask at line 15205, so the matching shift and block comment must be resolved from the previous chunk.
- Any `MPCC0`/`MPCC1` blocks and earlier MPC fields are outside this line range. This chunk should not be treated as whole-file MPCC coverage.
- `MPCC_OGAM3_MPC_GAMUT_REMAP_C33_C34_B` starts at line 17717, but this chunk ends at line 17719 after the two shift definitions. The corresponding `C33_B` and `C34_B` masks are expected in the next chunk.
- The runtime code that programs the OGAM LUT and gamut-remap matrices is not present here. This chunk only exposes the bit layouts those call sites consume.


### chunk_ecfdfe8ebc7f_0008 lines 17720-20177

# Chunk Research: chunk_ecfdfe8ebc7f_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_sh_mask.h`  
Line range: 17720-20177

## Scope

This chunk is a generated AMD DCN 3.2.1 register shift/mask header segment. It contains no C functions, types, includes, or executable statements. Its API surface is a large set of preprocessor constants that describe bit positions and masks for MPCC MCM color-management registers in the display MPC path.

The chunk starts with the final two mask macros for `MPCC_OGAM3_MPC_GAMUT_REMAP_C33_C34_B`, then covers the full `dce_dc_mpc_mpcc_mcm0_dispdec` and `dce_dc_mpc_mpcc_mcm1_dispdec` address blocks. It then begins `dce_dc_mpc_mpcc_mcm2_dispdec` and ends partway through `MPCC_MCM2_MPCC_MCM_1DLUT_RAMA_REGION_8_9`.

Major register families visible here:

- MPCC MCM shaper controls, offsets, scales, LUT index/data/write controls, and RAM A/B piecewise region tables.
- MPCC MCM 3D LUT mode, index, 16-bit/30-bit data, read/write control, output normalization, and output offset/scale fields.
- MPCC MCM 1D LUT control, index/data/control fields, RAM A/B start/end/offset fields, and RAM A/B region tables.
- MPCC MCM memory power control for instances 0 and 1.

## APIs

The public interface is macro-only. Each hardware field is exposed through generated names of the form:

- `REGISTER__FIELD__SHIFT` for the field bit offset.
- `REGISTER__FIELD_MASK` for the field bit mask.

The visible instance prefixes are `MPCC_MCM0_`, `MPCC_MCM1_`, and `MPCC_MCM2_`. Instances 0 and 1 are complete in this range; instance 2 is partial. These macros are intended to be paired with register address macros from companion generated headers such as `dcn_3_2_1_offset.h`, then consumed by AMD display register helper macros that build field tables with `SF(...)`-style references.

Important field groups include:

- Mode/status fields such as `MPCC_MCM_SHAPER_LUT_MODE`, `MPCC_MCM_SHAPER_MODE_CURRENT`, `MPCC_MCM_3DLUT_MODE`, `MPCC_MCM_3DLUT_MODE_CURRENT`, `MPCC_MCM_1DLUT_MODE`, `MPCC_MCM_1DLUT_SELECT`, and their current-state mirrors.
- LUT programming ports such as shaper `LUT_INDEX`, `LUT_DATA`, write-enable masks, 3D LUT index/data/read-write controls, and 1D LUT LUT index/data/control fields.
- RAM A/B region descriptor fields that repeat for paired regions `0_1` through `32_33` in complete blocks, using LUT offset and number-of-segments subfields.
- Per-channel color fields for R/G/B start, end, slope, base, offset, scale, and output offset/scale values.
- Memory power control fields for MCM0 and MCM1, including force, disable, shutdown, light-sleep, deep-sleep, and status bits.

## Control Flow

There is no executable control flow. The logical flow is the generated hardware-register order:

1. Finish the tail of the preceding OGAM3 gamut-remap register.
2. Define the complete MPCC MCM0 color pipeline programming surface: shaper, 3D LUT, 1D LUT, RAM A/B tables, and memory power control.
3. Repeat the same complete surface for MPCC MCM1.
4. Begin the same surface for MPCC MCM2 and stop in the 1D LUT RAM A region-table definitions.

Within each register comment, the generator generally emits all `__SHIFT` macros before the corresponding `_MASK` macros. For paired region registers, the low region usually occupies bits starting at `0x0`/`0xc`, and the high region uses `0x10`/`0x1c`, with masks such as `0x000001FFL`, `0x00007000L`, `0x01FF0000L`, and `0x70000000L`.

## State

The state represented here is hardware MMIO register state, not C program state. The macros describe how driver code can read or program:

- Shaper LUT enable/mode state, current mode feedback, per-channel offsets/scales, LUT write selection, and RAM A/B shaper region segmentation.
- 3D LUT mode and size, active/current mode feedback, RAM selection, 30-bit access mode, read selection, packed 16-bit data words, and output normalization/offset/scale.
- 1D LUT mode, bank selection, PWL disable, current mode/select feedback, host/debug/read/write controls, per-channel RAM A/B start/end/slope/base/offset parameters, and region tables.
- MPCC MCM memory power behavior and status for the complete MCM0 and MCM1 blocks.

The chunk exposes register fields that likely participate in double-buffered or banked color programming: the repeated RAM A/RAM B definitions and `*_CURRENT` fields imply a hardware-controlled transition between programmed and active state. The ordering, lock/update requirements, and timing of those transitions are not defined in this header.

## Dependencies

The chunk depends on generated AMD register naming conventions and hardware register databases:

- Companion offset/base-index macros are needed to turn these field masks into concrete MMIO accesses.
- AMD display MPC/MPCC code must use matching generated field names when constructing register field tables.
- Hardware documentation or generated metadata is needed for valid enum values for modes, LUT sizes, RAM selection, read selection, power-state controls, and configuration modes.
- Adjacent chunks in this same header provide the missing beginning of the OGAM3 register at the top edge and the rest of MPCC MCM2 at the bottom edge.

No local include dependencies, function calls, locks, or helper definitions are introduced in this chunk.

## Risks And Edge Cases

- The first two lines are only mask macros for `MPCC_OGAM3_MPC_GAMUT_REMAP_C33_C34_B`; the matching shifts and register context are in the preceding chunk.
- The range ends after only the first two shift macros for `MPCC_MCM2_MPCC_MCM_1DLUT_RAMA_REGION_8_9`; the remaining shifts/masks for that register and later MCM2 RAM A/B definitions are in the following chunk.
- MCM0 and MCM1 are complete and highly repetitive; using an MCM0 field table with MCM1 or MCM2 register addresses would compile but target the wrong hardware instance.
- Generated names such as `*_WRITE_EN_MASK_MASK` and memory-power fields ending in `_MASK` are intentional artifacts of fields whose hardware names include `MASK`; manual renaming would break consumers.
- Several masks are packed multi-field values in one 32-bit register. Incorrect shift/mask pairing can silently corrupt neighboring color parameters or region descriptors.
- Multi-bit fields accept many numeric values syntactically, but valid mode values are not encoded here. Invalid LUT mode, size, bank, or power-state values would only fail at hardware behavior level.
- `L`-suffixed constants should be handled with the expected 32-bit register width in call sites to avoid signedness or promotion surprises when composing values.

## Unresolved Cross-Chunk References

- Previous chunk: complete `MPCC_OGAM3_MPC_GAMUT_REMAP_C33_C34_B` field context, including the `C33_B` and `C34_B` shift macros and preceding OGAM3 gamut-remap registers.
- Following chunk: remaining `MPCC_MCM2_MPCC_MCM_1DLUT_RAMA_REGION_8_9` definitions, the rest of MCM2 1D LUT RAM A/RAM B tables, and likely MCM2 memory power control.
- Companion generated headers: register offsets and base indices for these masks, especially `dcn_3_2_1_offset.h`.
- Runtime users: MPC/MPCC color-management code that maps these masks into register field structs, serializes LUT programming, selects RAM A vs RAM B, and coordinates updates with display timing.


### chunk_db4234af7961_0009 lines 20178-22686

# Chunk Research: chunk_db4234af7961_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_sh_mask.h`
Line range: 20178-22686

## Scope

This chunk is a generated-style AMD DCN 3.2.1 register field mask header slice. It defines C preprocessor constants for display hardware register fields: `*_SHIFT` constants for bit positions and `*_MASK` constants for extracting or updating packed 32-bit MMIO register fields. There are no functions, structs, variables, includes, or executable C statements in this range.

The range starts in the middle of `MPCC_MCM2_MPCC_MCM_1DLUT_RAMA_REGION_8_9`, continues through the remainder of the `MPCC_MCM2` MCM 1D LUT RAMA/RAMB tail, defines the full visible `MPCC_MCM3` MCM block, defines MPC output mux/denorm/output CSC fields, defines complete ABM0 and ABM1 blocks, and ends inside the beginning of the ABM2 luma-statistics block. Both the first and last registers are therefore cross-chunk continuations.

## APIs And Data Defined

The API surface is the macro namespace consumed by AMDGPU Display Core register helpers. The consistent pattern is:

- `<REGISTER>__<FIELD>__SHIFT`: least-significant bit index for a field.
- `<REGISTER>__<FIELD>_MASK`: raw field mask, usually with an `L` suffix for 32-bit register constants.

Major groups visible in this chunk:

- Tail of `MPCC_MCM2_MPCC_MCM_1DLUT_RAMA_REGION_8_9`, plus `MPCC_MCM2_MPCC_MCM_1DLUT_RAMA_REGION_10_11` through `32_33`: two PWL/exponential 1D LUT regions per register, each with LUT offset and number-of-segments fields.
- `MPCC_MCM2_MPCC_MCM_1DLUT_RAMB_*`: RAMB start controls, start slope/base controls, end controls, RGB offsets, regions `0_1` through `32_33`, and `MPCC_MCM2_MPCC_MCM_MEM_PWR_CTRL`.
- `addressBlock: dce_dc_mpc_mpcc_mcm3_dispdec`: a full MPCC MCM3 instance. It includes shaper control, shaper offsets/scales, shaper LUT index/data/write masks, shaper RAMA/RAMB start/end/region registers, 3D LUT mode/index/data/read-write controls/output normalization/output offsets, 1D LUT control/index/data/LUT control, 1D LUT RAMA/RAMB start/slope/base/end/offset/region registers, and `MPCC_MCM3_MPCC_MCM_MEM_PWR_CTRL`.
- `addressBlock: dce_dc_mpc_mpc_ocsc_dispdec`: MPC output-side mux, denormalization, and output CSC fields. This includes `MPC_OUT0` through `MPC_OUT3` mux and denorm controls, `MPC_OUT_CSC_COEF_FORMAT`, and output CSC mode/coefficient registers for OCSC instances 0-3.
- `addressBlock: dce_dc_opp_abm0_dispdec`: complete ABM0 backlight/ambient/histogram block, including PWM levels, ABM PWM control, BL update sampling, group-2 register lock/update controls, ABM processing enable/bypass, IPCSC coefficient selection, ACE slopes/offsets/thresholds, missed-frame status/clear fields, HGLS read-progress/missed-frame fields, histogram/luma-statistics controls and readback fields, histogram bin shift controls, histogram result registers 1-24, and master lock.
- `addressBlock: dce_dc_opp_abm1_dispdec`: same visible ABM register layout as ABM0 for instance 1, through `ABM1_DC_ABM1_BL_MASTER_LOCK`.
- `addressBlock: dce_dc_opp_abm2_dispdec`: beginning of ABM2, from BL PWM level/control and register-lock fields through ACE controls, HGLS read-progress, HG miscellaneous control, luma sum/min/max, and the `SHIFT` definitions for `ABM2_DC_ABM1_LS_FILTERED_MIN_MAX_LUMA`.

## Control Flow

There is no local control flow. These macros only describe bit layouts used by code elsewhere.

Expected consuming flow outside this chunk is:

1. Select a register address from the companion DCN 3.2.1 address header.
2. Use the matching `SHIFT` and `MASK` macros with AMDGPU/DC register helpers such as field packing, `REG_SET`, `REG_UPDATE`, `REG_GET`, or equivalent MMIO helpers.
3. For MPCC MCM shaper/3DLUT/1DLUT paths, program mode/select controls, load LUT data through index/data/write-select fields, program PWL RAMA/RAMB region descriptors, then observe current-mode or memory-power state fields where relevant.
4. For MPC OCSC paths, select MPC output muxes, configure output rate/flow-control and denorm clamp fields, select CSC coefficient format/mode, then write A/B coefficient matrix pairs.
5. For ABM paths, set backlight and ambient/PWM levels, enable or bypass ABM processing, configure ACE and histogram/luma-statistics controls, coordinate double-buffered register locks and frame-start updates, and read histogram/luma/statistics result registers.

The chunk does not encode legal enum values, polling loops, lock sequencing, LUT programming order, write-one-to-clear behavior, reset values, or hardware access permissions.

## State And Data Effects

This header slice has no storage and mutates no state directly. It describes stateful hardware fields:

- MCM LUT fields control or expose MPCC color management state: shaper LUT mode/current mode, 3D LUT mode/size/current mode, 1D LUT mode/select/current status, LUT indices/data, RAM selection, write-enable masks, read selections, normalized output factors, per-channel offsets/scales, and PWL region layout.
- RAMA/RAMB region registers encode paired region descriptors. The common layout uses lower fields for even regions and upper fields for odd regions: LUT offset at bit 0 or 16 and segment count at bit 12 or 28.
- MCM memory power controls expose force, disable, low-power mode, and power-state fields for shaper, 3DLUT, and 1DLUT memories.
- MPC output mux registers select source/output routing and expose rate-control overflow/error acknowledgement, disable, rate-control enable, flow-control mode, and flow-control count fields.
- MPC denorm registers define per-channel clamp ranges and denorm mode.
- MPC OCSC registers define coefficient format and A/B coefficient matrices for four output CSC instances.
- ABM BL/PWM fields represent ambient light level, user level, target/current ABM level, final/min duty cycle, ABM enable, ambient-level use, automatic current-level update, automatic final-duty calculation, and step size.
- ABM group-lock and HGLS/ACE locks coordinate double-buffered register updates, frame-start selection, readback of buffered values, pending-update status, and ignore-master-lock behavior.
- ABM ACE fields hold offset/slope pairs, thresholds, missed-frame status and clear bits.
- ABM luma-statistics fields expose sum, min/max, filtered min/max, pixel count, threshold, and min/max pixel-count values.
- ABM histogram fields control sample rates, bin selection/format, bin shift flags/indexes, and 24 full-width histogram result registers.

Incorrect masks or shifts would surface only through consuming hardware programming paths. Likely symptoms include broken color LUT programming, corrupted output CSC coefficients, wrong MPC source selection, bad denorm clamps, incorrect memory power behavior, stale or missed ABM updates, wrong backlight/PWM behavior, or misleading histogram/luma statistics.

## Dependencies

- The only direct language dependency in this slice is the C preprocessor.
- These masks must be paired with register address macros from the companion DCN 3.2.1 generated address header, normally the matching `dcn_3_2_1_d.h`-style file.
- Consumers are AMDGPU Display Core register-access code that knows the appropriate hardware block instance and register address.
- Semantic correctness depends on AMD DCN 3.2.1 register metadata. This chunk records bit positions and masks only; it does not define reset defaults, legal field values, access types, lock protocols, or side effects.
- Repeated instance blocks are part of the contract: `MPCC_MCM2` and `MPCC_MCM3` should align structurally for shared MCM features, and `ABM0`, `ABM1`, and `ABM2` use the same internal `ABM1_*` field names under different instance prefixes.
- External driver code must match instance prefixes consistently with the corresponding MMIO addresses. A valid mask used with the wrong instance address can still program the wrong pipeline or ABM engine.

## Risks And Invariants

- The chunk is not self-contained. It begins after the `MPCC_MCM2_MPCC_MCM_1DLUT_RAMA_REGION_8_9` comment and initial fields, and it ends before the `ABM2_DC_ABM1_LS_FILTERED_MIN_MAX_LUMA` masks and the rest of ABM2.
- Every `SHIFT` and `MASK` pair must agree. Most multi-field registers pack adjacent fields tightly, so one wrong mask can corrupt neighboring fields during read-modify-write updates.
- The repeated RAMA/RAMB region pattern is an important invariant: even region offset/segment fields occupy low bits and odd region offset/segment fields occupy high bits. Manual edits to one region pair but not its siblings are high risk.
- High-bit masks such as `0x80000000L`, `0xFFFF0000L`, and `0xFFFFFFFFL` rely on consumers treating the values as 32-bit register masks. Regeneration or porting should preserve width and signedness assumptions used by existing register helper macros.
- Lock/update fields are only named here. The header does not distinguish read-only status, write-one-to-clear, double-buffered write, lock, or pending bits beyond naming convention.
- ABM instance names are potentially confusing: registers are prefixed `ABM0_`, `ABM1_`, or `ABM2_`, but many fields inside all three instances are named `ABM1_*`. Consumers must treat the outer register prefix as the hardware instance selector.
- The file appears generated from ASIC metadata. Hand-maintaining or reformatting definitions risks introducing silent hardware regressions without compiler diagnostics.

## Unresolved Cross-Chunk References

- The start of `MPCC_MCM2_MPCC_MCM_1DLUT_RAMA_REGION_8_9`, including its comment and first two `SHIFT` lines, is before line 20178.
- Earlier `MPCC_MCM2` shaper, 3DLUT, 1DLUT control, and RAMA setup context is outside this chunk.
- `ABM2_DC_ABM1_LS_FILTERED_MIN_MAX_LUMA` is incomplete at line 22686; its mask definitions and the rest of the ABM2 luma/histogram/result block continue after this range.
- Register address definitions are outside this mask header slice, so this report cannot map fields to MMIO offsets.
- Driver usage sites are outside this chunk; they are needed to determine which fields are actively used by DCN 3.2.1 color management, MPC OCSC programming, output muxing, ABM backlight control, histogram collection, and power-management flows.
- Hardware metadata is outside this chunk; valid field values, reset defaults, access permissions, side effects, and required sequencing remain unresolved.


### chunk_1fa356789f11_0010 lines 22687-25270

# Chunk Research: chunk_1fa356789f11_0010

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_sh_mask.h`  
Line range: 22687-25270

## Scope

This chunk is a generated-style AMD DCN 3.2.1 ASIC register field header slice. It defines C preprocessor constants for register field bit positions and masks, using the pattern:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

There are no functions, structs, loops, branches, or executable statements in this line range. The API surface is the macro namespace consumed by AMDGPU display code when composing or decoding MMIO register values. The chunk starts in the middle of the ABM2 light-sensor/histogram section and ends at the first field of `OTG1_OTG_V_TOTAL_INT_STATUS`, so adjacent chunks are required for complete ABM2 and OTG1 coverage.

## APIs And Register Families

### ABM2 Tail

Lines 22687-22782 finish the visible tail of the `ABM2` adaptive backlight management block:

- Light-sensor readback and thresholds: `ABM2_DC_ABM1_LS_PIXEL_COUNT`, `LS_MIN_MAX_PIXEL_VALUE_THRES`, `LS_MIN_PIXEL_VALUE_COUNT`, and `LS_MAX_PIXEL_VALUE_COUNT`.
- Histogram and light-sensor sample-rate controls: `ABM2_DC_ABM1_HG_SAMPLE_RATE` and `LS_SAMPLE_RATE`, including count-enable, reset-frame-counter, frame-count, initial count, and `ABM1_HGLS_REG_LOCK`.
- Histogram bin configuration/readback: `HG_BIN_1_32_SHIFT_FLAG`, shift-index groups for bins 1-8, 9-16, 17-24, and 25-32, plus full-width `HG_RESULT_1` through `HG_RESULT_24`.
- Backlight master lock: `ABM2_DC_ABM1_BL_MASTER_LOCK`.

The first two lines are masks for `ABM2_DC_ABM1_LS_FILTERED_MIN_MAX_LUMA`, whose comment and shift fields are in the previous chunk.

### ABM3

Lines 22785-23115 define `addressBlock: dce_dc_opp_abm3_dispdec`. This block mirrors the ABM feature set for ABM instance 3:

- PWM/backlight level registers for ambient light, user level, target/current ABM level, final duty cycle, and minimum duty cycle.
- `ABM3_BL1_PWM_ABM_CNTL` for enabling ABM, ambient-level use, automatic current-level update, automatic duty-cycle calculation, and step size.
- `ABM3_BL1_PWM_BL_UPDATE_SAMPLE_RATE` and `ABM3_BL1_PWM_GRP2_REG_LOCK` for frame-based update cadence, register locking, pending state, frame-start update selection, readback of double-buffered values, and master-lock bypass.
- ABM processing controls: `ABM3_DC_ABM1_CNTL`, `IPCSC_COEFF_SEL`, adaptive contrast enhancement offset/slope registers `ACE_OFFSET_SLOPE_0` through `_4`, threshold registers `ACE_THRES_12` and `ACE_THRES_34`, and `ACE_CNTL_MISC`.
- HGLS read progress and missed-frame clear bits: `ABM3_DC_ABM1_HGLS_REG_READ_PROGRESS`.
- Histogram/light-sensor configuration and readback: `HG_MISC_CTRL`, `LS_SUM_OF_LUMA`, `LS_MIN_MAX_LUMA`, `LS_FILTERED_MIN_MAX_LUMA`, `LS_PIXEL_COUNT`, min/max pixel-value thresholds/counts, HG/LS sample-rate controls, bin shift flags/indexes, and `HG_RESULT_1` through `HG_RESULT_24`.
- Backlight master lock: `ABM3_DC_ABM1_BL_MASTER_LOCK`.

### OPP Per-Pipe Blocks 0-3

Lines 23118-23947 cover repeated OPP-side instances for pipes 0 through 3. The same families recur with prefixes `DPG0`/`FMT0`/`OPPBUF0`/`OPP_PIPE0`/`OPP_PIPE_CRC0` through instance 3:

- Display pattern generator (`DPGx`): enable/mode, ramp controls, active dimensions, RGB/YUV component colors, segment offset/width, and double-buffer pending status.
- Formatter (`FMTx`): per-component clamp ranges, dynamic expansion, pixel encoding, stereo and subsampling controls, bit-depth truncation/dither controls, random seeds, clamp data enable/format, side-by-side stereo, 4:2:0 map memory power control, and 4:2:2 extra-pixel controls.
- Output pixel processor buffer (`OPPBUFx`): active width, segmentation, overlap, pixel repetition, 3D parameters, padded pixels, and double-buffer pending state.
- OPP pipe control (`OPP_PIPEx`): pipe clock enable/on state and digital bypass.
- OPP pipe CRC (`OPP_PIPE_CRCx`): CRC enable/continuous/one-shot/stereo/interlace control, source and window selection, masks, and CRC result registers.

The repeated macro names encode independent hardware instances. Consumers must select the instance matching the active pipe rather than treating the fields as a single shared register.

### DSCRM And OPP Top

Lines 23950-23976 define DSC remap/forwarding controls and OPP top-level control:

- `DSCRM0_DSCRM_DSC_FORWARD_CONFIG` through `DSCRM3_DSCRM_DSC_FORWARD_CONFIG` expose DSC forward output source select, forward enable, and output enable fields per instance.
- `OPP_TOP_CLK_CONTROL` exposes OPP clock gate disable/force-on fields and clock-on status.
- `OPP_ABM_CONTROL` exposes ABM output mux selection for ABM instances 0-3 and ABM mux enable.

### ODM0-ODM3

Lines 23979-24178 cover `addressBlock` groups `dce_dc_optc_odm0_dispdec` through `dce_dc_optc_odm3_dispdec`. Each ODM instance defines:

- Global input enable, mux selection, and 2-to-1 combine mode in `OPTC_INPUT_GLOBAL_CONTROL`.
- Data source selection and data enable.
- Data format, bytes-per-pixel, width control, input clock enable/on status, memory configuration, and spare register fields.

These are macro definitions for output data merger input setup and are typically paired with timing-generator/output-combining code elsewhere in the display driver.

### OTG0

Lines 24181-25201 define most of `addressBlock: dce_dc_optc_otg0_dispdec`, the timing generator instance 0 field map:

- Horizontal and vertical timing: totals, blank start/end, sync A start/end/control, H timing divider control, vertical min/max/mid totals, and `OTG_V_TOTAL_CONTROL`.
- Interrupt/status fields: `OTG_V_TOTAL_INT_STATUS`, `OTG_VSYNC_NOM_INT_STATUS`, vertical interrupt position/control registers 0-2, `OTG_INTERRUPT_CONTROL`, `OTG_GLOBAL_SYNC_STATUS`, and `OTG_DRR_TIMING_INT_STATUS`.
- Trigger and flow controls: `OTG_TRIGA_CNTL`, `TRIGA_MANUAL_TRIG`, `TRIGB_CNTL`, `TRIGB_MANUAL_TRIG`, `FORCE_COUNT_NOW_CNTL`, `FLOW_CONTROL`, manual force-vsync, `TRIG_MANUAL_CONTROL`, and `MANUAL_FLOW_CONTROL`.
- Core timing-generator state: `OTG_CONTROL`, interlace control/status, pixel data readback, status position/frame/vf/hv count registers, count control/reset, vertical sync control, stereo status/control, and snapshot status/control/position/frame.
- Update and double-buffering: `OTG_UPDATE_LOCK`, `OTG_DOUBLE_BUFFER_CONTROL`, `OTG_MASTER_EN`, `OTG_MASTER_UPDATE_MODE`, `OTG_MASTER_UPDATE_LOCK`, GSL controls/windowing, vupdate keepout, global control 0-4, and pipe update status.
- CRC and static-screen/3D state: `OTG_CRC_CNTL`, CRC0/CRC1 windows and result data, CRC2/CRC3 result data, CRC signature masks, static-screen control, and 3D structure control.
- Timing-related parameters: `OTG_GSL_VSYNC_GAP`, clock control, startup/update/ready params, DRR total reach/range/change/trigger/control, M constant DTO phase/modulo, request control, DSC start position, and spare register.

This is the densest control surface in the chunk and includes many fields with hardware side effects, status bits, interrupt clear bits, and pending indicators.

### OTG1 Beginning

Lines 25204-25270 start `addressBlock: dce_dc_optc_otg1_dispdec`:

- Complete field definitions are visible for `OTG1_OTG_H_TOTAL`, `H_BLANK_START_END`, `H_SYNC_A`, `H_SYNC_A_CNTL`, `H_TIMING_CNTL`, `V_TOTAL`, `V_TOTAL_MIN`, `V_TOTAL_MAX`, `V_TOTAL_MID`, and `V_TOTAL_CONTROL`.
- The chunk ends after `OTG1_OTG_V_TOTAL_INT_STATUS__OTG_SET_V_TOTAL_MIN_EVENT_OCCURRED__SHIFT`; the rest of that interrupt-status register and the remaining OTG1 field map are in the next chunk.

## Control Flow And State

There is no local runtime control flow. The implied consumer flow is:

1. Select a register address from companion DCN 3.2.1 offset/base-index headers.
2. Use this file's `*_MASK` and `*__SHIFT` macros to pack or extract a field.
3. Read, write, poll, or acknowledge hardware state through AMDGPU display MMIO helpers.

State represented by this chunk includes ABM/PWM levels and locks, histogram/light-sensor readback, formatter and dither configuration, pattern-generator state, OPP buffer segmentation, OPP pipe clock/bypass/CRC state, DSC forwarding, OPP top muxing, ODM input configuration, and OTG timing/update/interrupt/CRC/DRR/global-sync state.

Several fields encode synchronization or hardware-owned state rather than plain configuration: `*_REG_LOCK`, `*_UPDATE_PENDING`, `*_DOUBLE_BUFFER_PENDING`, `*_CLOCK_ON`, interrupt `*_INT_STATUS`, event `*_CLEAR`/`*_ACK`, snapshot/status fields, and master-update/GSL lock state.

## Dependencies

- This header is included by DCN 3.2.1 resource code at `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn321/dcn321_resource.c`.
- It depends conceptually on companion generated register address and base-index headers; this chunk only defines shifts and masks, not MMIO addresses.
- Consumers generally combine these macros with display register helper macros and per-block register lists in the AMD display driver.
- The macro namespace is ASIC-specific. Reusing these field masks with non-DCN-3.2.1 offsets or a mismatched register list can silently target the wrong bits.

## Risks

- Generated-header correctness is critical: any bad shift/mask value can corrupt neighboring hardware fields.
- Many registers pack multiple unrelated fields; consumers need read-modify-write discipline unless a full-register write is intended.
- Lock, pending, clear, and acknowledge fields imply ordering requirements not represented by the macros themselves.
- Histogram/result, CRC/result, and pixel-data readback fields are hardware-produced state; polling or read sequencing must be derived from the relevant block logic.
- OTG update-lock, GSL, DRR, and vupdate keepout fields affect display timing. Incorrect programming can cause missed updates, hangs, or visible corruption.
- The chunk has partial boundaries at both ends, so per-file analysis must merge adjacent chunks before claiming complete ABM2 or OTG1 coverage.

## Unresolved Cross-Chunk References

- `ABM2_DC_ABM1_LS_FILTERED_MIN_MAX_LUMA` begins before line 22687; only its two mask definitions are visible here.
- Earlier ABM2 registers, including the rest of the ABM2 address block and preceding ACE/HGLS controls, are outside this range.
- `OTG1_OTG_V_TOTAL_INT_STATUS` starts at line 25269 but is incomplete; masks and later OTG1 registers continue in the next chunk.
- File-level include guards, generation metadata, address definitions, enum meanings for field values, and register access helper usage are outside this chunk.


### chunk_f113ae47e9ab_0011 lines 25271-27736

# Chunk Research: chunk_f113ae47e9ab_0011

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_sh_mask.h`
Line range: 25271-27736

## Scope And Role

This chunk is part of a generated AMDGPU DCN 3.2.1 ASIC register shift/mask header. It exposes C preprocessor constants for register bitfield positions (`__SHIFT`) and bit masks (`_MASK`) rather than executable functions, structs, or runtime state. The visible range covers the tail of the OTG1 timing-generator block, complete OTG2 and most OTG3 timing-generator mask definitions, a small shared OPTC miscellaneous block, and the beginning of HPD0 hot-plug-detect definitions.

The file is included by `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn321/dcn321_resource.c`, and these generated names are normally consumed through AMD display register helper macros that combine register addresses from sibling headers with shifts and masks from this file.

## Visible APIs

The public API surface in this chunk is a large macro namespace:

- `OTG1_*` macros from the middle of `OTG1_OTG_V_TOTAL_INT_STATUS` through `OTG1_OTG_SPARE_REGISTER`.
- `OTG2_*` macros for the `dce_dc_optc_otg2_dispdec` address block, from `OTG2_OTG_H_TOTAL` through `OTG2_OTG_SPARE_REGISTER`.
- `OTG3_*` macros for the `dce_dc_optc_otg3_dispdec` address block, from `OTG3_OTG_H_TOTAL` through `OTG3_OTG_SPARE_REGISTER`.
- Shared OPTC miscellaneous macros under `dce_dc_optc_optc_misc_dispdec`: `GSL_SOURCE_SELECT`, `OPTC_CLOCK_CONTROL`, `ODM_MEM_PWR_CTRL`, `ODM_MEM_PWR_CTRL3`, `ODM_MEM_PWR_STATUS`, and `OPTC_MISC_SPARE_REGISTER`.
- HPD0 hot-plug macros at the start of `dce_dc_dio_hpd0_dispdec`: `HPD0_DC_HPD_INT_STATUS`, `HPD0_DC_HPD_INT_CONTROL`, `HPD0_DC_HPD_CONTROL`, and the shift-only portion of `HPD0_DC_HPD_FAST_TRAIN_CNTL`.

Each register field generally has a pair of macros:

- `<REGISTER>__<FIELD>__SHIFT` gives the low bit offset in the 32-bit register.
- `<REGISTER>__<FIELD>_MASK` gives the already shifted field mask.

Important visible field families include timing totals and sync windows, trigger A/B controls, force-count and flow controls, interlace/stereo/snapshot status, vertical interrupt positions, CRC windows/data/masks, static-screen and 3D-structure controls, global sync and global update controls, DRR timing status and limits, DSC start position, pipe update status, ODM memory power controls, and HPD interrupt/sense/timer controls.

## Control Flow

There is no C control flow in this chunk. The effective control flow is deferred to call sites that use these macros to read, write, mask, or compose MMIO register values. The hardware sequencing implied by the macro groups is:

- OTG timing programming uses horizontal/vertical total, blank, sync, and timing-control fields before enabling or updating a timing generator.
- OTG status and interrupt fields expose current blanking/sync/update state, frame counters, vertical interrupt positions, and explicit clear/ack/mask fields.
- Trigger, global-sync, global-lock, GSL, DRR, and manual-flow fields coordinate synchronized timing updates across pipes.
- CRC and readback fields support display test/validation paths.
- ODM and OPTC clock/power fields influence display output memory and clock gating behavior.
- HPD fields expose connector sense, delayed sense, RX interrupt status, interrupt acknowledgement, enable bits, and debounce/timer configuration.

## State Model

The macros do not store software state. They describe bit positions for hardware state in DCN registers:

- Status fields: examples include `OTG*_OTG_STATUS__OTG_V_BLANK_MASK`, `OTG*_OTG_STATUS_POSITION__OTG_VERT_COUNT_MASK`, `OTG*_OTG_PIPE_UPDATE_STATUS__OTG_FLIP_PENDING_MASK`, and `HPD0_DC_HPD_INT_STATUS__DC_HPD_SENSE_MASK`.
- Control fields: examples include `OTG*_OTG_CONTROL__OTG_MASTER_EN_MASK`, `OTG*_OTG_UPDATE_LOCK__OTG_MASTER_UPDATE_LOCK_MASK`, `OTG*_OTG_DOUBLE_BUFFER_CONTROL` fields, `ODM_MEM_PWR_CTRL__ODM_MEM*_PWR_FORCE_MASK`, and `HPD0_DC_HPD_CONTROL__DC_HPD_EN_MASK`.
- Interrupt/ack fields: examples include `OTG*_OTG_V_TOTAL_INT_STATUS` event/int/ack/mask fields, `OTG*_OTG_DRR_TIMING_INT_STATUS` occurred/int/clear/mask/type fields, and `HPD0_DC_HPD_INT_CONTROL__DC_HPD_INT_ACK_MASK`.

Many fields are repeated exactly across OTG1, OTG2, and OTG3 prefixes, implying per-pipe hardware instances with parallel layout. Shared names without an OTG instance prefix in the OPTC miscellaneous block likely represent common display-controller control registers rather than per-OTG copies.

## Dependencies And Integration

This chunk depends on the surrounding generated header for the include guard, other address blocks, and fields split across chunk boundaries. It is not useful alone; consumers also need register offset definitions from matching DCN 3.2.1 offset headers and the AMD display register access helpers.

The macro naming contract is the main integration point. AMD display code commonly builds per-generation register tables and field tables by token-pasting register and field names. A rename, missing suffix, or wrong mask width here can break compilation or silently corrupt register programming. The visible header also mirrors older and newer DCN generated headers, so cross-version consistency is part of its API contract.

## Risks

- Incorrect shift or mask constants can cause MMIO writes to touch the wrong hardware bits, with symptoms ranging from bad modesets and missed vblank/DRR events to display hangs.
- Because the macros are generated and repetitive, copy-generation errors across OTG instances may compile cleanly while affecting only one pipe.
- Boundary-split register definitions are risky for chunked research: the first visible line omits the initial `OTG1_OTG_V_TOTAL_INT_STATUS__OTG_SET_V_TOTAL_MIN_EVENT_OCCURRED__SHIFT` line, and the last visible register omits all `HPD0_DC_HPD_FAST_TRAIN_CNTL` mask macros.
- Some register names appear shared (`ODM_MEM_PWR_CTRL`, `OPTC_CLOCK_CONTROL`) rather than instance-prefixed, so consumers must match them to the correct address block and not assume every macro is per-OTG.
- The header provides no type safety; all correctness depends on call-site use of the right register/field pair.

## Unresolved Cross-Chunk References

- The start of `OTG1_OTG_V_TOTAL_INT_STATUS` is in the previous chunk: line 25270 defines `OTG1_OTG_V_TOTAL_INT_STATUS__OTG_SET_V_TOTAL_MIN_EVENT_OCCURRED__SHIFT`, while this chunk starts at the following interrupt/ack/mask fields.
- Earlier OTG1 timing definitions, including `OTG1_OTG_H_TOTAL`, blank/sync setup, `OTG1_OTG_V_TOTAL`, min/max/mid, and `OTG1_OTG_V_TOTAL_CONTROL`, are outside this chunk and are needed for a complete OTG1 block summary.
- The `HPD0_DC_HPD_FAST_TRAIN_CNTL` register continues in the next chunk with its mask definitions at lines 27737-27740, followed by `HPD0_DC_HPD_TOGGLE_FILT_CNTL` and HPD1 blocks.
- The final merged file report should reconcile this chunk with adjacent chunks that cover the rest of the HPD blocks and the surrounding include guard/generation context.


### chunk_1934f58b95b7_0012 lines 27737-30157

# Chunk Research: chunk_1934f58b95b7_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_sh_mask.h`
Line range: 27737-30157

## Scope

This chunk is a middle slice of the generated DCN 3.2.1 register shift/mask header. It contains C preprocessor constants for bitfield positions (`__SHIFT`) and bit masks (`_MASK`) used by AMD display code to update MMIO registers.

The range is data-only. It contains no functions, structs, enums, inline helpers, or executable statements. The visible content starts in the middle of `HPD0_DC_HPD_FAST_TRAIN_CNTL` masks, covers HPD1-HPD4 hotplug-detect field definitions, then covers a full DP0 stream/link field block, a full DIG0 front-end/HDMI/TMDS field block, and the beginning of DP1 through the `DP1_DP_GSP8_CNTL` shift fields. It ends before the corresponding `DP1_DP_GSP8_CNTL` masks.

Within the requested line range there are 2,169 `#define` lines: 1,087 shift constants, 1,082 mask constants, and 232 distinct register-prefix groups. The mismatch between shift and mask counts is expected for this chunk because both the start and end boundaries split register groups.

## APIs And Data Defined

- The exported API is a set of generated macro names shaped as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Field shift constants define the bit position used by register helper macros to encode and decode fields, for example HPD interrupt bits, DP secondary packet controls, HDMI generic packet controls, TMDS control symbols, and DisplayPort metadata scheduling bits.
- Field mask constants define the bit coverage inside each 32-bit register word. Examples visible in this range include single-bit control/status masks, small packed enable fields, byte-sized timer fields, 16-bit line-number fields, and full upper-half timing/line fields such as `0xFFFF0000L`.
- The HPD blocks expose repeated field layouts for `HPD1_DC_HPD_INT_STATUS`, `HPD*_DC_HPD_INT_CONTROL`, `HPD*_DC_HPD_CONTROL`, `HPD*_DC_HPD_FAST_TRAIN_CNTL`, and `HPD*_DC_HPD_TOGGLE_FILT_CNTL`. These fields cover hotplug sense, delayed sense, RX interrupt status, interrupt acknowledge/polarity/enable, HPD enable, connection/RX timers, fast-training delays, and toggle-filter connect/disconnect delays.
- The DP0 block exposes field definitions for link control, pixel format, MSA colorimetry and timing, stream control, steer FIFO, DPHY training/symbol/8b10b/PRBS/scrambler/CRC controls, secondary-data packet controls, audio M/N, MST MSE slot allocation tables and status, MSO, DSC mode, double-buffer controls, metadata transmission, ALPM, GSP8-GSP11 controls, GSP double-buffer status, and auxless ALPM controls.
- The DIG0 block exposes fields for digital front-end control, output CRC, test/random patterns, FIFO controls, HDMI metadata and control/status packets, HDMI audio/ACR/VBI/infoframe/generic packet scheduling, guard-band control, ACR values and status, AFMT control, digital back-end enable, TMDS control symbols, TMDS DC balancer, generated control symbols, DIG version, and forced disable.
- The DP1 block repeats the DP0-style DisplayPort stream/link schema through `DP1_DP_GSP8_CNTL` shift definitions. The chunk includes the complete DP1 definitions through `DP1_DP_ALPM_CNTL` and only the first half of `DP1_DP_GSP8_CNTL`.

## Control Flow

There is no direct runtime control flow in this header slice. The constants affect control flow indirectly through register access helpers:

1. `dcn321_resource.c` includes this header and the matching DCN 3.2.1 offset header.
2. Resource and hardware-object macros paste register and field names into these generated macro names.
3. Register helper calls such as `REG_UPDATE`, `REG_SET`, `REG_GET`, and related field-table initialization macros use the shifts and masks to encode writes or decode reads.
4. The resulting MMIO operations drive hotplug detection, DisplayPort stream setup, HDMI packet scheduling, metadata packet transmission, link training/status handling, and low-power link control.

Because the data is compiled into register tables, an incorrect shift or mask can change later driver behavior without changing any visible C branch in this file.

## State And Data Effects

- This chunk does not allocate memory, mutate software state, or perform MMIO by itself.
- Its constants describe mutable hardware state in DCN DIO blocks. Consumers can write HPD interrupt enables and acknowledgements, HPD timers and filters, DP stream/link controls, packet scheduling enables, line-number triggers, DPHY training/debug controls, HDMI infoframe and generic packet controls, and double-buffering controls.
- Consumers can also read hardware state fields such as HPD sense/status, DP send-pending/send-active/deadline-missed flags, CRC results, MSE SAT status, ACR status, and double-buffer taken/pending bits.
- The repeated DP0/DP1 and HPD instance naming is part of the state model: token-pasting code selects a hardware instance by prefix, while the field suffix supplies common bit semantics.
- Partial chunk boundaries matter for state interpretation. The HPD0 fast-training register lacks its visible shift definitions in this chunk, and `DP1_DP_GSP8_CNTL` lacks its visible mask definitions here.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn321/dcn321_resource.c` directly includes `dcn_3_2_1_sh_mask.h` and `dcn_3_2_1_offset.h` to build DCN 3.2.1 register tables.
- The matching offset API is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_offset.h`; this chunk provides fields, not register addresses.
- Stream encoder register tables in `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn32/dcn32_resource.h` reference many visible DP/DIG registers through `SRI_ARR(...)`, including HDMI generic packet controls, DP MSA timing, DP secondary-packet controls, DP metadata transmission, and DP GSP controls.
- Field tables in `sources/linux/drivers/gpu/drm/amd/display/dc/dio/dcn32/dcn32_dio_stream_encoder.h` consume visible fields through `SE_SF(...)`, including HDMI generic packet fields, DP metadata packet fields, DP DSC mode, DP double-buffer disable, MSA timing/colorimetry fields, and GSP packet fields.
- HPD-related fields are used by interrupt and link-encoder paths, including generic HPD acknowledge logic in `sources/linux/drivers/gpu/drm/amd/display/dc/irq/irq_service.c` and DCN DIO link-encoder construction paths that depend on HPD control/status semantics.
- Register access depends on AMD display helper infrastructure from `reg_helper.h`, including token-pasting macros that require exact generated names.

## Risks And Invariants

- Exact numeric fidelity is the main invariant. A one-bit shift or mask error can make later MMIO writes touch the wrong hardware field.
- Macro names are ABI-like inside the driver. Token-pasting consumers require the register prefix, field name, and `__SHIFT`/`_MASK` suffixes to match exactly.
- Shift and mask constants must remain paired for a given field. This chunk is not self-contained, so local validation must allow the split `HPD0_DC_HPD_FAST_TRAIN_CNTL` and `DP1_DP_GSP8_CNTL` groups.
- Repeated instance blocks must stay aligned. HPD1-HPD4 share a schema, and DP1 mirrors DP0 for most fields; a copy error between instances would compile but program a different link or hotplug block incorrectly.
- Several fields are status/acknowledge or pending/taken bits. Confusing a status mask with a write-one-to-clear or enable mask in consumers can lose interrupts, leave pending packet sends stuck, or misreport link state.
- Packet scheduling fields include line-number and send-any-line controls for HDMI and DP secondary data packets. Wrong masks can place HDR/metadata/infoframe packets on unintended lines or suppress them.
- DP secondary packet GSP controls have many repeated narrow fields (`SEND`, `PENDING`, `DEADLINE_MISSED`, `SEND_ANY_LINE`, line numbers, DB disables). These are high-risk for mechanical generation mistakes because the names differ mainly by packet number.
- Some masks intentionally cover packed multi-lane or multi-stream fields, such as MSO metadata enables and MSO/GSP enable nibbles. A checker must not assume every non-single-bit mask is suspicious.

## Unresolved Cross-Chunk References

- Lines before 27737 contain the start of the HPD0 block, including `HPD0_DC_HPD_FAST_TRAIN_CNTL` shift definitions and earlier HPD0 status/control fields.
- Lines after 30157 contain the rest of `DP1_DP_GSP8_CNTL`, including the mask constants, followed by later DP1 GSP controls, additional DP/DIG instances, and the closing portions of the generated header.
- Register offsets and base indices are outside this file and must be resolved through the matching DCN 3.2.1 offset header.
- The generated source database for these masks and shifts is not visible, so the authoritative reason for field widths, reserved gaps, and instance differences remains external.
- Actual behavior depends on consuming code in DCN 3.2/3.2.1 DIO stream encoder, link encoder, IRQ, and resource construction files; this chunk only provides the bitfield constants they consume.


### chunk_fe1006df0996_0013 lines 30158-32555

# Chunk Research: chunk_fe1006df0996_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_sh_mask.h`  
Line range: 30158-32555

## Scope

This chunk is a generated AMD DCN 3.2.1 register shift/mask header slice. It exports C preprocessor constants only: `__SHIFT` bit offsets and `_MASK` bit masks for display-engine MMIO register fields. There are no functions, structs, calls, branches, loops, locks, allocations, or direct register reads/writes in this line range.

The range starts in the middle of `DP1_DP_GSP8_CNTL`, covers the end of the visible DP1 secondary packet/auxless ALPM fields, then includes full `DIG1`, full `DP2`, full `DIG2`, and the beginning of `DP3` through part of `DP3_DP_DPHY_CNTL`.

## Exported APIs and Macro Families

- The API surface is the macro namespace. Each field is represented as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`; fields whose hardware name already includes `MASK` produce names such as `*_MASK_MASK`.
- `DP1_*` tail macros cover generic secondary packet controls `GSP8` through `GSP11`, GSP enable double-buffer pending status for packet slots 0-11, and auxless ALPM controls. Visible ALPM fields include PHY sleep repeat/delay/interval, hold time, wakeup send/pending/immediate, LFPS cycle parameters, FEC enable timing, silence period, wakeup/FEC line numbers, hardware mode controls, frame number, and wakeup interrupt status/clear/frame/line fields.
- `DIG1_*` macros describe digital frontend/backend instance 1. Fields cover source and stereo sync selection, digital bypass, split-link and input-pixel selection, Dolby Vision enable/status, clock and TMDS color-format fields, output CRC control/result, clock/test/random patterns, FIFO watermark/min/depth/underflow state, HDMI metadata/control/status/audio/ACR/VBI/infoframe/generic packet and double-buffer controls, AFMT, backend enable, TMDS control characters, sync characters, DC balancer, generated TMDS control bits, version, and force-disable.
- `DP2_*` macros describe a complete DisplayPort link instance. The block includes link status/training, pixel format, MSA colorimetry/misc/timing/VBID fields, lane config, video stream enable/defer/status, steer FIFO and TU overflow handling, video M/N timing, link framing, HBR2 eye pattern, video stream disable interrupt, DPHY control/training symbols/8b10b/PRBS/scrambler/CRC/fast training, secondary-data controls, audio M/N and timestamp fields, MSE stream allocation and timing fields, MSO controls, DSC enable, DB controls, metadata transmission, GSP8-GSP11, GSP double-buffer status, and ALPM/auxless ALPM controls.
- `DIG2_*` repeats the same digital frontend/backend, HDMI, AFMT, TMDS, CRC, FIFO, test-pattern, version, and force-disable macro families for digital instance 2.
- `DP3_*` begins the next DisplayPort instance. This chunk includes link status/training, pixel format, MSA colorimetry/misc, lane config, video stream control, steer FIFO/TU overflow, DPHY internal control, video timing M/N, link framing, HBR2 eye pattern, video MSA/VBID, video stream disable interrupt, and the first part of DPHY control shifts and masks.

## Control Flow and Programming Model

This chunk has no executable control flow. The hardware programming model is implied by the field names:

- Register helpers elsewhere combine companion register offsets with these masks and shifts to compose MMIO values, extract status fields, update selected bits, poll pending/active bits, and acknowledge interrupts.
- DP secondary-data fields imply a configure-send-poll flow for metadata, GSP, audio, timestamp, DSC, and stream allocation packets. Send, pending, active, deadline-missed, line-reference, and line-number fields expose scheduling and completion state.
- ALPM fields imply a sequence around PHY sleep/wakeup timing: program sleep pattern/repeat/delay/line/frame parameters, request wakeup or sleep, optionally use immediate/hardware modes, and observe pending or interrupt status.
- DP video-stream and DPHY fields imply normal link setup and maintenance: select format/lane/framing/M/N values, enable stream, configure FEC/scrambling/training/test patterns, handle FIFO/TU overflow or stream-disable interrupts, and read status bits.
- DIG/HDMI/TMDS fields imply packet-generation and output-encoding setup: configure frontend source and bypass, enable backend/TMDS/HDMI packet paths, program ACR and generic/infoframe packet schedules, use double-buffer controls, and monitor FIFO/CRC/status registers.

## State Represented

The macros describe hardware bit layout, not software-owned state. Visible hardware state categories include:

- DP1 and DP2 secondary packet state for GSP enables, MSO lane enables, packet line scheduling, send/pending/active/deadline status, and double-buffer pending state.
- DP1 and DP2 auxless ALPM state for main-link PHY sleep timing, wakeup LFPS timing, FEC timing, hardware sleep mode, frame/line scheduling, and wakeup interrupt state.
- DIG1 and DIG2 frontend/backend state for source routing, stereo sync, digital bypass, split-link grouping, Dolby Vision metadata status, symbol clock, output CRC, test/random pattern generation, FIFO thresholds/status, and backend enable/disable.
- DIG1 and DIG2 HDMI/AFMT/TMDS state for HDMI enable/deep-color modes, packet sends and line placement, ACR source and CTS/N values, AVI/VBI/infoframe/generic packet scheduling, double-buffer update controls, TMDS control/sync/DC-balance symbols, and generated TMDS control bits.
- DP2 state for link/video format, stream enable and defer status, MSA/VBID parameters, DPHY training/scrambler/CRC/FEC/test modes, secondary stream/audio/metadata packets, MST/MSE stream allocation slots, MSO and DSC controls, and DB/update state.
- DP3 state is only partially represented here: early link/video/MSA/framing/interrupt state plus partial DPHY control fields for lane ATEST selection, FEC, scrambler select, bypass, and skew bypass.

## Dependencies and Consumers

This header slice depends only on C preprocessor inclusion and AMD's generated ASIC register-header naming convention. It must be paired with companion DCN 3.2.1 register address/base-index headers that define the actual MMIO offsets for `DP1`, `DIG1`, `DP2`, `DIG2`, and `DP3` registers.

Expected consumers are AMDGPU Display Core register-access helpers and block-specific display code that use offset, mask, and shift triples to read, modify, or write hardware registers. This chunk does not define enum values, legal value ranges, reset defaults, units, alignment requirements, write-one-to-clear behavior, latch timing, or power/clock prerequisites.

## Risks

- The chunk starts mid-register. `DP1_DP_GSP8_CNTL` has only `DP_SEC_GSP8_LINE_NUM__SHIFT` and masks visible here; earlier shift definitions and the register comment are in the previous chunk.
- The chunk ends mid-register. `DP3_DP_DPHY_CNTL` only includes shifts and the first three lane ATEST masks through line 32555; remaining masks for lane 3, FEC, status, scrambler, bypass, and skew bypass continue in the next chunk.
- These constants directly define MMIO bit placement. Any incorrect mask or shift can corrupt adjacent fields in the same register and cause display link, packet scheduling, audio, training, DSC/MSO/MSE, ALPM, or HDMI/TMDS failures.
- Many fields are status, interrupt, ack, clear, mask, pending, or active bits adjacent to configuration fields. Callers must preserve unrelated bits and follow hardware-specific clear/ack semantics that are not documented in this header.
- Repeated instance families invite table or copy/paste drift. `DIG1` and `DIG2` are structurally parallel, while `DP2` is complete and `DP3` is only partial in this chunk; consumers should compare adjacent chunks before assuming every instance has the same visible coverage.
- Multi-bit selectors expose width and position only. Meanings for packet source selects, MSA values, pixel encodings, training patterns, DPHY test modes, generic packet lines, MSE/MSO topology, DSC mode, and ALPM timing units must come from driver code or hardware documentation.
- High-bit and full-width masks use `L`-suffixed constants. Downstream code should handle them as unsigned MMIO bitfields rather than relying on signed integer behavior.

## Unresolved Cross-Chunk References

- Lines before 30158 contain the beginning of `DP1_DP_GSP8_CNTL` and earlier DP1 secondary-data/ALPM context needed to understand the full DP1 block.
- Lines after 32555 complete `DP3_DP_DPHY_CNTL` and likely continue through the rest of the DP3 DisplayPort register family.
- Adjacent chunks are required to determine whether DP1, DP2, and DP3 have identical generated layouts outside this range.
- Companion DCN 3.2.1 offset/base-index headers are required to bind these masks and shifts to actual MMIO addresses.
- Driver source outside this header is required to resolve valid values, sequencing, clock/power dependencies, interrupt semantics, double-buffer update behavior, and how these macros are grouped into register tables.


### chunk_ccc1892d9d87_0014 lines 32556-34953

# Chunk Research: chunk_ccc1892d9d87_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_sh_mask.h`
Line range: 32556-34953

## Scope

This chunk is a middle slice of the generated DCN 3.2.1 shift/mask register header. It contains only C preprocessor `#define` constants for register bit positions and bit masks. There are no functions, structs, enums, executable statements, or include directives in this line range.

The visible range starts inside the `DP3_DP_DPHY_CNTL` register group, after the shift macros for that register were defined in the previous chunk. It then covers the rest of the DP3 DisplayPort/DIO field definitions, all of the DIG3 display encoder/HDMI/TMDS field definitions, all of the DP4 DisplayPort/DIO field definitions, and the beginning of the DIG4 display encoder/HDMI field definitions. The chunk ends in the middle of `DIG4_HDMI_ACR_PACKET_CONTROL`, after `HDMI_ACR_SEND_MASK`; the remaining masks for that register are outside this requested range.

## APIs And Data Defined

The public API surface is the generated macro namespace:

- `<REGISTER>__<FIELD>__SHIFT` constants define bit offsets within a 32-bit register.
- `<REGISTER>__<FIELD>_MASK` constants define the corresponding bit masks.
- Prefixes encode hardware instances: `DP3_` and `DIG3_` for DIO/DIG instance 3, and `DP4_` and `DIG4_` for instance 4.
- The numeric constants are compile-time data used by token-pasting register-list macros in the AMD DC driver.

Major visible register families:

- DP3 DPHY/link-layer fields: training pattern selection, 10-bit DPHY symbols, 8b/10b control, PRBS, scrambler control, DPHY CRC enable/control/result, MST CRC phase status, fast training control/status, FEC-related status bits, bypass controls, and HBR2 eye-pattern controls.
- DP3 secondary-data packet and MST transport fields: `DP_SEC_CNTL*`, framing registers, audio M/N and readback registers, timestamp, packet control, MSE rate control/update, stream allocation table registers and status mirrors, MSE link timing/misc, MSA timing parameters, MSO control, DSC enablement, GSP8-GSP11 controls, GSP enable double-buffer status, DB control, metadata transmission, ALPM and auxless ALPM controls.
- DIG3 frontend/output/HDMI/TMDS fields: source select, stereosync, bypass, split-link pixel grouping, Dolby Vision flags, output CRC, clock/test/random pattern generation, FIFO control/calibration, HDMI metadata/control/status/audio delay/ACR/VBI/infoframe/generic packet controls, HDMI GC, AFMT, backend enable, TMDS control characters, sync patterns, control-bit generation, DC balancer, version, and force-disable.
- DP4 DIO fields: link status, pixel format, colorimetry, lane configuration, stream enable/status, steer FIFO and TU overflow state, MSA misc, DPHY internal control, video timing M/N controls, link framing, DPHY control/training/CRC/fast training, secondary-data packet controls, MST stream allocation, MSO/DSC, GSP controls, DB control, metadata, ALPM, and auxless ALPM.
- DIG4 begins with the same frontend/output CRC/test/FIFO/HDMI metadata/control/status/audio/ACR pattern as DIG3, but this chunk stops before the full HDMI ACR mask set is visible.

Examples of field semantics visible in this chunk include enable bits (`DP_SEC_STREAM_ENABLE`, `DP_ALPM_ENABLE`, `DIG_FIFO_ENABLE`, `HDMI_DATA_SCRAMBLE_EN`), interrupt/status/acknowledge bits (`DP_FAST_TRAINING_COMPLETE_OCCURRED`, `DP_ALPM_WAKEUP_INTERRUPT_OCCURRED`, `HDMI_ERROR_ACK`), packed line/frame counters, packet line numbers, GSP send/pending/deadline flags, and CRC result fields.

## Control Flow

There is no direct runtime control flow. The macros influence driver behavior when included by DCN321 code that builds register shift and mask tables.

The consuming flow is:

1. `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn321/dcn321_resource.c` includes both `dcn_3_2_1_offset.h` and this `dcn_3_2_1_sh_mask.h`.
2. Resource code uses register-list macros such as `LINK_ENCODER_MASK_SH_LIST_DCN31(__SHIFT)`, `LINK_ENCODER_MASK_SH_LIST_DCN31(_MASK)`, `SE_COMMON_MASK_SH_LIST_DCN32(__SHIFT)`, and similar lists to initialize typed shift/mask structures.
3. Lower display code uses those structures with MMIO helper macros to update specific hardware fields, typically by combining a register address from the offset header with the shift/mask values from this header.
4. The actual control decisions are in Display Core stream encoder, link encoder, DIO, HDMI/DP, audio/packet, and resource-management code outside this generated header.

Because these definitions are data-only, a bad field position or mask does not create local control-flow changes; it causes later register updates to touch the wrong bits, which can alter DP link training, FEC, MST payload scheduling, infoframe transmission, HDMI scrambling/deep color, FIFO reset/calibration, ALPM wake/sleep behavior, or diagnostic CRC/test-pattern paths.

## State And Data Effects

- The chunk has no mutable software state and performs no reads or writes.
- Its constants describe hardware state fields inside DCN 3.2.1 DIO/DIG registers.
- Consumer writes can affect physical/link state for DP3/DP4, including stream enablement, video timing, scrambler/FEC/training, secondary packet generation, MST allocation slots, MSO/DSC flags, ALPM timing, and auxless ALPM wake interrupts.
- Consumer writes can affect DIG3/DIG4 frontend and HDMI/TMDS state, including input selection, stereosync, Dolby Vision packet status, output CRC generation, test patterns, FIFO reset/threshold calibration, metadata packets, HDMI audio clock regeneration, infoframes, generic packets, guard-band/control characters, and TMDS DC balancing.
- Consumer reads use masks for status fields such as FEC active/ready, fast-training complete, CRC result-valid/result data, GSP send pending/deadline missed, FIFO reset/error/calibration, HDMI active AVMUTE and packet errors, and ALPM wake interrupt state.
- Instance numbering is part of the state contract: `DP3_`/`DIG3_` and `DP4_`/`DIG4_` macros are numerically similar but bind to different hardware blocks when paired with offset-header addresses.

## Dependencies

- Direct include dependency: `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn321/dcn321_resource.c` includes this header at line 83.
- Address dependency: the paired `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_offset.h` supplies register offsets and base indexes; this chunk supplies only field positions and masks.
- Register helper dependency: DC resource code includes `reg_helper.h` and uses macro-generated register tables where `__SHIFT` and `_MASK` suffixes are pasted into generated macro names.
- Functional consumers are indirect through DCN321 resource tables and shared DCN/DCE display code for stream encoders, link encoders, audio/AFMT, AUX/HPD, HDMI/DP packet programming, and DIO register access.
- The file depends on AMD's generated register naming convention. The comments such as `//DP4_DP_SEC_CNTL2` are not parsed C APIs, but they document the register group associated with the following macros.

## Risks And Invariants

- Numeric fidelity is the primary invariant. Any shift/mask mismatch can compile cleanly while programming the wrong hardware bit.
- Each field generally needs a consistent shift/mask pair. This chunk has two boundary exceptions: it begins with `DP3_DP_DPHY_CNTL` masks whose shifts are in the previous chunk, and it ends before most `DIG4_HDMI_ACR_PACKET_CONTROL` masks.
- Token-pasting consumers require exact macro spelling, including instance prefixes, double underscores before field names, and the `__SHIFT` or `_MASK` suffix forms.
- DP3 and DP4 blocks are highly repetitive. Copy/paste or regeneration drift between instances could be difficult to notice in review because most field layouts are intentionally identical.
- DIG3 and DIG4 HDMI/TMDS blocks are also repetitive. A wrong instance prefix can target the wrong display encoder while preserving apparently valid bit values.
- Some masks occupy high bits such as `0x80000000L` and many fields use packed 16-bit halves or 4-bit lanes. Consumers must use unsigned/register-width-safe update helpers; ad hoc signed arithmetic would be risky.
- Status, acknowledge, clear, pending, and mask bits are adjacent in several registers. Incorrect field selection can turn a status poll into an acknowledge/clear write or leave an interrupt masked.
- Generated comments are the only local grouping markers. Tools that reorder or deduplicate macros can break human auditability and token-pasting assumptions even if C preprocessing still succeeds.

## Unresolved Cross-Chunk References

- Lines before 32556 contain the start of the DP3 DIO block and the missing `DP3_DP_DPHY_CNTL__...__SHIFT` macros corresponding to the first masks in this chunk.
- Lines after 34953 contain the remaining `DIG4_HDMI_ACR_PACKET_CONTROL` masks and the rest of the DIG4 HDMI packet, infoframe, generic packet, TMDS, and closing header content.
- The offset/base-index definitions for all registers in this chunk are in `dcn_3_2_1_offset.h`, outside this chunk.
- The register-list macros that decide which of these fields are copied into typed DC structures are defined across DCN/DCE headers outside this chunk; this report only sees the constants and the direct include site.
- The authoritative hardware register database or generator that produced this header is not visible here, so field semantics beyond names, shifts, masks, and adjacent grouping remain inferred from the generated names.


### chunk_f7b45350b6cd_0015 lines 34954-37364

# Chunk Research: chunk_f7b45350b6cd_0015

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_sh_mask.h`  
Line range: 34954-37364

## Scope

This chunk is a generated-style AMD DCN 3.2.1 register shift/mask header segment. It contains only C preprocessor `#define` constants for bit shifts and bit masks; it defines no functions, structs, enums, storage, or executable control flow.

The range starts mid-register at `DIG4_HDMI_ACR_PACKET_CONTROL` mask definitions and continues through several display I/O register blocks:

- `DIG4_*` HDMI/TMDS/audio-backend masks and shifts for link index 4.
- `AFMT0_*` through `AFMT4_*` audio formatter masks and shifts.
- `DME0_*` through `DME4_*` display micro-engine control and memory control masks and shifts.
- `VPG0_*` through `VPG4_*` video packet generator generic packet, update, status, memory power, ISRC, and MPEG info masks and shifts.
- Start of `DP_AUX0_*` AUX control, software control, and arbitration control shifts.

## APIs And Macro Surface

The public surface in this chunk is macro-only. Each register field is represented as one or both of:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

These macros are intended to be consumed by AMDGPU DC register helpers that compose or extract MMIO register fields, commonly through generated register-access tables and `REG_SET`, `REG_UPDATE`, `REG_GET`, or equivalent macros elsewhere in the driver.

Major visible macro families:

- `DIG4_HDMI_*`: controls HDMI VBI packets, audio/MPEG infoframe send/continuous bits, generic packet send/continuous/line-reference/update-lock behavior, immediate generic-packet send and pending bits, general control packet fields, deep-color control, ACR N/CTS values and status, AFMT selection, backend enable, TMDS control characters, sync patterns, control-bit generation, DC balancer behavior, version, and forced disable.
- `AFMT[0-4]_AFMT_*`: repeated per-DIG audio formatter fields for VBI/audio packet control, audio infoframe bytes, IEC 60958 channel status fields, audio CRC generation/result, ramp generation, status, source selection, infoframe control, interrupt status comment boundary, and memory power/light-sleep controls.
- `DME[0-4]_DME_*`: repeated per-DIG controls for DME enable/reset/ready, host-engine busy state, active/line timing fields, PHY symclk enable, update override, error reporting, and DME memory power/light-sleep state.
- `VPG[0-4]_VPG_*`: repeated per-DIG VPG fields for generic packet access/data bytes, frame and immediate update request/pending bits for generic packet slots 0-14, generic lock/conflict status, memory power state, ISRC indexed data bytes, and MPEG infoframe fields.
- `DP_AUX0_AUX_*`: beginning of AUX0 control and software transaction setup, plus the first seven arbitration-control shift definitions visible before the chunk ends.

## Control Flow

There is no runtime control flow in this chunk. All behavior is indirect: C code that includes this header uses these constants to drive register read-modify-write operations. The effective control flow is therefore in consumers, not here.

The field naming implies typical hardware programming sequences:

- HDMI/VPG generic packet slots can be configured, then frame or immediate update bits can be set and corresponding pending bits polled.
- DME blocks expose enable/reset/update/error/status fields that consumers likely sequence around link bring-up or teardown.
- AFMT blocks expose audio packet, infoframe, CRC, and ramp controls used during audio configuration and validation.
- AUX0 fields expose enable/reset/software-go/arbitration controls used around DisplayPort AUX transactions.

## State Represented

The chunk models hardware register state as bit positions and masks:

- Control bits: enable, reset, force disable, send, continuous send, update, immediate send, memory light-sleep disable, test/deglitch mode.
- Status bits: reset done, ready, busy, error, CRC result, packet update pending, generic lock/conflict, memory power state.
- Data fields: audio infoframe bytes, IEC 60958 channel-status fields, ISRC bytes, MPEG infoframe bytes, ACR N/CTS values, VPG generic packet bytes.
- Timing/configuration fields: VBI line selection, start/end line, line reference, deep-color packing/phase/disable, TMDS control patterns, AUX start delay and write byte count.

The repeated `AFMT[0-4]`, `DME[0-4]`, and `VPG[0-4]` families encode separate hardware instances. Consumers must pair these masks with the corresponding register addresses from the matching address header or generated register tables.

## Dependencies

This header depends on the wider generated ASIC register ecosystem:

- Register address definitions for the same DCN 3.2.1 blocks, likely in sibling `*_offset.h` or similar generated headers.
- AMDGPU DCN/DCE register-access helpers that expect this exact macro naming convention.
- Consumer code in display/audio/link modules that maps DIG, AFMT, DME, VPG, and AUX instances to the correct register blocks.

The constants are not self-validating. Correctness depends on consistency with AMD hardware specifications and with adjacent chunks of the same generated file.

## Risks

- The chunk begins in the middle of `DIG4_HDMI_ACR_PACKET_CONTROL`; the visible lines only include masks. Any consumer or researcher needs the preceding chunk for the matching shift definitions and register-comment boundary.
- The chunk ends in the middle of `DP_AUX0_AUX_ARB_CONTROL`; masks and later arbitration fields are outside this range.
- Repeated instance blocks are mechanically similar. A single copy/paste or generator error in one instance can silently route writes to the wrong field while still compiling.
- Several fields are status or pending bits. Incorrect consumer assumptions about write-one-to-clear, read-only, or self-clearing semantics cannot be resolved from this header alone.
- `DP_AUX0_AUX_ARB_CONTROL__AUX_SW_USE_AUX_REG_REQ__SHIFT` and `DP_AUX0_AUX_ARB_CONTROL__AUX_SW_PENDING_USE_AUX_REG_REQ__SHIFT` both use shift `0x10` in the visible chunk. This may be intentional aliasing between request and pending semantics, but it should be confirmed against the full register definition and consumers.
- `AFMT*_AFMT_INTERRUPT_STATUS` appears only as a comment marker in this chunk, immediately followed by `AFMT*_AFMT_AUDIO_SRC_CONTROL`. If no macros are defined for that register, this may be an empty generated register field set or a boundary artifact.

## Unresolved Cross-Chunk References

- Previous chunk: required to complete `DIG4_HDMI_ACR_PACKET_CONTROL`, especially its `__SHIFT` definitions and any register header/comment immediately before line 34954.
- Previous or broader file context: required to confirm whether `DIG4` is one of several repeated DIG link instances and to compare it with `DIG0`-`DIG3`/other instance definitions.
- Next chunk: required to complete `DP_AUX0_AUX_ARB_CONTROL`, including masks for the visible shifts and any remaining arbitration fields.
- Next chunk: likely continues additional `DP_AUX0` AUX transaction/data/status fields needed to understand the full AUX programming model.
- External consumers: needed to determine whether pending/status bits are polled, cleared by write, or read-only, and whether overlapping shift aliases are intentional.


### chunk_ccf93675cc6f_0016 lines 37365-39705

# Chunk Research: chunk_ccf93675cc6f_0016

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_sh_mask.h`
Line range: 37365-39705

## Scope

This chunk is a generated-style register shift/mask slice for AMD DCN 3.2.1 display I/O hardware. It contains only `#define` constants for bit shifts and masks; there are no functions, structs, enums, storage objects, preprocessor conditionals, or executable statements in the requested range.

The range begins in the middle of the `DP_AUX0_AUX_ARB_CONTROL` field list, then covers the rest of the `DP_AUX0` AUX/DDC support fields, complete `DP_AUX1` through `DP_AUX4` AUX field blocks, the shared display I2C controller field block, and most of the DIO miscellaneous control block. It ends in the middle of `DIO_LINKB_CNTL`.

## APIs And Data Defined

The API exported by this header slice is a macro namespace consumed by AMD display register helper tables:

- `<REGISTER>__<FIELD>__SHIFT` gives the field bit position.
- `<REGISTER>__<FIELD>_MASK` gives the field bit mask.
- Field names are global C preprocessor symbols after inclusion and must match the offset macros in the companion DCN 3.2.1 offset header.

Major register families in this chunk:

- Partial `DP_AUX0`: tail of `AUX_ARB_CONTROL`, then interrupt control, software and link-service status, software and link-service data buffer access, AUX DPHY TX/RX timing/status, GTC sync control/error/controller/status fields, and AUX PHY wake fields.
- Complete `DP_AUX1`, `DP_AUX2`, `DP_AUX3`, and `DP_AUX4` address blocks: each instance repeats the same logical register set for AUX enable/reset, LS read/update, HPD selection, SW command launch, arbitration between SW and DMCU users, interrupt acknowledgment/masking, SW/LS transaction status, data indexing, DPHY timing/status, GTC sync, and PHY wake.
- `DC_I2C_*`: shared DIO I2C controller fields for controller start/reset/DDC selection/transaction count, arbitration with DMCU/HW users, SW and per-DDC interrupt status/ack/mask bits, SW status/error bits, DDC1-DDC5 HW status, DDC1-DDC5 speed/setup timing, four transaction descriptors, circular data buffer access, EDID detect control, and DDC read-request interrupts for DDC1-DDC6/VGA.
- `DIO_*` miscellaneous fields: scratch registers, DP ALPM wakeup status per DIG A-G, DIO memory power status/control for I2C and DP links A-G, DIO clock gate disables, DIO power management reset/busy flags, per-DIG front/back-end soft resets, SOCCLK/SYMCLK/AFMT/TMDS clock gating, HDMI RX status timer fields, and the start of DIO link encoder selection.

The repeated AUX instances expose nearly identical bit layouts. This lets higher-level code use instance tables while reusing generic field names or generated per-instance field maps.

## Control Flow

There is no runtime control flow in this header chunk. The only ordering is generated register-map ordering:

1. Finish the already-open `DP_AUX0` block.
2. Define complete `DP_AUX1` through `DP_AUX4` blocks.
3. Define the shared DIO I2C controller fields.
4. Define DIO miscellaneous fields through the beginning of link-control selection.

Runtime sequencing is in consumers. For example, I2C code uses these fields to acquire the engine, deassert soft reset, program speed/setup, select a DDC line, write transaction descriptors and data bytes, set `DC_I2C_GO`, poll/interpret status, and release arbitration.

## State And Data Effects

This chunk has no direct state effects. It does not read or write registers by itself.

The constants indirectly describe hardware state touched by consumers:

- AUX state: enable/reset, HPD/disconnect behavior, SW and link-service transaction progress, receive errors, DPHY timing, GTC sync lock/error state, and PHY wake handshakes.
- I2C state: engine ownership, queued transfer behavior, reset/start flags, active DDC line, transfer count, NACK/timeout/abort/done status, HW EDID detect status, transfer timing, and circular buffer index/data access.
- DIO state: low-power memory gating for I2C and DP links, clock gate disables, soft reset bits for DIG front/back ends, ALPM wake status, HDMI RX timer status, and link-to-HPO encoder selection.

Incorrect field values here can cause correct-looking register helper calls to write the wrong bit within the correct register.

## Dependencies

Visible and inferred dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_offset.h` supplies the matching MMIO register offset macros. This file supplies bit positions and masks only.
- AMD display register helper macros such as `REG_GET`, `REG_UPDATE`, `REG_SET`, and generated field-table macros depend on the `REGISTER__FIELD__SHIFT/MASK` naming convention.
- `sources/linux/drivers/gpu/drm/amd/display/dc/dce/dce_i2c_hw.h` maps many `DC_I2C_*`, `DIO_MEM_PWR_CTRL`, and `DIO_MEM_PWR_STATUS` fields into `dce_i2c_shift` and `dce_i2c_mask`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/dce/dce_i2c_hw.c` uses those I2C fields for engine setup, transfer execution, status interpretation, data buffer reads/writes, speed programming, arbitration, and low-power memory handling.
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/hw_ddc.c` and `display/dc/gpio/ddc_regs.h` use DDC setup fields for EDID detect enable/mode handling.
- DIO memory power fields are referenced by display HW sequencing and I2C code to manage I2C/DP block light-sleep behavior.
- AUX field consumers are expected in DisplayPort AUX/DDC/link code; this chunk alone does not show those call sites.

## Risks And Invariants

- Boundary risk: line 37365 starts inside `DP_AUX0_AUX_ARB_CONTROL`; earlier shift definitions and the register comment are outside this chunk. A reader cannot reconstruct the full AUX0 arbitration field set from this chunk alone.
- Boundary risk: line 39705 ends after `DIO_LINKB_CNTL__HPO_HDMI_ENC_SEL__SHIFT`; the remaining `DIO_LINKB_CNTL` fields and masks are in the next chunk.
- The macro names encode instance number. Copying `DP_AUX3_*` masks into a `DP_AUX4` field table, or mixing DCN 3.2.1 shifts with another ASIC's offset header, would silently target the wrong instance or bit layout.
- Some fields have similar or aliased semantics, such as `AUX_SW_USE_AUX_REG_REQ` and `AUX_SW_PENDING_USE_AUX_REG_REQ` sharing the same bit position/mask, and likewise for DMCU AUX requests. Consumers must know whether they are writing a request bit or reading pending state.
- Status/ack/mask naming is repetitive across AUX, GTC sync, I2C done, and DDC read-request interrupt fields. Confusing an interrupt status bit with its ACK or mask bit can lose interrupts or leave them stuck.
- I2C transaction fields are split across four transaction registers, while generic code may use only the transaction0 field names in reusable tables. Field-list generation must preserve the intended aliasing or per-transaction mapping.
- DIO clock, reset, and memory-power fields are global or multi-link in effect. A bad mask can affect several display links, not just one connector.
- `0xFFFFFFFFL` scratch masks and high-bit masks rely on unsigned register helper behavior; signed interpretation in ad hoc code would be risky.

## Unresolved Cross-Chunk References

- The beginning of the `DP_AUX0` address block, including `DP_AUX0_AUX_CONTROL`, `DP_AUX0_AUX_SW_CONTROL`, and the first part of `DP_AUX0_AUX_ARB_CONTROL`, is before this chunk.
- The rest of `DIO_LINKB_CNTL`, plus likely `DIO_LINKC_CNTL` and later link-control blocks, follows this chunk.
- The companion offset definitions for every register in this slice are outside this file and must be checked in `dcn_3_2_1_offset.h`.
- File-level license, include guard, earlier DCCG/clock/register families, later DIO/audio/register families, and final `#endif` are outside the requested range.
- Hardware-level sequencing requirements, reset timing, polling timeouts, write-one-to-clear behavior, and reserved-bit constraints are not represented in this generated mask header and must be resolved from consumer code or hardware documentation.


### chunk_b915c823bc93_0017 lines 39706-42229

# Chunk Research: chunk_b915c823bc93_0017

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_sh_mask.h`
Line range: 39706-42229

## Scope

This chunk is a generated DCN 3.2.1 register shift/mask header slice. It begins inside the `DIO_LINKB_CNTL` field list, covers DCIO display decode, GPIO/DDC/HPD/AUX pad control, UNIPHY reserved macro-control windows, panel power sequencing and backlight PWM registers, and ends inside the `DSCC0_DSCC_PPS_CONFIG20` Display Stream Compression PPS range-table register.

The content is data-only C preprocessor material. It defines no functions, structs, enums, or executable statements. The visible API is 2,086 `#define` constants: 1,043 `__SHIFT` macros and 1,043 `_MASK` macros. The total shift/mask count is balanced in this line range, but the first and last register groups are split across chunk boundaries.

## APIs And Data Defined

- The exported surface is the standard AMD register field convention: `<REGISTER>__<FIELD>__SHIFT` gives the bit position and `<REGISTER>__<FIELD>_MASK` gives the corresponding 32-bit register mask.
- Values are hexadecimal integer constants, mostly with `L` suffixes, intended for token-pasted register helper macros in AMD display code.
- This file is a field-layout companion to the matching DCN 3.2.1 register offset header. Offsets and base addresses are not present in this chunk.

Major visible register groups:

- DIO link and generic DCIO controls: continuation of `DIO_LINKB_CNTL`, complete `DIO_LINKC_CNTL` through `DIO_LINKF_CNTL`, `DC_GENERICA`, `DC_GENERICB`, `DCIO_CLOCK_CNTL`, `DC_REF_CLK_CNTL`, UNIPHY A-E link inversion and channel crossbar source fields, `DCIO_WRCMD_DELAY`, `DC_PINSTRAPS`, and `DCIO_SPARE` at lines 39706-39881.
- DCIO status/control registers: `INTERCEPT_STATE`, pattern generator value/enable, backlight PWM frame-start display select, genlock/swaplock GSL pad control, and `DCIO_SOFT_RESET` bits for UNIPHY A-G, DSYNC A-G, and PWRSEQ0/1 at lines 39882-39963.
- Chip-level GPIO registers: generic GPIO mask/A/en/Y fields, DDC1-DDC5 and DDCVGA mask/A/en/Y fields, genlock and swaplock GPIO fields, HPD mask/A/en/Y fields, drive strength, pull-up, receive enable, TX impedance, TX12 enable, AUX/HPD analog pad controls, and AUX/I2C pad power-good status at lines 39965-40906.
- UNIPHY reserved windows: `DCIO_UNIPHY0_UNIPHY_MACRO_CNTL_RESERVED0` through `RESERVED57`, repeated for UNIPHY1, UNIPHY2, UNIPHY3, and UNIPHY4 at lines 40909-41789. Each reserved register exports a full 32-bit `UNIPHY_MACRO_CNTL_RESERVED` field.
- Panel power sequence and PWM block: `DC_GPIO_PWRSEQ_EN`, `DC_GPIO_PWRSEQ_CTRL`, `DC_GPIO_PWRSEQ_MASK`, `DC_GPIO_PWRSEQ_A_Y`, `PANEL_PWRSEQ_CNTL`, `PANEL_PWRSEQ_STATE`, delay/ref-div registers, `BL_PWM_CNTL`, `BL_PWM_CNTL2`, `BL_PWM_PERIOD_CNTL`, `BL_PWM_GRP1_REG_LOCK`, and `PWRSEQ_SPARE` at lines 41794-41967.
- DSC compressor 0 DSCC block: `DSCC0_DSCC_CONFIG0`, `DSCC0_DSCC_CONFIG1`, `DSCC0_DSCC_STATUS`, `DSCC0_DSCC_INTERRUPT_CONTROL_STATUS`, and `DSCC0_DSCC_PPS_CONFIG0` through the visible part of `DSCC0_DSCC_PPS_CONFIG20` at lines 41970-42229.

## Control Flow

There is no direct runtime control flow in this chunk. The constants influence control flow indirectly through register access helpers that include this header and write or read hardware fields.

Typical consuming flow:

1. DCN 3.2.1 display code binds a register symbol from the offset header to field shift/mask symbols from this header.
2. Register helper macros clear a `_MASK`, shift a value by `__SHIFT`, and write the result through MMIO.
3. Hardware state changes in the DCIO, GPIO/DDC/HPD/AUX, UNIPHY, PWRSEQ/PWM, or DSC DSCC block.
4. Driver control flow may later poll or branch on decoded status bits such as HPD receive state, power sequence done/state fields, PWM update pending, DSCC double-buffer update pending, or DSCC overflow/underflow/end-of-frame interrupt status.

The DSCC interrupt control/status group is especially control-flow relevant: it packs occurrence bits and interrupt-enable bits for four rate buffers, four rate-control buffer models, and end-of-frame-not-reached handling into one register at lines 41988-42040.

## State And Data Effects

- This chunk has no mutable software state. Its constants are compile-time data.
- Runtime writes using these masks can configure display link encoder selection, generic output clocks, UNIPHY lane inversion/crossbar routing, DCIO soft resets, GPIO ownership and output enables, DDC/AUX pad mode and polarity, HPD input conditioning, panel power sequencing, backlight PWM timing, and DSC PPS/rate-control parameters.
- Runtime reads using these masks can observe pinstrap configuration, intercept state for PWRSEQ/DPCS blocks, GPIO input/readback values, HPD receive status, AUX/I2C pad power-good state, panel power sequence state/done, PWM frame-start/update-pending status, DSCC update-pending status, and DSCC error/interrupt occurrence bits.
- Several register groups include fields whose names imply write-side side effects or latched status handling, such as soft reset fields, power sequence target/override bits, PWM register lock/update controls, and DSCC interrupt-control/status bits. This header does not encode read/write/clear semantics; it only provides positions and masks.
- The UNIPHY reserved windows expose full 32-bit fields. Consumers can write arbitrary bit patterns if they use these macros, so correctness depends entirely on external hardware documentation or generated register programming tables.

## Dependencies

- Direct dependency is the C preprocessor: consumers include this header and use the macros during compilation.
- The practical companion is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_offset.h`, which supplies register addresses for the field names defined here.
- AMD display register helpers depend on exact macro spelling and separators: register prefix, double-underscore field separator, `__SHIFT`, and `_MASK`.
- The chunk belongs to the DCN 3.2.1 ASIC register family. Similar generated headers for neighboring DCN versions may have near-identical layouts, but this file is the version-specific ABI for DCN 3.2.1 driver code.
- Hardware meaning depends on AMD DCIO, GPIO, UNIPHY, power-sequencer, PWM, and DSC register specifications, none of which are embedded in this header.

## Risks And Invariants

- Generated-map fidelity is the main invariant. A single incorrect shift or mask can compile cleanly while programming the wrong hardware bits.
- Boundary groups are incomplete in this chunk: `DIO_LINKB_CNTL` starts before line 39706, and `DSCC0_DSCC_PPS_CONFIG20` continues after line 42229. Any local per-register validation must account for those boundaries.
- Repeated DDC, AUX, HPD, and UNIPHY patterns are copy-sensitive. Instance prefix mistakes such as applying a DDC3 mask in a DDC4 table would be hard to catch at compile time.
- Some fields use non-uniform packing. HPD A/Y fields place HPD5 and HPD6 at bits 26 and 28, while HPD mask/enable groups have different spacing; consumers should not infer all instance layouts from one group.
- Several `_MASK_MASK` macro names are intentional because the hardware field itself is named `*_MASK`. String-based tooling must avoid treating this as a duplicate suffix error.
- Full-register masks such as `DCIO_SPARE__DCIO_SPARE_MASK`, `PWRSEQ_SPARE__PWRSEQ_SPARE_MASK`, and all `UNIPHY_MACRO_CNTL_RESERVED_MASK` values are broad `0xFFFFFFFFL` masks. Accidental writes through these fields can affect reserved or implementation-defined hardware state.
- Power sequencing and backlight PWM fields affect panel enable timing and brightness. Incorrect delay, ref-div, lock, or override programming can produce visible display failures or unsafe panel sequencing.
- DSCC PPS fields encode DSC protocol parameters. Incorrect bit widths, range QP fields, chunk size, picture/slice dimensions, or rate-control thresholds can corrupt compressed display streams.

## Unresolved Cross-Chunk References

- Lines before 39706 contain the beginning of `DIO_LINKB_CNTL`, including `ENC_TYPE_SEL__SHIFT` and `HPO_HDMI_ENC_SEL__SHIFT` at lines 39704-39705. This chunk only contains its `HPO_DP_ENC_SEL__SHIFT` and masks.
- Lines after 42229 contain the rest of `DSCC0_DSCC_PPS_CONFIG20`, specifically `RANGE_MAX_QP10_MASK` and `RANGE_BPG_OFFSET10_MASK`, followed by later PPS config registers.
- The address offsets, register base selection, and any generated register tables that pair these masks with offsets are outside this chunk.
- Legal field values, reset defaults, side-effect rules, and read/write/clear behavior are not defined here and must be resolved from hardware documentation or consuming AMD display code.
- The header continues well beyond this chunk, so whole-file conclusions about all DCN 3.2.1 register domains require adjacent chunk reports and the final merged per-file report.


### chunk_48acff6953e0_0018 lines 42230-44689

# Chunk Research: chunk_48acff6953e0_0018

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_sh_mask.h`
Line range: 42230-44689

## Scope

This chunk is a generated AMD DCN 3.2.1 ASIC register shift/mask header slice. It contains C preprocessor constants only, not executable C code. The visible range defines 2,136 `#define` entries: 1,070 `__SHIFT` macros and 1,066 `_MASK` macros. The shift/mask count is intentionally imbalanced in this slice because the requested range starts in the tail of one register group and ends before the final masks for another group.

The range begins inside the `DSCC0_DSCC_PPS_CONFIG20`/`DSCC0_DSCC_PPS_CONFIG21` display stream compression control area, then covers complete repeated DSCC/DSCCIF/DSC_TOP blocks for DSC instances 1-3, HPO top and stream-mapper fields, HPO HDMI stream encoder audio/video-packet blocks, HPO DP stream encoder/APG/DME/VPG blocks, and the beginning of DP symbol encoder 0 sideband-packet controls. The range ends inside `DP_SYM32_ENC0_DP_SYM32_ENC_SDP_GSP_CONTROL14`; the following `DP_SYM32_ENC0_DP_SYM32_ENC_SDP_CONTROL` group starts after this chunk.

## APIs And Data Defined

The exported API is the generated register-field macro contract used by AMD display register helpers:

- `<REGISTER>__<FIELD>__SHIFT` gives a field's least-significant bit position.
- `<REGISTER>__<FIELD>_MASK` gives the field mask, generally as a 32-bit literal with an `L` suffix.

The visible address blocks and macro families are:

- `dce_dc_dsc0_dispdec_dsccif_dispdec`: `DSCCIF0_DSCCIF_CONFIG0` and `DSCCIF0_DSCCIF_CONFIG1` define DSC compressor input-interface underflow recovery/status/interrupt enable, input pixel format, bits per component, double-buffer update pending, and picture width/height fields.
- `dce_dc_dsc0_dispdec_dsc_top_dispdec`: `DSC_TOP0_DSC_TOP_CONTROL` and `DSC_TOP0_DSC_DEBUG_CONTROL` define DSC clock enable, display/DSC clock root gate disables, debug enable, and test clock mux selection.
- `dce_dc_dsc1_dispdec_dscc_dispdec`, `dce_dc_dsc2_dispdec_dscc_dispdec`, and `dce_dc_dsc3_dispdec_dscc_dispdec`: repeated DSCC compressor register fields for instances 1, 2, and 3. These include compressor topology/configuration, rate-control model size, ICH disable, double-buffer status, detailed interrupt status/enable fields, PPS programming fields, memory-power controls, error counters, rate-buffer fullness fields, and rate-control-buffer fullness fields.
- `dce_dc_dsc1/2/3_dispdec_dsccif_dispdec`: repeated DSCCIF input-interface fields matching the DSC0 DSCCIF pattern for input format, bit depth, underflow recovery/status, update pending, and picture dimensions.
- `dce_dc_dsc1/2/3_dispdec_dsc_top_dispdec`: repeated DSC_TOP clock/debug fields. Instance 1 only exposes top control in this range; instances 2 and 3 include the same top control style visible here.
- `dce_dc_hpo_hpo_top_dispdec`: `HPO_TOP_CLOCK_CONTROL` and `HPO_TOP_HW_CONTROL` define HPO DP and HPO HDMI stream/backend/generic clocks, root clock gate disables, source clock gate disables, stream encoder clock enables, and HPO hub memory power-force/disables.
- `dce_dc_hpo_dp_stream_mapper_dispdec`: `DP_STREAM_MAPPER_CONTROL0` through `CONTROL3` expose HPO DP stream-to-link mapping select fields.
- `dce_dc_hpo_hdmi_stream_enc0_afmt_afmt_dispdec`: `AFMT5_*` fields define HDMI audio/AFMT controls: VBI and audio packet controls, audio infoframe words, IEC 60958 channel-status words, audio CRC control/result, ramp controls, status, infoframe control, audio source control, interrupt status, and AFMT memory power state.
- `dce_dc_hpo_hdmi_stream_enc0_dme_dme_dispdec`: `DME5_DME_CONTROL` and `DME5_DME_MEMORY_CONTROL` define HDMI display metadata engine enable/update/readback controls, AV mute controls, metadata line/reference fields, and memory power states.
- `dce_dc_hpo_hdmi_stream_enc0_vpg_vpg_dispdec`: `VPG5_*` fields define generic-packet access/data, generic sideband packet frame-update/immediate-update controls for generic packet slots 0-14, generic status/conflict bits, VPG memory power, ISRC access/data, and MPEG infoframe fields.
- `dce_dc_hpo_dp_stream_enc0_dispdec`: `DP_STREAM_ENC0_*` fields define DP stream encoder clock control, input mux selection, audio enable, clock ramp adjuster FIFO status/control, and spare bits.
- `dce_dc_hpo_dp_stream_enc0_apg_apg_dispdec`: `APG0_*` fields define DP audio packet generator enable/reset/clock controls, packet controls, debug generation, CRC control/result, status, memory power, and spare bits.
- `dce_dc_hpo_dp_stream_enc0_dme_dme_dispdec`: `DME6_*` fields define the DP stream metadata engine equivalent of the HDMI DME5 fields.
- `dce_dc_hpo_dp_stream_enc0_vpg_vpg_dispdec`: `VPG6_*` fields define the DP stream generic packet generator equivalent of VPG5.
- `dce_dc_hpo_dp_sym32_enc0_dispdec`: `DP_SYM32_ENC0_*` fields define symbol encoder 0 control, video FIFO control, video MSA double-buffer controls, pixel format, MSA data words, hblank control, and generic sideband packet controls 0-14.

## Control Flow

There is no direct runtime control flow in this chunk. It is a compile-time namespace of bit positions and masks. The implied runtime flow is in consumer display-driver code:

1. DCN 3.2.1 code includes this shift/mask header with the matching DCN 3.2.1 register offset header.
2. Register list macros or register accessor tables bind offset, mask, and shift identifiers by name.
3. Runtime display code programs memory-mapped hardware registers through read/modify/write helpers, field setters/getters, polling helpers, and interrupt acknowledgement helpers.
4. These constants determine which bits are written, read, masked, shifted, or acknowledged in DSC, HPO HDMI, HPO DP, AFMT, DME, VPG, APG, and DP symbol encoder hardware.

For DSC/DSCC fields, the implied flow is display stream compression setup: configure slice count and rate-control PPS fields, enable/clock DSC blocks, wait for double-buffer update completion, monitor rate-buffer conditions, and collect error metrics. For HPO HDMI/DP fields, the implied flow is stream encoder bring-up: select stream mappings and input muxes, enable clocks, program audio metadata and generic sideband packets, trigger frame or immediate updates, poll pending bits, and manage memory power state. For APG/AFMT/DME/VPG fields, consumers use the constants to configure audio packets, infoframes, metadata packets, CRC/status reporting, and packet-generator update timing.

## State And Data Effects

The macros allocate no storage and change no state by themselves. State effects occur only when external driver code applies these constants to hardware registers.

The hardware state described by this chunk includes:

- DSC compressor configuration: ICH reset policy, number of slices per line, alternate ICH encoding, vertical slice count, rate-control model size, disable-ICH bit, and double-buffer update pending status.
- DSC PPS programming: bit depths, line-buffer depth, block prediction, bits-per-pixel integer/fractional fields, picture/slice dimensions, chunk size, initial transmit/decode delays, scale increment/decrement intervals, BPG offsets, initial/final offsets, flatness QP bounds, RC model size, RC edge factors, quantization increment limits, target offsets, RC buffer thresholds, and range min/max QP/BPG offset pairs.
- DSC status/error reporting: interrupt occurred and interrupt enable fields for rate-buffer overflow/underflow, rate-control model overflow, and end-of-frame-not-reached events; per-channel squared error lower/upper registers; max absolute error registers; rate-buffer and rate-control-buffer max fullness levels.
- DSC and packet memory power controls: force, disable, default low-power state, and readback power-state fields for DSCC, native 4:2:2 DSCC memory, AFMT, DME, VPG, APG, and HPO hub memories.
- HPO clock and stream mapping state: HPO DP/HDMI stream/backend/generic clock enables, root/source gate disables, stream encoder clock enables, and DP stream mapper link selection.
- HDMI AFMT state: audio packet enable/update, VBI packet handling, audio infoframe contents, IEC 60958 fields, CRC generation/continuous mode, ramp controls, audio FIFO validity, infoframe send/line controls, interrupt bits, and selected audio source.
- DME state: metadata engine enable/reset/update/read, AV mute, metadata line number, reference mode, DME version, and generic packet data memory power state.
- VPG state: generic packet access indexes, packet data bytes, frame-update and immediate-update bits/pending bits for slots 0-14, conflict/lock status, ISRC access/data, MPEG infoframe contents, and packet generator memory power state.
- DP stream encoder/APG/symbol encoder state: DP stream encoder clocks, source mux, audio enable, ramp FIFO status, APG audio generator packet/CRC/status fields, symbol encoder enable/reset, video FIFO thresholds, MSA double-buffer pending/update controls, video pixel format, MSA payload words, hblank timing, and sideband GSP transmission controls.

If any mask or shift is wrong, the header can still compile. The failure would surface as incorrect hardware programming: broken DSC PPS programming, missed DSC interrupts, bad compression quality/accounting, stuck double-buffer updates, incorrect HPO clock gating, missing HDMI/DP audio or metadata packets, stale generic packet updates, invalid stream-to-link mapping, or incorrect sideband packet timing.

## Dependencies

This chunk depends on generated header context outside the requested range:

- The include guard, generation metadata, and any header-level grouping macros are outside this slice.
- Register address offsets are not defined here; consumers need the matching `dcn_3_2_1_offset.h` file.
- The range relies on the ASIC register database or generator for field widths, access semantics, reset values, side effects, and repeated-instance consistency.
- Runtime users are in AMD display code that builds register tables and calls register helper macros/functions. This chunk provides only preprocessor constants, not those helpers.
- Similar macro families exist in adjacent DCN generation headers, but consumers must pair these masks/shifts with DCN 3.2.1 offsets and hardware. Cross-generation copy/paste can silently compile with the wrong bit layout.

No functions, structs, enums, inline helpers, storage objects, or linkable symbols are introduced in this range. The only language-level dependency is the C preprocessor.

## Risks And Invariants

- Boundary risk: the first visible lines continue `DSCC0_DSCC_PPS_CONFIG20` from the previous chunk, and the last visible lines stop before all of `DP_SYM32_ENC0_DP_SYM32_ENC_SDP_GSP_CONTROL14` and the following SDP-control registers are complete.
- The main invariant is mask/shift alignment. Each `_MASK` must describe the same field as its paired `__SHIFT`, and consumers rely on this by name without local validation.
- Repeated DSCC1/2/3, DSCCIF0/1/2/3, DSC_TOP0/1/2/3, VPG5/6, and DME5/6 blocks are mechanically similar. A generator drift in one instance could affect only one DSC or HPO stream path while all other paths work.
- Dense interrupt naming raises misuse risk. `*_OCCURRED`, `*_INT_EN`, status, and ack-like fields are adjacent in the same register families; using the wrong mask can miss, mask, or fail to clear an event.
- Double-buffer pending/update bits appear in DSC, DSCCIF, AFMT, VPG, and DP symbol encoder controls. Polling or update ordering bugs in consumers can leave stale packet/video metadata programmed even when the mask definitions are syntactically correct.
- Memory-power fields mix force, disable, default low-power state, and readback state bits. Wrong bit positions can cause display power regressions, blocked clock gating, or unexpected light-sleep behavior.
- Full-width data/status masks such as `0xFFFFFFFFL` and high-bit masks require consumers to preserve intended unsigned width behavior and avoid signed-shift assumptions.
- Generated macro names are the ABI between this header and register-list code. Renaming or deduplicating these constants manually would break consumers even if the numeric values remain unchanged.

## Unresolved Cross-Chunk References

- Lines before 42230 contain the start of `DSCC0_DSCC_PPS_CONFIG20` and earlier DSCC0 PPS/configuration fields. This chunk only sees the tail of DSCC0 range programming plus later DSCC0 status/memory/error/fullness fields.
- Lines after 44689 finish `DP_SYM32_ENC0_DP_SYM32_ENC_SDP_GSP_CONTROL14` and continue into additional DP symbol encoder SDP-control/status definitions.
- The matching register-offset header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_offset.h`, is required to bind these fields to MMIO addresses.
- Runtime users in DSC setup, HPO DP/HDMI stream encoder setup, AFMT/audio, DME metadata, VPG generic-packet, APG audio, interrupt, and power-management code are outside this chunk.
- The source hardware register database that generated these field names and values is not visible here, so reset values, access type, write-one-to-clear behavior, and side effects cannot be proven from this slice alone.


### chunk_c836a279be0d_0019 lines 44690-47086

# Chunk Research: chunk_c836a279be0d_0019

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_sh_mask.h`
Line range: 44690-47086

## Scope

This chunk is a middle slice of the generated DCN 3.2.1 shift/mask register header. It contains C preprocessor constants only: `#define` symbols for bit shifts and masks used to encode or decode register fields. There are no functions, structs, enums, inline helpers, or executable statements.

The range starts inside the `DP_SYM32_ENC0_DP_SYM32_ENC_SDP_GSP_CONTROL14` field list, then covers the tail of `DP_SYM32_ENC0`, complete HPO stream encoder/APG/DME/VPG/SYM32 groups for encoder instances 1 and 2, most HPO stream encoder/APG/DME/VPG setup for instance 3, and ends inside `DP_SYM32_ENC3_DP_SYM32_ENC_SDP_GSP_CONTROL7`. The chunk contains 2,140 visible `#define` lines.

## APIs And Data Defined

- The public API is a set of macro constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Shift macros encode the bit position of a hardware register field, for example `APG1_APG_CONTROL2__APG_ENABLE__SHIFT 0x0` or `DP_SYM32_ENC1_DP_SYM32_ENC_CONTROL__DP_SYM32_ENC_RESET_DONE__SHIFT 0x8`.
- Mask macros encode the field bit mask, for example `VPG7_VPG_GENERIC_PACKET_DATA__VPG_GENERIC_DATA_BYTE3_MASK 0xFF000000L` or `DP_STREAM_ENC1_DP_STREAM_ENC_CLOCK_CONTROL__DP_STREAM_ENC_CLOCK_ON_SYMCLK32_MASK 0x00010000L`.
- The visible groups are instance-numbered. APG instances are `APG1`, `APG2`, and `APG3`; DME instances are `DME7`, `DME8`, and `DME9`; VPG instances are `VPG7`, `VPG8`, and `VPG9`; SYM32 instances are `DP_SYM32_ENC0` through partial `DP_SYM32_ENC3`.

Major register families visible in this chunk:

- `DP_STREAM_ENC1`, `DP_STREAM_ENC2`, and `DP_STREAM_ENC3`: clock enable/status selection, pixel/audio input mux selection, clock-ramp-adjuster FIFO control/status, calibrated FIFO levels, and spare register fields.
- `APG1`, `APG2`, and `APG3`: audio packet generator reset/enable, DP audio stream ID, channel-count override, debug audio generation, packet source selection, audio CRC controls/results, audio/HBR/fifo status, output-active status, memory power fields, and spare fields.
- `DME7`, `DME8`, and `DME9`: metadata engine controls for HUBP requestor ID, engine enable, stream type, double-buffer pending/taken/disable state, missed-transmission status/clear bits, and DME memory power controls.
- `VPG7`, `VPG8`, and `VPG9`: generic packet indexed data access, frame-update and immediate-update bits for generic packets 0-14 plus their pending bits, lock/conflict status, memory power fields, ISRC indexed data access, and MPEG info packet byte fields.
- `DP_SYM32_ENC1` and `DP_SYM32_ENC2`: full symbol encoder control, pixel-to-symbol FIFO, video MSA and pixel-format double buffering, MSA data registers 0-8, hblank control, SDP generic-stream-packet controls 0-14, SDP/audio/metadata controls, MSA/VBID stream controls, panel replay, CRC, memory power, and spare fields.
- `DP_SYM32_ENC0`: the tail of the same SYM32 encoder schema after `SDP_GSP_CONTROL14`.
- `DP_SYM32_ENC3`: the beginning and middle of the same SYM32 encoder schema through part of `SDP_GSP_CONTROL7`.

## Control Flow

This chunk has no runtime control flow. It contributes compile-time constants that are consumed by AMD display register access helpers and register-table macros.

The typical consuming flow is:

1. A DCN 3.2.1 display implementation includes this generated `*_sh_mask.h` header together with the matching offset header.
2. Register helper macros token-paste a register and field name into the corresponding `__SHIFT` and `_MASK` symbols.
3. Read/modify/write helpers use the mask to isolate the field and the shift to place or extract the value.
4. The resulting MMIO operation programs HPO DP stream encoders, audio packet generators, metadata engines, video packet generators, or DP SYM32 encoders.

Although this chunk has no branches, bad constants here can redirect downstream control decisions: polling a reset-done, pending, overflow, CRC-done, or output-active bit with the wrong mask can make driver code wait incorrectly, skip required programming, or report false hardware state.

## State And Data Effects

- The macros themselves are immutable compile-time data and perform no reads or writes.
- Consumers use these constants to mutate hardware state for HPO DP stream output: clocks, muxes, FIFO state, audio packet generation, metadata transmission, generic packet update timing, DP symbol encoding, video stream enablement, audio mute, CRC capture, and memory power policy.
- Many fields represent hardware state rather than configuration, including `*_RESET_DONE`, `*_PENDING`, `*_STATUS`, `*_OUTPUT_ACTIVE`, `*_FIFO_ERROR`, `*_CRC_DONE`, `*_CRC_VALID`, `*_AUDIO_MUTE_STATUS`, and memory power state fields.
- Several fields are clear or trigger bits, such as APG audio CRC done clear, audio FIFO overflow clear, DME metadata taken/missed clear, VPG generic conflict clear, and GSP one-shot send/update bits. Consumers must preserve write-one/trigger semantics defined by hardware.
- The repeated `GSP_CONTROL0` through `GSP_CONTROL14` registers use a stable field layout: continuous video/idle transmission enables, one-shot trigger/position, double buffering, payload size, SOF reference, deadline-missed/pending/double-buffer-pending status, and a 16-bit transmission line number in the upper halfword.

## Dependencies

- This header depends on the matching generated DCN 3.2.1 offset header for register addresses. The shift/mask symbols in this chunk are not useful without the corresponding `mm...` register offsets.
- AMD display code commonly consumes these symbols through field-update helpers and register-list macros rather than spelling every mask directly.
- The register groups correspond to HPO DP stream encoder hardware blocks, APG audio packet generators, DME metadata engines, VPG video packet generators, and DP SYM32 encoders in the DCN 3.2.1 display pipeline.
- The numeric layout is generated from AMD ASIC register definitions. The generator/source database is not present in this chunk, so the header should be treated as an authoritative contract rather than hand-maintained logic.
- Neighboring chunks provide missing field definitions at both boundaries: earlier lines contain the beginning of `DP_SYM32_ENC0_DP_SYM32_ENC_SDP_GSP_CONTROL14`, and later lines contain the rest of `DP_SYM32_ENC3_DP_SYM32_ENC_SDP_GSP_CONTROL7` and following SYM32 encoder 3 registers.

## Risks And Invariants

- Exact numeric fidelity is the main invariant. A one-bit shift or mask error can make a register update touch the wrong hardware field.
- `__SHIFT` and `_MASK` pairs must stay synchronized. For example, a field shifted by `0x10` generally has a corresponding upper-halfword mask such as `0xFFFF0000L`; changing only one side corrupts field packing.
- Instance prefixes must not be mixed. APG1/APG2/APG3, DME7/DME8/DME9, VPG7/VPG8/VPG9, and DP_SYM32_ENC1/2/3 repeat similar layouts, so copy/paste or generator bugs can compile while programming the wrong block.
- Repeated generic packet fields intentionally map packet indexes 0-14 into low bits and pending status into bits 16-30. A validator must not flag the repetition as duplication without considering the indexed hardware pattern.
- The chunk is not independently complete. It starts after the first fields of one register and stops before the last fields of another, so local pair-count or register-completeness checks will produce false positives unless they account for chunk boundaries.
- Some fields are status or clear bits, not ordinary writable configuration bits. Treating `*_CLR`, `*_CLEAR`, `*_PENDING`, or `*_STATUS` fields as plain persistent settings can cause missed events or incorrect polling.
- The `L` suffix and 32-bit hexadecimal mask values are part of the generated C preprocessor API. Formatting changes that alter signedness or width assumptions could affect macro consumers.

## Unresolved Cross-Chunk References

- Lines before 44690 contain the start of `DP_SYM32_ENC0_DP_SYM32_ENC_SDP_GSP_CONTROL14`, so this chunk cannot fully document that register's shift/mask pair set.
- Lines after 47086 contain the remaining masks for `DP_SYM32_ENC3_DP_SYM32_ENC_SDP_GSP_CONTROL7`, then `GSP_CONTROL8` onward and the rest of the SYM32 encoder 3 block.
- The matching offset header is outside this chunk; absolute MMIO register addresses and base indexes cannot be verified here.
- Consumer code that maps these macros into register tables or performs MMIO updates is outside this chunk, so exact call sites and ordering requirements are inferred from naming and standard AMD display register-helper patterns.
- Hardware reset values, access permissions, write-one-to-clear behavior, and side effects are not encoded by the macro names or masks alone and require the ASIC register specification or consuming driver code.


### chunk_bed547c8b30b_0020 lines 47087-49653

# Chunk Research: chunk_bed547c8b30b_0020

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_sh_mask.h`
Line range: 47087-49653

## Scope

This chunk is a generated-style AMD DCN 3.2.1 shift/mask header slice. It contains only C preprocessor register-field constants: `#define` entries for `__SHIFT` values and matching `_MASK` values. It does not define executable C, structs, enums, inline helpers, function-like macros, or storage.

The range starts inside the mask half of `DP_SYM32_ENC3_DP_SYM32_ENC_SDP_GSP_CONTROL7`, then covers the tail of the HPO DP Sym32 encoder instance 3, HPO DP link/DPHY instances 0 and 1, HDA/Azalia controller and endpoint register field layouts, legacy VGA indexed registers, and the beginning of F2 codec input endpoint fields. It ends inside `AZALIA_F2_CODEC_INPUT_PIN_CONTROL_MULTICHANNEL1_ENABLE`.

## APIs and Register Surfaces

The API exported by this chunk is a macro namespace used by AMDGPU/DCN code to compose and decode hardware register fields. The visible naming pattern is:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Major macro groups visible in this line range:

- `DP_SYM32_ENC3_*` fields for GSP sideband packet control registers 8-14, SDP stream/audio/metadata controls, video MSA/VBID/stream/panel replay/CRC controls, memory power, and spare bits. The opening lines also include the final masks for `GSP_CONTROL7` from the preceding chunk.
- `DP_LINK_ENC0_*` and `DP_LINK_ENC1_*` link encoder clock and spare fields, each grouped under separate HPO DP link encoder address blocks.
- `DP_DPHY_SYM320_*` and `DP_DPHY_SYM321_*` DPHY Sym32 fields for control/status, SAT update, per-VC rate counters, per-VC SAT counters/status, training-pattern configuration, PRBS seeds, square pulse/custom TP data, error status, symbol override, CRC config/status/count, and related test/control fields.
- HDA controller fields for CORB/RIRB command rings, immediate command/response interfaces, DMA position buffers, wall clock aliasing, stream descriptor controls, and output stream descriptor data for `AZSTREAM0` through `AZSTREAM7`.
- HDA endpoint/root/input endpoint immediate command data/index fields, separate from the controller stream descriptors.
- Legacy VGA indexed register fields for sequencer (`SEQ00`-`SEQ04`), CRT controller (`CRT00` through selected `CRT22`), graphics controller (`GRA00`-`GRA08`), and attribute controller (`ATTR00`-`ATTR14`).
- `AZALIA_F2_CODEC_*` output converter and pin control fields covering converter format, stream/channel IDs, digital converter flags, stripe/ramp/GTC embedding controls, audio widget capability parameters, supported rates/formats, connection list entries, pin sense, default configuration, channel allocation, audio descriptors, multichannel enables, lipsync, HBR, codec status overrides, LPIB snapshots, coding type, format-changed status, wireless display identification, remote keepalive, and pin capability parameters.
- `AUDIO_DESCRIPTOR0` through `AUDIO_DESCRIPTOR13` descriptor-index fields for sample rates, channel count, bit depth, formats, reserved bytes, maximum bit rate, and descriptor enable state.
- Sink info fields for manufacturer/product IDs, sink description length, two port IDs, and `SINK_DESCRIPTION0` through `SINK_DESCRIPTION17` byte slots.
- Azalia CRC result fields for input CRC0/CRC1 channel 0-7 and output/controller CRC0/CRC1 channel 0-7.
- Initial `AZALIA_F2_CODEC_INPUT_*` converter and input pin-control fields, including converter format, channel/stream ID, digital converter flags, input widget capabilities, supported size/rates, stream formats, input pin sense/default configuration, channel allocation, even-numbered multichannel enables, HBR, and the start of odd-numbered multichannel enables.

Visible address block comments identify these hardware blocks:

- `dce_dc_hpo_dp_link_enc0_dispdec`
- `dce_dc_hpo_dp_dphy_sym320_dispdec`
- `dce_dc_hpo_dp_link_enc1_dispdec`
- `dce_dc_hpo_dp_dphy_sym321_dispdec`
- `dce_dc_hda_azcontroller_azdec`
- `dce_dc_hda_azendpoint_azdec`
- `dce_dc_hda_azinputendpoint_azdec`
- `dce_dc_hda_azroot_azdec`
- `dce_dc_hda_azstream0_azdec` through `dce_dc_hda_azstream7_azdec`
- `vga_vgaseqind`, `vga_vgacrtind`, `vga_vgagrphind`, and `vga_vgaattrind`
- `azendpoint_f2codecind`, `azendpoint_descriptorind`, and `azendpoint_sinkinfoind`
- `azf0controller_azinputcrc0resultind`, `azf0controller_azinputcrc1resultind`, `azf0controller_azcrc0resultind`, and `azf0controller_azcrc1resultind`
- `azinputendpoint_f2codecind`

## Control Flow

There is no runtime control flow in this chunk. The only ordering is textual: comments name a register or address block, followed by its generated field shift constants and mask constants.

The implied consumer flow is external:

1. DCN/AMDGPU code includes this header alongside companion register offset/default headers.
2. A register helper or table initializer selects a register and field by macro name.
3. The field value is shifted with the `__SHIFT` macro and constrained with the `_MASK` macro, or a raw register value is decoded with the same pair.
4. Any runtime behavior, such as acknowledging an interrupt, programming an audio stream descriptor, selecting a VGA indexed register, or enabling HBR/multichannel audio, happens in the downstream register read/modify/write call, not in this header.

The chunk has strong repetition across hardware instances: DPHY instance 0 and 1 share the same field shapes with different macro prefixes, output streams 0-7 repeat the same descriptor layout, CRC channel groups repeat channel 0-7, and audio descriptor/sink description indexed registers repeat byte or descriptor fields.

## State Model

This header describes hardware state layout rather than software-owned state.

- `DP_SYM32_ENC3_*` fields model HPO DisplayPort Sym32 encoder sideband packet transmission state, audio SDP generation, metadata packet behavior, video stream controls, panel replay status/control bits, CRC enable/status/result fields, and memory power settings.
- `DP_LINK_ENC*` and `DP_DPHY_SYM32*` fields model high-performance DP link encoder and DPHY state: active/ready status, scheduling update bits, virtual-channel rate/SAT counters, link training pattern generation, custom symbol/test pattern data, error detection counters/status, symbol override controls, and CRC capture.
- HDA controller and stream descriptor fields model CORB/RIRB ring pointers and controls, immediate command/response transaction state, DMA position buffer base addresses, stream run/reset/interrupt/FIFO/status bits, stream format, buffer length, last valid index, FIFO size, BDL pointers, and link-position aliases.
- VGA groups model legacy indexed register state for sequencer, CRT controller, graphics controller, and attribute controller fields. These macros represent field extraction/programming for legacy display compatibility paths, not modern DCN pipe state.
- F2 codec output endpoint fields model HDMI/DP audio converter state, digital converter flags, pin widget configuration, default ELD/connection-related values, speaker/channel allocation, audio descriptor data, HBR capability/enables, multichannel enable/mute/channel IDs, LPIB snapshot state, coding/format status, wireless-display identification, remote keepalive, and codec pin/widget capability parameters.
- Audio descriptor and sink-info indexed registers model ELD-like sink capability data: supported rates, channel count, bit depth, format code, maximum bit rate, manufacturer/product/port identity, and sink description bytes.
- CRC result groups expose per-channel 32-bit CRC result registers for input and output/controller audio paths.
- The input endpoint tail models an input converter and input pin-control path that mirrors parts of the output endpoint shape but with input-specific enable/sense/multichannel fields.

## Dependencies

Direct dependencies are preprocessor-level and naming-contract based:

- Runtime users need companion DCN 3.2.1 register address headers, typically generated `*_offset.h` files, because this chunk contains field positions and masks but no register addresses.
- The macro naming convention must remain synchronized with AMD register helper macros and generated register tables that refer to symbols by exact names or by token concatenation.
- Field semantics depend on AMD DCN 3.2.1 hardware documentation and the generated register database that produced this header. The shift/mask file alone cannot identify reset values, write-one-to-clear behavior, access type, clock domain, or side effects.
- The HDA/Azalia sections depend conceptually on HD Audio controller and codec register semantics: CORB/RIRB, stream descriptors, converter formats, pin controls, ELD/sink info, and CRC result behavior.
- The HPO DP sections depend conceptually on DisplayPort link encoder/DPHY/sideband packet programming code elsewhere in the AMDGPU display stack.
- The VGA sections depend on legacy indexed VGA access conventions and the surrounding AMD display code that maps these fields to actual indexed I/O or MMIO windows.

## Risks and Edge Cases

- The chunk opens mid-register: `DP_SYM32_ENC3_DP_SYM32_ENC_SDP_GSP_CONTROL7` has only its final mask definitions visible here; its register comment and shift definitions are in the previous chunk.
- The chunk ends mid-register: `AZALIA_F2_CODEC_INPUT_PIN_CONTROL_MULTICHANNEL1_ENABLE` has only its first visible lines in this chunk, and later fields or masks continue after line 49653.
- Long generated macro names are brittle. A one-character typo can break token-concatenating register helpers even if the numeric value looks reasonable.
- Many groups are highly repetitive across instances and channels. Copy/paste or generator alignment errors would be easy to miss in review, especially for `DP_DPHY_SYM320` versus `DP_DPHY_SYM321`, `AZSTREAM0` through `AZSTREAM7`, and audio descriptor/sink description indexes.
- Some masks cover full 32-bit registers, such as CRC channels, LPIB snapshots, stream-format bitmaps, audio descriptor data, and sink-description data. Consumers must know whether these are data payloads, status snapshots, or control words from external documentation.
- Address and pointer fields are split into lower/upper base-address registers for RIRB, DMA position, stream BDL, and related HDA buffers. Downstream code must combine/program them according to the hardware address-width rules.
- Several fields look status-like or side-effectful when written through downstream helpers, including CORB/RIRB reset/error/interrupt fields, stream descriptor status/interrupt bits, immediate command status, DPHY error/CRC status, pin sense, format changed, remote keepalive, and snapshot locks.
- Legacy VGA indexed register fields may have access sequencing requirements outside this header; these macros do not capture index/data port ordering or latch behavior.
- Numeric fields such as sample base divisor/multiple/rate, bits per sample, channel counts, VC rates, SAT counters, stream IDs, and channel IDs are only bit layouts here. Valid value ranges and reserved encodings are not expressed beyond the masks.

## Unresolved Cross-Chunk References

- The preceding chunk is needed for the full `DP_SYM32_ENC3_DP_SYM32_ENC_SDP_GSP_CONTROL7` definition and likely for earlier `GSP_CONTROL*` registers in the same sequence.
- Follow-on chunks are needed for the rest of `AZALIA_F2_CODEC_INPUT_PIN_CONTROL_MULTICHANNEL1_ENABLE`, odd-numbered input multichannel registers, input endpoint LPIB/status fields, and any remaining Azalia input endpoint definitions.
- Register addresses, reset values, access permissions, and generated instance tables are outside this `*_sh_mask.h` chunk and must be resolved from companion generated AMD DCN headers.
- Runtime programming flows for DP sideband packet generation, DPHY link training/CRC/error handling, HDA stream setup, CORB/RIRB command processing, ELD/sink-info publication, and VGA indexed access live in AMDGPU/DCN source files outside this header.
- Whether any status or interrupt fields are read-only, write-one-to-clear, write-one-to-set, sticky, or double-buffered cannot be determined from this shift/mask-only slice.


### chunk_61dc909c46f7_0021 lines 49654-52102

# Chunk Research: chunk_61dc909c46f7_0021

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_sh_mask.h`
Line range: 49654-52102

## Scope

This chunk is a generated AMD DCN 3.2.1 ASIC register shift/mask header slice. It contains only C preprocessor constants for Azalia audio register bit fields: `__SHIFT` macros and corresponding `_MASK` macros. There are no functions, structs, enums, storage definitions, include directives, conditional branches, or executable statements in this range.

The range starts inside `AZALIA_F2_CODEC_INPUT_PIN_CONTROL_MULTICHANNEL1_ENABLE`, after its shift definitions and first mask, then continues through F2 input pin/root/function fields, all F0 stream latency/FIFO blocks for stream0 through stream15, complete F0 output endpoint blocks for endpoint0 through endpoint2, and the beginning of endpoint3. It ends inside `AZF0ENDPOINT3_AZALIA_F0_CODEC_PIN_CONTROL_MULTICHANNEL_ENABLE`, after the first visible mask for `MULTICHANNEL01_ENABLE`.

## APIs And Data Defined

The exported API is a collection of preprocessor names consumed by AMDGPU display/audio register access code. Each register field is represented by one or both of these constants:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset inside a 32-bit hardware register.
- `<REGISTER>__<FIELD>_MASK` gives the field mask as a long integer literal, usually with contiguous bits already positioned.

Major visible macro groups:

- F2 input pin tail: `AZALIA_F2_CODEC_INPUT_PIN_CONTROL_MULTICHANNEL1_ENABLE` tail masks; full `MULTICHANNEL3_ENABLE`, `MULTICHANNEL5_ENABLE`, and `MULTICHANNEL7_ENABLE`; LPIB snapshot, raw LPIB, LPIB timer snapshot, input activity/status, HDMI/DP audio infoframe fields, channel status low/high, and input pin audio widget/pin capability parameter fields.
- F2 root/function block under `addressBlock: azroot_f2codecind`: root vendor/device ID, revision ID, subordinate node count, function power state, subsystem ID byte fields, converter synchronization, codec reset, function subordinate node count, group type, supported size/rates, stream formats, and power states including `CLKSTOP` and `EPSS`.
- F0 stream blocks under `addressBlock: azf0stream0_streamind` through `azf0stream15_streamind`: each stream exposes FIFO sizing, latency counter reset, worst-case latency count, cumulative latency count, and cumulative request count fields.
- F0 output endpoint0, endpoint1, and endpoint2 full blocks: converter capability/control, pin capability/control, audio descriptors, multichannel routing, sink information, hot-plug and unsolicited response controls, configuration default, channel-status overrides, LPIB/status fields, format change, remote keepalive, and audio enabled/disabled/format-changed interrupt fields.
- F0 output endpoint3 partial block: converter capability/control, pin capability/control, audio descriptors 0-13, and the beginning of `CODEC_PIN_CONTROL_MULTICHANNEL_ENABLE`.

## Control Flow

There is no local control flow. The only ordering is generated declaration order:

1. Finish part of an F2 input pin multichannel register from the previous chunk.
2. Emit F2 input pin, root, and function register field constants.
3. Emit the same stream register schema for F0 streams 0-15.
4. Emit repeated endpoint register schemas for endpoint0, endpoint1, and endpoint2.
5. Start endpoint3 and stop mid-register at the chunk boundary.

Runtime behavior is supplied by external driver code that includes this header, selects an indexed Azalia register through companion address/offset macros, reads or writes a 32-bit value, and uses these shifts/masks to pack or unpack fields.

## State And Data Effects

This chunk owns no memory and mutates no software state. Its constants describe hardware register layout state that affects behavior only when used by other code.

Hardware state represented here includes:

- F2 codec input state: multichannel enable/mute/channel ID fields, LPIB snapshot locking and wrap count, input activity, channel layout, unsolicited-response enables, infoframe channel count/allocation/validity, channel status words, and input pin capability bits.
- F2 root/function state: codec identity responses, power-state set/actual fields, clock-stop capability/status fields, subsystem ID byte responses, converter synchronization, reset control, supported audio rate/bit capabilities, supported stream formats, and supported power-state flags.
- F0 stream telemetry/configuration: per-stream FIFO min/max/latency support, latency counter reset, worst-case latency, cumulative latency, and request counters.
- F0 endpoint converter state: widget capabilities, converter format, stream/channel IDs, digital converter flags, supported stream formats and rates, stripe control, ramp rate, GTC embedding control, and GTC counter delta/min/max values.
- F0 endpoint pin/sink state: pin capabilities, unsolicited response configuration, pin sense, output widget enable, speaker/channel allocation, 14 audio descriptors, multichannel pair and odd-channel routing, lipsync, HBR, sink manufacturer/product/port/description fields, hot-plug audio enable, pin default configuration, IEC 60958 channel-status overrides, LPIB snapshots, coding type, format-change reason/response, wireless display identification, remote keepalive, and audio event interrupt flags/masks/types.

## Dependencies

This header slice depends only on the C preprocessor, but it is useful only with the surrounding generated AMD ASIC register headers and driver helpers:

- Sibling DCN 3.2.1 offset/address headers provide the matching register addresses or indexed register IDs for these field names.
- AMDGPU display/audio register helpers combine `_MASK` and `__SHIFT` constants when programming or decoding MMIO and indexed Azalia registers.
- Higher-level DCN audio code decides which stream or endpoint prefix corresponds to a display link, connector, or audio stream.
- The hardware register database or generator that produced this header is the external source of truth for legal field encodings and reset/access semantics.

No local type definitions, include guards, helper macros, or call sites are visible in this chunk.

## Risks And Invariants

- Boundary integrity is important. The chunk begins in the middle of `AZALIA_F2_CODEC_INPUT_PIN_CONTROL_MULTICHANNEL1_ENABLE` and ends in the middle of endpoint3 `CODEC_PIN_CONTROL_MULTICHANNEL_ENABLE`.
- These macros are positional hardware contracts. A wrong shift or mask can silently alter the wrong bit, decode status incorrectly, or preserve/clear reserved bits incorrectly in a read/modify/write sequence.
- Endpoint0, endpoint1, endpoint2, and the visible part of endpoint3 are near-duplicates with only the endpoint number changed. Generation drift or accidental cross-endpoint macro use would compile cleanly but target the wrong field.
- Stream0 through stream15 are also duplicated schemas. Manual edits or ad hoc consumers should avoid assuming stream count or endpoint count from this chunk alone because adjacent chunks may contain other related blocks.
- Several masks use high bits or full-register values, including `0x80000000L`, `0xC0000000L`, `0xF0000000L`, and `0xFFFFFFFFL`. Consumers should use the established unsigned register helper types to avoid width/sign surprises.
- The macros do not define legal enum values, access permissions, reset values, or write-one-clear behavior. Correct use still depends on external hardware documentation and driver conventions.

## Unresolved Cross-Chunk References

- Lines before 49654 contain the beginning of `AZALIA_F2_CODEC_INPUT_PIN_CONTROL_MULTICHANNEL1_ENABLE`, including its comment, shifts, and first mask.
- Lines after 52102 contain the rest of endpoint3 `CODEC_PIN_CONTROL_MULTICHANNEL_ENABLE` masks and subsequent endpoint3 pin/status/control definitions.
- The corresponding DCN 3.2.1 register address and indexed-register offset macros are outside this chunk.
- Driver call sites that consume these macros, plus helper macros that combine shifts and masks, are outside this requested range.
- The generator input or canonical hardware register specification for `dcn_3_2_1_sh_mask.h` is not visible here, so individual bit positions cannot be independently validated from this chunk alone.


### chunk_4329b6bcb594_0022 lines 52103-54473

# Chunk Research: chunk_4329b6bcb594_0022

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_sh_mask.h`
Line range: 52103-54473

## Scope

This chunk is a generated bitfield mask/shift slice for DCN 3.2.1 Azalia/HDA audio endpoint registers. It contains C preprocessor constants only: `#define` entries for field shifts and field masks, plus `//` register-block comments used as generated structure markers.

The visible range starts in the middle of the `AZF0ENDPOINT3` pin-control multichannel-enable block, covers the end of endpoint 3, covers full generated address blocks for `azf0endpoint4_endpointind`, `azf0endpoint5_endpointind`, and `azf0endpoint6_endpointind`, and then covers most of `azf0endpoint7_endpointind` up through `AZF0ENDPOINT7_AZALIA_F0_CODEC_PIN_ASSOCIATION_INFO`. The requested stop line cuts endpoint 7 before its trailing digital-output, LPIB, coding-type, remote-keepalive, and interrupt-status blocks.

The chunk has 2,049 `#define` lines and 314 comment lines in the requested 2,371-line range. Macro count by visible endpoint prefix is:

- `AZF0ENDPOINT3`: 215 defines, because the endpoint block began before this chunk.
- `AZF0ENDPOINT4`: 470 defines.
- `AZF0ENDPOINT5`: 470 defines.
- `AZF0ENDPOINT6`: 470 defines.
- `AZF0ENDPOINT7`: 424 defines, because the endpoint block continues after this chunk.

## APIs And Data Defined

The API surface is compile-time constants named:

- `AZF0ENDPOINT<n>_<REGISTER>__<FIELD>__SHIFT`
- `AZF0ENDPOINT<n>_<REGISTER>__<FIELD>_MASK`

These constants are intended to be paired with matching register offset macros from the DCN 3.2.1 offset header and with AMD display register access/update helpers that use field masks and shifts to pack or extract hardware register fields.

For complete endpoint blocks visible here, the generated register families are highly regular:

- Converter capability and control fields:
  - `CODEC_CONVERTER_PARAMETER_AUDIO_WIDGET_CAPABILITIES` exposes widget metadata such as channel count, power/control/presence-detect capabilities, widget type, delay, connection-list support, and CP capability.
  - `CODEC_CONVERTER_CONTROL_CONVERTER_FORMAT` defines stream format fields for channel count, bits per sample, sample base rate, multiplier, divisor, and type.
  - `CODEC_CONVERTER_CONTROL_CHANNEL_STREAM_ID` defines channel and stream identifiers.
  - `CODEC_CONVERTER_CONTROL_DIGITAL_CONVERTER` defines digital-converter state, validity, validity config, emphasis, copyright, non-audio, professional, level, and category code bits.
  - `CODEC_CONVERTER_PARAMETER_STREAM_FORMATS`, `SUPPORTED_SIZE_RATES`, `STRIPE_CONTROL`, `RAMP_RATE`, `GTC_EMBEDDING`, and `GTC_COUNTER_DELTA*` expose supported formats, sample sizes/rates, HDMI/DP audio striping, ramping, global-time-counter embedding, and timing-delta fields.
- Pin capability and control fields:
  - `CODEC_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES` and `CODEC_PIN_PARAMETER_CAPABILITIES` describe pin widget metadata and digital/HDMI/DP/EAPD/impedance/presence-detect behavior.
  - `CODEC_PIN_CONTROL_UNSOLICITED_RESPONSE`, `RESPONSE_PIN_SENSE`, `WIDGET_CONTROL`, and `CHANNEL_SPEAKER` expose unsolicited-response enable/tag, pin sense/presence/ELD-valid state, widget output enable, and per-speaker allocation bits.
  - `CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR0` through `AUDIO_DESCRIPTOR13` define EDID-like audio descriptor fields such as max channels, supported frequencies, descriptor byte payloads, sample sizes, and maximum bit rate.
  - `CODEC_PIN_CONTROL_MULTICHANNEL_ENABLE` and `MULTICHANNEL_ENABLE2` define per-pair and odd-channel enable/mute/channel-id fields for channels 0-7.
  - `CODEC_PIN_CONTROL_MULTICHANNEL_MODE` exposes the mode selector for multichannel routing.
  - `CODEC_PIN_CONTROL_RESPONSE_LIPSYNC`, `RESPONSE_HBR`, `SINK_INFO0` through `SINK_INFO8`, `HOT_PLUG_CONTROL`, `UNSOLICITED_RESPONSE_FORCE`, and `RESPONSE_CONFIGURATION_DEFAULT` define lip-sync values, high-bit-rate audio capability/enable, sink manufacturer/product/description/port-id fields, hot-plug/audio-enabled state, forced unsolicited response payloads, and default HDA pin configuration fields.
- IEC 60958 channel-status override fields:
  - `PIN_CONTROL_CODEC_CS_OVERRIDE_0` through `_8` define source mode/number, clock accuracy, word length, sampling frequency, original sampling frequency, sampling frequency coefficient, MPEG surround, CGMS-A, validity, and channel-number fields.
- Runtime/status fields:
  - `CODEC_PIN_ASSOCIATION_INFO` carries a full-width association-info value.
  - For endpoint 3 and complete endpoints 4-6, the chunk also includes `DIGITAL_OUTPUT_STATUS`, `LPIB_SNAPSHOT_CONTROL`, `LPIB`, `LPIB_TIMER_SNAPSHOT`, `CODING_TYPE`, `FORMAT_CHANGED`, `WIRELESS_DISPLAY_IDENTIFICATION`, `REMOTE_KEEPALIVE`, `AUDIO_ENABLE_STATUS`, and audio enabled/disabled/format-changed interrupt status fields.

Notable field layouts repeated across endpoints include:

- Single-bit booleans generally have masks like `0x00000001L`, `0x00000002L`, or other one-bit positions.
- Packed 4-bit channel identifiers use nibble masks such as `0x000000F0L`, `0x0000F000L`, `0x00F00000L`, and `0xF0000000L`.
- Sink description bytes are packed four per register in `SINK_INFO4` through `SINK_INFO7`, with `SINK_INFO8` carrying bytes 16 and 17.
- Full-register payload fields use `0xFFFFFFFFL`, for example port IDs, LPIB values, timer snapshots, GTC deltas, wireless-display identification, remote keepalive payloads, and association info.

## Control Flow

There is no executable control flow in this chunk. The header contributes constants that later code uses during compile-time macro expansion and runtime MMIO field programming.

The typical consuming flow is:

1. DCN 3.2.1 display/audio code includes the matching offset and mask headers.
2. Register-table macros paste a symbolic register and field name into the generated macro names.
3. Read/modify/write helpers use the `*_MASK` and `*__SHIFT` values to isolate, clear, pack, or decode fields in a 32-bit register value.
4. Those packed values are written through MMIO to configure HDA/Azalia converter and pin widgets for display audio endpoints.

The chunk therefore affects runtime behavior indirectly. Incorrect shifts or masks can cause later audio programming to set or read the wrong bits even when the register offset itself is correct.

## State And Data Effects

The chunk itself has no mutable state, no functions, and no direct hardware side effects. Its constants describe bit layout for hardware state managed elsewhere.

Hardware state represented by these definitions includes:

- Display-audio converter format, stream/channel assignment, digital converter metadata, supported stream formats, sample sizes, sample rates, and timing/GTC fields.
- Pin widget capabilities, unsolicited-response behavior, pin sense, ELD/presence status, channel/speaker allocation, audio descriptors, HBR support, lip-sync data, sink identity/description, and hot-plug/audio-enabled state.
- Multichannel enable, mute, channel-id, and mode state for channels 0-7.
- IEC 60958 channel-status override state, including sampling frequency, word length, channel numbers, CGMS-A, MPEG surround, and related override-enable bits.
- Runtime progress/status fields such as LPIB snapshot, LPIB timer snapshot, coding type, format-change state, remote keepalive, wireless-display identification, audio enable status, and endpoint audio interrupts.

Because the constants are generated preprocessor API, their "state" is the source-level contract between the ASIC register database and display/audio code. Numeric stability and exact macro spelling are the primary invariants.

## Dependencies

- This header depends conceptually on the matching DCN 3.2.1 offset header for register addresses. This file only defines field positions and masks, not register offsets.
- Consumers depend on AMD display register access helpers and token-pasting macros that combine register names with `__FIELD__SHIFT` and `FIELD_MASK` definitions.
- The surrounding generated header supplies other endpoint blocks and the include guard; this range is not a complete standalone C header.
- Adjacent generated ASIC versions and nearby endpoint instances are useful comparison points, but this DCN 3.2.1 file is the contract for this ASIC's field layout.
- The field semantics correspond to HDA/Azalia and HDMI/DP display audio concepts such as converter widgets, pin widgets, ELD/sink info, IEC 60958 channel status, HBR, and LPIB.

## Risks And Invariants

- The main invariant is exact generated bit layout. A single wrong mask or shift can silently corrupt unrelated fields in the same 32-bit register.
- Mask and shift pairs must agree. For example a field shifted by `0x4` should use a mask covering the intended bits at that position, not the unshifted low bits.
- Endpoint blocks are intentionally repetitive. Endpoint 4, 5, and 6 are complete and have the same generated shape and define count in this chunk; endpoint 3 and 7 are partial because of chunk boundaries. A local diff that treats those partial counts as semantic differences would be misleading.
- Token-pasting consumers require exact names, including endpoint number, register component order, double-underscore field separator, and `__SHIFT`/`_MASK` suffixes.
- The `L` suffix on masks is part of the generated style used throughout the header. Changing literal type/format could affect warning behavior or macro comparisons in consumers.
- Full-width masks such as `0xFFFFFFFFL` must be handled carefully on platforms where plain `long` width differs; existing generated code consistently uses this style, so local changes should not "fix" it in isolation.
- Many fields are single bits next to multi-bit fields in the same register, such as digital converter state and hot-plug control. Read/modify/write helpers must preserve unrelated bits when updating one field.
- Status and interrupt fields are represented the same way as control fields. Consumers need external knowledge of read-only, write-one-to-clear, sticky, or latched behavior; it is not encoded in these macros.
- The chunk is generated data. Manual edits risk diverging from the ASIC register source database and from sibling offset/mask headers.

## Unresolved Cross-Chunk References

- Lines before 52103 contain the start of the `AZF0ENDPOINT3_AZALIA_F0_CODEC_PIN_CONTROL_MULTICHANNEL_ENABLE` block and earlier endpoint 3 converter/pin/audio-descriptor fields. This chunk begins at the `MULTICHANNEL45_MUTE` field, so endpoint 3 cannot be validated as complete from this range alone.
- Lines after 54473 contain the rest of endpoint 7 after `CODEC_PIN_ASSOCIATION_INFO`, including blocks visible for endpoints 3-6 such as `DIGITAL_OUTPUT_STATUS`, LPIB snapshot/value/timer, coding type, format changed, wireless display identification, remote keepalive, audio enable status, and audio interrupt status.
- The matching register offset macros for these fields are outside this chunk, so this report cannot confirm absolute MMIO addresses or endpoint instance offset strides.
- The generated source database or script that produced this header is not visible here; field meanings, access permissions, reset values, and write semantics must be confirmed against external register documentation or neighboring generated artifacts.
- Runtime users of these exact endpoint macros are outside this chunk. Cross-referencing display audio setup code is needed to identify which endpoint instances and fields are actively programmed on DCN 3.2.1 hardware.


### chunk_d323ba39364f_0023 lines 54474-56598

# Chunk Research: chunk_d323ba39364f_0023

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_sh_mask.h`
Line range: 54474-56598

## Scope

This chunk is the final slice of the generated DCN 3.2.1 shift/mask header. It contains C preprocessor bitfield definitions for Azalia/HDA codec endpoint registers and ends with the file's closing `#endif` at line 56598.

The range is data-only header content. It has no structs, enums, functions, inline helpers, or executable statements. It begins inside the `AZF0ENDPOINT7` output endpoint register group, then defines complete repeated `azf0inputendpointN_inputendpointind` address blocks for input endpoints 0 through 7.

## APIs And Data Defined

- The public API surface is a set of `#define` constants named as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- This range contains 1,902 `#define` directives: 951 shift constants and 951 mask constants.
- All visible constants are bitfield metadata, not register offsets. Register addresses come from the companion `dcn_3_2_1_offset.h` header.
- The line range closes the full include guard for `dcn_3_2_1_sh_mask.h`; there is no following source content after line 56598.

The opening partial output-endpoint tail covers `AZF0ENDPOINT7_AZALIA_F0_*` fields for:

- codec pin digital output activity, LPIB snapshot/position/timer values, coding type, format-change state and acknowledgement, wireless display identification, remote keepalive capability/enable, audio enable status, and audio enabled/disabled/format-changed interrupt status.

Each input endpoint block from `AZF0INPUTENDPOINT0` through `AZF0INPUTENDPOINT7` repeats the same register-field shape:

- Input converter audio widget capabilities: channel capability, amplifier presence/override, format override, stripe, processing widget, unsolicited response support, connection list, digital/power/LR-swap flags, delay, and widget type.
- Input converter format and stream controls: number of channels, bits per sample, sample base divisor/multiple/rate, stream type, channel ID, stream ID, digital converter flags (`DIGEN`, validity/config/preemphasis/copy/non-audio/professional/level/category code), and keepalive.
- Input converter stream-format and supported-size/rate capability bitmaps.
- Input pin audio widget and pin capabilities: jack/impedance detection, headphone/output/input capabilities, balanced I/O, HDMI/DP flags, VREF control, and EAPD capability.
- Input pin controls and responses: unsolicited response tag/enable, input pin sense impedance and presence detect, input widget enable, HBR capability/enable, channel allocation, hot-plug clock-gating/audio-enabled state, forced unsolicited response payload, default configuration fields, LPIB snapshot/position/timer, input activity/channel layout status, and audio infoframe fields.
- Two multichannel control registers per endpoint split channels 0-3 and 4-7. Each channel has enable, mute, and 4-bit channel-ID fields.

## Control Flow

There is no runtime control flow in this chunk. The macros are consumed by AMD display code through token-pasting register helper macros.

The typical consuming flow is:

1. DCN 3.2.1 code includes `dcn_3_2_1_offset.h` and this matching `dcn_3_2_1_sh_mask.h`.
2. Register-list or field-list macros paste a register name and field suffix into `reg...` offset constants plus `...__SHIFT`/`..._MASK` constants.
3. Helper macros build absolute MMIO addresses from the offset header and use the shift/mask constants to read, write, or update fields.

For this specific chunk, visible consumers include DCN 3.2.1 resource setup in `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn321/dcn321_resource.c`, which includes both DCN 3.2.1 generated headers and defines register helper macros such as `SR`, `SRI`, and field-selection forms. Audio endpoint register construction also follows shared DCE/DCN audio patterns such as `SRI(AZALIA_F0_CODEC_ENDPOINT_INDEX, AZF0ENDPOINT, id)` and `SRI(AZALIA_F0_CODEC_ENDPOINT_DATA, AZF0ENDPOINT, id)` in nearby resource/audio headers.

## State And Data Effects

- The chunk itself has no mutable program state and performs no hardware access.
- Its constants affect hardware state indirectly when consumers program Azalia/HDA codec endpoint registers.
- The visible fields describe state for HDMI/DP audio input endpoint capabilities, stream format negotiation, audio pin presence and hot-plug status, unsolicited responses, high bit rate audio, LPIB stream position snapshots, audio infoframe status, channel layout/allocation, and multichannel enable/mute/channel mapping.
- Mask/shift pairs must be interpreted together. For example, a field's mask identifies the occupied bits in the 32-bit register and the shift gives the least-significant bit position used by register update helpers.
- Endpoint instance numbers are part of the ABI-like macro names. `AZF0INPUTENDPOINT3_...` and `AZF0INPUTENDPOINT4_...` have the same field layout but target different generated register symbols.

## Dependencies

- The companion offset dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_offset.h`, which supplies `reg...` addresses and `reg..._BASE_IDX` selectors for the same DCN 3.2.1 hardware map.
- DCN 3.2.1 display resource code includes this header from `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn321/dcn321_resource.c`.
- Register access depends on AMD display helper macros from `reg_helper.h` and resource-specific token-pasting macros that combine offset, base index, field shift, and field mask constants.
- Audio endpoint programming depends on common DCE/DCN audio abstractions under `sources/linux/drivers/gpu/drm/amd/display/dc/dce/`, especially register-list shapes for Azalia codec endpoint index/data registers.
- Hardware semantics are tied to the generated DCN 3.2.1 ASIC register database. This header records field positions but not reset values, access permissions, side effects, or verb-level codec protocol behavior.

## Risks And Invariants

- Numeric fidelity is the core invariant. Changing a shift or mask can make a field update modify the wrong bits while still compiling cleanly.
- Every visible field has a paired shift and mask in this chunk. Validators should preserve one-to-one pairing by exact `<REGISTER>__<FIELD>` stem.
- The chunk starts mid-address-block. The preceding chunk owns earlier `AZF0ENDPOINT7` output endpoint fields, including the register comments and field families before `DIGITAL_OUTPUT_STATUS`.
- The eight input endpoint blocks are intentionally repetitive. Copy/paste or generation errors that mix endpoint instance numbers would compile but route field metadata to the wrong endpoint register names.
- Multichannel masks use packed 8-bit lanes with enable/mute/channel-ID subfields; incorrect channel-ID masks can corrupt adjacent mute/enable bits or neighboring channel IDs.
- Some masks use high bits such as `PRESENCE_DETECT_MASK 0x80000000L`, `INFOFRAME_VALID_MASK 0x80000000L`, and hot-plug `AUDIO_ENABLED_MASK 0x80000000L`. Signedness-sensitive consumers must keep these as unsigned bit masks in practice even though the generated suffix is `L`.
- Full-width masks such as `LPIB_MASK 0xFFFFFFFFL`, `LPIB_TIMER_SNAPSHOT_MASK 0xFFFFFFFFL`, and stream format bitmaps should not be treated as narrow fields.
- Manual edits are high risk because the file is generated. Regeneration from the authoritative ASIC source is safer than hand-adjusting individual masks unless the hardware erratum is explicit.

## Unresolved Cross-Chunk References

- Lines before 54474 contain the include guard, earlier DCN 3.2.1 shift/mask definitions, and the start of the `AZF0ENDPOINT7` output endpoint block. This chunk only sees its tail.
- Register offsets, base-index selectors, and absolute address construction are outside this file in `dcn_3_2_1_offset.h` and in the DCN resource helper context.
- Runtime code that decides when to program audio endpoint fields is outside this generated header, primarily in DCN resource/audio/display stream code and the broader HDA/Azalia handling paths.
- Field reset values, read/write permissions, write-one-to-clear behavior, and any side effects are not represented by this chunk.
- The hardware generator/source database that explains why these endpoint blocks are repeated, why each field occupies its numeric position, and whether any field is reserved on a specific SKU is not visible here.

