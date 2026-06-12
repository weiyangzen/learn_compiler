# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_2_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_c5a90a308429_0001: lines 1-4039
- chunk_8028a85291f6_0002: lines 4040-7908
- chunk_0876d6a958a0_0003: lines 7909-11518
- chunk_a6e1bed09c49_0004: lines 11519-15030
- chunk_beba1d062519_0005: lines 15031-18695

## Synthesized Findings

### chunk_c5a90a308429_0001 lines 1-4039

# Chunk Research: chunk_c5a90a308429_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_2_sh_mask.h`  
Line range: 1-4039

## Scope And Role

This chunk is the beginning of the generated AMD DCE 11.2 register bitfield header. It contains the license, the `DCE_11_2_SH_MASK_H` include guard, and 4014 `#define` constants that describe register field masks and shifts. There are no functions, types, storage definitions, or executable statements in this range.

The visible macro contract follows the generated naming pattern:

- `<REGISTER>__<FIELD>_MASK` gives the unshifted 32-bit register bit mask for a field.
- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset for the same field.

These macros are intended to be paired with register-address macros from `dce_11_2_d.h` and with AMD display helper macros such as `get_reg_field_value` and `set_reg_field_value`, which use the register and field names to select the matching mask and shift definitions.

## APIs And Visible Entry Points

The only public interface in this chunk is the preprocessor namespace exported by the header:

- Include guard: `DCE_11_2_SH_MASK_H`.
- Power-gating fields for display pipes `PIPE0_PG_*` through `PIPE5_PG_*`, including force-on, power-gate enable, PGFSM read data, debug power status, desired/requested power state, and PGFSM power status.
- `DCPG_*` interrupt, request, PGFSM, status, and test-debug fields for display core power-gating control.
- Backlight/PWM and ABM fields under `BL1_PWM_*`, `DC_ABM1_*`, and `ABM_TEST_DEBUG_*`, covering ambient/user/target/current duty values, ABM enable/update controls, double-buffer locks, ACE slope/threshold tables, histogram/light-sensor readback, sample rates, result bins, and ABM debug status.
- CRTC timing and control fields under `CRTC_*`, covering horizontal/vertical totals and blanking, sync A/B, vertical-total controls, trigger controls, stereo/3D state, CRTC enable/blanking, interlace, status counters, snapshots, interrupts, test patterns, master update locks, colors, CRC windows/data, external timing sync, static-screen detection, global-swap-lock controls, and debug selectors.
- Analog DAC fields under `DAC_*`, covering enable/source selection, CRC, sync tristate, autodetect, force output, powerdown, control, comparator, power control, FIFO status, and DAC debug.
- Performance monitor/counter fields under `PERFCOUNTER_*` and `PERFMON_*`, including counter selection, state, interrupt/ack status, read values, and debug access.
- Clock-generation and synchronization fields under `REFCLK_*`, `DCCG_*`, `DPREFCLK_*`, `DCE_VERSION`, `AVSYNC_*`, `DMCU_SMU_*`, `SMU_*`, `DAC_CLK_ENABLE`, `DVO_CLK_ENABLE`, `DISPCLK_*`, `SCLK_*`, `PIXCLK*`, `PHYPLL*`, `MICROSECOND_TIME_BASE_DIV`, `MILLISECOND_TIME_BASE_DIV`, and per-CRTC pixel-rate/DTO controls.
- Memory/interface fields under `DMIF_*`, `PIPE*_ARBITRATION_CONTROL3`, `PIPE*_MAX_REQUESTS`, `DVMM_*`, `MCIF_*`, `RBBMIF_*`, `DCI_*`, and per-pipe DMIF buffer controls.
- DCIO/physical-output fields under `DC_GENERIC*`, `DC_PAD_EXTERN_SIG`, `DC_REF_CLK_CNTL`, `DC_GPIO_DEBUG`, `UNIPHY*`, impedance calibration registers, pin straps, DVO/LVTMA/backlight controls, GSL pads, GPU timer controls, DCIO clock/debug/soft-reset/DPCS interrupt/semaphore/test-debug fields, generic GPIO fields, and the start of DDC GPIO fields.

The line range ends inside `DC_GPIO_DDC2_MASK`; only the first two DDC2 clock fields are visible in this chunk.

## Control Flow

There is no runtime control flow. The compiler/preprocessor only evaluates the include guard and expands constants where downstream C code includes this header.

The effective usage flow is external:

1. A DCE 11.2 implementation file includes `dce/dce_11_2_d.h` for `mm...` register addresses.
2. It includes this header for matching `..._MASK` and `...__SHIFT` field constants.
3. Driver helpers read or write a 32-bit register value and combine the mask/shift pair to extract or update the requested field.

The macro order mirrors the register-documentation order and mostly matches the address order in `dce_11_2_d.h`. Some register groups are repeated per pipe, CRTC, PHY, DTO, or generic GPIO lane with identical field layouts and different macro prefixes.

## State And Data

This chunk defines hardware-layout data only. It has no mutable C state, but the constants describe hardware state surfaces that driver code can observe or mutate:

- Power state: pipe power-gating force/enable/status bits, DCPG interrupts, PGFSM request/status bits, and clock-gate disable/turn-on/turn-off delay controls.
- Display timing state: CRTC totals, blanking, sync windows, vertical total min/max, current counters, frame counters, snapshots, trigger events, stereo/3D flags, CRC capture windows, and external timing sync state.
- Backlight and adaptive backlight state: PWM levels, ABM enable paths, histogram/light-sensor data, sample-rate counters, lock/update-pending bits, and debug/interrupt clear bits.
- Memory/interface state: DMIF arbitration/status, DVMM PTE/fault controls, MCIF write-combine/VMID controls, RBBMIF timeout/status bits, DCI memory power and reset controls.
- Output/PHY/GPIO state: DAC control, DVO/LVTMA power sequencing, UNIPHY link/channel/impedance controls, DCIO DPCS interrupt status, semaphores, generic GPIO output/enable/readback fields, and the beginning of DDC GPIO fields.

All values are integer constants, generally fitting in 32 bits. Full-register fields use `0xffffffff`; single-bit fields use powers of two; multi-bit fields use contiguous masks with the matching shift.

## Dependencies

