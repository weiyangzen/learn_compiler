# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_offset.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_b5e2f3d731ea_0001: lines 1-2695
- chunk_c14e52dbf91b_0002: lines 2696-5219
- chunk_0516319d09c4_0003: lines 5220-7848
- chunk_81c729f793ed_0004: lines 7849-10426
- chunk_bcb06c36b551_0005: lines 10427-13008
- chunk_81db8149b989_0006: lines 13009-13271

## Synthesized Findings

### chunk_b5e2f3d731ea_0001 lines 1-2695

# Chunk Research: chunk_b5e2f3d731ea_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_offset.h`
Line range: 1-2695

## Scope

This chunk is the opening 2,695 lines of the AMD DCN 3.0.1 register offset header. It starts with the AMD MIT-style license and the `_dcn_3_0_1_OFFSET_HEADER` include guard, then defines a generated macro map from DCN register names to numeric register offsets plus companion `_BASE_IDX` macros.

The range is entirely preprocessor data. It contains no C functions, structs, variables, executable statements, or inline helpers. There are 1,188 visible register offset macros of the form `mm<REGISTER>` and 1,188 companion `mm<REGISTER>_BASE_IDX` macros; the remaining `#define` in the range is the include guard symbol.

The visible register blocks cover early DCN display, audio, memory hub, hubbub, VM, HUBP, cursor, and perfmon regions. The requested range ends in the middle of the `dce_dc_dcbubp2_dispdec_hubp_dispdec` address block, after `mmHUBP2_DCSURF_SEC_VIEWPORT_DIMENSION_C_BASE_IDX`.

## APIs And Data Defined

The API surface is a macro namespace consumed by AMDGPU display and DMUB code:

- Include guard: `_dcn_3_0_1_OFFSET_HEADER`.
- Register offset macros: `#define mmNAME 0xNNNN`, where the value is the register's generated offset within the appropriate MMIO/address space.
- Base index macros: `#define mmNAME_BASE_IDX N`, where `N` selects the register base segment used by AMD register-access helpers.
- Address-block comments that group the macros by hardware block and sometimes annotate a block base address, such as `dce_dc_dccg_dccg_dispdec` or `dce_dc_dcbubp0_dispdec_hubpreq_dispdec`.

Major register groups visible in this chunk include:

- VGA and legacy indexed VGA-style registers, including `VGA_MEM_*`, `CRTC8_*`, `SEQ8_*`, `DAC_*`, `VGA_RENDER_CONTROL`, `D1VGA_CONTROL` through `D6VGA_CONTROL`, and VGA source/cache/status controls.
- HDA/Azalia controller, stream, endpoint, input endpoint, root, CRC, DTO, DMA, and codec parameter registers.
- DCCG display clock generator registers for pixel clock resync, DTOs, refclk/dispclk/symclk controls, soft reset, audio DTOs, vsync latches, and clock gating.
- DC perfmon blocks `DC_PERFMON0` through `DC_PERFMON7` as they appear for DCCG, DMU, MMHUBBUB, HDA, DCHUBBUB, and HUBP instances.
- DMU, DMCU, IHC, RBBMIF, and DMCUB registers for power domains, firmware/RAM access, mailbox/outbox, scratch, interrupts, timers, fault addresses, and memory power.
- MCIF writeback and MMHUBBUB registers for writeback buffers, arbitration, warmup, VGA source split, memory power, soft reset, and VMID control.
- DCHUBBUB registers for SDPIF, return path, arbitration, watermarks, global timer, VM contexts, page-table base/start/end addresses, fault status, and host VM control.
- HUBP/HUBPREQ/HUBPRET/CURSOR instance 0 and instance 1 register sets, plus the beginning of instance 2 `HUBP2_DCSURF_*` viewport/surface configuration macros.

The macros are raw constants, not typed APIs. Callers combine them with generated shift/mask headers and SOC15-style register helpers to read or write actual hardware registers.

## Control Flow

There is no runtime control flow in this range. The only compile-time control flow is the include guard:

- If `_dcn_3_0_1_OFFSET_HEADER` is not already defined, this chunk defines it and exposes the offset macros.
- The closing `#endif` is outside the requested range because the full header continues to line 13,271.

Runtime behavior emerges only in consumers that pass these macros to register-access helpers. Typical control flow is: ASIC-specific code includes this offset header, includes the matching shift/mask header, selects a register macro for the current hardware generation, and then invokes read/write/update macros that use both the offset and `_BASE_IDX` values to address MMIO registers.

## State And Data Effects

This chunk does not allocate storage or mutate state. Its state model is compile-time register metadata:

- Each `mm...` macro gives the numeric address offset used for hardware access.
- Each `_BASE_IDX` macro selects one of the generated register base arrays or base-address classes used by AMDGPU/DC register access code.
- Several macros intentionally share the same numeric offset when hardware aliases multiple names onto one indexed or multifunction register, such as the legacy VGA and HDA immediate-command names.
- Repeated block families encode instance state by suffix, for example stream indexes `AZF0STREAM0` through `AZF0STREAM15`, VM contexts `DCN_VM_CONTEXT0` through `DCN_VM_CONTEXT15`, and HUBP/HUBPREQ/HUBPRET instance prefixes `HUBP0`, `HUBP1`, and the start of `HUBP2`.

Although the header itself is inert, incorrect values can directly alter driver state at runtime by causing reads or writes to hit the wrong display register. A wrong offset or base index can affect clocks, interrupts, VM page tables, DMCUB communication, framebuffer addresses, cursor configuration, watermarks, power gating, or perf counters.

## Dependencies

Direct dependencies in this chunk are minimal:

- The C preprocessor and integer constant expressions.
- No local include statements appear in the requested range.
- No C type names, function declarations, or external symbols are referenced.

Practical dependencies are outside the chunk:

- The matching `dcn_3_0_1_sh_mask.h` header supplies field masks and shifts for many of the same register names.
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn301.c` includes this header for DCN 3.0.1 DMUB register programming.
- AMD register-access helpers such as SOC15/DC read-write macros depend on the offset and `_BASE_IDX` convention, even though those helpers are not defined here.
- Neighboring generated offset headers for other DCN revisions, such as `dcn_3_0_0_offset.h`, `dcn_3_0_2_offset.h`, and `dcn_3_0_3_offset.h`, provide similar names with generation-specific offsets and availability.

## Risks And Invariants

The main invariant is that every offset/base-index pair must match the DCN 3.0.1 hardware register map. This file is generated-style register metadata; manual edits are high risk unless they come from the same hardware-register source used to generate the sibling mask/shift header.

The `_BASE_IDX` values are as important as the offsets. A correct-looking `mm...` numeric value paired with the wrong base index can address the wrong MMIO aperture in callers that use base-indexed access helpers.

Alias definitions are expected and must not be deduplicated mechanically. Some registers share one offset because the hardware exposes indexed data, read/write aliases, or different semantic names for overlapping locations.

The repeated instance blocks must preserve naming and stride relationships. HUBP/HUBPREQ/HUBPRET instance 0 and instance 1 are visible, and instance 2 begins at the chunk boundary. Consumers commonly rely on instance-specific macro names rather than computing all offsets dynamically.

There is no type checking or bounds checking. A consumer can compile while using a DCN 3.0.1 macro on the wrong ASIC generation, with the wrong shift/mask header, or in the wrong block context.

The requested chunk is not a standalone header: the include guard does not close here, and the final address block is incomplete. Automated parsers should treat line 2695 as a chunk boundary, not as a semantic end of the `HUBP2` block.

## Unresolved Cross-Chunk References

- The remainder of `dce_dc_dcbubp2_dispdec_hubp_dispdec` starts at line 2696 with additional `HUBP2` request-size, control, clock, VMPG, and debug registers.
- Later chunks define the rest of HUBP/HUBPREQ/HUBPRET/CURSOR instances and many additional DCN blocks not visible here.
- The closing `#endif` for `_dcn_3_0_1_OFFSET_HEADER` is far after this chunk.
- Field-level semantics are not present in this offset header; they are resolved through `dcn_3_0_1_sh_mask.h` and hardware documentation.
- Actual read/write ordering, locking, polling, interrupt handling, and DMCUB mailbox protocols are implemented in consumer source files, not in this macro-only range.
- The generator or authoritative register database used to produce these constants is not visible in this chunk, so the source of truth for validating offsets remains external.


### chunk_c14e52dbf91b_0002 lines 2696-5219

# Chunk Research: chunk_c14e52dbf91b_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_offset.h`
Line range: 2696-5219

## Scope

This chunk is a generated-style C preprocessor register-offset surface for AMD DCN 3.0.1 display hardware. It contains only `#define` constants and address-block comments; there are no functions, structs, enums, includes, branches, or runtime statements in this line range. The API exposed by the chunk is the macro namespace consumed by DRM/AMD display code that programs memory-mapped display registers.

Every register macro has a paired `_BASE_IDX` macro. In this chunk all visible `_BASE_IDX` values are `2`, indicating consumers must combine the symbolic register offset with register-access helpers that understand base index `2` for these DCN blocks.

## Exported Macro Areas

The beginning of the chunk continues the HUBP2 block from the previous chunk with `mmHUBP2_DCHUBP_REQ_SIZE_CONFIG` through measurement-window controls at lines 2696-2713. The chunk then defines the full visible HUBPREQ2, HUBPRET2, CURSOR0_2, and DC_PERFMON8 groups:

- `mmHUBPREQ2_*` at lines 2716-2879 maps surface pitch, VMID, primary/secondary surface and meta addresses, flip controls, surface-in-use tracking, TTU/QoS, VM aperture/TLB, blanking, prefetch, vblank, flip, nominal timing, per-line delivery, cursor settings, pixel-frequency conversion, and memory power registers for HUBP instance 2.
- `mmHUBPRET2_*` at lines 2882-2903 maps HUBP return/read-line control, interrupt, value, and status registers.
- `mmCURSOR0_2_*` at lines 2906-2941 maps cursor control, address, size, position, hotspot, stereo, destination offset, memory power, and DMDATA registers.
- `mmDC_PERFMON8_*` at lines 2944-2964 maps performance-counter control/state/value registers attached to the HUBP2 perfmon block.

The next visible HUBP instance is instance 3:

- `mmHUBP3_*` at lines 2966-3007 maps surface config/address/tiling, primary and secondary viewport geometry, request sizing, HUBP control/clock/VMPG/debug, and measurement-window controls.
- `mmHUBPREQ3_*` at lines 3010-3173 mirrors the HUBPREQ2 surface, VM, flip, prefetch, timing, TTU, DMDATA VM, and memory-power macro set for instance 3.
- `mmHUBPRET3_*`, `mmCURSOR0_3_*`, and `mmDC_PERFMON9_*` at lines 3176-3257 mirror the HUBPRET, cursor, and perfmon macro families for instance 3.

The remainder of the chunk starts DPP register instances. DPP0 is complete in this chunk:

- `mmDPP_TOP0_*` at lines 3260-3274 covers top-level DPP control, soft reset, CRC values/control, and host-read control.
- `mmCNVC_CFG0_*` at lines 3276-3340 covers pixel format, format control, floating-point conversion bias/scale, color keyer, alpha LUT, pre-dealpha, pre-CSC matrix banks, coefficient format, pre-degamma, and pre-realpha.
- `mmCNVC_CUR0_*` at lines 3342-3352 covers cursor color/control conversion registers.
- `mmDSCL0_*` at lines 3354-3424 covers scaler coefficient RAM access, filter setup, DSCL control/autocal/update, overscan, OTG blanking, recout/MPC sizing, line-buffer format/memory/status, DSCL memory power, and output-buffer control.
- `mmCM0_*` at lines 3426-3928 is a large color-management register map covering post-CSC, gamut remap, gamma correction LUTs and RAM A/B regions, blend gamma LUTs and RAM A/B regions, HDR multiplier, memory power/status, dealpha, coefficient format, shaper LUTs and RAM A/B regions, 3D LUT mode/index/data/read-write/output normalization/offsets, and test debug registers.
- `mmDC_PERFMON10_*` at lines 3930-3949 maps DPP0 perfmon counters.

DPP1 is also complete in this chunk:

- `mmDPP_TOP1_*`, `mmCNVC_CFG1_*`, `mmCNVC_CUR1_*`, and `mmDSCL1_*` at lines 3952-4116 repeat the DPP top, converter config, converter cursor, and scaler pattern for DPP instance 1.
- `mmCM1_*` at lines 4118-4619 repeats the large color-management map for DPP instance 1, including post-CSC, gamut, gamma, blend gamma, shaper, 3D LUT, memory-power, and debug registers.
- `mmDC_PERFMON11_*` at lines 4622-4641 maps DPP1 perfmon counters.

DPP2 begins in this chunk but is not complete here:

- `mmDPP_TOP2_*`, `mmCNVC_CFG2_*`, `mmCNVC_CUR2_*`, and `mmDSCL2_*` at lines 4644-4808 repeat the top, converter, cursor, and scaler macro sets for DPP instance 2.
- `mmCM2_*` begins at lines 4810-5219 and reaches only through `mmCM2_CM_SHAPER_RAMA_REGION_12_13_BASE_IDX`. The rest of the CM2 shaper RAMA/RAMB, memory-power, 3D LUT, debug, and likely DPP2 perfmon continuation is outside this chunk.

## Control Flow

There is no executable control flow. Compile-time control is limited to unconditional macro definitions. Runtime sequencing is imposed by external display driver code that includes this header and writes or reads these registers through AMD register-access macros.

The implied hardware programming flow visible from naming is:

