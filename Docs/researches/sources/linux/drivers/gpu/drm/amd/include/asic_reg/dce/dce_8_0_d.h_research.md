# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_8_0_d.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_a5d42c146cf3_0001: lines 1-3029
- chunk_e3eea3978db0_0002: lines 3030-5712

## Synthesized Findings

### chunk_a5d42c146cf3_0001 lines 1-3029

# Chunk Research: chunk_a5d42c146cf3_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_8_0_d.h`  
Line range: 1-3029

## Scope And Purpose

This chunk is the opening portion of the generated DCE 8.0 register-address header. It contains the license block, include guard `DCE_8_0_D_H`, and approximately 3,004 preprocessor constants mapping AMD display-engine register symbolic names to numeric register offsets or indirect indexes. There are no functions, structs, enums, runtime branches, or data objects; the public surface is entirely C preprocessor API.

The constants are consumed by AMDGPU display code through register access helpers/macros that expect `mm*` names for MMIO register offsets and `ix*` names for indexed debug or indirect registers. This file supplies addresses only; bit fields, masks, and shifts are expected in companion `_mask.h` or similarly named register headers outside this chunk.

## API Surface

- `mmPIPE[0-5]_PG_*`, `mmDC_PGFSM_*`, and `mmDCPG_TEST_DEBUG_*` expose display pipe power-gating and debug register offsets near lines 27-50.
- `mmBL1_PWM_*` and `mmDC_ABM1_*` define backlight PWM and adaptive backlight management registers, including ambient/user/target/current duty cycle controls and histogram/luma sampling results.
- `mmCRTC_*` and `mmCRTC[0-5]_*` define timing-generator and scanout-control aliases. The unqualified symbol maps to CRTC0, while the numbered symbols map the same logical register across CRTC instances 0-5. Covered registers include timing totals, blank/sync windows, vertical total interrupts, triggers, stereo, snapshots, test patterns, master update locking, overscan/blank/black colors, vertical interrupts, CRC windows/data, external timing sync, static screen, GSL, and debug index/data.
- `mmDAC_*` defines DAC output, CRC, autodetect, power, comparator, DFT, FIFO, and reserved macro control addresses.
- `mmPERFCOUNTER_*`, `mmPERFMON_*`, and `mmDC_PERFMON[0-9]_*` expose display performance counter/perfmon registers. Instances span global low offsets and CRTC/DCP adjacent blocks.
- `mmDCCG_*`, `mmDP_DTO*`, `mmCRTC[0-5]_PIXEL_RATE_CNTL`, and `mmDCCG_PLL[0-3]_*` define display clock-generation, clock enable/reset, DTO, audio DTO, debug, and PLL register offsets.
- `mmDMIF_*`, `mmPIPE[0-5]_ARBITRATION_CONTROL3`, `mmPIPE[0-5]_MAX_REQUESTS`, `mmPIPE[0-5]_DMIF_BUFFER_CONTROL`, `mmMCIF_*`, and `mmDCI_*` define display memory interface, memory client interface, arbitration, VMID, buffer manager, XDMA interface, clock, memory power, RBBMIF, and debug registers. `ixDMIF_DEBUG02_CORE*` and `ixIDDCCIF*_DBG_*` are indirect debug indexes.
- `mmDC_*`, `mmDCO_*`, `mmDCIO_*`, `mmDC_GPIO_*`, `mmUNIPHY*`, `mmPHY_AUX_CNTL`, `mmDVO_*`, `mmLVTMA_*`, and `mmBL_PWM_*` define DCIO/output PHY, GPIO/DDC/HPD/power-sequence, impedance calibration, panel power/backlight, timing generator pads, GPU timer, debug bus, and transmitter PHY offsets.
- `mmUNIPHY_*` with `mmDCIO_UNIPHY[0-6]_*` aliases maps logical UNIPHY controls to seven physical UNIPHY instances. This includes TX controls, power, PLL dividers, spread-spectrum, data synchronization, reg test, and test output registers.
- `mmGRPH_*`, `mmOVL_*`, `mmPRESCALE_*`, `mmINPUT_CSC_*`, `mmOUTPUT_CSC_*`, `mmCOMM_MATRIX*`, `mmDENORM_*`, `mmOUT_*`, `mmKEY_*`, `mmDEGAMMA_*`, `mmGAMUT_REMAP_*`, `mmDCP_*`, `mmCUR*`, `mmDC_LUT_*`, `mmDCP_CRC_*`, `mmREGAMMA_*`, `mmVGA*`, `mmDCP_DEBUG*`, `mmALPHA_CONTROL`, and `mmGRPH_XDMA_*` define DCP plane/scaler/color/cursor/LUT/CRC/debug/XDMA addresses. As with CRTC, unqualified aliases map to DCP0 and `mmDCP[0-5]_*` provide per-instance offsets.
- `mmDIG_*`, `mmDIG[0-6]_*`, `mmHDMI_*`, and `mmAFMT_*` begin the digital encoder, HDMI, and audio-format register group. This chunk reaches `mmDIG5_AFMT_ISRC2_0` at line 3029; DIG6 for that same register and the rest of the AFMT/DIG table continue into the next chunk.