This header has no `#include` directives in the visible range. Its practical dependencies are naming and generation contracts with other AMD display register headers and helper code:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_2_d.h` provides the corresponding `mm<REGISTER>` address macros. For example, this chunk's early `PIPE*_PG_*`, `DCPG_*`, `BL1_PWM_*`, `DC_ABM1_*`, and `CRTC_*` field names align with register addresses visible at the top of `dce_11_2_d.h`.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_2_enum.h` is the sibling generated enum header for this ASIC generation, though this chunk itself does not reference enum names.
- Include sites visible in this repository include DCE 11.2 display/power-management code such as `display/dc/hwss/dce112/dce112_hwseq.c`, `display/dc/dce112/dce112_compressor.c`, `display/dc/clk_mgr/dce112/dce112_clk_mgr.c`, `display/dc/resource/dce112/dce112_resource.c`, and `pm/powerplay/smumgr/vegam_smumgr.c`.
- Downstream code depends on helper macros/functions outside this file, such as `set_reg_field_value`, `get_reg_field_value`, `dm_read_reg`, and `dm_write_reg`, to apply these constants correctly.

## Risks And Edge Cases

- This is generated hardware documentation. Manual edits risk drifting from AMD's register database and from the sibling address/enum headers.
- The chunk's macros live in the global preprocessor namespace. Collisions are avoided by verbose register/field prefixes, but there is no C namespacing.
- Correctness depends on exact spelling alignment among register-address macros, mask/shift macros, and helper macro token-pasting. A renamed field or register prefix breaks compile-time expansion rather than failing at runtime.
- Some fields are write-one-to-clear, status, lock, update-pending, power-gate, or reset controls. The mask header does not encode access semantics; callers must know from surrounding driver logic or hardware documentation whether a field is read-only, self-clearing, destructive on write, or requires polling.
- Several groups expose duplicated layouts for pipes, CRTCs, PHYs, DTOs, and GPIO lanes. Copy/paste mistakes in users of these macros can compile cleanly while targeting the wrong instance.
- Full-width masks such as `0xffffffff` are plain integer constants. In unusual arithmetic contexts they can be treated as unsigned or signed depending on the compiler rules and surrounding expression; normal kernel register-helper usage should keep them in `uint32_t`-style paths.
- The requested range stops mid-register group at `DC_GPIO_DDC2_MASK`. Any analysis of the complete DDC2 layout and subsequent DDC/AUX/HPD GPIO groups requires later chunks.

## Unresolved Cross-Chunk References

- The closing `#endif /* DCE_11_2_SH_MASK_H */` is outside this chunk at the end of the full file.
- The rest of `DC_GPIO_DDC2_MASK` continues after line 4039, followed by the remaining DCE 11.2 GPIO/DDC/AUX/HPD and later register field definitions.
- Higher-level behavior for these fields is implemented in DCE 11.2 driver source files outside this header. This chunk only provides bit positions, not sequencing rules for power gating, timing updates, ABM programming, memory-interface setup, PHY programming, or interrupt handling.
- Full per-file analysis must correlate this chunk with later chunks of `dce_11_2_sh_mask.h`, the sibling `dce_11_2_d.h` address definitions, and actual include-site usage to distinguish actively used fields from generated-but-unused register documentation.


### chunk_8028a85291f6_0002 lines 4040-7908

# Chunk Research: chunk_8028a85291f6_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_2_sh_mask.h`
Line range: 4040-7908

## Scope

This chunk is a generated-style AMD DCE 11.2 register field header. It contains C preprocessor constants only: every visible entry is a `#define` for a register field mask or its corresponding bit shift. There are no functions, structs, inline helpers, or executable statements in this line range.

The range starts mid-register at `DC_GPIO_DDC2_MASK` and continues through display GPIO, AUX/HPD pad controls, reserved PHY/macro windows, graphics plane and display color pipeline fields, HDMI/AFMT/TMDS digital encoder fields, and DMCU microcontroller fields. The range ends inside `DMCU_INTERRUPT_STATUS`, so both the first and last register groups are cross-chunk fragments.

## APIs and Register Field Surface

- GPIO DDC/AUX pads: `DC_GPIO_DDC2_*` through `DC_GPIO_DDC6_*`, plus `DC_GPIO_DDCVGA_*`, define mask, output value (`_A`), output enable (`_EN`), and sampled value (`_Y`) fields for DDC clock/data lines. These include AUX pad mode, AUX polarity, pull-down enable, receive status, and per-line drive strength fields.
- Analog/sync/genlock GPIOs: `DC_GPIO_SYNCA_*`, `DC_GPIO_GENLK_*`, and `DC_GPIO_PWRSEQ_*` define HSYNC/VSYNC, genlock clock/vsync, swaplock, backlight/panel-power, and external sync input fields. The fields cover mask bits, pull-down or pull-up control, receive status, muxing to CRTC sync sources, output enable, and sampled values.
- Hotplug detect pads: `DC_GPIO_HPD_*`, `DC_GPIO_HPD_CTRL_0`, and `DC_GPIO_HPD_CTRL_1` define HPD1-HPD6 mask/status/enable/value fields and pad electrical controls such as Schmitt enable, slew, fall slew select, spike filter enable/select, CSEL/RSEL, and bias controls.
- Pad strength and miscellaneous GPIO pad controls: `DC_GPIO_PAD_STRENGTH_1`, `DC_GPIO_PAD_STRENGTH_2`, `PHY_AUX_CNTL`, `DC_GPIO_I2CPAD_*`, `DVO_VREF_CONTROL`, `DVO_SKEW_ADJUST`, `DC_GPIO_RECEIVER_EN0`, `DC_GPIO_RECEIVER_EN1`, `DC_GPIO_I2S_SPDIF_*`, `DC_GPIO_TX12_EN`, and `DC_GPIO_AUX_CTRL_0/1/2` expose electrical tuning for AUX, HPD, I2C, DVO, I2S/SPDIF, transmitter, and receiver paths.
- Reserved macro windows: `DAC_MACRO_CNTL_RESERVED0-3`, `UNIPHY_MACRO_CNTL_RESERVED0-159`, `DCRX_PHY_MACRO_CNTL_RESERVED0-379`, and `DPHY_MACRO_CNTL_RESERVED0-63` all expose full-register `0xffffffff` masks with shift zero for reserved control words.
- Graphics/DCP plane registers: `GRPH_ENABLE`, `GRPH_CONTROL`, surface address/pitch/offset/window fields, update and flip controls, DFQ status/control, pflip interrupt status/control, prescale, input/output CSC matrices, clamp/denorm/keying, degamma/gamut remap, spatial dithering, cursor state, LUT access/control, CRC, DVMM PTE, GSL, stereo flip, rotation, XDMA underflow detection, and surface counters.
- Regamma fields: `REGAMMA_CONTROL`, LUT index/data/write-enable, and A/B piecewise region controls define start, slope, end, end base, LUT offsets, and segment counts for regions 0-15.
- Digital encoder and HDMI/AFMT/TMDS fields: `DIG_FE_CNTL`, output CRC, test/random patterns, FIFO and DISPCLK switch status, HDMI control/status/audio/ACR/VBI/infoframe/generic packet fields, AFMT audio/isrc/info/audio CRC/ramp/status controls, backend controls, TMDS control characters, stereo sync, debug, DC balancer, CTL generator, DIG version/lane enable, and DIG test debug index/data.
- DMCU fields: `DMCU_CTRL`, `DMCU_STATUS`, firmware/PC address and checksum registers, RAM access controls for ERAM/IRAM, event trigger, internal interrupt status, static-screen interrupt status/clear bits, and the visible part of host `DMCU_INTERRUPT_STATUS`.

