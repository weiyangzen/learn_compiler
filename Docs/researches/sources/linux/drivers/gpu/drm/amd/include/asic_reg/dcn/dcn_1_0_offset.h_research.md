# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_offset.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_82b8c534b32f_0001: lines 1-2771
- chunk_d094fefb2c27_0002: lines 2772-5325
- chunk_6159d7e01cec_0003: lines 5326-7971
- chunk_003b397e71c4_0004: lines 7972-10481
- chunk_bec1e56f0f52_0005: lines 10482-13115
- chunk_2eb0d03b4615_0006: lines 13116-14114

## Synthesized Findings

### chunk_82b8c534b32f_0001 lines 1-2771

# Chunk Research: chunk_82b8c534b32f_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_offset.h`
Line range: 1-2771

## Scope

This chunk is the opening portion of the generated AMD DCN 1.0 register-offset header. It contains the copyright/license block, include guard start, address-block comments, and a large set of `#define` macros mapping symbolic register names to numeric offsets plus companion `_BASE_IDX` macros.

The range covers early DCN display, audio, clock, hub, writeback, and hub pipe register families. It ends inside the `dce_dc_dcbubp1_dispdec_hubpreq_dispdec` block after `mmHUBPREQ1_DST_AFTER_SCALER_BASE_IDX`, so the `HUBPREQ1` register family and the file-level include guard continue in later chunks.

## APIs And Data Defined

- The public surface is macro-only: `mm...` register offset constants and matching `mm..._BASE_IDX` constants for use by AMDGPU/DCN register access macros.
- Lines 21-22 open the `_dcn_1_0_OFFSET_HEADER` include guard.
- This chunk contains 2,333 `#define` lines: 1,167 register-name offset macros and 1,166 `_BASE_IDX` macros.
- Address-block comments group the defines by hardware block and instance. Visible groups include HDA/Azalia controller and stream blocks, VGA legacy blocks, DCCG clock blocks, DC perfmon blocks, DMU/DMCU/IHC blocks, writeback converter/scaler blocks, MCIF writeback blocks, MMHUBBUB, DCHUBBUB, and DCBUBP/HUBP/HUBPREQ cursor-related blocks.
- Offset macros use a consistent `mm<REGISTER>` naming convention. Instance suffixes such as `AZSTREAM0..7`, `CNV0..1`, `WBSCL0..1`, `MCIF_WB0..1`, `HUBP0..1`, and `HUBPREQ0..1` expose replicated hardware units.
- `_BASE_IDX` values visible in this chunk are `0`, `1`, or `2`. These are part of the register-addressing contract used by AMD display register helpers to select the correct base-address table entry for a given offset.
- Some names intentionally alias the same numeric offset, reflecting hardware register windows or read/write/index/data views. Examples include legacy VGA aliases at offsets `0x002d`-`0x0033`, HDA CORB/RIRB fields sharing offsets, stream `FIFO_SIZE` and `FORMAT` sharing stream offsets, and Azalia endpoint index/data register pairs.

## Control Flow

There is no runtime control flow in this chunk. The only preprocessor control is the include guard start. All other content is unconditional macro definition or comment text.

Runtime control flow is indirect: driver code that includes this header passes these macros to register read/write/update helpers. Those call sites decide sequencing, locking, polling, error handling, and whether a register is read-only, write-only, latched, indexed, or stateful. None of that behavior is encoded in this offset header.

## State And Data Effects

- The header itself stores no data and mutates no state.
- The macros name hardware state that consuming driver code may read or write. Visible state domains include audio DMA descriptors, VGA compatibility registers, display clock generation and DTO programming, power-gating domains, DMCU firmware/control registers, interrupt/status registers, writeback buffer and scaler setup, memory controller interface writeback buffers, DCHUBBUB arbitration and watermark controls, VM aperture/page-table controls, surface flip state, cursor state, and performance counters.
- Correct state access depends on pairing each offset macro with its `_BASE_IDX` macro and with the corresponding mask/shift/field headers. A raw offset alone is not enough to perform a safe register operation.
- Several families expose low/high address halves or luma/chroma/primary/secondary variants. Consuming code must program these as coherent register sets; this chunk only supplies the addresses.

## Dependencies

- This header is part of the Linux AMDGPU DCN ASIC register include set under `drivers/gpu/drm/amd/include/asic_reg/dcn`.
- Consumers are expected to include matching DCN 1.0 mask/shift headers, such as `dcn_1_0_sh_mask.h`, and AMD display register helper macros that combine `mm...`, `mm..._BASE_IDX`, and field masks.
- The numerical meaning of `_BASE_IDX` depends on base-address tables or register access infrastructure outside this chunk.
- Hardware semantics for each register are not documented here; they come from AMD DCN register specifications and from the driver modules that use these macros.

## Risks And Invariants

- This appears generated. Manual edits are high risk because register names, offsets, instance numbering, and `_BASE_IDX` values must match the ASIC register database exactly.
- The one-to-one pattern between most offset macros and `_BASE_IDX` macros is an invariant expected by register-list macros and generated driver tables. Missing or mismatched companion macros can break compilation or route accesses to the wrong MMIO aperture.
- Intentional aliases must be preserved. Deduplicating same-offset macros would remove semantic names used by callers for different hardware views.
- Block instance spacing is meaningful. Repeated families such as Azalia streams, writeback instances, MCIF writeback instances, and HUBP/HUBPREQ instances rely on consistent per-instance offsets.
- The chunk boundary is not a semantic boundary. It cuts off the `HUBPREQ1` block before later registers such as prefetch, vblank, nominal, delivery, cursor, and memory-power controls that are visible in the complete `HUBPREQ0` block earlier in this chunk.
- The header guard is opened but not closed in this range; any parser treating this chunk alone as a complete C header will see an unterminated preprocessor region.

## Unresolved Cross-Chunk References

- The remainder of `dcn_1_0_offset.h` continues after line 2771, including the rest of `HUBPREQ1` and many later DCN register blocks.
- Matching mask/shift definitions and field-level semantics are outside this chunk.
- Register access helper macros and the base-index-to-address mapping are outside this chunk.
- Call sites that order reads/writes, handle hardware synchronization, poll status bits, or protect MMIO access are outside this chunk.
- The generation source for these offsets is not visible here, so the authoritative source for validating offset values is unresolved within this chunk.