1. Configure HUBP surface addressing, viewport, VM, prefetch, flip, timing, and request behavior.
2. Configure cursor and DMDATA registers for each HUBP instance.
3. Configure DPP top, converter, scaler, and color-management blocks per DPP instance.
4. Optionally access perfmon blocks to count or inspect display-pipeline behavior.

That sequence is inferred from register names only; this chunk does not implement or enforce it.

## State Model

The state represented here is hardware state, not C storage. Each macro names a memory-mapped register offset. Consumers likely use these constants with generated field-mask/shift headers and register read/write helpers.

Important state categories visible in the chunk include:

- Surface and metadata address state for HUBPREQ2/HUBPREQ3, split into low/high address registers and primary/secondary plus `_C` companion variants.
- Flip and surface-in-use state for HUBPREQ instances, including earliest-in-use tracking and flip interrupts.
- VM and TLB state through VMID, system aperture, L1 TLB control, and DMDATA VM control registers.
- QoS and prefetch/timing state through TTU, vblank, flip, nominal, per-line delivery, and destination-delta registers.
- Memory-power state for HUBPREQ/HUBPRET/cursor/DSCL/OBUF/CM blocks through `*_MEM_PWR_CTRL`, `*_MEM_PWR_STATUS`, and CM secondary memory power registers.
- Color pipeline state through CNVC pre-CSC matrices, CM post-CSC/gamut matrices, gamma/blend/shaper LUT indices/data/control, region tables, 3D LUT registers, HDR multiplier, dealpha, and coefficient-format registers.
- Diagnostic state through perfmon counter control/value macros and `*_TEST_DEBUG_INDEX/DATA`.

## Dependencies

This chunk depends on consumers treating the macro names and numeric offsets as an ABI-like contract with the ASIC register map. The header itself has no local include dependencies in this range, but practical use depends on:

- Adjacent offset-header chunks that define earlier HUBP0/HUBP1 and later DPP2/DPP3+ registers.
- Matching mask/shift headers for the same DCN 3.0.1 register families, because offsets alone are insufficient to construct bitfield values safely.
- AMD DRM display register-access helpers that accept an offset macro and `_BASE_IDX` value and translate them to the correct MMIO address.
- Generated naming conventions used elsewhere in the AMD display stack, such as instance suffixes `0`, `1`, `2`, `3` and perfmon numbering `8`, `9`, `10`, `11`.

## Risks

- Offset correctness is critical. Any incorrect numeric literal can make driver code read or write the wrong hardware register, which can cause display corruption, hangs, power-management failures, or misleading diagnostics.
- The repeated macro families are highly regular, so copy-generation or manual edit errors can be hard to spot in review. Instance suffix, addressBlock base address, and hex offset must remain synchronized.
- All visible `_BASE_IDX` values are `2`; if any register in this ASIC generation belongs to a different base index, this chunk would not reveal validation logic and the error would surface only in consumers or hardware behavior.
- CM register ranges are large and table-like. Missing one region macro or misordering RAMA/RAMB region offsets could break gamma, blend, shaper, or HDR programming paths while still compiling cleanly.
- DPP2 CM is cut off at the chunk boundary, so validating completeness requires the following chunk.

## Unresolved Cross-Chunk References

- Lines 2696-2713 continue an already-open HUBP2 block. The corresponding `addressBlock` comment and preceding HUBP2 macros are in the previous chunk.
- The full file prologue, include guards, generation metadata, and any top-level naming context are outside this chunk.
- DPP2 CM is incomplete at line 5219; continuation macros after `mmCM2_CM_SHAPER_RAMA_REGION_12_13_BASE_IDX` must be read from the next chunk.
- Later DPP2 perfmon and any DPP3/DPP4/DPP5 register instances are not visible here.
- Bitfield definitions for all registers are absent from this offset header chunk and must be correlated with companion mask/shift files.


### chunk_0516319d09c4_0003 lines 5220-7848

# Chunk Research: chunk_0516319d09c4_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_offset.h`
Line range: 5220-7848

## Scope

This chunk is a generated AMD DCN 3.0.1 ASIC register-offset header slice. It contains C preprocessor constants only, not executable code. The visible content maps generated `mm...` register names to 32-bit register offsets and maps the companion `mm..._BASE_IDX` names to a base-index selector, almost always `2` in this range.

The range starts in the middle of the DPP2 color-management (`CM2`) address block, at `mmCM2_CM_SHAPER_RAMA_REGION_14_15`, and continues through DPP3, OPP, OPTC, DIO, AUX, VPG, AFMT, DME, and the beginning of DIG0 HDMI register definitions. It ends on `mmDIG0_HDMI_GC` at line 7848 before that register's `_BASE_IDX` companion on the next line.

Within the requested line range there are 2,401 visible `#define` lines: 1,201 register-offset macros and 1,200 `_BASE_IDX` macros. The one-register imbalance is caused by the chunk ending between `mmDIG0_HDMI_GC` and `mmDIG0_HDMI_GC_BASE_IDX`.

## APIs And Data Defined

This chunk exports generated preprocessor constants with two related forms:

- `mm<block>_<register>` gives the ASIC register offset used by AMD display register-access helpers.
- `mm<block>_<register>_BASE_IDX` gives the base segment index used with the offset when building a concrete MMIO address.

No C functions, structs, enums, inline helpers, or runtime APIs are defined here. The macros are an input contract for register-list macros and low-level display code that expect exact generated names.

The visible source starts with the tail of the `CM2` color-management shaper table. It includes shaper RAM A region entries 14-33, all RAM B start/end/region entries, `CM2` memory-power status/control, 3D LUT index/data/read-write/output-normalization registers, and test-debug index/data registers.

The DPP3 group covers:

- `DPP_TOP3`: DPP control, soft reset, CRC values/control, and host-read control.
- `CNVC_CFG3`: surface pixel format, format conversion bias/scale, color keyer, alpha LUT, pre-dealpha/realpha, pre-CSC A/B coefficients, coefficient format, and pre-degamma.
- `CNVC_CUR3`: cursor surface address, control, position, hotspot, and color registers.
- `DSCL3`: scaler mode/taps/ratio/init/filter/tap/readback/manual-replicate/round-offset/control and memory-power registers.
- `CM3`: a full color-management block with post-CSC, gamut remap, bias, gamma correction RAM A/B, blending gamma RAM A/B, HDR multiplier, memory power, dealpha, coefficient format, shaper LUT/RAM A/B, 3D LUT, and test-debug registers.
- `DC_PERFMON13`: DPP3 performance counter and monitor registers.

The OPP section defines four repeated output-pixel-processing instances, each with format (`FMT0`-`FMT3`), display pattern generator (`DPG0`-`DPG3`), OPP buffer (`OPPBUF0`-`OPPBUF3`), OPP pipe control, and OPP pipe CRC registers. It also includes shared OPP top clock/ABM control, DSCRM DSC-forwarding config for DSCRM0-2, and `DC_PERFMON14`.