## Control Flow

There is no local control flow. The header contributes symbolic constants that downstream driver code uses in register read/modify/write sequences, usually by combining a field mask and shift to pack or extract bitfields.

The only implicit "flow" is naming convention:

1. A hardware register is represented by one or more `REGISTER__FIELD_MASK` constants.
2. The same field normally has a matching `REGISTER__FIELD__SHIFT` constant.
3. Driver code outside this file can clear a field with the mask, shift a value by the shift constant, and apply it to MMIO register values.

The chunk therefore has no branch conditions, loops, locking, error paths, or initialization order of its own. All sequencing requirements live in the consumers that program the display engine, GPIO pads, encoder, audio formatter, or DMCU.

## State and Side Effects

This chunk defines compile-time preprocessor state only. It does not allocate storage, mutate data, perform MMIO, or directly affect hardware at runtime.

The represented hardware state is broad:

- GPIO/DDC/HPD/sync/power sequencing pin state, pad enables, pull controls, receiver status, and drive strength.
- Graphics plane state including format, tiling, addresses, pitch, visible extents, update synchronization, flip behavior, DFQ/XDMA state, and pflip interrupt bits.
- Color pipeline state including prescale, CSC matrices, denorm/clamp/keying, degamma/gamut/regamma, LUT programming, dithering, alpha, cursor, and CRC.
- Digital encoder state including source select, lane enable, TMDS/HDMI packet generation, audio metadata, FIFO status, test patterns, and clock switching status.
- DMCU state including microcontroller reset/enable, firmware address windows, RAM host access, software/internal interrupts, static screen interrupts, and display power-related interrupt status.

Any runtime side effects arise when another compilation unit writes registers using these masks; those writes are outside this chunk.

## Dependencies

- This header depends on the surrounding generated register include convention for AMD DCE ASICs: field names must match register offset definitions in adjacent headers and table-driven driver code.
- Consumers likely include AMDGPU/DC display code that uses helpers/macros for register field packing and MMIO access. Those helpers are not visible here.
- The constants must match the DCE 11.2 hardware register specification. The header itself provides no validation that masks are contiguous, shifts match masks, or fields are legal for a given ASIC revision.
- The `*_MASK` and `*__SHIFT` pairs depend on C preprocessor textual inclusion. Name collisions, include order, and architecture-specific register-map selection are managed outside this chunk.

## Risks and Edge Cases

- Because this is generated bitfield data, a single incorrect mask or shift can silently program the wrong hardware bits. The compiler cannot detect semantic mismatches between a mask and its shift.
- The line range begins inside `DC_GPIO_DDC2_MASK`; earlier DDC2 fields are not visible here, so any assessment of that register's full layout is incomplete in this chunk.
- The line range ends inside `DMCU_INTERRUPT_STATUS`; later interrupt fields, if any, are outside this report.
- Several interrupt/status registers define occurred and clear fields on the same bit positions, for example static-screen and DMCU interrupt fields. Consumers must use the proper read/write semantics for status versus write-one-to-clear behavior.
- Reserved macro control fields expose full `0xffffffff` masks. Treating those as ordinary writable fields could be risky unless the consuming code and hardware documentation explicitly allow access.
- Address fields such as graphics primary/secondary/recovery surface addresses expose low and high portions separately. Consumers must coordinate programming order and alignment requirements outside this header.
- Pad electrical controls are repeated across DDC, AUX, HPD, I2C, I2S/SPDIF, and VGA-related registers. Cross-register consistency matters for signal integrity but is not encoded by these constants.
- Many similarly named fields differ subtly by bit position or grouping, such as HPD5/HPD6 positions, power-sequence HSYNC/VSYNC bits, and AUX/HPD pair controls. Manual use is error-prone without table-driven register access.

## Unresolved Cross-Chunk References

- The full `DC_GPIO_DDC2_MASK` definition starts before line 4040. Missing leading fields must be read from the previous chunk to reconstruct the whole DDC2 mask register.
- `DMCU_INTERRUPT_STATUS` continues after line 7908 if additional fields exist. The visible part ends at `DCPG_IHC_DCFE0_POWER_UP_INT_CLEAR`.
- Register offset definitions, register block instance mappings, and any generated enum/table data are outside this `*_sh_mask.h` chunk.
- Consumer code that interprets these constants, including register pack/unpack helpers and hardware sequencing, is outside this source file and must be reviewed separately.
- The relationship between reserved windows and real hardware access policy is not resolvable from this chunk alone.


### chunk_0876d6a958a0_0003 lines 7909-11518

# Chunk Research: chunk_0876d6a958a0_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_2_sh_mask.h`
Line range: 7909-11518

## Scope

This chunk is a middle slice of the generated AMD DCE 11.2 shift/mask header. It contains only C preprocessor `#define` constants for register field masks and bit shifts; it has no functions, structs, variables, inline helpers, or executable logic.

The requested range starts inside the `DMCU_INTERRUPT_STATUS` field family, after earlier DMCU interrupt fields already appeared in a previous chunk. It ends inside the color-management prescale fields at `PRESCALE_VALUES_B__PRESCALE_BIAS_B__SHIFT`, before the corresponding blue scale field and later color-management/output-processing definitions. The range is therefore not a complete logical header section by itself.

## APIs And Data Defined

The public API surface is macro-only. Each field is exposed as paired constants in the generated form:

- `<REGISTER>__<FIELD>_MASK`
- `<REGISTER>__<FIELD>__SHIFT`

These macros are intended to be combined with DCE 11.2 register address macros from companion generated headers and AMDGPU register access helpers. Major register domains visible in this chunk are:

- DMCU interrupt routing and status: `DMCU_INTERRUPT_STATUS`, `_STATUS_1`, `DMCU_INTERRUPT_TO_HOST_EN_MASK`, `DMCU_INTERRUPT_TO_UC_EN_MASK`, and `DMCU_INTERRUPT_TO_UC_XIRQ_IRQ_SEL` cover ABM readiness/update interrupts, SCP/MCP/internal microcontroller interrupts, DSI/DCFE/DCFEV power-up and power-down events, static-screen events, vblank events, and generic DMCU interrupt bits.
- DMCU scratch, counters, checksum, clock gating, and communication ports: `DC_DMCU_SCRATCH`, `DMCU_INT_CNT`, `DMCU_FW_CHECKSUM_SMPL_BYTE_POS`, `DMCU_UC_CLK_GATING_CNTL`, `MASTER_COMM_*`, and `SLAVE_COMM_*` define host-to-DMCU and DMCU-to-host byte lanes, command registers, interrupt request bits, and message-in-progress state.
- DMCU and DCE performance-monitor interrupts: `DMCU_PERFMON_INTERRUPT_STATUS1..5`, `DMCU_PERFMON_INTERRUPT_TO_UC_EN_MASK1..5`, and `DMCU_PERFMON_INTERRUPT_TO_UC_XIRQ_IRQ_SEL1..5` define occurred/clear, enable, and XIRQ routing fields for DCI, DCO, DCCG, DCFE0..5, writeback, DCRX, DCCG_PERFMON2, and DCFEV0..1 performance counter interrupts plus counter-off interrupts.
- DPRX interrupt fields: `DMCU_DPRX_INTERRUPT_STATUS1`, `DMCU_DPRX_INTERRUPT_TO_UC_EN_MASK1`, and `DMCU_DPRX_INTERRUPT_TO_UC_XIRQ_IRQ_SEL1` cover DisplayPort receiver stream, MSA, VBID, vertical interrupt, SDP, DPHY error threshold, lock/loss, AUX/I2C/CPU, and AUX timeout events for port 0/stream descriptors visible in this range.
- DisplayPort link, video, DPHY, secondary-data, and MST fields: `DP_LINK_CNTL`, `DP_PIXEL_FORMAT`, `DP_MSA_COLORIMETRY`, `DP_CONFIG`, `DP_VID_STREAM_CNTL`, `DP_STEER_FIFO`, `DP_MSA_MISC`, `DP_VID_TIMING`, `DP_LINK_FRAMING_CNTL`, `DP_DPHY_*`, `DP_SEC_*`, `DP_MSE_*`, and DP debug/test macros describe link training state, pixel format/colorimetry, VBID/MSA timing, PHY training and CRC controls, secondary packet/audio timestamp controls, and MST stream allocation table fields.
- AUX channel fields: `AUX_CONTROL`, `AUX_SW_CONTROL`, `AUX_ARB_CONTROL`, `AUX_INTERRUPT_CONTROL`, `AUX_SW_STATUS`, `AUX_LS_STATUS`, `AUX_SW_DATA`, `AUX_LS_DATA`, `AUX_DPHY_*`, `AUX_GTC_SYNC_*`, and `DP_AUX_DEBUG_A..Q` describe software and link-service AUX transactions, arbitration between software and DMCU, done/ack/mask interrupts, reply counts, timeout/error status, DPHY timing/status, GTC synchronization thresholds and status, and debug windows.
- DVO output fields: `DVO_ENABLE`, `DVO_SOURCE_SELECT`, `DVO_OUTPUT`, `DVO_CONTROL`, `DVO_CRC_*`, `DVO_FIFO_ERROR_STATUS`, and DVO test/debug masks define digital video output enablement, source selection, clock/rate/channel/color/sync polarity controls, CRC controls/results, and FIFO error calibration/ack state.
- Frame buffer compression fields: `FBC_CNTL`, `FBC_START_STOP_DELAY`, `FBC_COMP_CNTL`, `FBC_COMP_MODE`, `FBC_DEBUG*`, `FBC_IND_LUT0..15`, `FBC_CSM_REGION_OFFSET_*`, `FBC_CLIENT_REGION_MASK`, `FBC_DEBUG_CSR*`, `FBC_MISC`, `FBC_STATUS`, `FBC_ALPHA_*`, and FBC test/debug macros define compression enable/source/modes, supported compression depths, debug/indirection tables, memory-region offsets, error handling, alpha handling, and decompressor force/reset controls.
- Formatter fields: `FMT_CLAMP_*`, `FMT_DYNAMIC_EXP_CNTL`, `FMT_CONTROL`, `FMT_BIT_DEPTH_CONTROL`, `FMT_DITHER_RAND_*`, `FMT_CRC_*`, `FMT_DEBUG*`, and FMT test/debug macros describe clamp ranges and formats, dynamic expansion, pixel encoding/subsampling, truncation, spatial and temporal dithering, random seeds/offsets, CRC configuration/signatures, side-by-side stereo, 4:2:0 timing, and debug selectors.
- Line-buffer, memory viewport, and multiview fields: `LB_*`, `LBV_*`, `MVP_*`, and `DC_MVP_LB_CONTROL` describe data format, memory control and size, desktop height, vline/vblank interrupt/status, sync reset, keyer colors, buffer level/urgency/status, AFR flip control, multiview FIFO/control/CRC/debug, and chroma-specific LBV counters.
- Scaler fields: `SCL_*`, viewport/overscan macros, and `SCLV_*` define coefficient RAM selection/data, scaler mode/taps/control, replicate and automatic ratio controls, horizontal/vertical filter ratios and initial phases, round offsets, update locking/completion, sharpness, ALU control, coefficient RAM conflict status, viewport coordinates/sizes, overscan, mode-change detection, and debug/test fields. `SCLV_*` mirrors this for the video/chroma scaler path with additional chroma ratio/init/viewport fields.
- Color-management input fields at the end of the chunk: `COL_MAN_UPDATE`, `COL_MAN_INPUT_CSC_CONTROL`, `INPUT_CSC_*_A`, `INPUT_CSC_*_B`, `PRESCALE_CONTROL`, and partial `PRESCALE_VALUES_*` define update lock/pending/taken state, input color-space conversion mode/type, A and B input CSC matrix coefficients, and prescale bias/scale components.

## Control Flow

There is no runtime control flow in this chunk. The only operation is compile-time macro definition.

