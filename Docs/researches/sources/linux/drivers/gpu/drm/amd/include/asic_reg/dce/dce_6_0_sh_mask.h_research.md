# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_6_0_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_f1190a6a6f0e_0001: lines 1-3623
- chunk_21ea03e51497_0002: lines 3624-7463
- chunk_73001ff64a57_0003: lines 7464-9948

## Synthesized Findings

### chunk_f1190a6a6f0e_0001 lines 1-3623

# Chunk Research: chunk_f1190a6a6f0e_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_6_0_sh_mask.h`
Line range: 1-3623

## Scope and Role

This chunk starts the AMD DCE 6.0 shift/mask register-field header. It contains the copyright/license block, the `DCE_6_0_SH_MASK_H` include guard, and preprocessor constants for bit masks and bit shifts used to pack, unpack, set, clear, and test hardware register fields in Southern Islands-era AMD display code.

The visible range is declarative only: it defines `#define` constants and no C functions, structs, enums, storage, or executable statements. Its effective API is the macro namespace of `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT` pairs. These are paired with register address macros from `dce_6_0_d.h` and used by driver code through direct MMIO accessors such as `RREG32`, `WREG32`, and read-modify-write helpers.

The chunk is not a complete view of the header. It ends at line 3623 inside the `DC_GPIO_GENLK_MASK` field group, so the rest of that register and many later DCE 6.0 register families continue in subsequent chunks.

## Visible Macro API

- Header guard: `DCE_6_0_SH_MASK_H` opens at lines 24-25. The closing `#endif` is outside this chunk.
- Every normal field is represented by a mask macro and a shift macro, for example `CRTC_CONTROL__CRTC_MASTER_EN_MASK` and `CRTC_CONTROL__CRTC_MASTER_EN__SHIFT`. Full-register fields use masks such as `0xffffffffL` and shift zero.
- Macro names encode the register and field, not a type-safe C object. Downstream code must combine them with the correct MMIO register address from companion address headers.
- Masks are mostly 32-bit constants with an `L` suffix. Shift values are hex literals, usually zero-padded in this DCE 6.0 header.
- A few field names contain the literal word `MASK`, yielding doubled spellings such as `DAC_CRC_SIG_CONTROL_MASK__DAC_CRC_SIG_CONTROL_MASK_MASK` and `DC_GPIO_DDC1_MASK__DC_GPIO_DDC1CLK_MASK_MASK`. These are generated names, not typos by themselves.

## Register Families Covered

- Lines 26-31 define ABM debug index/data fields for indirect debug register access.
- Lines 32-379 cover AFMT audio/video packet formatting: IEC 60958 channel-status fields, audio CRC/debug DTO controls, HDMI/DP audio infoframes, AVI infoframes, generic packet bytes/header, MPEG infoframes, ISRC payload bytes, audio test ramp controls, status bits, and VBI packet update controls.
- Lines 380-445 cover VGA attribute controller registers `ATTR00` through `ATTR14`, plus attribute data/index accessors `ATTRDR`, `ATTRDW`, and `ATTRX`.
- Lines 446-557 define repeated `AUDIO_DESCRIPTOR0` through `AUDIO_DESCRIPTOR13` short audio descriptor layouts with channel count, supported frequencies, stereo-frequency bits, and descriptor byte fields.
- Lines 558-787 cover AUX channel control, arbitration, DPHY RX/TX timing/status, interrupt control, low-speed and software AUX data/status windows, and AUXP/AUXN impedance calibration.
- Lines 788-1678 define Azalia/HD-audio controller and codec fields: DMA control, DTO phase/module, codec converter format and digital converter fields, root/function parameters, pin controls, HBR/lipsync/sink info, unsolicited responses, channel allocation/multichannel enable fields, codec channel-status override registers, stream debug/index/data, FIFO sizing, latency counters, and audio-test debug access.
- Lines 1685-1758 cover backlight PWM and ABM-linked PWM state: duty-cycle levels, ambient/current/target/user levels, update sample rates, group lock/update-pending controls, PWM period, fractional mode, and output/power-sequence overrides.
- Lines 1759-1780 cover BPHYC DAC calibration and macro analog controls.
- Lines 1781-1834 cover pipe/audio connectivity and color conversion matrices `COMM_MATRIXA_*` and `COMM_MATRIXB_*`.
- Lines 1835-1948 cover legacy VGA CRT controller `CRTxx` register fields for horizontal/vertical timing, sync, cursor, start address, line compare, graphics latch, and protection/preset-row fields.
- Lines 1949-2456 cover CRTC timing-generator fields: per-pipe pixel-rate controls for CRTC0-5, 3D structure control, CRTC index/data, blanking colors, master enable, clock gating, double buffering, flow control, global swap lock, timing totals/blank/sync windows, interlace, interrupts, snapshots, stereo, test pattern, trigger A/B controls, update lock, vertical-total events, and vupdate/vsync status.
- Lines 2457-2506 cover cursor color, enable/mode, magnify, hotspot, position, size, surface address, request filter, and update-lock/pending/taken fields.
- Lines 2507-2566 cover VGA controls for D1 through D6, each with mode enable, timing select, sync polarity, overscan color enable, and rotation fields.
- Lines 2567-2724 cover DAC autodetect, comparator, clock enable, output control, CRC, data/index, FIFO status, powerdown, power control, source/stereo-sync selection, and sync tristate controls.
- Lines 2725-2946 cover `DC_ABM1_*` adaptive backlight and ambient/edge/color enhancement fields: ACE slopes/thresholds, ABM enable/source, HGLS locks, histogram result registers, sample rates, local-slope min/max/count/sum values, and overscan pixel values.
- Lines 2947-3084 cover DCCG clock/audio DTO fields: audio DTO modules/phases, DTO source selection, CAC status, clock gate disables, GTC enable/current/modulo, performance monitor selection/enables/run state, soft reset, test clock selection, debug index/data, and `DCCG_VPCLK_CNTL` light-sleep/memory-shutdown controls.
- Lines 3085-3126 cover DC debug output muxing, DMCU scratch, and DVO/VIP data mapping controls.
- Lines 3127-3222 cover DCFE soft reset fields for pipes 0-5, DCFE debug selection, and DCFE memory light-sleep/power-state controls.
- Lines 3223-3246 cover generic clock outputs `DC_GENERICA` and `DC_GENERICB`, including enable, select, and UNIPHY clock-source selection fields.
- Lines 3247-3623 cover the beginning of DC GPIO definitions: DDC1-DDC6 and DDCVGA A/EN/MASK/Y registers, GPIO debug controls, DVO data GPIO A/EN/MASK/Y registers, generic GPIO A/EN/MASK/Y registers, GENLK A/EN registers, and the first three `DC_GPIO_GENLK_MASK` macros.