The OPTC section defines output timing/composition registers:

- `ODM0`-`ODM3`: memory-power, combiner control, pixel-count output, slice width, memory control, status, and debug control for each ODM instance.
- `OTG0`-`OTG3`: timing generator totals, blanking and sync windows, trigger controls, flow/count/status/stereo/snapshot/update-lock/master-enable/vertical-interrupt/CRC/static-screen/3D/GSL/master-update/DRR/DTO/request/DSC-start/pipe-update/spare registers for four timing generators.
- Shared OPTC miscellaneous registers for memory power, GSL source selection, timing double buffer, `OPTC_INPUT_GLOBAL_CONTROL`, `DWB_SOURCE_SELECT`, and `DC_PERFMON15`.

The DIO section defines display I/O sideband and link-support registers:

- `DC_I2C`: DDC I2C control, arbitration, interrupt, software status, DDC1-DDC4 hardware status, speed/setup, transaction slots, data, EDID detect, and read-request interrupt.
- `DIO`: scratch registers, memory-power status/control, clock control, power-management, DIG soft reset, HDMI RX status timer, and generic interrupt message/clear.
- `HPD0`-`HPD3`: HPD interrupt status/control, HPD control, fast-train control, and toggle-filter control.
- `DC_PERFMON16`: DIO performance counter and monitor registers.
- `DP_AUX0`-`DP_AUX3`: AUX control, software/arb/interrupt/status/data registers, DPHY TX/RX control/status, GTC sync control/status/error registers, controller status, and PHY wake control.

The range then begins DIG0-related packet/audio/encoder blocks:

- `VPG0`: generic packet access/data, GSP frame/immediate update, generic status, memory power, ISRC access/data, and MPEG info registers.
- `AFMT0`: VBI and audio packet controls, audio info/channel-status registers, audio CRC, ramp controls, status, infoframe control, interrupt status, audio source control, and memory power.
- `DME0`: DME control and memory control.
- `DIG0`: front-end control, output CRC, clock/test/random patterns, FIFO status, HDMI metadata/control/status/audio/ACR/VBI/infoframe/generic packet controls, ending at `HDMI_GC`.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is the generated declaration order, grouped by `// addressBlock:` and `// base address:` comments.

The indirect consumer flow is:

1. A DCN 3.0.1 display component includes `dcn_3_0_1_offset.h`, usually with the matching `dcn_3_0_1_sh_mask.h`.
2. Register-list macros expand generated names such as `mmOTG0_OTG_CONTROL` or `mmDP_AUX0_AUX_CONTROL` into register table initializers.
3. Runtime helper macros/functions such as `REG_OFFSET`, `REG_READ`, `REG_WRITE`, `REG_SET`, `REG_UPDATE`, or field helpers combine the offset macro, the base-index macro, and shift/mask definitions from the companion header.
4. The resulting MMIO accesses program or query display hardware.

The only direct include observed in this repository slice is `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn301.c`, which includes both this offset header and the matching shift/mask header. That specific file uses common DMUB register-list expansion; many macros in this chunk may instead be consumed through other DCN generation-specific display tables or through names that are shared with adjacent generated headers.

## State And Data Effects

The macros allocate no storage and mutate no state by themselves. Their state effect is entirely through downstream register access performed by display code after macro expansion.

The constants describe hardware-visible state for:

- DPP color processing: CSC/gamut remap, gamma correction, blending gamma, shaper LUT/RAMs, 3D LUTs, HDR multiplier, dealpha, coefficient formats, and memory power.
- DPP viewport conversion and scaling: pixel format, format conversion, pre-CSC, cursor, DSCL scaler ratios/taps/filters, and scaler memory power.
- OPP formatting and output processing: component clamps, dynamic expansion, bit depth, dithering seeds, 4:2:0/4:2:2 formatting, pattern generation, OPP buffer, OPP pipe routing, and CRC capture.
- Timing and composition: ODM combine state, OTG timing totals/sync/blanking, trigger and update lock state, vertical interrupt positions, CRC windows/results, DRR timing, GSL/master update, DSC start position, and pipe update status.
- Display I/O sideband: DDC I2C transactions, HPD detection/interrupts, AUX transactions and PHY status, DIO memory/clock/power, HDMI RX status timing, and generic DIO interrupts.
- DIG0 stream packet/audio state: VPG generic packets and ISRC/MPEG info, AFMT audio/infoframe/CRC/ramp/status, DME control, and the first DIG0 HDMI controls.
- DC performance counters for DPP2, DPP3, OPP, OPTC, and DIO blocks.

The dominant invariant is name/value pairing: every complete register macro in this generated header normally has an immediately following `_BASE_IDX` macro. Complete blocks in this chunk follow that pattern with base index `2`; the final `mmDIG0_HDMI_GC` companion falls outside the requested range.

## Dependencies

- The file-level include guard, license, generator context, and earlier address blocks are outside the requested range.
- The matching `dcn_3_0_1_sh_mask.h` header supplies field shifts and masks for the register names defined here. Offsets alone are not enough for field-level updates.
- DCN base-address macros and register-access helper infrastructure are outside this chunk. Consumers typically need base segment definitions, register list macros, and helper macros such as `REG_OFFSET` or `FD_MASK`/`FD_SHIFT`.
- Generated register names are coupled to AMD's hardware register database. The semantic meaning, reset value, access mode, and side effects of each hardware register are not described in this offset header.
- Repeated instance groups depend on exact naming symmetry: DPP2/DPP3, FMT/DPG/OPPBUF/OPP pipe instances 0-3, ODM0-3, OTG0-3, HPD0-3, and DP_AUX0-3 must stay aligned with their corresponding hardware instance numbering.
- The chunk uses only the C preprocessor. There are no include-time type dependencies visible inside the requested lines.

## Risks And Invariants

- The chunk is not logically self-contained. It starts inside the `CM2` address block and ends inside the `DIG0` address block.
- The final `mmDIG0_HDMI_GC` line lacks its `_BASE_IDX` within this range. Any chunk-local parser that assumes all register macros are paired inside the same chunk will report a false missing companion unless it checks the next chunk.
- Macro names are part of a generated hardware ABI for the driver. Renaming or deleting a macro can break compile-time register-list expansion even if no direct textual reference is visible in a simple search.
- Offset correctness is critical. A wrong offset can program the wrong MMIO register while still compiling cleanly, causing display timing, color processing, AUX/I2C/HPD, audio packet, or power-management failures.
- Instance repetition is mechanically fragile. The FMT/DPG/OPPBUF/OTG/AUX/HPD blocks repeat with regular offsets but different base addresses; copy or generation drift can silently route programming to the wrong pipe, timing generator, or connector sideband block.
- Several visible registers are status, interrupt, pending, CRC, or power-control registers. Incorrect offsets may acknowledge the wrong event, poll the wrong status bit container, or leave hardware in an unexpected power state.
- Color and LUT programming registers (`CM2`, `CM3`) are especially sensitive to index/data pairing. A bad offset for index, data, write-enable, normalization, or RAM region controls can produce valid-looking but visibly wrong color output.
- DIO sideband offsets are connector-sensitive. Errors in DDC I2C, HPD, AUX, or PHY wake registers can affect monitor detection, EDID reads, DisplayPort AUX transactions, or link training.
- Cross-generation reuse is risky. Similar macro names exist in DCE/DCN 2.x/3.x headers, but offsets can differ by ASIC generation and instance.