Runtime control flow is external. Display driver code includes this header, selects matching register address and mask/shift macros, then performs read-modify-write, poll, set, clear, and wait sequences through AMDGPU register access helpers. For example, DMCU interrupt paths can test an `*_OCCURRED_MASK` and clear the same bit with an `*_CLEAR_MASK`; AUX transaction code can start a software request, poll `AUX_SW_STATUS__AUX_SW_DONE`, and inspect timeout/overflow/reply-count fields; scaler and color-management code can lock updates, write ratios or matrix coefficients, then release or poll update completion. Those sequences are not present in the chunk.

The macro naming does encode some implicit state-machine interaction:

- Many interrupt status registers pair `*_INT_OCCURRED` with `*_INT_CLEAR` on the same bit position.
- Many enable/routing registers have the same field layout as their corresponding status register, allowing code to enable, route, and clear one event family consistently.
- Update registers such as `SCL_UPDATE`, `SCLV_UPDATE`, and `COL_MAN_UPDATE` expose pending/taken/lock bits that external code must sequence correctly around multi-register programming.
- AUX and GTC fields expose request/done/status/error bits that external transaction logic must poll and acknowledge.

## State And Data Effects

The macros themselves allocate no storage and have no side effects. When used by driver code, they describe direct access to DCE hardware state:

- Interrupt state: DMCU, performance-monitor, DPRX, AUX, vblank, static-screen, DCFE/DCFEV power, and FIFO/status interrupt fields can be enabled, routed to the microcontroller, routed to XIRQ, observed, and cleared.
- Microcontroller communication state: DMCU scratch, host/master and slave communication registers, interrupt bits, and in-progress flags form a shared command/data mailbox between host code and display microcontroller firmware.
- Link and AUX state: DP link training, DPHY symbols/scrambling/CRC, secondary packets, MST allocation, AUX arbitration, AUX DPHY timing, and GTC sync fields model live display link and sideband transaction state.
- Display pipeline state: DVO output controls, FBC compression/decompression, FMT clamp/dither/CRC, LB/LBV memory and vline/vblank tracking, MVP multiview state, SCL/SCLV scaling ratios/viewports/taps, and input CSC/prescale coefficients directly affect visible scanout, color, timing, compression, and debug behavior.
- Diagnostic state: test debug index/data registers, performance monitor interrupts, CRC signatures, FIFO status, AUX debug windows, scaler conflict status, and FBC debug CSR fields expose debug and instrumentation surfaces that can influence or report hardware internals.

## Dependencies

- The include guard, license banner, and earlier DCE 11.2 definitions are outside this chunk. This slice assumes the surrounding header context from `dce_11_2_sh_mask.h`.
- Register address macros are not defined here. Consumers need matching DCE 11.2 address headers, typically `dce_11_2_d.h` or related generated `*_d.h` files, to pair a register address with these field masks and shifts.
- Consumers depend on kernel/AMDGPU register access helpers and field helper macros outside this file, such as raw `RREG32`/`WREG32` paths and display-engine helper code that builds read-modify-write values from mask/shift pairs.
- The generated names correspond to AMD DCE 11.2 hardware blocks. Correct use depends on display topology and ASIC-specific instance routing outside the header, especially for replicated DCFE, DCFEV, DP/AUX, LB/LBV, SCL/SCLV, and pipe-related blocks.
- Legal values for enumerated fields are mostly not defined in this chunk. Names reveal field purpose, but not all value encodings for pixel formats, colorimetry, dither modes, scaler modes, tap counts, AUX state values, link rates, or color-space conversion modes.
- Adjacent chunks are needed to complete partial field families at both boundaries.

## Risks And Invariants

- Mask/shift pairs must remain consistent. A correct mask with an incorrect shift, or vice versa, silently writes or decodes the wrong hardware bitfield.
- Many fields intentionally reuse the same bit for status and write-one-to-clear semantics, for example `*_INT_OCCURRED` and `*_INT_CLEAR`. Treating these as independent fields can clear events accidentally.
- Families are highly repetitive across counters, pipes, lanes, DCFE instances, and debug windows. Copy/paste or generated-data drift can produce off-by-one bit positions that are hard to detect in review.
- Interrupt enable/routing registers mirror status layouts. If software enables a bit from one family using a mask from a similarly named but different family, interrupts can be missed, misrouted, or repeatedly asserted.
- AUX, DPHY, DP link-training, MST, scaler update, color-management update, and FBC control fields affect hardware state machines. Incorrect sequencing can cause failed AUX transactions, bad link training, visible corruption, stale coefficients, CRC mismatches, underflow/fifo errors, or display hangs.
- Several debug/test/force fields are not passive observations. Examples include FBC force/reset/decompressor controls, AUX test/debug writes, DVO FIFO recalibration, scaler coefficient RAM writes, and DP PHY test/training controls.
- The chunk boundary is itself a risk for automated analysis: line 7909 starts after `DMCU_INTERRUPT_STATUS` already began, and line 11518 stops before `PRESCALE_VALUES_B` is complete.

## Unresolved Cross-Chunk References

- Earlier chunks define the start of `DMCU_INTERRUPT_STATUS`, including the fields before `DCPG_IHC_DCFE1_POWER_UP_INT_OCCURRED`, plus the file header and include guard.
- Later chunks complete the prescale blue component fields and continue through remaining color-management/output-processing register masks for this DCE 11.2 header.
- Companion address definitions for every register named here are outside this chunk.
- Driver call sites that program DMCU mailboxes, handle DMCU/DPRX/perfmon/AUX interrupts, perform DP link/AUX transactions, configure FBC/FMT/LB/MVP/SCL/SCLV, and load input CSC/prescale values are outside this generated mask file.
- Hardware value tables and sequencing rules for enumerated fields, clear-on-write fields, update locks, and debug/test registers are not visible in the mask/shift definitions alone.


### chunk_a6e1bed09c49_0004 lines 11519-15030

# Chunk Research: chunk_a6e1bed09c49_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_2_sh_mask.h`  
Line range: 11519-15030

## Scope

This chunk is a declarative register bitfield section from the AMD DCE 11.2 generated ASIC register mask header. It contains only C preprocessor `#define` constants, almost entirely paired `*_MASK` and `*__SHIFT` macros. There are no functions, structs, enums, inline helpers, executable statements, or local comments in this line range.

The visible register families cover the tail of color-management output conversion, denormalization clamp and gamma correction registers, UNP graphics/front-end registers, legacy VGA register fields, DPG/DPGV display power-gating and watermark controls, and a large Azalia/HD-audio over HDMI/DP register block. The chunk starts mid-family with `PRESCALE_VALUES_B__PRESCALE_SCALE_B` and ends mid-family at `AZALIA_F2_CODEC_INPUT_PIN_CONTROL_MULTICHANNEL7_ENABLE__MULTICHANNEL7_CHANNEL_ID_MASK`; its final `__SHIFT` partner is outside this requested range.