## Control Flow

There is no local control flow in this chunk. The file is a compile-time constant table.

At runtime, control flow appears in consumers that include this header. Typical usage is:

1. Read a 32-bit register using a register address from `dce_6_0_d.h`.
2. Clear a field with `~<REGISTER>__<FIELD>_MASK`.
3. Insert a new value with `(value << <REGISTER>__<FIELD>__SHIFT) & <REGISTER>__<FIELD>_MASK`.
4. Write the updated value back, or test masked status bits directly.

Examples visible from local consumers include `dce_v6_0.c` testing and modifying `CRTC_CONTROL__CRTC_MASTER_EN_MASK` and audio code using `AFMT_AUDIO_PACKET_CONTROL__AFMT_60958_CS_UPDATE_MASK` and `AFMT_AUDIO_PACKET_CONTROL__AFMT_AUDIO_SAMPLE_SEND_MASK` in neighboring DCE versions. The chunk itself does not enforce ordering, locks, polling, or ack behavior; those behaviors live in driver code.

## State Modeled by the Macros

- AFMT/Azalia fields model display audio state: channel status, stream/channel IDs, packet send/update bits, FIFO overflow ack/status, audio infoframes, HBR capability/enable, lipsync, sink identity, supported rates, DMA snoop/isochronous mode, codec power/reset state, and unsolicited responses.
- AUX fields model DisplayPort AUX ownership/arbitration, software and low-speed transaction buffers, DPHY timing, timeout/error/status bits, interrupts, hot-plug disconnect state, and pad impedance calibration.
- VGA/CRT/CRTC fields model legacy and native timing state: totals, blanking windows, sync positions/polarity, interlace, frame and counter snapshots, CRTC master enable, update locks, interrupt masks/types/status, trigger state, stereo/3D state, and test pattern generation.
- Cursor fields model cursor memory address, size, position, hotspot, colors, display mode, magnification, urgent behavior, and update state.
- PWM/ABM fields model backlight levels, sample-rate counters, frame-start double-buffer locks, histogram/local-slope statistics, ACE coefficients, and ABM source/enable flags.
- DAC/BPHYC fields model analog output enable, calibration, comparator/autodetect, CRC, force-data, FIFO calibration, powerdown, output selection, and sync tristate state.
- DCCG/DCFE fields model display clock gating, DTOs, GTC counters, debug/perf muxes, soft resets, and light-sleep/memory-shutdown controls.
- GPIO fields model DDC/AUX/VGA/generic/DVO/GENLK pin values, output enables, masks, pull controls, receive status, strength, AUX pad mode, and polarity.