### chunk_d094fefb2c27_0002 lines 2772-5325

# Chunk Research: chunk_d094fefb2c27_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_offset.h`  
Line range: 2772-5325

## Scope Summary

This chunk is a generated AMD DCN 1.0 register-offset header slice. It contains preprocessor `#define` constants only; there are no C functions, structs, enums, or executable statements. The macros map display-controller register symbolic names to numeric MMIO/register offsets and pair every visible register macro with a `<name>_BASE_IDX` macro, almost always value `2` in this range.

The chunk begins in the middle of the `dce_dc_dcbubp1_dispdec_hubpreq_dispdec` address block, covering the tail of `HUBPREQ1` timing/prefetch/memory-power registers. It then covers complete register blocks for HUBP/HUBPREQ/HUBPRET/CURSOR/performance-monitor instances 2 and 3, followed by DPP instances 0 through 3. The DPP coverage includes DPP top control, CNVC configuration and cursor color conversion, DSCL scaler control, CM color-management blocks, and DPP perfmon blocks. The range ends inside the DPP3 `CM3` color-management register block.

There are 1206 non-`_BASE_IDX` register constants visible in this slice, from `mmHUBPREQ1_PREFETCH_SETTINS` at `0x067e` through `mmCM3_CM_CMOUT_CONTROL` at `0x1081`.

## APIs and Entry Points

The API exposed by this chunk is a flat macro namespace consumed by AMDGPU display code and generated register-access tables:

- Register offset macros use the form `mm<INSTANCE>_<REGISTER>` and expand to hexadecimal register indices, for example `mmHUBPREQ2_DCSURF_SURFACE_PITCH`, `mmDSCL1_SCL_COEF_RAM_SELECT`, and `mmCM2_CM_RGAM_LUT_DATA`.
- Base-index companion macros use the form `mm<INSTANCE>_<REGISTER>_BASE_IDX` and expand to a small integer selector. All visible companion macros in this chunk use `2`, matching the DCN display register base index used by these blocks.
- Address-block comments provide the hardware grouping and the per-instance base address used by the generator, for example DCBUBP instances at `0x310`, `0x620`, and `0x930`, DPP instances at `0x0`, `0x46c`, `0x8d8`, and `0xd44`, and per-block perfmon bases such as `0x3530`, `0x399c`, and `0x3e08`.

Important macro families in this chunk:

- `HUBPREQ1` tail: prefetch settings, chroma prefetch settings, vblank/nominal timing parameters, per-line delivery, cursor settings, ref-to-pixel-frequency ratio, and HUBPREQ memory power control/status.
- `HUBP2` and `HUBP3`: surface configuration, address/tiling configuration, primary/secondary viewport start and dimensions for luma/chroma, request-size configuration, control, clock control, VM page config, debug, and measurement-window controls.
- `HUBPREQ2` and `HUBPREQ3`: surface pitch, primary/secondary luma and chroma addresses, metadata addresses, flip/frame-pacing/in-use registers, TTU/QoS controls, DCN VM aperture/context/TLB controls, blank/destination/scaler timing, prefetch/vblank/nominal parameters, per-line delivery, cursor settings, ref-clock conversion, and memory power control/status.
- `HUBPRET1` through `HUBPRET3`: HUBPRET control, memory power control/status, read-line control/value/status, and interrupt registers.
- `CURSOR1` through `CURSOR3`: cursor control, surface address high/low, size, position, hot spot, stereo control, destination offset, and cursor memory power control/status.
- `DC_PERFMON9` through `DC_PERFMON14`: performance counter control/state, perfmon control, current-value, high, and low registers attached to HUBP and DPP blocks.
- `DPP_TOP0` through `DPP_TOP3`: DPP control, required-opportunistic-clock, clock control, DPP debug, debug bus, and host-read control.
- `CNVC_CFG0` through `CNVC_CFG3`: surface pixel format, alpha control, format-control, clamp, component bit depth, color-space conversion mode, and color-key red/green/blue registers.
- `CNVC_CUR0` through `CNVC_CUR3`: cursor0 control, color0, color1, and FP scale/bias registers.
- `DSCL0` through `DSCL3`: scaler coefficient RAM selection/tap/data, mode, tap control, viewport/recout geometry, manual ratio/init controls, horizontal and vertical filter scale/initial phase, autoscale, debug, secondary viewport/recout and manual controls, and output-buffer memory power control.
- `CM0` through visible `CM3`: color-management pipeline control, alpha/LUT memory power, test/debug, input CSC, gamut remap, output CSC, bias/scale, degamma LUT and piecewise RAM A/B controls, regamma LUT and piecewise RAM A/B controls, HDR multiplier coefficient, range clamps, denorm, and CM output control. `CM3` continues beyond this chunk.

## Control Flow

There is no runtime control flow in this header slice. The only processing model is compile-time macro substitution:

1. A source file includes `dcn_1_0_offset.h`, normally along with matching mask/shift headers and local register-list macros.
2. Register-table or register-access macros reference these `mm...` names to produce a register offset and the matching `_BASE_IDX` value.
3. AMDGPU/DCN register helpers combine the symbolic offset with the selected base index and device-specific register access path to read or write hardware state.

The ordering in the file is still semantically useful. Macros are grouped by generated `addressBlock` comments, and repeated instances follow the hardware pipeline order: DCBUBP/HUBP resources first, then DPP resources by instance. Numeric offsets generally increase within a block and across instances, with gaps for reserved or out-of-scope registers.

## State and Data Structures

This chunk defines constants, not mutable state. The hardware state represented by these constants includes:

- HUBP/HUBPREQ surface-fetch state: framebuffer and metadata addresses, pitch, tiling, viewport geometry, VM aperture and page-table configuration, TTU/QoS watermarks, flip state, in-use addresses, blank/destination/scaler timing, and memory power status.
- HUBPRET line-read state: read-line controls, read-line values, status, interrupts, and local memory power state.
- Cursor fetch state: cursor image address, size, position, hot spot, stereo control, destination offset, and cursor-local memory power state.
- DPP top and CNVC state: DPP enable/control/debug/clocking state, input pixel format, alpha behavior, clamping, component depth, CSC mode, color-key channels, and cursor color conversion values.
- DSCL scaler state: coefficient RAM programming, mode/tap selection, viewport/recout rectangles, scale ratios, initial phase, autoscale, debug, and output-buffer power status.
- CM color-management state: input/output CSC matrices, gamut remap matrix, bias/scale, degamma/regamma LUT index/data/write masks, piecewise curve RAM A/B segments and regions, HDR multiplier, range clamp, denormalization, output control, and memory power/debug state where the complete CM block is visible.
- Perfmon state: counter controls, state, current value, high/low counter values, and miscellaneous current-value interrupt state.

The macro naming encodes hardware instances. `HUBP2`, `HUBPREQ2`, `HUBPRET2`, `CURSOR2`, `DSCL2`, `CM2`, and related `DPP_TOP2`/`CNVC_*2` macros describe one pipeline instance; the same pattern repeats for other instance numbers.

## Dependencies

This header slice depends on the outer include guard and license/header context defined at the top of `dcn_1_0_offset.h`. It also depends on consumers knowing the semantics of the generated macro naming convention.

Practical consumers usually pair these offsets with:

- Matching DCN 1.0 mask/shift headers, which define field-level bit positions for the same register names.
- AMDGPU/DC display register access macros and tables that concatenate or list `mm...` names and `_BASE_IDX` names.
- Hardware generation code or hand-maintained register lists that assume a register macro and its `_BASE_IDX` companion both exist.
- The rest of this oversized offset header, because this chunk starts and ends inside larger address-block sequences.

No symbols in this chunk call external functions or include other headers directly.

## Risks and Edge Cases

- The chunk is generated data. Manual edits are risky because a single wrong hex offset or base index can route display programming to the wrong register.
- The file contains spelling as generated from hardware names, including `PREFETCH_SETTINS` and `CURSOR_SETTINS`. Consumers may depend on those exact misspellings, so correcting them locally would be an ABI/source-compatibility break for register macros.
- The range starts mid-block at `HUBPREQ1`; a reader using only this chunk will miss earlier `HUBPREQ1` address, pitch, surface, VM, blank, and destination macros.
- The range ends mid-block at `CM3`; a reader using only this chunk will miss the following `CM3` random seed, memory power, and test-debug macros.
- Repeated instance blocks are similar but not interchangeable. Perfmon numbering is not equal to DPP/HUBP instance numbering: for example HUBP1 perfmon is `DC_PERFMON9`, DPP0 perfmon is `DC_PERFMON12`, and DPP2 perfmon is `DC_PERFMON14`.
- Numeric gaps are visible between some adjacent macro groups. Those gaps likely represent reserved or separately generated registers; code should not infer contiguous ranges unless a hardware table explicitly says so.
- Because all visible `_BASE_IDX` values are `2`, accidental use of a macro from another header generation or ASIC family might compile but target an incompatible register layout.

## Unresolved Cross-Chunk References

- Lines before 2772 contain the start of `dce_dc_dcbubp1_dispdec_hubpreq_dispdec` at line 2644 and the earlier `HUBPREQ1`/`HUBP1` register offsets. This chunk only captures the tail beginning at `mmHUBPREQ1_PREFETCH_SETTINS`.
- Lines after 5325 continue the `dce_dc_dpp3_dispdec_cm_dispdec` block with `mmCM3_CM_CMOUT_RANDOM_SEEDS`, `mmCM3_CM_MEM_PWR_CTRL`, `mmCM3_CM_MEM_PWR_STATUS`, `mmCM3_CM_TEST_DEBUG_INDEX`, and `mmCM3_CM_TEST_DEBUG_DATA`.
- Field masks, shifts, enumerated values, and access semantics for every register named here are outside this file or in separate generated headers.
- Higher-level DCN code that builds register tables from these macros is outside this chunk; the exact consumer list must be resolved by searching for individual macro names such as `mmHUBPREQ2_DCSURF_PRIMARY_SURFACE_ADDRESS`, `mmDSCL0_SCL_MODE`, or `mmCM3_CM_RGAM_CONTROL`.
- ASIC-family compatibility is not determined here. This file is specifically `dcn_1_0_offset.h`; related DCN versions may define the same symbolic names with different offsets, missing entries, or different instance counts.


### chunk_6159d7e01cec_0003 lines 5326-7971

# Chunk Research: chunk_6159d7e01cec_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_offset.h`
Line range: 5326-7971

## Scope

This chunk is a generated DCN 1.0 register-offset header slice. It contains preprocessor constants only: `mm...` register names mapped to MMIO/register offsets plus matching `..._BASE_IDX` constants for address-space selection. There are no C functions, structs, enums, or executable statements in this range.

The visible span starts in the tail of a CM3 color-management block at `mmCM3_CM_CMOUT_RANDOM_SEEDS` (`0x1082`) and ends inside the `dce_dc_dio_dp_aux1_dispdec` address block at `mmDP_AUX1_AUX_DPHY_TX_CONTROL` (`0x1f75`). Within the requested range there are 2,399 `#define` lines: 1,200 register-offset macros and 1,199 visible `_BASE_IDX` macros. The mismatch is because line 7971 includes a register macro whose paired `_BASE_IDX` is on line 7972, outside the chunk.

## APIs And Data Defined