## Control Flow

There is no executable control flow. The only preprocessor flow is the include guard:

- Lines 24-25 open `#ifndef DCE_8_0_D_H` / `#define DCE_8_0_D_H`.
- The closing `#endif` is outside this chunk, so consumers only see a complete guarded header when all later chunks are present in the real file.

Semantic "flow" is generated-table ordering by display hardware block. The chunk starts with power/backlight/ABM definitions, proceeds through CRTC timing blocks, DAC and perfmon, DCCG/PLL/DMIF/MCIF/DCIO/UNIPHY, then DCP plane/color/cursor/LUT blocks, and finally enters DIG/HDMI/AFMT.

## State And Data Model

The chunk contributes no mutable C state. Its state model is a static namespace of integer constants:

- `mm*` constants represent MMIO register offsets used by low-level read/write helpers.
- `ix*` constants represent indexed debug/indirect register selector values used with corresponding debug index/data registers.
- Instance aliases are generated by address stride. For example, CRTC0 is based around `0x1bxx`, CRTC1 around `0x1exx`, CRTC2 around `0x41xx`, CRTC3 around `0x44xx`, CRTC4 around `0x47xx`, and CRTC5 around `0x4axx`. DCP instances similarly use `0x1axx`, `0x1dxx`, `0x40xx`, `0x43xx`, `0x46xx`, and `0x49xx`; DIG uses seven instances including `0x4exx`; UNIPHY includes a seventh high-offset instance around `0x4dfx`.
- Unqualified block names such as `mmCRTC_H_TOTAL`, `mmGRPH_ENABLE`, `mmUNIPHY_TX_CONTROL1`, and `mmDIG_FE_CNTL` alias instance 0. Code that intends to address a nonzero pipe must use the numbered alias or a higher-level indexed address table.

## Dependencies And Integration

This header depends only on the C preprocessor. It does not include other headers and does not declare types.

Downstream dependencies are implicit:

- Register access code must agree that these numeric constants are DCE 8.0 offsets, not byte addresses unless the local access macro documents that convention.
- Companion bitfield headers are needed to interpret register contents safely.
- Generated register tables in other AMDGPU files may use these symbols to build per-ASIC register lists. The aliasing convention is part of that contract.
- Debug/indexed registers require paired use of `*_TEST_DEBUG_INDEX`/`*_TEST_DEBUG_DATA` or block-specific index/data registers; this chunk supplies both direct MMIO endpoints and some `ix*` selector values.

## Risks

- Because this is a generated hardware register map, a single wrong constant silently redirects MMIO to the wrong register. That can cause display misprogramming, hangs, corrupted scanout, or power-management faults.
- Unqualified aliases are convenient but risky in multi-pipe code: using `mmCRTC_*`, `mmGRPH_*`, or `mmDIG_*` where an instance-specific register is required will target instance 0.
- The chunk has no type safety. All symbols are plain macros, so namespace collisions or accidental arithmetic misuse are caught only by build failures or hardware behavior.
- The line range ends mid-family at `mmDIG5_AFMT_ISRC2_0`; isolated analysis of this chunk cannot validate the full DIG/AFMT register sequence or include-guard closure.
- `ix*` and `mm*` constants are visually similar but used through different access mechanisms. Mixing indexed selector constants with MMIO offsets is a plausible integration error.

## Unresolved Cross-Chunk References