## Dependencies

- This header is consumed by AMD DRM display and SI-generation support code, including `amdgpu/dce_v6_0.c`, `amdgpu/si.c`, legacy power management, and DCE60 display/IRQ code.
- Register addresses are not defined here. Consumers must pair these masks with companion address macros from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_6_0_d.h`.
- Helper macros or functions outside this chunk perform the actual bitfield operations and MMIO reads/writes. This header supplies only numeric constants.
- Hardware semantics come from the DCE 6.0 register specification and from adjacent generated headers for later revisions (`dce_8_0_sh_mask.h`, `dce_10_0_sh_mask.h`, and others), which use the same naming scheme with revision-specific differences.
- Some fields represent side-effect hardware controls such as reset, ack, clear, update, force, lock, and powerdown bits. Correct semantics depend on callers knowing whether a bit is write-one-to-clear, sticky status, double-buffered, or a normal latched setting.

## Risks and Invariants

- The mask and shift macros must remain paired. A copied mask with a shift from a different field can silently program the wrong bits.
- This file is generated-style hardware data. Manual edits risk drifting from the register spec and from companion address headers.
- Because macros are untyped, the compiler cannot detect use of a DCE 6.0 mask with a register from another ASIC family or another register block that happens to share a similar field name.
- Several fields have duplicate or alias-like definitions over the same bits. For example, `AUX_ARB_CONTROL__AUX_DMCU_PENDING_USE_AUX_REG_REQ_MASK` and `AUX_ARB_CONTROL__AUX_DMCU_USE_AUX_REG_REQ_MASK` both map to bit 24, and the SW equivalents both map to bit 16. These may reflect read/write naming aliases, but consumer code must preserve the intended access direction.
- Some generated names are awkward but meaningful. Double `MASK_MASK` suffixes indicate a field named `*_MASK`, not necessarily a duplicate definition.
- Most values use `L`-suffixed integer constants. On normal Linux targets this is fine for 32-bit register values, but arithmetic should still be kept in unsigned 32-bit contexts when composing fields that touch bit 31.
- Hardware side-effect bits are easy to misuse. Fields named `*_ACK`, `*_CLEAR`, `*_RESET`, `*_FORCE_*`, `*_POWERDOWN`, `*_SOFT_RESET`, and `*_REG_LOCK` should not be treated as passive state without checking the caller-side protocol.
- The chunk includes repeated pipe/channel families (`CRTC0-5`, `D1VGA-D6VGA`, `DCFE0-5`, `DDC1-6`). The bit positions are intentionally similar, but the register addresses differ; loops must add the right block offset rather than infer addresses from macro names.
- Line 3623 stops in the middle of `DC_GPIO_GENLK_MASK`; any parser or report that assumes the visible range contains complete register groups will miss the remaining GENLK mask fields.

## Unresolved Cross-Chunk References

- The `DC_GPIO_GENLK_MASK` register group is incomplete at line 3623. The visible lines include only `DC_GPIO_GENLK_CLK_MASK` and `DC_GPIO_GENLK_CLK_PD_DIS_MASK`; the shift for `CLK_PD_DIS` and additional GENLK/VSYNC/SWAPLOCK mask, pull, and receive fields continue after this chunk.
- The include guard opened here is closed after the requested range.
- Later chunks of this same header define the remaining DCE 6.0 shift/mask macros, so consumers of the full header have a much larger API surface than is visible here.
- Register address definitions are external in `dce_6_0_d.h`; this chunk cannot identify absolute MMIO offsets by itself.
- Runtime semantics for ack/clear/update/lock/reset fields are unresolved in this chunk and must be read in the driver code that programs the corresponding registers.


### chunk_21ea03e51497_0002 lines 3624-7463

# Chunk Research: chunk_21ea03e51497_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_6_0_sh_mask.h`  
Line range: 3624-7463

## Scope And Purpose

This chunk is part of the generated DCE 6.0 register field mask/shift header for AMD display hardware. It contains preprocessor constants only: each register field is represented by a `<REGISTER>__<FIELD>_MASK` constant and a matching `<REGISTER>__<FIELD>__SHIFT` constant. These constants are consumed by display, GPIO, interrupt, framebuffer, DP, HDMI, and power-management code to build or decode MMIO register values.

The range begins inside the `DC_GPIO_GENLK_MASK` definition group and ends inside the `HDMI_INFOFRAME_CONTROL0` group. There are no functions, structs, enums, runtime branches, or local storage in this chunk.

## APIs And Generated Interfaces

The public interface exported by this chunk is a large set of C preprocessor macros for DCE 6.0 bit fields. Major register families covered here include:

- GPIO and hotplug pins: `DC_GPIO_GENLK_*`, `DC_GPIO_HPD_*`, `DC_GPIO_I2CPAD_*`, `DC_GPIO_PWRSEQ_*`, `DC_GPIO_SYNCA_*`, and `DC_HPD1_*` through `DC_HPD6_*`.
- Display controller I2C/DDC: `DC_I2C_ARBITRATION`, `DC_I2C_CONTROL`, `DC_I2C_DATA`, `DC_I2C_DDC1_*` through `DC_I2C_DDC6_*`, `DC_I2C_DDCVGA_*`, `DC_I2C_INTERRUPT_CONTROL`, `DC_I2C_SW_STATUS`, and `DC_I2C_TRANSACTION0` through `DC_I2C_TRANSACTION3`.
- Display clocks, reset, memory power, and debug: `DCI_*`, `DCIO_*`, `DCO_*`, `DCP_*`, `DCPG_*`, `DENTIST_DISPCLK_CNTL`, `DISPCLK_*`, `DOUT_*`, and many `*_TEST_DEBUG_*`/`*_DEBUG*` registers.
- LUT, gamma, gamut, dither, and formatter state: `DC_LUT_*`, `DEGAMMA_CONTROL`, `DENORM_CONTROL`, `FMT_*`, and `GAMUT_REMAP_*`.
- Interrupt and microcontroller state: `DISP_INTERRUPT_STATUS*`, `DMCU_*`, `DMCU_INTERRUPT_*`, `DMCU_RAM_ACCESS_CTRL`, and `DMCU_UC_*`.
- Memory/display pipe arbitration: `DMIF_*`, `DPG_PIPE_*`, and related urgency/stutter control fields.
- Digital output and DisplayPort: `DIG_*`, `DP_AUX*_DEBUG_*`, `DP_DPHY_*`, `DP_DTO*`, `DP_LINK_*`, `DP_MSA_*`, `DP_MSE_*`, `DP_SEC_*`, `DP_STEER_FIFO`, and `DP_VID_*`.
- DVO, frame-buffer compression, VGA legacy, and graphics surface programming: `DVO*`, `FBC_*`, `GEN*`, `GRA00` through `GRA08`, `GRPH8_*`, and `GRPH_*`.
- HDMI audio/video packet programming at the end of the range: `HDMI_ACR_*`, `HDMI_ACR_PACKET_CONTROL`, `HDMI_AUDIO_PACKET_CONTROL`, `HDMI_CONTROL`, `HDMI_GC`, `HDMI_GENERIC_PACKET_CONTROL0/1`, and the first visible fields of `HDMI_INFOFRAME_CONTROL0`.

Callers typically use these definitions either directly with bit operations or through AMD helper macros such as `REG_SET_FIELD`/`REG_GET_FIELD`, which depend on the exact `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` names.

## Control Flow

There is no executable control flow in this chunk. The only "flow" is declarative ordering by hardware register block. Consumers impose runtime behavior by:

- Reading an MMIO register with `RREG32`, clearing or setting these masks, then writing the result with `WREG32`.
- Encoding field values with `value << <REGISTER>__<FIELD>__SHIFT`, often combined with a mask.
- Using helper macros that resolve a register/field pair into the corresponding mask and shift definitions.

Visible consumer examples elsewhere in the tree include HPD enable/ack/polarity handling, display interrupt status tables, HDMI packet programming, DP secondary packet control, graphics surface format setup, and GPIO pin translation.

## State And Data Flow

This header owns no mutable state. The state described by the macros is hardware state in DCE 6.0 MMIO registers. Data flow is from symbolic field names to numeric constants:

- `*_MASK` constants identify which bits in a 32-bit register hold a field.
- `*__SHIFT` constants identify the low-bit position used to encode or decode the field.
- Single-bit fields are used as boolean enable, status, ack, reset, pending, or interrupt bits.
- Multi-bit fields encode timing values, DDC line selection, I2C transaction counts, LUT indices/data, clock settings, memory tiling format, DP/HDMI packet line numbers, and display pipe arbitration parameters.

Important state families represented in this chunk include HPD connection/RX interrupt state, I2C transaction/arbitration state shared with DMCU, display interrupt status for up to six display pipes, DMCU-to-host and host-to-DMCU interrupt state, graphics primary/secondary surface addresses and update locks, frame-buffer compression state, and HDMI ACR/infoframe/audio packet state.

## Dependencies