- The chunk exports C preprocessor macro names used as the low-level register API for AMD DCN 1.0 display code.
- Every complete register entry follows the pattern `#define mmREGISTER_NAME 0x...` and `#define mmREGISTER_NAME_BASE_IDX 2` in this chunk. The base index is consistently `2` for all visible complete entries, indicating the same register base/address aperture category for these DCN display blocks.
- Address blocks visible in this range include:
  - DPP3 performance monitor tail: `DC_PERFMON15_*`.
  - MPC/MPCC composition registers: `MPCC0_*` through `MPCC3_*`, `MPC_*`, update-lock set registers for address and cursor paths, and `DC_PERFMON16_*`.
  - ABM/backlight blocks: `ABM0_*` and `ABM1_*`, including PWM levels, ambient/user/target/current duty values, ACE/HG/LS controls and histogram/result registers.
  - OPP/FMT output pixel processor blocks for pipes 0-5: `FMT0_*` through `FMT5_*`, `OPPBUF*`, `OPP_PIPE*`, CRC registers, OPP top, and `DC_PERFMON17_*`.
  - ODM and OPTC timing blocks: `ODM0_*` through `ODM5_*`, `OTG0_*` through `OTG5_*`, OPTC misc, and `DC_PERFMON18_*`.
  - DIO/display I/O blocks: DAC, DOUT I2C, generic I2C, DIO scratch/memory-power/clock/reset/interrupt registers, HPD0-HPD5 hot-plug detect registers, `DC_PERFMON19_*`, full DP AUX0 register group, and the beginning of DP AUX1.

## Control Flow

There is no direct runtime control flow. These macros become constants consumed by AMD display driver initialization tables and register-access helpers.

The implied control flow is hardware-control flow in consumers: display resource setup and per-block constructors select register tables for a DCN generation, then higher-level modules use helpers/macros such as `REG(...)`, `SF(...)`, `OPP_SF(...)`, `ABM_SF(...)`, `AUX_SF(...)`, and array forms to read or write the physical registers named here. For example, the chunk's families are referenced by DCN/DCE MPC composition code, OPP formatting code, OPTC timing code, ABM/backlight code, AUX/DDC code, HPD interrupt handling, GPIO translation, and resource setup.

## State And Data Effects

- The header itself has no state and performs no reads or writes.
- The constants define the addresses used by stateful display hardware programming. Incorrect values would redirect MMIO operations to the wrong DCN register.
- Affected hardware state categories include MPCC layer selection and blending, MPC muxing/CRC/performance counters, ABM/PWM backlight and histogram state, OPP formatting/dithering/CRC/output buffers, OTG timing/blanking/vertical interrupt/CRC/state-machine registers, DIO power/clock/reset and scratch registers, HPD interrupt/sense registers, and AUX channel control/status/data.
- Several blocks are replicated per hardware instance. Consumers rely on suffix-numbered macro families (`MPCC0..3`, `FMT0..5`, `OTG0..5`, `HPD0..5`, `DP_AUX0..1`) preserving both naming regularity and offset spacing.

## Dependencies

- The file is protected by the broader `_dcn_1_0_OFFSET_HEADER` include guard, declared near the top of `dcn_1_0_offset.h`.
- Bit-field masks and shifts are not in this chunk; consumers pair these offset macros with `dcn_1_0_sh_mask.h`.
- Direct includes of this offset header appear in DCN 1.0 IRQ, GPIO, resource, and related display modules, including `irq_service_dcn10.c`, `hw_factory_dcn10.c`, `hw_translate_dcn10.c`, `hw_translate_dcn20.c`, and `dcn10_resource.c`.
- The macro naming scheme must match downstream register-table macros in display headers such as `dcn10_mpc.h`, `dcn10_optc.h`, `dcn10_opp.h`, `dce_abm.h`, `dce_aux.h`, and IRQ/GPIO translation code.
- This chunk depends on neighboring generated offset-header chunks for register blocks that start before or continue after the requested range.

## Risks And Invariants

- This is generated hardware contract data. Manual edits are risky because the numeric values must match DCN 1.0 ASIC register maps exactly.
- The `_BASE_IDX` pairing invariant is important. Most visible registers have an immediate paired `*_BASE_IDX`; line 7971 is a chunk-boundary exception, not a source inconsistency, because its pair appears on line 7972.
- Suffix families must remain aligned. For repeated blocks, corresponding registers across instances should retain stable ordering and expected stride patterns, such as HPD base addresses `0x0, 0x20, ...`, OTG base addresses `0x0, 0x200, ...`, OPP pipe base addresses `0x0, 0x168, ...`, and DP AUX base addresses `0x0` and `0x70`.
- Macro names are public within the driver build. Renaming a register macro without updating all `REG`/field-table consumers will break compilation; changing only the numeric offset can compile but break hardware behavior.
- The header provides offsets only, not access permissions, sequencing, reset timing, or field meanings. Correct programming order is enforced in consumers and hardware specs, not here.

## Unresolved Cross-Chunk References

- The chunk begins after the start of the CM3 address block, so the full CM3 color-management register group is outside this range.
- The DP AUX1 block continues after line 7971; `mmDP_AUX1_AUX_DPHY_TX_CONTROL_BASE_IDX` and subsequent AUX1 RX/status/GTC macros are outside this chunk.
- Mask/shift definitions for all registers in this range are in `dcn_1_0_sh_mask.h`, not in this offset header range.
- Higher-level register tables and access routines that define how these offsets are used are outside this chunk.
- Validation against the authoritative ASIC register database or generator is not visible here.


### chunk_003b397e71c4_0004 lines 7972-10481

# Chunk Research: chunk_003b397e71c4_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_offset.h`
Line range: 7972-10481

## Scope

This chunk is a generated-style slice of the DCN 1.0 register offset header. It defines MMIO register offset macros and matching `_BASE_IDX` macros for display I/O blocks. There are no functions, structs, enums, storage objects, or executable statements in this range.

The range contains 2,426 `#define` lines: 1,213 register offset macros and 1,213 matching `_BASE_IDX` macros. Every visible `_BASE_IDX` value is `2`, which indicates these registers are addressed through the same SOC15 register base segment expected by DCN display code.

The chunk begins in the middle of `dce_dc_dio_dp_aux1_dispdec`, continues through AUX2-AUX6, covers DIG0-DIG6 and DP0-DP6, includes most of the global DCIO block, and ends immediately after the first two register macros of `dce_dc_dcio_dcio_chip_dispdec`.

## APIs And Data Defined

This header exports preprocessor constants used by AMDGPU DCN 1.0 code to form register addresses. The API surface is the macro naming convention:

- `mm<REGISTER>`: register offset within the relevant ASIC register base segment.
- `mm<REGISTER>_BASE_IDX`: base-index selector paired with the offset; all visible values are `2`.

Major register families in this range:

- Partial `DP_AUX1` tail: `AUX_DPHY_RX_CONTROL0/1`, TX/RX status, and GTC sync status/error registers. Earlier `DP_AUX1` control/data registers are before this chunk.
- Complete `DP_AUX2` through `DP_AUX6` blocks: each has 17 register offsets covering AUX control, software control/status/data, LS status/data, DPHY TX/RX controls/status, and GTC sync status/error handling.
- `DIG0` through `DIG6` blocks: each instance has 82 register offsets covering digital front-end control, output CRC, test/random patterns, FIFO status, HDMI packet/control/status registers, AFMT audio/infoframe/generic packet registers, digital back-end enable/control, TMDS controls, version/lane enable, and AFMT VBI controls.
- `DP0` through `DP6` blocks: each instance has 69 register offsets covering DisplayPort link control, pixel format, MSA colorimetry/misc/timing/VBID, stream control, DPHY training/symbol/scrambler/CRC controls, secondary data packet controls, audio M/N readback/programming, MST/MSE rate and slot allocation controls, HBR2 pattern controls, MSA timing parameters, MSO/DSC controls, debug bus control, and late secondary-packet controls.
- Global `dce_dc_dcio_dcio_dispdec` block: DC generic/refclk/debug registers; UNIPHY A-G link and channel crossbar controls; DCIO write-command delay, pin straps, DVO data config, LVTMA power sequencing, backlight PWM controls, genlock/swaplock pad controls, clock/soft-reset/DPHY select; UNIPHY and AUX impedance calibration; DPCS TX/RX interrupts; DCIO semaphores 0-7; and USB-C flip enable selection.
- Start of `dce_dc_dcio_dcio_chip_dispdec`: `mmDC_GPIO_GENERIC_MASK` and `mmDC_GPIO_GENERIC_A`; the remaining GPIO chip block is outside this chunk.

The repeated DIG/DP instance offsets follow a regular stride pattern. For example, DIG front-end starts at `mmDIG0_DIG_FE_CNTL` `0x2068`, then `mmDIG1_DIG_FE_CNTL` `0x2168`, through `mmDIG6_DIG_FE_CNTL` `0x2668`. DP link control similarly runs from `mmDP0_DP_LINK_CNTL` `0x2108` through `mmDP6_DP_LINK_CNTL` `0x2708`.

## Control Flow

There is no runtime control flow in this chunk. The preprocessor also has no conditionals or include-guard logic within the requested range. The only ordering is the generated register-map order:

1. Finish the already-open AUX1 block.
2. Define complete AUX2-AUX6 blocks.
3. Alternate complete DIGn and DPn blocks for n = 0 through 6.
4. Define the global DCIO block.
5. Start the DCIO chip GPIO block.

Runtime control flow lives in consumers that include this header and choose which link/encoder/AUX/DCIO instance to program.

## State And Data Effects

This chunk has no direct state effects. It does not allocate memory, read hardware, write hardware, take locks, or mutate driver state.

The constants indirectly control hardware state when consumer code passes these macros to register read/write helpers. Mistakes in this range would affect:

- AUX transactions and AUX DPHY programming for DP AUX instances 1-6.
- HDMI packet generation, AFMT audio/infoframe generation, TMDS programming, DIG lane enablement, and digital front/back-end controls for seven DIG instances.
- DisplayPort link setup, stream enablement, DPHY link training, CRC/debug, MST/MSE slot/rate programming, DSC/MSO controls, and secondary packet emission for seven DP instances.
- Global display I/O functions such as UNIPHY routing, DCIO resets, reference clocks, backlight PWM, panel power sequencing, impedance calibration, DPCS interrupts, semaphores, and USB-C flip selection.

Because these are offset macros rather than field masks, consumers depend on the invariant that each `mm*` value identifies the correct register address for the matching field layout in `dcn_1_0_sh_mask.h`.

## Dependencies

Visible and inferred dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_sh_mask.h` provides the field shift/mask definitions for the registers whose offsets are defined here.
- DCN 1.0 display code includes this header directly, including `display/dc/irq/dcn10/irq_service_dcn10.c`, `display/dc/gpio/dcn10/hw_factory_dcn10.c`, `display/dc/gpio/dcn10/hw_translate_dcn10.c`, and `display/dc/resource/dcn10/dcn10_resource.c`.
- Some newer GPIO translation code also includes this DCN 1.0 offset header, such as `display/dc/gpio/dcn20/hw_translate_dcn20.c`, so these symbols may be reused as a compatibility baseline beyond the original DCN 1.0 path.
- Register helper macros in AMD display code rely on the `mm` prefix and `_BASE_IDX` pairing to build register descriptors and call SOC15 register accessors.
- SOC15 IP base definitions provide the higher-level base address associated with base index `2`; this header supplies only per-register offsets.
- Hardware register database generation is an external dependency. The file is structured as generated register metadata, and local source alone does not prove that an offset matches silicon documentation.

## Risks And Invariants

- Boundary risk: line 7972 is a `_BASE_IDX` macro for `mmDP_AUX1_AUX_DPHY_TX_CONTROL`, whose offset is before the requested range. A report or tool that treats this chunk as self-contained will see a base-index macro without its paired offset.
- Boundary risk: line 10481 defines `mmDC_GPIO_GENERIC_A`, but its `_BASE_IDX` and the rest of the `dce_dc_dcio_dcio_chip_dispdec` GPIO block are after this range.
- The one-to-one pairing between `mm<REGISTER>` and `mm<REGISTER>_BASE_IDX` is an important generated-header invariant. Within the visible range there are 1,213 offsets and 1,213 base-index macros, but two pairs cross chunk boundaries.
- All visible `_BASE_IDX` values are `2`. Changing one value independently would route a register access through the wrong register base even if the offset value remained correct.
- The DIG and DP blocks are highly repetitive across instances 0-6. Copy/paste or generation errors can be subtle because most names differ only by instance number and the offsets follow regular strides.
- DP/AUX/DIG registers include control, status, interrupt, DPHY, clocking, audio, packet, and training surfaces. Wrong offsets can cause failed display bring-up, bad link training, corrupted HDMI/DP packets, stale status polling, or writes to unrelated display hardware.
- DCIO registers are global rather than per-link. Incorrect offsets for `DCIO_SOFT_RESET`, `DCIO_DPHY_SEL`, impedance calibration, semaphores, or UNIPHY crossbar/link controls could affect multiple display outputs at once.
- Offset headers must stay synchronized with the matching shift/mask header and with instance tables in DCN resource, GPIO, link, and IRQ code. A correct field mask with an incorrect offset is still a hardware programming bug.
- Macro namespace is global after inclusion. Including incompatible ASIC-family offset headers in the same translation unit can create duplicate macro definitions or silently select wrong offsets.

## Unresolved Cross-Chunk References

- The beginning of `dce_dc_dio_dp_aux1_dispdec`, including `mmDP_AUX1_AUX_CONTROL` through `mmDP_AUX1_AUX_DPHY_TX_CONTROL`, is before this chunk.
- `mmDP_AUX1_AUX_DPHY_TX_CONTROL_BASE_IDX` appears at the first line of this chunk, but its offset macro is immediately before the range.
- The remainder of `dce_dc_dcio_dcio_chip_dispdec` follows this chunk, beginning with the missing `_BASE_IDX` for `mmDC_GPIO_GENERIC_A` and continuing through DDC/GPIO-related registers.
- The file-level include guard, license header, earlier register blocks, later GPIO blocks, and final `#endif` are outside this range.
- Bit-level semantics for all visible offsets require `dcn_1_0_sh_mask.h`; this offset chunk alone cannot identify field widths, write-one-to-clear bits, status-only bits, or reserved fields.
- Actual register sequencing requirements, polling loops, delays, and lock ordering live in consumer driver code and hardware documentation, not in this macro-only header slice.