## Unresolved Cross-Chunk References

- Lines before 5220 contain the beginning of the `dce_dc_dpp2_dispdec_cm_dispdec` address block and earlier `CM2` registers, including shaper offsets, scales, LUT controls, and early RAM A region entries.
- The `CM2` block's `// addressBlock:` and `// base address:` comments are before this chunk; the last visible prior base address is `0xb58`.
- Lines after 7848 continue the `DIG0` block, beginning with `mmDIG0_HDMI_GC_BASE_IDX`, then additional HDMI generic packet controls, ACR values/status, AFMT count, DIG backend enable/control, TMDS controls, and later DIG0 registers.
- The complete `DIG0`, later DIG instance blocks, and any DIO DP/HDMI link-encoder tables that consume these offsets are outside the requested range.
- Field-level semantics for all registers require the companion shift/mask header and, for full confidence, the AMD hardware register specification or generator input.
- Runtime code that maps DC pipe/link objects to these generated register instances is outside this chunk, so this report cannot prove which visible offsets are actively used for a given DCN 3.0.1 product path.


### chunk_81c729f793ed_0004 lines 7849-10426

# Chunk Research: chunk_81c729f793ed_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_offset.h`
Line range: 7849-10426

## Scope

This chunk is a generated AMD DCN 3.0.1 register-offset header slice. It contains preprocessor constants for MMIO register offsets and matching `_BASE_IDX` selectors, not executable functions or data definitions. The visible range starts inside the `DIG0` block, covers most DIO/link-output related blocks for instances 0-3, then covers DCIO, DSC 0-2, DWB, DCHVM, MPCC 0-3, and the beginning of MPCC OGAM0.

The chunk defines 1205 register offset macros and 1205 base-index macros, though both ends are split by chunk boundaries. Most registers use `_BASE_IDX` value `2`; the MPC/MPCC register blocks in this range use `_BASE_IDX` value `3`.

## APIs And Macros Defined

- `mmDIG0_*` tail macros cover HDMI generic packet controls, HDMI audio clock regeneration/status, AFMT control, DIG back-end enable/control, TMDS control/pattern/balancer registers, DIG version, lane enable, and force-disable offsets.
- `mmDP0_*` through `mmDP3_*` define DisplayPort link offsets for link control, pixel format, MSA/colorimetry/timing/VBID, video stream control, DPHY training/scrambling/CRC/FEC-like test controls, secondary-data/audio packet controls, MSE/MST stream allocation and status, MSO/DSC controls, ALPM, GSP8-GSP11 controls, and generic-stream packet enable/status.
- `mmVPG1_*`, `mmVPG2_*`, and `mmVPG3_*` define video packet generator offsets for generic packet access/status/data, frame and immediate update controls, and MPEG info registers. `VPG0` is not in this chunk.
- `mmAFMT1_*`, `mmAFMT2_*`, and `mmAFMT3_*` define audio formatter offsets for VBI/audio/infoframe packet controls, IEC 60958 channel-status registers, audio CRC/status, audio source control, and memory power. `AFMT0` is not in this chunk.
- `mmDME1_*`, `mmDME2_*`, and `mmDME3_*` define DME control and memory-control offsets. `DME0` is only in the previous chunk.
- `mmDC_*`, `mmDCIO_*`, `mmUNIPHYA_*` through `mmUNIPHYD_*`, `mmPANEL_*`, `mmBL_*`, `mmPHY_AUX_CNTL`, and `mmAUXI2C_PAD_ALL_PWR_OK` define shared display I/O offsets for generic DC registers, clock/reference-clock control, UNIPHY link and channel crossbar control, write-command delay, pinstraps, panel power sequencing, backlight PWM, genlock/swaplock pads, soft reset, global sync, hot-plug detect, AUX/I2C pad control, PHY AUX control, and UNIPHY1-3 macro reserved control ranges.
- `mmDSC_TOP0_*` through `mmDSC_TOP2_*`, `mmDSCCIF0_*` through `mmDSCCIF2_*`, and `mmDSCC0_*` through `mmDSCC2_*` define Display Stream Compression top, CIF, core, PPS, status/error, rate-control, buffer, debug, and perfmon offsets for DSC instances 0-2.
- `mmDWB_*`, `mmFC_*`, and `mmDC_PERFMON20_*` define display writeback top, format-converter/source controls, writeback perfmon, DWB capture/line-buffer/scaler/gamut-remap, and DWB output gamma LUT/RAM A/RAM B offsets.
- `mmDCHVM_*` defines host-VM/display VM control, clock, memory, RIOMMU control, and RIOMMU status offsets.
- `mmMPCC0_*` through `mmMPCC3_*` define MPCC compositor controls for top/bottom selection, OPP routing, state machine, update lock, gains, background color, memory power, and status.
- The visible start of `mmMPCC_OGAM0_*` defines MPCC output-gamma control, LUT index/data/control, RAM A start/slope/base/end/offset, and RAM A region registers through `REGION_10_11`.

## Control Flow

There is no C runtime control flow in this range. The only "flow" is preprocessor symbol expansion by consumers. DCN 3.0.1 code includes this header, combines `mm..._BASE_IDX` with IP base macros, and stores absolute register addresses into per-block register tables.

The consumer pattern is visible in `dcn301_resource.c`: helpers such as `SR`, `SRI`, `SRII`, and related macros expand register names into `BASE(mm..._BASE_IDX) + mm...`. That means every register macro here has an implicit contract with its matching `_BASE_IDX` macro and with the `DCN_BASE__INST0_SEG...` base table. DMUB DCN 3.0.1 code also includes this header and uses `REG_OFFSET`-style expansion for common DMUB-accessed registers.

The register blocks are ordered as generated address blocks. Instance repetition is regular: DIG/DP instances advance by `0x100` offset steps for visible DIO link instances, VPG/AFMT/DME instance blocks are aligned with DIG instances, DSC instances advance from `0x3000` to `0x3170` to `0x32e0`-style block offsets for the visible top/core/perfmon groups, and MPCC instances use base-index segment `3` with compact offsets `0x0000`, `0x0020`, `0x0040`, and `0x0060`.

## State And Data Effects

This header does not allocate storage or mutate state by itself. Its values describe hardware state surfaces:

- DIO stream encoder and DP link registers control live display-output behavior, including link training, stream format, MSA metadata, secondary-data packets, audio timing packets, DSC-over-DP, ALPM, and packet update status.
- AFMT, VPG, and DME registers expose packet/audio formatting state associated with stream encoders.
- DCIO and UNIPHY registers expose physical display I/O routing, resets, clocks, hot-plug detect, AUX/I2C pads, panel power sequencing, and backlight PWM state.
- DSC registers expose compression programming, PPS configuration, rate-control state, error/status counters, and perfmon counters for three DSC engines.
- DWB registers expose writeback enable, source, capture, scaler, gamut, gamma LUT, and perfmon state.
- DCHVM registers expose display VM/RIOMMU state used by display memory access.
- MPCC registers expose compositor routing/blending/update-lock state. The MPCC OGAM0 subset exposes output-gamma LUT/RAM state for MPCC output processing, but the chunk ends before the block is complete.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn301/dcn301_resource.c` includes this offset header together with `dcn_3_0_1_sh_mask.h`, `vangogh_ip_offset.h`, and other IP headers. Its register-list macros depend on these names compiling exactly.
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn301.c` includes this header for DMUB register offset tables.
- Field masks and shifts for these offsets are in the paired `dcn_3_0_1_sh_mask.h`; this chunk only supplies addresses.
- Address-block comments and `_BASE_IDX` values depend on generated IP base definitions such as `DCN_BASE__INST0_SEG2` and `DCN_BASE__INST0_SEG3`, supplied outside this header by DCN/IP offset infrastructure.
- Higher-level users are the DC display modules for stream encoders, link encoders, VPG, AFMT, DSC, DWB, MPCC, panel control, AUX/I2C, and DMUB register access. Those modules use local register-list macros that refer to selected symbols from this generated namespace.

## Risks And Invariants

- The range is not standalone. It starts at `mmDIG0_HDMI_GC_BASE_IDX` without the matching `mmDIG0_HDMI_GC` offset macro, and it ends at `mmMPCC_OGAM0_MPCC_OGAM_RAMA_REGION_10_11` without the matching `_BASE_IDX` line.
- Offset and base-index pairs are an invariant. A consumer expanding `BASE(mmX_BASE_IDX) + mmX` will fail to compile if either macro is missing, or will access the wrong MMIO address if a value is changed incorrectly.
- The `_BASE_IDX` split between `2` and `3` is significant. Accidentally moving MPCC/OGAM registers to segment `2`, or DIO/DCIO/DSC/DWB/DCHVM registers to segment `3`, would silently calculate wrong register addresses.
- The chunk contains many repeated per-instance blocks. Copy/paste or generation drift in a single instance can affect only one display pipe/link, making failures hardware- and connector-dependent.
- Reserved UNIPHY macro ranges are still part of the register ABI. Removing or renaming `RESERVED*` macros may break generated tables or downstream code even if the semantic field names are unknown.
- DSC, DWB OGAM, and MPCC OGAM programming uses grouped RAM/region registers where order and pairing matter. Missing a region/base-index line can corrupt LUT programming or make register-list macro expansion incomplete.
- Because this is generated hardware register data, there is little local type checking beyond macro existence. Semantic correctness depends on ASIC documentation and matching the paired `sh_mask` header.

## Unresolved Cross-Chunk References

- The beginning of the `DIG0` block, including `mmDIG0_HDMI_GC`, `DIG0` front-end registers, `VPG0`, `AFMT0`, and `DME0`, is before this chunk.
- The rest of `MPCC_OGAM0`, starting with `mmMPCC_OGAM0_MPCC_OGAM_RAMA_REGION_10_11_BASE_IDX`, continues after this chunk.
- The paired masks and shifts for all visible registers are outside this file slice in `dcn_3_0_1_sh_mask.h`.
- The definitions of `DCN_BASE__INST0_SEG2`, `DCN_BASE__INST0_SEG3`, `BASE(...)`, `REG_OFFSET`, `SRI`, `SRII`, and related register-list expansion helpers are outside this chunk.
- Runtime behavior for programming these registers is in downstream DC/DMUB modules, including DIO stream/link encoder, VPG, AFMT, DSC, DWB, MPCC, panel, AUX/I2C, and resource construction code.


### chunk_bcb06c36b551_0005 lines 10427-13008

# Chunk Research: chunk_bcb06c36b551_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_offset.h`
Line range: 10427-13008

## Scope

This chunk is a generated AMD DCN 3.0.1 register-offset header slice. It contains only preprocessor constants, not executable C. Each visible hardware register is exposed as a `#define` for an offset value, commonly paired with a `<name>_BASE_IDX` define that selects the register base/index group used by AMDGPU/DC display register access macros.

The requested range starts inside the `dce_dc_mpc_mpcc_ogam0_dispdec` address block, after its block header and first OGAM registers. It then covers complete blocks for `MPCC_OGAM1`, `MPCC_OGAM2`, `MPCC_OGAM3`, MPC configuration/output-CSC/RMU/perfmon registers, ABM0-3 backlight registers, VGA indirect spaces, and Azalia/HD-audio indirect spaces through the first part of endpoint7. The chunk ends mid-block in `azf0endpoint7_endpointind`, so the endpoint7 register list continues after this range.

## APIs And Data Defined

- The visible API surface is the macro namespace consumed by AMDGPU display code and generated register-list initializers. There are no structs, functions, inline helpers, or enums in this range.
- `mm...` macros define MMIO-style DC display register offsets. Most have a sibling `mm..._BASE_IDX` define. In this chunk, the display/MPC/ABM register base indexes are primarily `3` for `MPCC_OGAM*`, `MPC_*`, `DC_PERFMON21_*`, and `ABM*_*`.
- `ix...` macros define indirect register indexes for VGA and Azalia register windows. These entries do not have paired `_BASE_IDX` macros in the visible range because they are indirect-address values, not direct MMIO offsets.
- The chunk contains 2,390 `#define` lines.

Major register families visible here:

- Partial `MPCC_OGAM0` output gamma definitions starting at `mmMPCC_OGAM0_MPCC_OGAM_RAMA_REGION_10_11_BASE_IDX`, then the remaining RAMA/RAMB region, gamut remap mode, and gamut remap coefficient offsets.
- Complete `MPCC_OGAM1`, `MPCC_OGAM2`, and `MPCC_OGAM3` blocks. Each block contains OGAM control/LUT registers, RAMA/RAMB start/end/offset/region registers for B/G/R channels, and gamut remap coefficient sets A and B. Their address-block comments show base addresses `0x200`, `0x400`, and `0x600`.
- `dce_dc_mpc_mpc_cfg_dispdec` with MPC clock/debug/reset/configuration and multiplexer-related offsets, including `MPC_CLOCK_CONTROL`, `MPC_SOFT_RESET`, `MPC_CONTROL`, `MPC_DEBUG_CONTROL`, `MPC_TEST_DEBUG_INDEX/DATA`, `MPC_CRC_RESULT_GB/R`, `MPC_GSL_CONTROL`, `MPC_GSL_MUX_CONTROL`, `MPC_OUT_MUX_*`, and `MPC_DWB*_MUX`.
- `dce_dc_mpc_mpc_ocsc_dispdec` with MPC output mux and output CSC coefficient/register groups for outputs 0-3.
- `dce_dc_mpc_mpc_rmu_dispdec` with RMU control, manual flow control, CRC/debug, RMU mux control, RMU OCSC coefficients, 3D LUT control, X/Y/Z region tables, and per-channel 3D LUT start/end/offset definitions for RMU0 and RMU1.
- `dce_dc_mpc_mpc_dcperfmon_dc_perfmon_dispdec` with `DC_PERFMON21_*` control/count/high/low offsets.
- `dce_dc_opp_abm0_dispdec` through `dce_dc_opp_abm3_dispdec`, each with ABM/PWM/current-gain/interrupt, backlight target/current, frame average, debug bus, and master-lock registers. Their base addresses step by `0x104`: `0x0`, `0x104`, `0x208`, and `0x30c`.
- VGA indirect index blocks: sequencer (`ixSEQ00`-`ixSEQ04`), CRT controller (`ixCRT00`-`ixCRT22` with gaps), graphics controller (`ixGRA00`-`ixGRA08`), and attribute controller (`ixATTR00`-`ixATTR14`).
- Azalia/HD-audio indirect blocks for F2 codec converter/pin descriptors, audio descriptor registers, sink info, input/output CRC channel result registers, input endpoint F2 codec controls, root F2 codec parameters, stream0-stream15 FIFO/latency/BRA/cumulative request registers, and F0 endpoint0-endpoint7 codec converter/pin controls.

## Control Flow

There is no direct control flow. Runtime behavior comes from code outside this header that includes `dcn_3_0_1_offset.h` and passes these macro constants into generated register access helpers.

Typical consuming flow is:

1. DCN 3.0.1-specific code selects this offset header for the ASIC/display IP version.
2. Register-list macros or hardware blocks combine a symbolic register name with its offset and base index.
3. Common AMDGPU/DC read-modify-write helpers issue MMIO or indirect-register accesses to the selected register.
4. Higher-level display paths program MPC composition, output gamma, gamut remap, ABM backlight control, VGA compatibility, or Azalia audio state through those helper-generated register lists.

The `ix...` indirect definitions are expected to be used with an address/data or indexed-register path rather than with direct `mm...` MMIO access. The chunk itself does not show the accessor selection.

## State And Data Effects

- The header defines compile-time constants only. It does not allocate storage, mutate state, or perform I/O.
- When consumed, the `mm...` constants determine which hardware registers are read or written for display pipeline state. Wrong values would redirect writes to unrelated registers or leave intended hardware state unchanged.
- The `MPCC_OGAM*` and MPC OCSC/RMU constants influence color pipeline state indirectly: output gamma LUT programming, gamut remap matrices, output CSC matrices, RMU LUTs, and composition muxing.
- The `ABM*` constants influence adaptive backlight/PWM state indirectly, including current gain, target/current backlight level, frame average, and interrupt/debug state.
- The Azalia constants influence display-audio state indirectly: codec parameters, converter format/stream selection, audio descriptors, sink information, CRC result reads, stream FIFO and latency controls, endpoint pin controls, audio enable status, and audio interrupt/status registers.
- The VGA constants expose legacy indexed VGA register addresses and are stateful only when external code writes through the VGA index/data mechanism.

## Dependencies

- This file is included by DCN 3.0.1-specific display code; one visible repository include is `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn301.c`.
- Consumers depend on sibling generated headers for bit masks and shifts, such as DCN 3.0.1 `*_sh_mask.h` files. This chunk provides offsets only; field layout is outside this range.
- The constants depend on the broader AMDGPU/DC register access framework that interprets `mm...` and `_BASE_IDX` values, including SOC15/DCN register base tables and generated `REG_LIST`-style macros.
- The indirect `ix...` constants depend on separate indexed-register access mechanisms for VGA and Azalia address spaces.
- Correct use also depends on surrounding portions of this same header for adjacent blocks. The chunk starts and ends inside address-block sequences rather than at complete file-level boundaries.

## Risks And Invariants

- This is generated hardware interface data. Manual edits are high risk because names, offsets, and base indexes must match the ASIC register database.
- The chunk boundary starts in the middle of `MPCC_OGAM0`; the address-block comment and earlier OGAM0 control/LUT/start-register definitions are before line 10427. Any per-block analysis must merge this range with the preceding chunk for a complete OGAM0 view.
- The chunk boundary ends in the middle of `azf0endpoint7_endpointind`; only endpoint7 definitions through `ixAZF0ENDPOINT7_AZALIA_F0_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR8` are visible here. Later endpoint7 pin controls, sink info, hot-plug, override, and status definitions continue after line 13008.
- The `mm..._BASE_IDX` companion macros are part of the ABI between generated offset headers and register access macros. A correct numeric offset with a wrong base index can still address the wrong register block.
- Repeated block patterns rely on consistent per-instance spacing: `MPCC_OGAM1/2/3` are structurally identical with base-address comments stepping by `0x200`, and `ABM0/1/2/3` step by `0x104`. Any missing or shifted definition would break generated per-instance register lists.
- Many Azalia endpoint and stream blocks repeat nearly identical index values with only the endpoint/stream number changed. Copy/paste or generation errors would be hard to catch by type checking because every entry is a preprocessor constant.
- Since these are macros, there is no namespace safety beyond naming convention. Conflicting includes or accidental redefinitions would be preprocessor-level failures or silent value substitution depending on include order.

## Unresolved Cross-Chunk References

- The beginning of `dce_dc_mpc_mpcc_ogam0_dispdec`, including its block header, base address, OGAM control/LUT definitions, and first RAMA region definitions, is before line 10427.
- The completion of `azf0endpoint7_endpointind` is after line 13008, and subsequent Azalia input endpoint blocks may also continue later in the file.
- The file prologue, include guards, generated-source provenance, and ASIC-family context are outside this chunk.
- Bit-field masks/shifts for these register offsets are not in this offset header slice and must be read from the corresponding generated mask header(s).
- Actual call sites that program MPCC OGAM, MPC OCSC/RMU, ABM, VGA, or Azalia registers are outside this chunk; this range only names the address/index constants they would use.
- Hardware sequencing requirements, locking, polling, interrupt handling, and validation for these registers are not visible here and must be inferred from display/audio driver consumers.


### chunk_81db8149b989_0006 lines 13009-13271

# Chunk Research: chunk_81db8149b989_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_offset.h`
Line range: 13009-13271

## Scope