## APIs And Data Surface

The exported surface is macro-only. Downstream AMDGPU/DC/DCE code can use these constants to compose register values, extract bitfields from MMIO reads, or describe hardware register layouts to generic register access helpers.

Major visible macro groups:

- Color management and CSC: `COL_MAN_OUTPUT_CSC_CONTROL`, paired `OUTPUT_CSC_C11_C12_*` through `OUTPUT_CSC_C33_C34_*`, `DENORM_CLAMP_CONTROL`, per-channel `DENORM_CLAMP_RANGE_*`, `COL_MAN_FP_CONVERTED_FIELD`, `GAMMA_CORR_CONTROL`, `GAMMA_CORR_LUT_*`, and `GAMMA_CORR_CNTLA/CNTLB_*` start/slope/end/region controls.
- UNP graphics path: `UNP_GRPH_CONTROL`, `UNP_GRPH_CONTROL_C`, `UNP_GRPH_CONTROL_EXP`, swap controls, primary/secondary L/C surface addresses and high-address registers, pitch, viewport offsets and extents, update/lock bits, outstanding request limits, DVMM PTE/debug state, page-flip interrupt status/control, stereo-sync flip state, CRC controls, hardware rotation, and UNP debug/test indexed access.
- Legacy VGA and DAC state: `GENMO_*`, `GENENB`, `GENFC_*`, `GENS*`, `DAC_*`, VGA sequencer `SEQ*`, CRTC `CRT*`, graphics controller `GRA*`, attribute controller `ATTR*`, render/source/mode controls, memory base/pitch/surface-address controls, HDP/cache controls, per-display `D1VGA_CONTROL` through `D6VGA_CONTROL`, VGA interrupts/status/test/debug controls, and sequencer reset controls.
- BPHY/DAC and DPG/DPGV display power controls: `BPHYC_DAC_*`, `DPG_PIPE_*`, `DPG_WATERMARK_MASK_CONTROL`, `DPG_PIPE_STUTTER_CONTROL`, `DPG_PIPE_NB_PSTATE_CHANGE_CONTROL`, non-latched stutter controls, DPG repeaters/debug/DVMM status, and mirrored `DPGV0_*`/`DPGV1_*` variants.
- Azalia root/controller registers: immediate command interfaces, global capabilities/version/control/status, wake/status, stream payload capability, interrupt control/status, CORB/RIRB buffers, DMA position, stream synchronization, latency counters, DMA/cache/clock controls, CRC controls, FIFO/output/pack error state, DTO/SCLK/underflow controls, and payload/arbitration controls.
- Azalia codec function/converter/pin surfaces for F0 and F2: root/function parameters, power/reset/subsystem IDs, audio widget capabilities, stream format and sample-rate fields, converter format/channel-stream IDs, digital converter channel-status fields, stripe/ramp/GTC embedding controls, pin capabilities and configuration defaults, speaker/channel allocation, audio descriptors, multichannel enable/mute/channel-id fields, lipsync/HBR controls, sink info/description fields, hot-plug, unsolicited response, LPIB snapshot, IEC 60958 channel status override bytes, input converter fields, and input pin fields.

## Control Flow

There is no runtime control flow in this chunk. The ordering is data-layout ordering: register groups are emitted as contiguous macro blocks, and each logical bitfield is represented by a mask macro plus a shift macro. The effective downstream flow is established by users of the header:

- Write paths normally clear a target mask from a register value, left-shift a field value by the corresponding `__SHIFT`, mask it, and OR it into the register value before MMIO write.
- Read paths normally mask a register value and right-shift by the corresponding `__SHIFT` to recover a field value.
- Indexed register access is implied for groups such as `COL_MAN_FP_CONVERTED_FIELD`, VGA `SEQ8/CRTC8/GRPH8`, `UNP_TEST_DEBUG_*`, `DPG_TEST_DEBUG_*`, and Azalia immediate command/index/data interfaces, but the actual index sequencing is not visible in this header slice.
- Repeated hardware instances are encoded by macro name rather than loops: display VGA controls are duplicated as `D1VGA_CONTROL` through `D6VGA_CONTROL`; display power-gating variants appear as base `DPG_*` plus `DPGV0_*` and `DPGV1_*`; audio descriptors and sink descriptions are expanded as numbered macros.

## State

This file does not allocate or mutate software state. The state described by the macros is hardware register state in DCE 11.2 display/audio blocks.

Visible state categories include:

- Color output state: output color-space conversion matrix coefficients, denormalization clamp mode/ranges, input/output gamma LUT controls, and gamma piecewise region descriptors for A/B channels.
- Graphics plane state: UNP graphics format, tiling, crossbar/endian swap, primary/secondary surface addresses, pitch, viewport coordinates, update locks, pending/taken update flags, DVMM PTE behavior, page-flip interrupts, stereo-sync flip pending bits, CRC capture, rotation, and debug selectors.
- VGA compatibility state: generic VGA mode/status, DAC palette indexing/data, sequencer reset/memory-map controls, CRTC timing/cursor/display-start fields, graphics controller modes, attribute palette/mode fields, display-pipe VGA selection, render mode, cache/memory aperture behavior, interrupts, and clear/status bits.
- Power and watermark state: DPG/DPGV arbitration weights, urgency/stutter/NB-pstate watermarks, DPM and memory-clock change enables, non-latched stutter policy, repeater programming, and DVMM forced-flip status/clear bits.
- Azalia audio state: HDA global controller capabilities and reset/interrupts, CORB/RIRB and DMA descriptors, stream format/control/status, cyclic buffer and LPIB positions, clock gating, CRC/debug counters, output/input payload capabilities, codec power/reset/subsystem identity, HDMI/DP pin capabilities/config defaults, audio descriptors, sink information, channel allocation, IEC 60958 channel-status overrides, converter digital status, GTC timestamp embedding, hot-plug and unsolicited response state, HBR enable/capability, and multichannel enable/mute/channel-id fields.

## Dependencies

This chunk depends on the rest of `dce_11_2_sh_mask.h` for a complete DCE 11.2 bitfield namespace. The adjacent chunks provide preceding color-management and register families and the remaining Azalia definitions after line 15030.

The macro names correspond to register names defined elsewhere, typically in the companion offset/address header for this ASIC generation. Consumers need both the register address macro and the mask/shift macro to perform typed MMIO access.