### chunk_bec1e56f0f52_0005 lines 10482-13115

# Chunk Research: chunk_bec1e56f0f52_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_offset.h`
Line range: 10482-13115

## Scope and Role

This chunk is a generated-style hardware register offset header slice for AMD DCN 1.0 display hardware. It does not define executable code, structs, enums, or callable APIs. Its exported interface is a large set of C preprocessor constants consumed by display driver code to compute MMIO register addresses and indexed-register selectors.

Within this line range there are 2,405 `#define` entries:

- 1,304 offset or indexed-register constants.
- 1,101 matching `_BASE_IDX` constants for MMIO register address calculation.

The constants in this chunk cover DCIO GPIO, DAC, UNIPHY, COMBOPHY, ZCAL, VGA indexed registers, and Azalia/HD-audio endpoint indexed registers.

## Public API Surface

The visible API consists of macro names and numeric values. Consumers include this header together with `dcn_1_0_sh_mask.h` and SoC base-address headers, then use local helper macros such as:

- `BASE(mmREG_BASE_IDX) + mmREG` for MMIO registers.
- `REG(name)` and `REGI(name, block, id)` in GPIO and resource code.
- `SR`, `SRI`, and similar initializer macros in DCN resource tables.
- `ix...` constants as indexed-register addresses where the access path is not a direct `mm...` MMIO offset.

Representative visible macro families:

- `mmDC_GPIO_*`: GPIO register offsets for generic GPIO, DVO data, DDC1-DDC6, DDCVGA, SYNCA, GENLK, HPD, PWRSEQ, I2C pad, I2S/SPDIF, AUX control, RX enable, and pullup enable.
- `mmDAC_MACRO_CNTL_RESERVED*`: DAC reserved macro-control offsets.
- `mmDCIO_UNIPHY{0..3}_UNIPHY_MACRO_CNTL_RESERVED{0..159}`: large reserved-control regions for four UNIPHY instances.
- `mmDC_COMBOPHYCMREGS{0..3}_*`: common COMBOPHY fuse, TX control, lane reset/power-management, ZCAL, margin/deemphasis, and RFU offsets.
- `mmDC_COMBOPHYTXREGS{0..3}_*LANE{0..3}`: per-lane TX command, global, margin/deemphasis, and RFU offsets.
- `mmDC_COMBOPHYPLLREGS{0..3}_*`: PLL frequency, bandwidth, calibration, loop, observe, DFT, VREG, and wrap-control offsets.
- `mmZCAL_*` and `mmCOMP_EN_*`: ZCAL and compensation-control offsets.
- `ixSEQ*`, `ixCRT*`, `ixGRA*`, `ixATTR*`: VGA sequencer, CRT controller, graphics, and attribute indexed-register selectors.
- `ixAZALIA_*`: Azalia codec converter, pin-control, descriptor, sink-info, CRC, and input endpoint indexed-register selectors.

## Address Blocks in This Chunk

The chunk starts in the middle of the previous address block. Lines 10482-10626 continue `dce_dc_dcio_dcio_chip_dispdec` content visible just before the requested range, beginning at `mmDC_GPIO_GENERIC_A_BASE_IDX` and ending at `mmDC_GPIO_PULLUPEN_BASE_IDX`.

Address blocks fully or partly visible in the requested range:

- `dce_dc_dcio_dcio_dac_dispdec`, base `0x0`: DAC reserved macro-control offsets.
- `dce_dc_dcio_dcio_uniphy0_dispdec`, base `0x0`: UNIPHY0 reserved macro-control offsets.
- `dce_dc_combophy_dc_combophycmregs0_dispdec`, base `0x0`: COMBOPHY common registers for instance 0.
- `dce_dc_combophy_dc_combophytxregs0_dispdec`, base `0x0`: COMBOPHY TX lane registers for instance 0.
- `dce_dc_combophy_dc_combophypllregs0_dispdec`, base `0x0`: COMBOPHY PLL registers for instance 0.
- The same UNIPHY/COMBOPHY common/TX/PLL pattern repeats for instance 1 at base `0x360`, instance 2 at base `0x6c0`, and instance 3 at base `0xa20`.
- `dce_dc_dcio_dcio_zcal_dispdec`, base `0x0`: ZCAL reserved macro-control offsets.
- `dce_dc_zcal_dc_zcalregs_dispdec`, base `0x0`: compensation-enable and fuse offsets.
- `vga_vgaseqind`, `vga_vgacrtind`, `vga_vgagrphind`, and `vga_vgaattrind`, base `0x0`: VGA indexed-register selectors.
- `azendpoint_f2codecind`, base `0x0`: Azalia output converter and pin-control indexed registers.
- `azendpoint_descriptorind`, base `0x0`: audio descriptor indexed registers.
- `azendpoint_sinkinfoind`, base `0x0`: sink manufacturer/product/description indexed registers.
- `azf0controller_azinputcrc0resultind`, `azf0controller_azinputcrc1resultind`, `azf0controller_azcrc0resultind`, and `azf0controller_azcrc1resultind`, base `0x0`: per-channel CRC result indexed registers.
- `azinputendpoint_f2codecind`, base `0x0`: input converter and input pin-control indexed registers. This block continues beyond line 13115.