- The include guard closure and any trailing declarations/macros are in later lines.
- DIG/HDMI/AFMT definitions continue after line 3029, starting with `mmDIG6_AFMT_ISRC2_0` and further `AFMT_ISRC2_*`/audio packet or encoder registers.
- Bit masks, shifts, reset values, and field-level semantics are not present in this `_d.h` chunk and must be reconciled with companion DCE 8.0 mask/header chunks.
- Consumers that map logical pipes/connectors to CRTC, DCP, DIG, UNIPHY, DMIF, or perfmon instances are outside this chunk; this report can identify address patterns but not policy for choosing instances.


### chunk_e3eea3978db0_0002 lines 3030-5712

# Chunk Research: chunk_e3eea3978db0_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_8_0_d.h`
Line range: 3030-5712

## Purpose And Format

This chunk is the final 2683 lines of the AMD DCE 8.0 register-address header. It is not executable code; it is a compile-time address map used by AMDGPU and DC display code to name memory-mapped registers and indexed-register offsets.

The range contains 2681 `#define` records, split into:

- 2318 `mm*` macros for direct memory-mapped register addresses.
- 363 `ix*` macros for indexed register selectors or indirect codec/VGA/AUX offsets.
- One closing include guard at line 5712: `#endif /* DCE_8_0_D_H */`.

The chunk starts mid-family at line 3030 with `mmDIG6_AFMT_ISRC2_0`, while the generic `mmAFMT_ISRC2_0` and lower DIG aliases are in the preceding chunk. It then continues through audio/HDMI formatting, DisplayPort, AUX, display microcontroller, DVO/FBC/FMT/LB/SCL/VGA/DMIF/Azalia/BLND/SI/CNV/SISCL/XDMA register blocks and reaches file end.

## API Surface Visible In This Chunk

The visible API surface is a large set of preprocessor constants. Downstream code includes this header and passes these constants to AMD register access helpers such as `RREG32`, `WREG32`, `dm_read_reg`, `dm_write_reg`, or DC register-table macros. The macros provide stable symbolic names for DCE 8.0 hardware addresses; they do not provide bit masks, shifts, accessors, or type safety.

Major register families in this chunk include:

- AFMT/HDMI/DIG/TMDS/LVDS output formatting: `mmAFMT_*`, `mmHDMI_*`, `mmDIG*_AFMT_*`, `mmDIG*_HDMI_*`, `mmDIG_BE_*`, `mmTMDS_*`, `mmLVDS_DATA_CNTL`, and `mmDIG_LANE_ENABLE` cover infoframes, ISRC/AVI/MPEG/generic packets, HDMI audio clock regeneration, audio status/control, TMDS control characters, digital backend enablement, and lane enablement.
- Display output common registers: `mmDOUT_SCRATCH*`, HPD status/control/filter registers for HPD1-HPD6, DDC and generic I2C registers, display interrupt status continuation registers, DOUT power/timer/test-debug registers, and stereo sync selection.
- DP AUX indexed debug selectors: `ixDP_AUX1_DEBUG_*` through `ixDP_AUX6_DEBUG_*` expose per-AUX debug indices with channel-specific numeric ranges.
- DMCU register block: `mmDMCU_*`, `mmDC_DMCU_SCRATCH`, master/slave communication registers, and perfmon interrupt mask/status registers define display microcontroller firmware loading, memory access, interrupts, event triggers, clock gating, and host/uC mailbox state.
- DisplayPort stream/link blocks: `mmDP_*` plus `mmDP0_` through `mmDP6_` aliases cover link control, pixel format, MSA/colorimetry/timing, video M/N, DPHY training/symbol/scramble/CRC, secondary-data framing/audio/timestamp packets, MST rate/allocation controls, and DP test-debug index/data.
- AUX channel blocks: `mmAUX_*` plus `mmDP_AUX0_` through `mmDP_AUX5_` aliases define control, arbitration, interrupt/status/data, DPHY TX/RX, and GTC sync registers.
- DVO and FBC: `mmDVO_*` exposes digital video output control/status/CRC registers; `mmFBC_*` exposes framebuffer compression control, status, debug, LUT, and CSM region registers.
- FMT output formatter instances: `mmFMT_*` plus `mmFMT0_` through `mmFMT5_` aliases cover component clamp, dynamic expansion, control, forced output data, bit depth, dithering seeds/patterns, CRC, debug, and test-debug registers.
- LB line-buffer instances: `mmLB_*` plus `mmLB0_` through `mmLB5_` aliases cover data format, memory sizing/control, vertical counters/status, vblank/vline interrupts, sync reset, keyer colors, buffer urgency/status, MVP-related controls, debug, and test-debug registers.
- MVP shared block: `mmMVP_*` covers multi-view/flip FIFO/control/status, keyer, CRC, receive counters, debug, and test-debug registers.
- SCL scaler instances: `mmSCL_*` plus `mmSCL0_` through `mmSCL5_` aliases cover coefficient RAM selection/data, mode/tap/control, bypass and replication, horizontal/vertical filter setup, viewport and overscan, update, sharpness/ALU, mode-change detection/mask, coefficient conflicts, and debug/test-debug registers.
- Legacy VGA register access: `mmGEN*`, `mmDAC_*`, `mmSEQ8_*`, `ixSEQ*`, `mmCRTC8_*`, `ixCRT*`, `mmGRPH8_*`, `ixGRA*`, `mmATTR*`, `ixATTR*`, `mmVGA_*`, `mmD1VGA_CONTROL` through `mmD6VGA_CONTROL`, and `ixVGADCC_DBG_DCCIF_C` cover VGA indexed ports, sequencer/CRTC/graphics/attribute indices, display pipe VGA controls, status, interrupts, debug, and test access.
- DMIF/DPG pipe-gating and watermark registers: `mmDPG_*` plus `mmDMIF_PG0_` through `mmDMIF_PG5_` aliases cover pipe arbitration, watermark masking, urgency, DPM, stutter, NB P-state change, repeater programming, and debug/test-debug registers.
- Azalia/HD-audio register and codec-index spaces: `mmAZROOT_*`, `ixAZALIA_F2_*`, `mmCC_RCU_DC_AUDIO_PORT_CONNECTIVITY`, `mmAZALIA_*`, `mmAZF0STREAM*`, `mmAZF0ENDPOINT*`, `ixAZALIA_FIFO_*`, and `ixAZALIA_F0_*` cover HDA root/function/converter/pin parameters, audio descriptors, sink info, immediate command interfaces, stream/endpoint index-data pairs, response rings, CORB/RIRB, DMA position, wall clock, and codec pin controls.
- BLND blend blocks: `mmBLND_*`, `mmSM_CONTROL2`, `mmPTI_CONTROL`, and `mmBLND0_` through `mmBLND5_` aliases expose blending control, updates, underflow interrupt, vertical-update locks, update status, and debug/test-debug registers.
- SI/CNV/SISCL surface input and converter/scaler blocks: `mmSI_*`, `mmCNV_*`, and `mmSISCL_*` cover surface input enable/debug, converter mode/window/source size/update, CSC coefficients/round/clamp, converter CRC/test-debug, and SISCL coefficient/filter/clamp/overflow/backpressure/debug registers.
- XDMA display-side registers: `mmXDMA_*` covers MC/PCIe client config, local tiling, interrupt, clock gating, memory power, BIF/interface status, performance status, test-debug, RBBMIF read/write control, page-generator control/data/status, and always-on debug registers.

The alias pattern is important: a generic macro usually names instance 0, while prefixed aliases name per-instance addresses. For example, DP uses `mmDP_*` and `mmDP0_` through `mmDP6_`; FMT/LB/SCL/BLND/DMIF use six pipe instances; AFMT/HDMI/TMDS/DIG use seven DIG instances. Many drivers also use a generic base macro plus a runtime offset instead of selecting a numbered alias directly.

## Control Flow

There is no runtime control flow in this header chunk. The effective flow is compile-time substitution:

1. A C file includes `dce_8_0_d.h`, usually with `dce_8_0_sh_mask.h`.
2. The preprocessor replaces a register symbol such as `mmAFMT_AUDIO_SRC_CONTROL` or `mmDPG_PIPE_STUTTER_CONTROL` with its numeric address.
3. Driver code passes the address to register read/write helpers, often adding a pipe, DIG, AFMT, DMIF, AUX, or endpoint offset.
4. Bit masks and shifts from the sibling `_sh_mask.h` header are applied to the value read from or written to the address.