Likely users are AMDGPU display and audio code under `drivers/gpu/drm/amd/`, especially DCE/DC register access layers that include generated `asic_reg` headers and use register helper macros for read-modify-write operations. This chunk itself has no include dependencies visible because it is only a section of a larger header.

Several fields mirror hardware specifications rather than Linux-owned abstractions:

- VGA fields depend on legacy VGA register semantics and DCE-specific display-pipe routing.
- Azalia fields depend on HD Audio/HDMI/DisplayPort audio codec semantics, including CORB/RIRB, stream descriptors, pin widget capabilities, IEC 60958 channel-status bytes, sink descriptors, and unsolicited response behavior.
- DPG/DPGV fields depend on display memory arbitration, stutter/self-refresh, NB p-state change, DVMM, and watermark programming rules enforced in other driver code.

## Risks

- Mask/shift correctness is critical. A one-bit error can silently program the wrong hardware field, corrupt adjacent fields, or misread status bits. This is especially risky for dense registers such as Azalia interrupt/status fields, VGA timing fields, DPG watermarks, and gamma region descriptors.
- Some register names contain repeated `MASK` wording, such as `*_WATERMARK_MASK_MASK` and `GAMMA_CORR_LUT_WRITE_EN_MASK__..._MASK`. These are legitimate generated names for fields named `*_MASK`, but they are easy to misuse or "simplify" incorrectly.
- The chunk contains many repeated numbered and instance-specific patterns. Mechanical edits can accidentally change one instance but not its peers, for example `D1VGA_CONTROL` through `D6VGA_CONTROL`, `DPGV0` versus `DPGV1`, audio descriptor 0-13, or multichannel lane groups.
- The line range ends after a `_MASK` without the matching `__SHIFT` for `AZALIA_F2_CODEC_INPUT_PIN_CONTROL_MULTICHANNEL7_ENABLE__MULTICHANNEL7_CHANNEL_ID`; tools that process chunks independently must not infer that the field has no shift definition.
- Read/clear/status fields are indistinguishable from writable control fields at this layer. Downstream code must know register access semantics from the register spec or driver logic; this header only provides bit positions.
- Several fields represent global or timing-sensitive hardware behavior: controller reset, stream DMA control, CORB/RIRB pointers, clock gating, hot-plug/unsolicited response, display stutter/DPM/P-state watermarks, and page-flip update locks. Incorrect values can cause display underruns, audio loss, missed hot-plug events, or hangs.

## Unresolved Cross-Chunk References

- Lines before 11519 contain the beginning of the color-management family, including at least the earlier pieces of `PRESCALE_VALUES_B` and likely related input gamma/prescale fields needed to understand the first visible macro.
- Lines after 15030 contain the rest of `AZALIA_F2_CODEC_INPUT_PIN_CONTROL_MULTICHANNEL7_ENABLE`, starting with the missing `MULTICHANNEL7_CHANNEL_ID__SHIFT`, and likely additional F2 input-pin or Azalia tail definitions.
- Companion address/register headers are not visible in this chunk, so exact MMIO offsets and register instance mapping cannot be resolved here.
- Consumer code that writes these fields is outside this header. This report cannot determine which masks are actively used, which are legacy/generated-only, or which register fields have special read-clear/write-one-to-clear semantics.
- Hardware-level semantics for enumerated values are not included. The macros identify bit positions but not valid value ranges beyond mask widths, reset values, side effects, or programming sequences.


### chunk_beba1d062519_0005 lines 15031-18695

# Chunk Research: chunk_beba1d062519_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_2_sh_mask.h`
Line range: 15031-18695

## Scope

This chunk is the final slice of the DCE 11.2 shift/mask header. It contains 3,663 `#define` constants and the closing `#endif /* DCE_11_2_SH_MASK_H */`. The definitions expose hardware register field masks and bit shifts for AMD DCE 11.2 display, audio, writeback, interrupt, I2C, XDMA, PHY, PLL, and DisplayPort/HDMI transmitter blocks. There are no functions, structs, enums, or executable control-flow statements in this range.

The chunk starts mid-register-family with the last `AZALIA_F2_CODEC_INPUT_PIN_CONTROL_MULTICHANNEL7_ENABLE` shift definition, so the matching mask and earlier Azalia definitions are outside this chunk. It ends with complete `DPCSTX_*` field definitions followed by the file-level include-guard terminator.

## APIs And Data Surface

The public API in this chunk is a preprocessor namespace of `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT` constants. Callers combine these with register addresses from `dce_11_2_d.h`, for example `mmBLND_CONTROL`, `mmDC_I2C_CONTROL`, `mmXDMA_MSTR_CNTL`, `mmPPLL_UPDATE_CNTL`, and `mmDPCSTX_TX_CNTL`.

Major register families covered:

- `AZALIA_F2_CODEC_INPUT_PIN_CONTROL_*`: tail of input audio pin control masks for multichannel input, channel allocation, input activity/status, infoframe fields, channel status, LPIB snapshot, and timer snapshot.
- `BLND_*` and `BLNDV_*`: blender control, stereo/alpha modes, update locking, underflow interrupt state/ack/mask, vertical update locking, register update status, and debug/test access. `BLNDV_*` mirrors the main blender set for the virtual pipe path.
- `WB_*` and `CNV_*`: writeback enable, clock/memory power control, converter capture mode, crop/source/window dimensions, CSC coefficients, round offsets, clamps, CRC/test/debug, input selection, soft reset, and warm-up controls.
- `DCFE_*` and `DCFEV_*`: display controller front-end clock gates, soft reset fields, memory power control/status, flush state, debug fields, and virtual front-end/DMIFV equivalents.
- `DC_HPD_*`: hot-plug-detect interrupt status/control, HPD control, fast-training control, and toggle filter timing.
- `DCO_*`, `DISP_INTERRUPT_STATUS*`, `FMT_MEMORY*_CONTROL`, `DPDBG_*`, and `DIG_SOFT_RESET*`: display core scratch registers, VCE control, chained display interrupt status registers through `CONTINUE10`, DCO memory/clock/power/reset/debug controls, formatter memory controls, DP debug interrupt fields, digital soft reset fields, stereosync, HDMI RX status timer, PSP interrupt/status clear, and generic interrupt message/clear fields.
- `DC_I2C_*` and `GENERIC_I2C_*`: DDC/I2C engine control, arbitration, interrupt control, software status, DDC1-DDC6 and VGA hardware status/speed/setup, transaction slots, data port, EDID detect, read-request interrupt decoding, and generic I2C pin selection/debug.
- `CRTCV_*`: virtual CRTC timing totals, blank/sync windows, control, start-line behavior, overscan/black colors, CRC controls/windows/data, and test debug fields.
- `XDMA_*`: XDMA client configuration, local surface tiling, interrupts, clock gating, memory power, status/debug, page controls, master/slave channel control, local/remote/cache address fields, urgent controls, NACK/status, latency/performance counters, and remote GPU address fields.
- `CMD_BUS_*`, `MARGIN_DEEMPH_*`, `TX_DISP_RFU*`, and `COMMON_*`: per-lane transmitter command bus, margin/de-emphasis, reserved-for-future-use lane registers, and common lane power/reset/impedance/control fields.
- `FREQ_CTRL*`, `BW_CTRL_*`, `CAL_CTRL`, `LOOP_CTRL`, `VREG_CFG`, `OBSERVE*`, `DFT_OUT`, `PLL_WRAP_CNTRL*`, and `PPLL_*`: clock/PLL frequency control words, bandwidth, calibration, loop control, regulator configuration, observation/debug/DFT, wrapper control, pixel PLL refclk/clkout/postdiv/update/status fields.
- `COMP_EN_CTL` and `DPCSTX_*`: compensation/ZCAL controls, DPCS PHY reset, TX symbol clock controls, TX FIFO/link/PLL-update controls, CBUS delays/reset, register/TX FIFO error status and clear/mask fields, indexed/PLL update address/data ports, and DPCSTX debug/test access.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time control-flow role is that line 18695 closes the header guard opened earlier in the file. Functional control flow is supplied by users of these macros through register access helpers such as field read/write macros in AMD display and power-management code.