## Control Flow

There is no runtime control flow in this chunk. All behavior is compile-time macro substitution.

The practical control flow appears in consumers:

- GPIO translation code switches on computed offsets such as `REG(DC_GPIO_DDC1_A)` or `REG(DC_GPIO_HPD_A)` to map MMIO offsets and bit masks to logical GPIO IDs.
- GPIO factory code builds static DDC, HPD, and generic GPIO register tables from these offsets.
- DCN resource construction code uses the offset constants to initialize hardware block register tables.

Those consumers rely on this header being self-consistent: each `mm...` offset used with `REG` must have a matching `mm..._BASE_IDX`, and bitfield names must match the companion shift/mask header.

## State Model

This chunk carries no mutable software state. Its constants describe hardware state locations.

Important state encoded by the constants:

- GPIO line state/control registers use suffixes such as `_MASK`, `_A`, `_EN`, and `_Y`, corresponding to mask/control, asserted/input/output-control style views used by GPIO helpers.
- Multiple DDC lines and HPD lines are represented as separate fixed offsets.
- Four physical link/PHY instances are represented by repeated UNIPHY and COMBOPHY instance prefixes with base-address comments stepping by `0x360`.
- COMBOPHY TX state is per lane through `LANE0` through `LANE3` variants.
- VGA and Azalia sections use `ix` selectors, implying state is reached through indexed register mechanisms rather than direct MMIO constants.

## Dependencies

Direct local dependency context:

- The header guard and copyright are outside this chunk at the top of the file.
- Companion field definitions are in `dcn_1_0_sh_mask.h`; offsets alone are insufficient for read/modify/write bitfield operations.
- Consumers combine `_BASE_IDX` values with SoC segment-base macros from headers such as `soc15_hw_ip.h` and `vega10_ip_offset.h`.

Observed include consumers in the AMD display tree include:

- `display/dc/gpio/dcn10/hw_factory_dcn10.c`
- `display/dc/gpio/dcn10/hw_translate_dcn10.c`
- `display/dc/gpio/dcn20/hw_translate_dcn20.c`
- `display/dc/resource/dcn10/dcn10_resource.c`
- `display/dc/irq/dcn10/irq_service_dcn10.c`

This chunk also mirrors naming and value patterns found in other generated ASIC register headers for later DCN/DCE versions, so accidental edits may break shared macro-table assumptions even when direct textual references are hard to grep.

## Risks

- Register offset drift is high impact. Any wrong numeric value can send the driver to the wrong hardware register while still compiling cleanly.
- `_BASE_IDX` constants are part of the address calculation contract. Missing or incorrect `_BASE_IDX` values can miscompute the absolute MMIO address even when the offset value is correct.
- This chunk begins and ends mid-address-block context. A merger must preserve continuity with the previous GPIO block and the following Azalia input endpoint block.
- Many UNIPHY and COMBOPHY symbols are reserved or RFU-style names. They may be generated from hardware descriptions and should not be renamed for readability; consumers or out-of-tree diagnostics may still depend on exact names.
- Repeated instance patterns make copy/paste or generation mistakes difficult to spot. Instance 0/1/2/3 blocks should be validated as patterned offsets rather than reviewed as unrelated constants.
- `ixAZALIA_F2_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR` and `ixAZALIA_F2_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR_DATA` share the same visible value `0x3776`; this may be intentional aliasing, but a merge report should flag it as an alias rather than assuming uniqueness.
- The many blank `// base address: 0x0` entries between the VGA and Azalia sections appear to represent empty generated address blocks. Removing them may not affect compilation but would lose generator/source-map context.

## Unresolved Cross-Chunk References

- The first visible line is `mmDC_GPIO_GENERIC_A_BASE_IDX`; its paired `mmDC_GPIO_GENERIC_A` definition and the `dce_dc_dcio_dcio_chip_dispdec` address-block marker are in the previous chunk.
- The `azinputendpoint_f2codecind` block starts at line 13100 and continues beyond line 13115, so the full input endpoint pin-control/register surface must be completed by the next chunk.
- The file-level report should reconcile this chunk with the top-level header guard and any trailing `#endif` outside this range.
- Field-level semantics for the registers named here require the companion `dcn_1_0_sh_mask.h`; this chunk only provides offsets and indexed selectors.
- Runtime use should be reconciled with macro-list headers such as GPIO/DDC/HPD register-list definitions and DCN resource tables, because those consumers build concrete register tables indirectly through preprocessor expansion.


### chunk_2eb0d03b4615_0006 lines 13116-14114

# Chunk Research: chunk_2eb0d03b4615_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_offset.h`
Line range: 13116-14114

## Scope

This chunk is the final segment of a generated AMD DCN 1.0 register-offset header. It contains C preprocessor constants for Azalia/HD-audio indirect register indices and ends with the file's closing `#endif`. There are no functions, structs, variables, inline helpers, executable statements, loops, or branches.

The range starts inside the `azinputendpoint_f2codecind` address block that began before this chunk. It then covers the complete visible `azroot_f2codecind` root/function block, all visible `azf0stream0..15_streamind` stream blocks, all visible `azf0endpoint0..7_endpointind` output endpoint blocks, and all visible `azf0inputendpoint0..7_inputendpointind` input endpoint blocks.

## API Surface

The exported API is a set of `#define` names in the `ix*` namespace. Consumers include this header and pass these constants to AMDGPU/DCN register access helpers as indirect register indices.