The ordering in the chunk follows generated hardware-block groupings rather than C control flow. It progresses from digital output/audio packet registers to common DOUT/HPD/I2C state, DMCU, DP/AUX, formatter/line-buffer/scaler blocks, legacy VGA and DMIF, Azalia audio, blend, SI/CNV/SISCL, and XDMA. Line 5712 closes the include guard and the file.

## State And Invariants

The encoded state is the DCE 8.0 hardware register map:

- Macro names are the stable API. A change in spelling breaks includes and register-table initializers even if the numeric address remains unchanged.
- Numeric values are hardware contract values. A wrong address can redirect reads/writes to an unrelated display register.
- The `mm` namespace denotes direct MMIO addresses in this header; the `ix` namespace denotes indexed offsets used through an index/data pair or indirect space.
- Alias groups must stay internally consistent. The generic macro and instance 0 alias normally share the same address, while later instances advance by the block stride for that hardware family.
- Per-family instance counts differ: AFMT/HDMI/DP/DIG expose DIG0-DIG6 or DP0-DP6 aliases; AUX exposes AUX0-AUX5 direct register aliases plus AUX1-AUX6 debug-index groups; FMT/LB/SCL/DMIF/BLND expose six pipe instances; Azalia exposes six stream aliases and seven endpoint aliases.
- This file only maps addresses. Field-level semantics, reset values, masks, write-one-to-clear behavior, and polling requirements must be read from companion mask headers and driver code.

## Dependencies

Direct users visible in the tree include AMDGPU ASIC and display code that includes this header together with `dce/dce_8_0_sh_mask.h`, such as `cik.c`, `gmc_v7_0.c`, `gfx_v7_0.c`, `dce_v8_0.c`, DCE80 DC resource/timing/GPIO/IRQ/HW-sequence files, and CI power-management code.

Semantic dependencies include:

- Register access helpers in AMDGPU/DC code (`RREG32`, `WREG32`, `dm_read_reg`, `dm_write_reg`, and register-table macros) that consume the numeric addresses.
- Sibling mask/shift definitions in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_8_0_sh_mask.h`.
- Runtime offset tables and objects such as CRTC pipe offsets, DIG/AFMT offsets, DMIF pipe offsets, AUX channel offsets, and Azalia endpoint/stream offsets.
- Hardware-family assumptions for DCE 8.0/CIK display blocks. The same-looking register names in DCE 10/11 headers may have different addresses or instance counts.

## Risks

- The range begins mid-AFMT group. Any merged report must consult the previous chunk before concluding the full AFMT ISRC surface.
- Address aliases can be mistaken for duplicate mistakes. Many repeated values are intentional aliases for generic instance 0 and explicitly numbered instance 0.
- Instance stride assumptions are easy to overgeneralize. Different families use different base addresses and gaps; consumers should use the provided aliases or driver-maintained offsets instead of deriving addresses blindly.
- `ix*` values are not direct MMIO addresses. Treating indexed Azalia, AUX, VGA, or codec offsets like `mm*` registers would access the wrong space.
- Some register names are debug/test or status/control pairs where writes may have side effects. This address table does not mark read-only, write-one-to-clear, lock/update, or polling requirements.
- Legacy VGA macros use small port-like values and indexed register selectors. They do not follow the higher DCE display-block address layout.
- The chunk includes both old display paths and newer DC-facing blocks. Cross-family reuse in DCE 10/11 or DCN code should be checked against that generation's own register header.
- Manual editing is high risk because generated register maps are broad and repetitive; a single wrong digit in an address or alias prefix can compile cleanly but corrupt hardware programming.

## Unresolved Cross-Chunk References

- Lines before 3030 are needed to complete the AFMT ISRC1/ISRC2 block that is already in progress when this chunk starts.
- Earlier chunks are needed for the first half of `dce_8_0_d.h`, including pipe power-gating, backlight/ABM, CRTC, DCP, GRPH, cursor, and other display-core register families not visible here.
- The sibling `dce_8_0_sh_mask.h` is required to explain field names, masks, shifts, and bit-level semantics for every address in this chunk.
- Driver users are needed to resolve which aliases are actively used versus present for generated completeness, and which runtime offsets correspond to DIG, AFMT, CRTC, DMIF, SCL, LB, BLND, AUX, and Azalia endpoint instances.
- Hardware documentation or generated register metadata would be needed to validate access type, reset values, side effects, and whether each debug/test register is safe outside diagnostic paths.