This chunk is the final section of the generated-style DCN 3.0.1 register offset header. It contains C preprocessor constants only: 228 `#define` macros for Azalia/HD-audio indirect endpoint register indices, plus address-block comments and the file-level `#endif`. There are no functions, structs, enums, storage definitions, or executable statements in this range.

The range starts in the middle of the `azf0endpoint7_endpointind` output endpoint block at `ixAZF0ENDPOINT7_AZALIA_F0_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR9`, completes output endpoint 7's pin/audio-status register-index list, then defines complete repeated `azf0inputendpoint0_inputendpointind` through `azf0inputendpoint7_inputendpointind` input endpoint blocks.

## APIs And Data Defined

- `ixAZF0ENDPOINT7_*` tail constants define indirect register indices for output endpoint 7:
  - Audio descriptor indices 9-13 at `0x0031`-`0x0035`.
  - Multichannel, lipsync, and HBR controls at `0x0036`-`0x0038`.
  - Sink info indices 0-8 at `0x003a`-`0x0042`.
  - Hot-plug, forced unsolicited-response, default configuration, multichannel mode, and channel-status override indices at `0x0054`-`0x0061`.
  - Association info, digital-output status, LPIB snapshot/value/timer, coding type, format-change, wireless display identification, remote keepalive, audio enable status, and audio enable/disable/format-change interrupt status at `0x0062`-`0x006e`.
- `ixAZF0INPUTENDPOINT0_*` through `ixAZF0INPUTENDPOINT7_*` define eight symmetrical input endpoint indirect-index blocks. Each block has:
  - Input converter widget capabilities, converter format, channel/stream ID, digital converter control, stream formats, and supported size/rates at `0x0001`-`0x0006`.
  - Input pin widget capabilities, pin capabilities, unsolicited response, input pin sense response, and widget control at `0x0020`-`0x0024`.
  - Multichannel enable, multichannel enable2, and HBR response at `0x0036`-`0x0038`.
  - Channel allocation, hot-plug control, forced unsolicited-response, and default configuration at `0x0053`-`0x0056`.
  - LPIB snapshot control, LPIB, LPIB timer snapshot, input status control, and input infoframe at `0x0064`-`0x0068`.
- The source comments declare every visible input block's address-block base as `0x0`, meaning these `ix...` values are offsets inside the per-endpoint indirect register namespace rather than direct MMIO addresses.

## Control Flow

There is no direct control flow. The macros are compile-time constants used by AMD display/audio code when it selects an endpoint index/data MMIO window and then reads or writes an indirect codec register.

Runtime control flow is external to this header. A consumer must select a direct endpoint window such as `mmAZF0ENDPOINT7_AZALIA_F0_CODEC_ENDPOINT_INDEX`/`DATA` or `mmAZF0INPUTENDPOINT<n>_AZALIA_F0_CODEC_INPUT_ENDPOINT_INDEX`/`DATA`, write one of these `ix...` indices, and then access the data register. Sequencing for hot-plug reporting, unsolicited responses, LPIB snapshots, HBR enablement, channel allocation, infoframe updates, and interrupt status handling lives in driver code and hardware programming sequences outside this chunk.

## State And Data Effects

- This chunk allocates no runtime state and mutates nothing by itself.
- The constants are state-critical indirectly because each value selects a hardware codec register behind an indexed Azalia endpoint access path.
- The eight input endpoint blocks are structurally identical. That symmetry is an important invariant for code that chooses an endpoint by instance number and expects the same register layout for all input endpoints 0-7.
- The output endpoint 7 tail uses a broader output-pin surface than the input endpoints, including audio descriptors, sink info, channel-status overrides, digital output status, coding/format status, remote keepalive, and audio enable/disable/format interrupt status.
- The input endpoints expose capture/input-side state surfaces: converter stream format and channel/stream ID, pin sense and widget control, multichannel channel mapping, hot-plug/audio enabled state, LPIB snapshots, input activity/layout status, and input infoframe fields.

## Dependencies

- The direct MMIO index/data registers needed to use these indirect indices are defined earlier in the same header. Relevant visible companions outside this chunk include `mmAZF0ENDPOINT7_AZALIA_F0_CODEC_ENDPOINT_INDEX`/`DATA` and `mmAZF0INPUTENDPOINT0..7_AZALIA_F0_CODEC_INPUT_ENDPOINT_INDEX`/`DATA`, all with `_BASE_IDX 2`.
- Field meanings depend on the matching DCN 3.0.1 shift/mask header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_sh_mask.h`; this offset header only names registers and their indirect indices.
- The header guard starts before this range (`_dcn_3_0_1_OFFSET_HEADER`) and closes at line 13271. Inclusion semantics depend on the full file.
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn301.c` includes both `dcn_3_0_1_offset.h` and `dcn_3_0_1_sh_mask.h`, so DMUB/DCN 3.0.1 display code is a visible consumer of these generated register definitions.
- Numeric values are generated from AMD ASIC register descriptions. Manual edits require synchronization with the hardware database and matching shift/mask definitions.

## Risks And Invariants

- Boundary risk: the chunk starts mid-output-endpoint block. The address-block comment and earlier endpoint 7 converter, pin capability, pin sense, widget control, channel speaker, and audio descriptor 0-8 indices are before line 13009.
- Output and input endpoint macro names are very similar. Accidentally using `AZF0ENDPOINT7` output indices with an `AZF0INPUTENDPOINT7` input endpoint window, or vice versa, can address the wrong indirect register while still compiling.
- Repeated input endpoint blocks must remain identical unless the hardware specification explicitly diverges. A single wrong value in one endpoint can create endpoint-specific audio capture/status failures that are hard to detect by inspection.
- Apparent gaps are hardware-defined. For example, output endpoint 7 skips from sink info `0x0042` to hot-plug control `0x0054`, and input endpoints skip from HBR `0x0038` to channel allocation `0x0053`; consumers should not synthesize missing indices.
- These macros do not encode access type, write-one-to-clear behavior, polling requirements, snapshot locking rules, interrupt acknowledgement semantics, or ordering constraints. Those rules must come from the matching masks/specification and consuming driver code.
- The file ends immediately after this chunk, so any missing final newline/header-guard change would affect all users of `dcn_3_0_1_offset.h`.

## Unresolved Cross-Chunk References

- The earlier part of `azf0endpoint7_endpointind`, including the address-block comment and output endpoint 7 converter/pin/audio descriptor 0-8 indices, is before line 13009.
- Direct endpoint index/data MMIO definitions for output endpoint 7 and input endpoints 0-7 are earlier in the same file, outside this chunk.
- Field-level masks and shifts for every register named here are in the companion shift/mask header, outside this chunk.
- Consumer code that maps these macros into register lists, endpoint selection logic, audio hot-plug handling, infoframe handling, LPIB snapshots, and interrupt flows is outside this chunk.
- The generated-source metadata or ASIC register database that produced these constants is not visible in this source slice.