This chunk depends on the rest of `dce_6_0_sh_mask.h` for the include guard and adjacent register field definitions. It also pairs with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_6_0_d.h`, which defines the `mm...` register offsets that these field masks are applied to.

Known include consumers of this header include:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/dce_v6_0.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/si.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v6_0.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v6_0.c`
- `sources/linux/drivers/gpu/drm/amd/pm/legacy-dpm/si_dpm.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/dce60/*`
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dce60/*`
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dce60/*`
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dce60/*`

Runtime correctness depends on the DCE 6.0 hardware register specification, the generated register offset header, and the AMD register helper macros that assume the exact naming convention.

## Risks And Edge Cases

The range starts at a `__SHIFT` line whose corresponding mask is outside the chunk. Any per-chunk consumer must treat the first visible definition as incomplete context for `DC_GPIO_GENLK_MASK__DC_GPIO_GENLK_CLK_PD_DIS`.

The range ends at `HDMI_INFOFRAME_CONTROL0__HDMI_AVI_INFO_CONT_MASK`; the matching shift and additional HDMI infoframe/status/VBI fields continue after this chunk. HDMI packet programming must not be documented as complete from this range alone.

Several names contain repeated words such as `*_MASK_MASK`, which is intentional: the register field itself is named `..._MASK`, and the generated suffix adds `_MASK`. Manual cleanup would break callers that use generated names.

Some register groups are repeated per instance (`DC_HPD1` through `DC_HPD6`, DDC1-DDC6/DDCVGA, DP AUX1-AUX6, `DISP_INTERRUPT_STATUS_CONTINUE*`). Instance offsets and array indexing in callers must match the same hardware ordering as these macro names.

Bit values are hard-coded hardware ABI. An incorrect mask or shift can produce display hotplug failures, I2C/DDC hangs, lost display interrupts, invalid framebuffer tiling/format setup, bad HDMI/DP audio/video packets, or unsafe power/reset sequencing.

The file has a generated style with occasional duplicate or variant definitions, for example repeated `GRPH_CONTROL__GRPH_ARRAY_MODE_MASK` formatting later in the range. Consumers normally rely on the preprocessor accepting identical redefinitions; changing one copy without the other would be risky.

## Unresolved Cross-Chunk References

Earlier chunks contain the file header, include guard, audio formatter fields, generic GPIO/DDC fields, CRTC fields, and the missing mask paired with the first visible shift in this chunk.

Later chunks continue HDMI infoframe/status/VBI definitions and then other DCE register families. The full HDMI programming surface is not visible here.

The semantic meaning of many numeric field encodings is not defined in this header. Values such as `GRPH_DEPTH_*`, `GRPH_FORMAT_*`, DP/HDMI mode values, I2C status encodings, and DMCU interrupt meanings are defined or interpreted in other AMD display headers, driver source, and hardware documentation.

The actual MMIO offsets (`mmDC_HPD1_CONTROL`, `mmGRPH_CONTROL`, `mmHDMI_ACR_PACKET_CONTROL`, and similar) are in `dce_6_0_d.h`, outside this chunk. This chunk only supplies the bit layout within those registers.


### chunk_73001ff64a57_0003 lines 7464-9948

# Chunk Research: chunk_73001ff64a57_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_6_0_sh_mask.h`  
Line range: 7464-9948

## Scope

This chunk is the final section of a generated AMD DCE 6.0 register field mask/shift header. It contains only C preprocessor constants and the closing `#endif` for the include guard opened earlier in the file. There are no functions, structs, enums, inline helpers, runtime branches, or storage definitions in this range.

The exported API surface is a large set of `#define` symbols using the pattern:

- `<REGISTER>__<FIELD>_MASK`
- `<REGISTER>__<FIELD>__SHIFT`

Consumers use these constants with separately defined register addresses, typically to compose read-modify-write values, extract hardware status fields, or program bitfields in display-engine registers.

## Register Families And API Surface

Lines 7464-7498 finish HDMI packet/infoframe field definitions. The chunk begins inside `HDMI_INFOFRAME_CONTROL0`, so the corresponding earlier `HDMI_AUDIO_INFO_*` and `HDMI_AVI_INFO_CONT_MASK` definitions are outside this chunk. Visible HDMI APIs cover AVI/MPEG infoframe send/continuous bits, infoframe line fields, HDMI status bits for active AVMUTE and packet errors, and VBI packet controls for GC, ISRC, ACP, and null packet sends.

Lines 7499-7578 define debug, input color, keying, line-buffer, and light-sleep fields. `IDDCCIF*_DBG_DCCIF_*`, `LB_DEBUG*`, `LB_TEST_DEBUG_*`, and `LIGHT_SLEEP_CNTL` expose diagnostic and power gating bits. `INPUT_CSC_*`, `INPUT_CSC_CONTROL`, and `INPUT_GAMMA_CONTROL` define input color-space conversion matrix fields and graphics/overlay color pipeline mode fields. `KEY_CONTROL` and `KEY_RANGE_*` define overlay/graphics keying modes and per-channel key ranges.

Lines 7579-7666 cover low-power tiling, LVDS, and LVTMA panel power sequencing. `LOW_POWER_TILING_CONTROL` exposes tile layout fields such as pipe count, bank count, row size, and rows per channel. `LVDS_DATA_CNTL` controls 24-bit formatting, second-channel sync/data-enable fields, and LVDS polarity. `LVTMA_PWRSEQ_*` defines enable/target state, DIGON/SYNCEN/BLON override and polarity bits, power-up/down delays, ref dividers, and readback state fields.

Lines 7667-7778 cover master communication, master update, MC/DC nack status, MCIF policy, and time-base dividers. `MASTER_COMM_*` and `SLAVE_COMM_*` later in the chunk expose byte-wide command/data mailboxes and interrupt/control bits. `MASTER_UPDATE_*` provides update locking and update mode fields. `MC_DC_INTERFACE_NACK_STATUS` exposes DMIF, MCIF, and VIP nack occurrence/clear fields. `MCIF_CONTROL`, `MCIF_MEM_CONTROL`, `MCIF_VMID`, and `MCIF_WRITE_COMBINE_CONTROL` configure memory-client behavior, address translation, cache policy, VMIDs, write combining, urgent levels, and latency counters. `MICROSECOND_TIME_BASE_DIV` and `MILLISECOND_TIME_BASE_DIV` define clock source and divider fields.

Lines 7779-8020 are dominated by `MVP_*` masks. These fields cover multi-view or multi-GPU video path control: AFR flip FIFO control, black keyer values, mixer/channel/rate control, DVOCNTL muxing, flow control, CRC enable/masks/results, extensive debug readbacks, FIFO status/overflow/underflow interrupt state, flip line insertion, in-band capability, receive counters, slave status, and test-debug index/data access.

Lines 8021-8162 cover output CSC and overlay plane programming. `OUTPUT_CSC_*` and `OUTPUT_CSC_CONTROL` mirror the input CSC style for output conversion coefficients and selection. `OUT_ROUND_CONTROL` controls rounding truncation depth. `OVL_*` masks describe overlay enable, pitch, start/end geometry, surface addresses and high-address registers, in-use surface address readbacks, swap control, update locking/pending/taken state, double-buffer behavior, stereosync flip fields, DFQ control/status, and edge-pixel controls via `OVLSCL_EDGE_PIXEL_CNTL`.

Lines 8163-8300 cover PHY AUX, display pipes, pixel-clock resync, and pipe power gating. `PHY_AUX_CNTL` exposes AUX clock delay, reset, and force bits. `PIPE0_*` through `PIPE5_*` repeat the same field model for six pipes: arbitration efficiency weight, DMIF buffer allocation/completion, max requests, power-gate enable/config, and power FSM/readback status. `PIXCLK0_RESYNC_CNTL` through `PIXCLK2_RESYNC_CNTL` define resync enable and deep-color control fields.

Lines 8301-8446 define PLL configuration fields. `PLL_ANALOG`, `PLL_CNTL`, `PLL_DEBUG_CNTL`, `PLL_DISPCLK_DTO_CNTL`, `PLL_DS_CNTL`, `PLL_FB_DIV`, `PLL_IDCLK_CNTL`, `PLL_POST_DIV`, `PLL_REF_DIV`, `PLL_SS_*`, `PLL_UNLOCK_DETECT_CNTL`, `PLL_UPDATE_*`, and `PLL_VREG_CNTL` expose reset/powerdown/lock status, calibration, reference source selection, feedback/post/reference dividers, display clock DTO update handshakes, spread-spectrum controls, unlock detection, and analog/vreg settings.

Lines 8447-8652 cover graphics/overlay prescale and regamma programming. `PRESCALE_*` defines bypass/sign/select bits and per-channel bias/scale pairs for graphics RGB and overlay Y/Cb/Cr. `REGAMMA_CNTLA_*` and `REGAMMA_CNTLB_*` define two parallel region tables: region start/end, base/slope, linear slope, LUT offsets, and segment counts for regions 0-15. `REGAMMA_CONTROL`, `REGAMMA_LUT_DATA`, `REGAMMA_LUT_INDEX`, and `REGAMMA_LUT_WRITE_EN_MASK` expose mode selection and indexed LUT writes.

Lines 8653-8742 cover scaler control. `SCL_SCALER_ENABLE`, `SCL_ALU_CONTROL`, `SCL_BYPASS_CONTROL`, `SCL_COEF_RAM_*`, `SCL_F_SHARP_CONTROL`, horizontal/vertical filter controls, scale ratios, mode-change detection/masking, debug access, update lock/pending/taken bits, and vertical filter initialization fields are defined. The horizontal filter init fields are completed at the end of the chunk in lines 9935-9945.

Lines 8743-8786 define legacy sequencer/VGA sequencer-style masks (`SEQ00` through `SEQ04`, plus `SEQ8_DATA` and `SEQ8_IDX`). These expose reset, dot clock, font/map mask, character map, memory mode, chain, odd/even, and index/data fields.

Lines 8787-9012 cover sink descriptions, slave communication, symbol clocks, and TMDS. `SINK_DESCRIPTION0` through `SINK_DESCRIPTION17` provide raw byte fields. `SLAVE_COMM_*` mirrors the master mailbox layout and has interrupt plus interrupt-mask control. `SYMCLKA_CLOCK_ENABLE` through `SYMCLKF_CLOCK_ENABLE` expose symbol-clock enable, force, and force-source selection for links A-F. `TMDS_*` masks cover color format, pixel encoding, sync/control character generation, DC balancing, debug/readback, stereosync selector, and sync character patterns.

Lines 9013-9386 cover UNIPHY and link PHY control. The visible API includes AB/CD/EF test pattern generator controls and seeds, angular BIST, channel crossbar, data synchronization, per-link impedance calibration for links A-F plus period and PSW pairs, link enable/invert/stagger controls, UNIPHY PLL programming, power controls, test output, soft reset for DSYNC A-F, and transmitter voltage/pre-emphasis/output controls.

Lines 9387-9638 cover VGA PLLs, VGA legacy display state, and viewport geometry. `VGA25_PPLL_*`, `VGA28_PPLL_*`, and `VGA41_PPLL_*` expose analog, feedback divider, post divider, and ref divider fields for three VGA PLL instances. `VGA_*` masks cover cache policy, readback/debug, display buffer surface addresses, HDP/reset behavior, interrupts/status, main timing/readback control, memory base/page addresses, mode/render/sequencer reset controls, source select, surface pitch select, and test control. `VIEWPORT_SIZE` and `VIEWPORT_START` define 14-bit width/height and X/Y start fields.

Lines 9639-9852 define XDMA control/status fields. `XDMA_CLOCK_GATING_CNTL`, `XDMA_IF_BIF_STATUS`, and `XDMA_INTERRUPT` expose clock gating, BIF error status/clear, master memory urgent/underflow interrupts, and slave read urgent interrupts. `XDMA_LOCAL_SURFACE_TILING*`, memory/PCIe client config, memory power, master and slave enables/resets/status, local and remote address fields, pitch/height/read-command fields, nack status, urgent/stall controls, latency counters, writeback rate control, and debug access fields are all exposed.

Lines 9854-9945 are a visibly appended block with comment headers and tab-aligned shifts. It adds or restates generic display controller fields: `DATA_FORMAT`, `DC_LB_MEMORY_SPLIT`, `DC_LB_MEM_SIZE`, `SCL_TAP_CONTROL`, `INT_MASK`, `PRIORITY_A_CNT`, `PRIORITY_B_CNT`, `VLINE_STATUS`, `VBLANK_STATUS`, and horizontal scaler filter initialization for RGB/luma and chroma.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time control-flow element is the final `#endif` on line 9948, which closes the header guard defined before this chunk.

The operational control flow is indirect and lives in consumers:

1. A driver includes this header together with a register offset header.
2. The driver reads or prepares a 32-bit register value.
3. It clears a field with `<FIELD>_MASK`, shifts an input value by `<FIELD>__SHIFT`, and ORs the result into the register value.
4. For status paths, the driver masks and shifts readback data to interpret hardware state.

Because this file defines only bit layout constants, sequencing requirements such as update locks, pending/taken handshakes, FIFO resets, interrupt acks, PLL resets, power-gate transitions, and LUT programming order are implied by field names but not enforced here.

## State Represented

The chunk maps many hardware state machines and data paths:

- Link/packet state: HDMI infoframes, VBI packets, TMDS symbol/control generation, UNIPHY link/PLL/impedance calibration, symbol-clock enables, and LVDS/LVTMA panel sequencing.
- Color pipeline state: input and output CSC matrices, input gamma, graphics/overlay prescale, regamma region/LUT configuration, output rounding, keying, overlay plane geometry and surfaces, and scaler coefficients/filter parameters.
- Memory/display fetch state: MCIF cache/VMID/write-combine behavior, pipe DMIF buffer allocation, low-power tiling, line-buffer memory split/size, priority marks, viewport geometry, and XDMA local/remote surfaces.
- Synchronization and update state: master update locks, scaler and overlay update pending/taken/lock bits, vline/vblank status and interrupt masks, PLL DTO update handshakes, AFR flip FIFO state, and stereosync fields.
- Debug/test/readback state: multiple `*_TEST_DEBUG_INDEX`, `*_TEST_DEBUG_DATA`, raw `*_DEBUG*` fields, CRC controls/results, BIST/test pattern controls, and VGA/XDMA status/debug readbacks.
- Power/reset state: light sleep, memory shutdown, pipe power gates/status, VGA and XDMA resets, PLL reset/powerdown/lock, UNIPHY soft resets, and LVTMA power sequence target/readback state.

No software state is allocated in this header; all state is encoded as constants that describe hardware register bit positions.

## Dependencies

This chunk depends on the header guard and license/comments located earlier in the file. The first macro in the requested range is not the first field of `HDMI_INFOFRAME_CONTROL0`, so the line range depends on prior chunk context for the complete HDMI infoframe field group.

Functional consumers depend on matching register-address definitions elsewhere, most likely the companion DCE 6.0 register offset header in the same generated AMD ASIC register include tree. These masks alone do not identify MMIO addresses.

The macros assume Linux/DRM C preprocessor use and 32-bit register operations. Mask constants commonly use the `L` suffix, but a few visible constants do not, for example `HDMI_VBI_PACKET_CONTROL__HDMI_ACP_SEND_MASK 0x1000` and `__SHIFT 0xc`; consumers must tolerate both suffixed and unsuffixed integer constants.

The constants are hardware-contract data. They implicitly depend on AMD DCE 6.0 register layout stability and on all same-name field masks/shifts staying synchronized with generated register offset headers and any higher-level DCE programming code.

## Risks And Edge Cases

The range starts mid-register group at `HDMI_INFOFRAME_CONTROL0__HDMI_AVI_INFO_CONT__SHIFT`. Any per-chunk merge or review that treats this slice as independent could miss the paired mask at line 7463 and the audio info fields immediately above the slice.

Several fields include `MASK_MASK` in the macro name, such as interrupt-mask fields and CRC mask fields. This is intentional generated naming for a hardware field named `*_MASK`, but it can look like duplication and is easy to mishandle in ad hoc macro parsers.

The appended block from lines 9854-9945 uses a different formatting style with comment section headers and tabbed indentation, unlike the generated run before it. That does not change semantics, but it indicates this tail may have been manually added or generated by a different path. Regeneration tools or style-normalizers could accidentally drop or reorder these definitions.

Some field groups represent destructive or handshake-sensitive hardware actions, such as nack clears, interrupt ACKs, FIFO resets, PLL resets, update requests, power gates, and indexed LUT/coef RAM writes. The header cannot encode write-one-to-clear, polling, ordering, or safe update windows; incorrect consumer sequencing can cause display glitches, missed interrupts, bad PLL programming, or stale LUT/scaler state even when masks are numerically correct.

Duplicated families are easy to confuse. Examples include `PIPE0_*` through `PIPE5_*`, `SYMCLKA_*` through `SYMCLKF_*`, `UNIPHY_IMPCAL_LINKA` through `LINKF`, `VGA25/VGA28/VGA41_PPLL_*`, and master/slave XDMA registers. A wrong instance prefix can still compile while programming the wrong hardware block.

Address-width and field-width assumptions are visible but not validated here. Many surface/address fields expose either full 32-bit low address masks or 8-bit high address masks, while geometry fields are frequently 14-bit. Consumers must enforce alignment and range limits before shifting values into these masks.

## Unresolved Cross-Chunk References

The complete include guard, license header, and early macro families are outside this chunk. This chunk only closes the guard.

The corresponding register offsets for every `<REGISTER>` name are outside this file or outside this line range. Without those offsets, this chunk describes bit layout but not MMIO addresses.

`HDMI_INFOFRAME_CONTROL0` is split across the previous chunk boundary. Lines 7459-7463 define audio and AVI mask fields that pair with the first visible shift in this chunk.

Some related display pipeline families began earlier in the file and are continued or complemented here. Examples include DCP CRC and DMIF address calculation masks seen earlier in the same header, while this chunk adds later color, scaler, timing, pipe, VGA, XDMA, and interrupt/status masks.

The semantic meaning of enumerated field values is not present. For fields such as gamma/regamma modes, CSC modes, pixel encodings, PLL source selectors, tiling modes, request modes, and power FSM status values, consumers need separate documentation or driver constants to map shifted numeric values to behavior.

Runtime sequencing for update locks, interrupt acknowledgment, coefficient/LUT RAM indexing, PLL programming, pipe power gating, and panel power sequencing is not described in this header and must be recovered from driver code or hardware programming guides in other chunks/files.