Visible macro families:

- `ixAZALIA_F2_CODEC_INPUT_*`: tail of a function-2 input endpoint codec block, including multichannel enables, HBR, LPIB snapshot/value/timer, input status, infoframe, channel status, and input-pin capability parameter offsets.
- `ixAZALIA_F2_CODEC_ROOT_*` and `ixAZALIA_F2_CODEC_FUNCTION_*`: root/function-level codec parameter and control offsets for vendor/device ID, revision ID, subordinate node counts, power state, subsystem ID response words, converter synchronization, reset, group type, supported size/rates, stream formats, and power states.
- `ixAZF0STREAM0_*` through `ixAZF0STREAM15_*`: sixteen repeated stream-indirect blocks. Each block exports five offsets: FIFO size control, latency counter control, worst-case latency count, cumulative latency count, and cumulative request count.
- `ixAZF0ENDPOINT0_*` through `ixAZF0ENDPOINT7_*`: eight repeated output endpoint-indirect blocks. Each block exports converter parameter/control offsets, pin parameter/control offsets, audio descriptor offsets 0-13, sink info offsets 0-8, multichannel and HBR/lipsync controls, hot-plug and unsolicited-response controls, channel-status override offsets, LPIB and format/coding status offsets, wireless display identification, remote keepalive, and audio enable/disable/format interrupt status offsets.
- `ixAZF0INPUTENDPOINT0_*` through `ixAZF0INPUTENDPOINT7_*`: eight repeated input endpoint-indirect blocks. Each block exports input converter parameter/control offsets and input pin parameter/control offsets for unsolicited response, input pin sense, widget control, multichannel enables, HBR, channel allocation, hot plug, forced unsolicited response, default configuration, LPIB snapshot/value/timer, input status, and infoframe.

All address-block comments in this range show `base address: 0x0`, so the values are relative indices for their selected indirect block rather than standalone MMIO byte addresses.

## Control Flow

There is no software control flow in this chunk. The preprocessor only publishes numeric constants.

The implied consumer flow is:

1. Select the correct Azalia/DCN indirect register aperture or endpoint block in driver code.
2. Use one of these `ix*` constants as the indirect register index.
3. Read or write the corresponding hardware register through AMDGPU display/audio register helpers.
4. For packed fields, pair these offsets with companion shift/mask headers and `REG_GET_FIELD` or `REG_SET_FIELD` style macros.

The repeated stream and endpoint blocks imply instance-based driver logic outside this file: stream number, output endpoint number, or input endpoint number is selected by choosing the matching macro family. This header does not provide arrays or calculation helpers for deriving endpoint offsets programmatically.

## State And Side Effects

The macros themselves create no runtime state and have no direct side effects. They affect compilation by defining symbolic names for hardware register indices.

When used by driver code, these constants address hardware state such as:

- Azalia codec identity, revision, subordinate node counts, power state, converter synchronization, and reset.
- Stream FIFO sizing, latency counters, cumulative latency, and cumulative request counters for streams 0-15.
- Output endpoint converter format, stream/channel IDs, digital converter state, stripe/ramp/GTC controls, audio descriptors, sink information, hot-plug audio enablement, unsolicited responses, multichannel mode, channel-status overrides, LPIB snapshots, coding/format state, keepalive, and audio interrupt status.
- Input endpoint converter format, stream/channel IDs, digital converter state, input pin presence/status, multichannel and HBR settings, channel allocation, hot-plug/unsolicited response controls, LPIB status, input status control, and infoframe state.

Correctness depends on the driver using the proper indirect address/data path and preserving unrelated register fields during read-modify-write operations. This offset header does not encode read-only/write-only semantics, write-one-to-clear bits, reset values, power-domain requirements, polling rules, or ordering constraints.

## Dependencies

Primary dependencies visible from this chunk:

- Companion DCN 1.0 shift/mask headers, especially the matching `dcn_1_0_sh_mask.h`, are needed to interpret fields inside the registers named here.
- AMDGPU/DCN register access infrastructure is needed to map `ix*` indices to actual indexed register reads and writes.
- Hardware register database/specification is the authority for reset values, legal field values, access permissions, and sequencing.
- Adjacent chunks of this same file are required for the include guard opening, earlier DCN register offset groups, and the beginning of the `azinputendpoint_f2codecind` block.

The visible address-block names are metadata for generated register tables. They are not C symbols, but they document which indirect register namespace each group belongs to.

## Risks And Invariants

- Boundary incompleteness: line 13116 starts after earlier `azinputendpoint_f2codecind` offsets such as converter controls and channel allocation, so this chunk only sees that block's tail.
- The file ends at line 14114 with `#endif`; any file-level include guard name and generation banner are outside this chunk.
- Repetition is intentional. Stream blocks 0-15 use the same five local offsets, output endpoint blocks 0-7 use the same 71-offset layout, and input endpoint blocks 0-7 use the same 23-offset layout.
- Identical numeric offsets across endpoint instances are expected because each instance is selected through its own indirect block. Treating the values as globally unique MMIO addresses would be wrong.
- Macro names are long and similar. Mixing `AZF0ENDPOINT*` output macros with `AZF0INPUTENDPOINT*` input macros, or using the wrong endpoint number, can compile cleanly while addressing the wrong hardware register.
- Generated-header edits are high risk: a wrong constant silently changes low-level display-audio hardware programming and is unlikely to be caught by type checking.
- The `ix*` prefix indicates register indices only; bit masks and shifts are intentionally absent from this offset header.

## Unresolved Cross-Chunk References

- Previous chunk is needed for the start of the `azinputendpoint_f2codecind` address block and for the macros immediately before `ixAZALIA_F2_CODEC_INPUT_PIN_CONTROL_MULTICHANNEL0_ENABLE`.
- Earlier chunks are needed for the file-level include guard opening, licensing/generation context, and other DCN 1.0 register offset namespaces.
- Companion shift/mask chunks are needed to map each offset to individual bit fields and to understand read-modify-write field composition.
- Driver implementation outside this header is needed to identify which Azalia/DCN register helpers consume these constants, how endpoint instances are selected, and which status/interrupt registers require explicit acknowledgement.