Several hardware protocols are implicit in the field names:

- Update-lock protocols: `BLND_UPDATE_LOCK`, `CNV_UPDATE_LOCK`, `PPLL_UPDATE_LOCK`, and related pending/taken/ready bits describe caller-managed sequencing around double-buffered or synchronized register updates.
- Interrupt protocols: status, ack/clear, and mask fields appear for blender underflow, display interrupt chains, HPD, DC I2C, generic I2C, DP debug, PSP/generic DCO, XDMA, and DPCSTX FIFO errors.
- Reset/clock protocols: `*_SOFT_RESET`, `*_CLOCK_ENABLE`, gate-disable, clock-on, and memory power-state fields expose ordering-sensitive controls that must be driven by higher-level driver code.
- Indexed access protocols: `DPCSTX_PLL_UPDATE_ADDR/DATA`, `DPCSTX_INDEX_MODE_ADDR/DATA`, and multiple `*_TEST_DEBUG_INDEX/DATA` pairs define address/data windows where callers must write an index before reading or writing data.

## State And Side Effects

The macros themselves have no storage or side effects. They describe mutable hardware state in memory-mapped or indexed registers. State categories visible in this chunk include:

- Display composition state: blender gain, mode, stereo polarity/type, alpha, feedthrough, update status, and virtual blender equivalents.
- Capture/writeback state: writeback enable, converter crop/source sizes, CSC matrix and clamps, CRC/test signatures, debug source selection, soft reset, and warm-up parameters.
- Power and clock state: DCO/DCFE/DCFEV/WB memory power modes and states, clock gating disable bits, active clock enables, PLL dividers, regulator power/reference fields, and lane power management.
- Event/interrupt state: chained display interrupt status continuation bits, HPD and AUX events, I2C events, underflows, read-request events, XDMA errors/status, DPCSTX FIFO errors, and PSP/generic interrupt messages.
- Link/PHY state: per-lane TX control, margin/de-emphasis, common resets/ZCAL, DPCSTX TX FIFO/link mode, CBUS delays, PLL update handshakes, and debug muxes.
- Data movement state: XDMA master/slave enables, surface base/pitch/tiling, remote GPU addresses, cache base, urgent thresholds, NACK accounting, latency/perf measurement, and channel start/dimensions.

## Dependencies

This header depends on consumers having the matching register address definitions from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_2_d.h`. The chunk only supplies field masks/shifts; it does not identify register offsets by itself.

Known direct includes of `dce_11_2_sh_mask.h` in this tree include:

- `sources/linux/drivers/gpu/drm/amd/display/dc/dce112/dce112_compressor.c`
- `sources/linux/drivers/gpu/drm/amd/pm/powerplay/smumgr/vegam_smumgr.c`

The broader AMD display stack uses generated register field tables and macros across ASIC families. Similar field names also appear in later DCN/DPCS headers, so consumers may rely on this naming convention when building register structs or `REG_UPDATE`/`REG_GET` helper tables.

## Risks

- Bitfield constants are hardware ABI. Any wrong mask or shift can silently program the wrong bit, which is especially risky for PLL, clock, reset, power, HPD/AUX/I2C, and DPCSTX link-training fields.
- This chunk begins with only the `AZALIA_F2_CODEC_INPUT_PIN_CONTROL_MULTICHANNEL7_ENABLE__MULTICHANNEL7_CHANNEL_ID__SHIFT` line; its corresponding mask is in a prior chunk. A merged report should avoid treating the Azalia multichannel7 register as fully defined here.
- The file closes at line 18695. Any generated insertion after this chunk without respecting the include guard would leave definitions outside `DCE_11_2_SH_MASK_H`.
- Several fields encode write-one-to-clear, ack, pending, lock, reset, or clock gate semantics in their names but not in type-safe APIs. Callers must know whether a bit is status-only, sticky, clear-on-write, or safe to modify through read-modify-write.
- Names such as `*_MASK_MASK` occur for fields whose field name itself includes `MASK` (for example interrupt-mask or CRC-mask fields). Tooling that strips suffixes naively can misidentify the field name.
- Some register families are repeated by pipe, lane, or continuation number. Generated code that assumes contiguous ordinal mapping must verify the address file and hardware docs, not only these field constants.

## Unresolved Cross-Chunk References

- Prior chunk needed for the beginning of the Azalia F2 input-pin control group, including the mask paired with the first shift at line 15031.
- Prior chunks needed for the start of the header guard, licensing block, and earlier DCE 11.2 register field families before `AZALIA_F2_CODEC_INPUT_PIN_CONTROL_*`.
- Matching address definitions are outside this source file in `dce_11_2_d.h`; this chunk cannot resolve register offsets, indexed-vs-mmio access type, or per-instance address stride by itself.
- Consumer behavior is outside this chunk. In particular, correct sequencing for update locks, PLL update handshakes, I2C transactions, XDMA start/urgent controls, and DPCSTX indexed writes must be confirmed in driver code or hardware documentation.

