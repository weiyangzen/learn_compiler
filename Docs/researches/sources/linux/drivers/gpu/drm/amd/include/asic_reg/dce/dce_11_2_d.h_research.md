# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_2_d.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_037204f3bb38_0001: lines 1-3030
- chunk_4b923ab401c9_0002: lines 3031-6044
- chunk_21a11377cca4_0003: lines 6045-9071
- chunk_d35fd3aaba61_0004: lines 9072-10084

## Synthesized Findings

### chunk_037204f3bb38_0001 lines 1-3030

# Chunk Research: chunk_037204f3bb38_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_2_d.h`
Line range: 1-3030

## Scope

This chunk is the opening portion of the DCE 11.2 register-address header. It contains the license block, include guard start, and 3,005 preprocessor constants mapping AMD display-controller register names to numeric MMIO or indexed-register addresses.

The range is declarative only: it defines `#define` symbols such as `mmCRTC_H_TOTAL`, `mmDCCG_AUDIO_DTO0_PHASE`, `mmDC_GPIO_HPD_MASK`, and `mmDCIO_UNIPHY0_UNIPHY_MACRO_CNTL_RESERVED156`. It does not contain functions, structs, enums, field masks, or executable code. Bitfield masks and shifts for these addresses are expected in the paired `dce_11_2_sh_mask.h` header, not in this chunk.

## APIs And Data Defined

- Header guard: `DCE_11_2_D_H` begins at the top of the file and remains open past this chunk.
- Power-gating and display-core power-management registers:
  - `mmPIPE0_PG_CONFIG` through `mmPIPE5_PG_STATUS`.
  - `mmDCPG_INTERRUPT_STATUS`, `mmDCPG_INTERRUPT_CONTROL`, `mmDCPG_INTERRUPT_CONTROL2`.
  - `mmDC_IP_REQUEST_CNTL`, `mmDC_PGFSM_*`, `mmDC_PGCNTL_STATUS_REG`, and DCPG debug index/data registers.
- Backlight and adaptive backlight management registers:
  - `mmBL1_PWM_*` for PWM levels, duty cycle, ABM control, sampling, and lock.
  - `mmDC_ABM1_*` for ABM coefficients, thresholds, histogram/luma-stat collection, sample rates, histogram result bins, overscan pixel value, and master lock.
  - `mmABM_TEST_DEBUG_INDEX` and `mmABM_TEST_DEBUG_DATA`.
- CRTC register address aliases:
  - Base aliases such as `mmCRTC_H_TOTAL`, `mmCRTC_V_TOTAL`, `mmCRTC_CONTROL`, `mmCRTC_STATUS`, `mmCRTC_INTERRUPT_CONTROL`, color registers, vertical interrupt registers, CRC windows/data, external timing sync, static screen, 3D, GSL, and test debug registers.
  - Per-instance aliases for CRTC0 through CRTC5. For each logical CRTC register, the chunk maps the six instances to separate address ranges: CRTC0 around `0x1bxx`, CRTC1 around `0x1dxx`, CRTC2 around `0x1fxx`, CRTC3 around `0x41xx`, CRTC4 around `0x43xx`, and CRTC5 around `0x45xx`.
- DAC and performance-monitor registers:
  - `mmDAC_*` covers DAC enable/source, CRC, sync tristate, autodetect, forced output/data, powerdown, comparator, DFT, FIFO, and debug registers.
  - `mmPERFCOUNTER_*` and `mmPERFMON_*` define shared perf counter registers plus aliases for `DC_PERFMON0` through `DC_PERFMON13` across multiple display blocks.
- Display clock, PLL, and DCCG registers:
  - Reference/display/DP clock controls, AVSYNC/GTC/DS DTO controls, SMU/DMCU interrupt controls, clock-gate controls, PHYPLL pixel-rate controls, DP DTOs for CRTC0-5, SYMCLK enables, audio DTO controls, DCCG debug registers, and `mmDENTIST_DISPCLK_CNTL`.
  - Repeated reserved macro blocks for CPLL0-3 and PLL0-2 (`mmCPLL_MACRO_CNTL_RESERVED*`, `mmPLL_MACRO_CNTL_RESERVED*`, and `mmDCCG_*` instance aliases).
- DMIF, DVMM, MCIF, RBBMIF, DCI, and pipe-buffer address constants:
  - Global DMIF status/control/debug, per-pipe arbitration/max-request/buffer-control registers, DVMM PTE/fault/control registers, MCIF control/VMID/memory registers, RBBMIF timeout/status, and DCI clock/memory-power/reset/debug registers.
- DCIO, GPIO, and output/link registers:
  - Generic DCIO registers, UNIPHY link and channel crossbar controls, impedance calibration, pinstraps, DVO/LVTMA/backlight PWM, GSL/swaplock, GPU timer, soft reset, DPCS interrupts, semaphores, and DCIO debug indexed constants.
  - GPIO groups for generic, DDC1-6, DDCVGA, sync, genlock, HPD, power sequencing, I2C pad, I2S/SPDIF, AUX, HPD control, and receiver enable.
- UNIPHY reserved macro matrix:
  - The chunk starts a large repeated matrix at line 1625. Each `mmUNIPHY_MACRO_CNTL_RESERVED<N>` base alias is paired with per-instance `mmDCIO_UNIPHY0` through `mmDCIO_UNIPHY7` aliases.
  - The visible matrix covers `RESERVED0` through the first instance of `RESERVED156`. The remaining aliases for `RESERVED156` and later reserved entries continue after this chunk.
- Indexed-register constants:
  - A smaller number of `ix*` constants appear for debug or indirect register indexes, including `ixDMIF_DEBUG02_CORE0`, `ixDMIF_DEBUG02_CORE1`, `ixIDDCCIF02_DBG_DCCIF_C`, `ixIDDCCIF04_DBG_DCCIF_E`, `ixIDDCCIF05_DBG_DCCIF_F`, and `ixDCIO_DEBUG*`.

## Control Flow

There is no runtime control flow in this chunk. The macros are expanded by C preprocessor consumers into numeric register addresses used by register access helpers elsewhere in the AMDGPU/display code.

The implied runtime flow is:

1. DCE 11.2-specific source files include this header and the paired mask header.
2. Higher-level register helper macros or functions, such as direct `RREG32`/`WREG32` paths or display-core register tables, select a macro by block and instance.
3. The selected numeric address is used for MMIO access, indirect indexed access, or generated register-table initialization.

The CRTC and UNIPHY groups encode instance selection in the macro name rather than in code here. For example, a generic CRTC register can be referred to through a base alias or through a per-instance alias, while consuming code decides which instance is active.

## State And Data Effects

- The header itself has no storage, no initialization, and no state mutation.
- Runtime state effects occur only when consumers use these constants to read or write hardware registers.
- The constants address display-pipeline state including power gating, backlight/ABM state, timing-generator programming, interrupts, CRC/debug capture, display/performance counters, clocks and PLLs, memory interface state, GPIO/HPD/DDC/AUX controls, and link/PHY configuration.
- Correct behavior depends on address identity:
  - Some aliases intentionally share values, such as `mmCRTC_H_TOTAL` and `mmCRTC0_CRTC_H_TOTAL`.
  - Per-instance aliases intentionally follow block-specific strides that are not uniform across all blocks.
  - Reserved macro entries are still addressable hardware registers and may be used by low-level bring-up, diagnostics, or generated register sequences even though names do not describe bit semantics.

## Dependencies

- Primary consumers include DCE 11.2 display and power-management code. Visible include sites in this repository include:
  - `sources/linux/drivers/gpu/drm/amd/display/dc/dce112/dce112_compressor.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dce112/dce112_hwseq.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dce112/dce112_clk_mgr.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dce112/dce112_resource.c`
  - `sources/linux/drivers/gpu/drm/amd/pm/powerplay/smumgr/vegam_smumgr.c`
- The paired semantic dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_2_sh_mask.h`, which supplies register-field shifts and masks for these address names.
- Register access depends on AMDGPU/display helper infrastructure outside this chunk, including MMIO read/write helpers, generated register-list macros, block-instance macros, and display-core hardware sequencing code.
- This header is part of a family of ASIC register headers. Adjacent versions such as `dce_11_0_d.h`, `dce_8_0_d.h`, and `dce_12_0_offset.h` expose similar names with version-specific addresses and, for newer offset headers, base-index metadata.

## Risks And Invariants

- This is likely generated hardware collateral. Manual edits are high risk because a one-nibble address change can redirect reads/writes to unrelated display hardware.
- Alias equality is intentional and must be preserved. Generic aliases commonly equal the instance-0 address; changing only one name in an alias group would create inconsistent behavior between generic and instance-specific call sites.
- Instance mapping is an invariant. CRTC0-5, perfmon0-13, CPLL/PLL instances, and UNIPHY0-7 aliases encode hardware layout in macro names. Reordering or normalizing them mechanically could break register access.
- The chunk boundary splits a logical UNIPHY reserved-register group. Line 3030 contains only `mmDCIO_UNIPHY0_UNIPHY_MACRO_CNTL_RESERVED156`; the aliases for UNIPHY1-7 and subsequent reserved entries are outside the requested range.
- Address constants use hexadecimal integer literals without type annotations. They rely on existing register-access helper expectations for address units and base selection; consumers must not reinterpret them as byte offsets without checking the local access convention.
- The `ix*` constants are not MMIO addresses in the same sense as `mm*` constants. Confusing indexed debug-register identifiers with direct register offsets would cause incorrect accesses.
- Because field masks are separate, this chunk alone is insufficient to validate whether a write preserves reserved bits or uses legal field values.

## Unresolved Cross-Chunk References

- The include guard closing `#endif` is outside this chunk.
- The rest of the UNIPHY reserved macro matrix continues after line 3030, starting with the remaining `RESERVED156` instance aliases.
- Later portions of this same header define additional DCE 11.2 register address groups not visible here.
- The paired `dce_11_2_sh_mask.h` field definitions are outside this source range, so bit-level semantics for the visible addresses are unresolved here.
- The generated source or register database used to produce this header is not visible in the chunk.
- Runtime register access patterns, sequencing requirements, locking, polling, and hardware workarounds are in consuming C files and display-core helper headers, not in this declarative address range.


### chunk_4b923ab401c9_0002 lines 3031-6044

# Chunk Research: chunk_4b923ab401c9_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_2_d.h`
Line range: 3031-6044

## Scope

This chunk is a generated-style DCE 11.2 register address header slice. It contains only C preprocessor `#define` constants mapping symbolic AMD display-controller register names to MMIO register offsets. It has no functions, structs, enums, includes, or executable statements in the requested range.

The range starts in the middle of the `UNIPHY_MACRO_CNTL_RESERVED` address block and ends in the middle of the DisplayPort multi-stream secondary allocation table (`DP_MSE_SAT*`) block, so it is not a standalone register family boundary.

## APIs And Data Defined

- The public surface of this chunk is a large set of `mm...` register-address macros.
- The macros are untyped integer constants, generally hexadecimal register offsets such as `0x1a00`, `0x4a00`, or `0x4ad2`.
- The chunk defines both generic aliases and instance-specific aliases. For example, a generic DCP register such as `mmGRPH_ENABLE` maps to the DCP0 offset, while `mmDCP0_GRPH_ENABLE` through `mmDCP5_GRPH_ENABLE` map the same logical register across six display controller pipes.
- Repeated instance patterns are visible:
  - `DCP0..DCP5` offsets use pipe bases `0x1a00`, `0x1c00`, `0x1e00`, `0x4000`, `0x4200`, and `0x4400` plus each register's local offset.
  - `DIG0..DIG8` and `DP0..DP8` offsets use encoder/link bases around `0x4a00`, `0x4b00`, `0x4c00`, `0x4d00`, `0x4e00`, `0x4f00`, `0x5400`, `0x5600`, and `0x5700`.
  - `DCIO_UNIPHY0..7` aliases in the visible opening lines continue a UNIPHY lane/register-bank pattern from the previous chunk.

Major register families visible in this chunk include:

- Tail of `UNIPHY_MACRO_CNTL_RESERVED156..159` aliases for DCIO UNIPHY instances.
- `DCRX_PHY_MACRO_CNTL_RESERVED0..379` and `DPHY_MACRO_CNTL_RESERVED0..63` reserved PHY macro address ranges.
- DCP graphics plane setup: `GRPH_ENABLE`, `GRPH_CONTROL`, surface addresses, pitch, x/y offsets, viewport start/end, update, flip, interrupt, DFQ, compression, outstanding request, XDMA recovery, and underflow registers.
- DCP color pipeline registers: input gamma, prescale, input/output CSC matrices, common matrices, denorm, output round/clamp, color keying, degamma, gamut remap, spatial dither, DC LUT, DCP CRC, regamma LUT and region controls, and alpha control.
- Cursor registers: `CUR_CONTROL`, cursor surface address/high, size, position, hot spot, colors, update, request filtering, and stereo control.
- DCP debug and MMU-related registers: `DVMM_PTE_CONTROL`, `DCP_DEBUG*`, `DCP_DVMM_DEBUG`, test debug index/data, GSL control, and line-buffer chunk gap.
- DIG frontend/backend, HDMI/AFMT, TMDS, and encoder test/debug registers.
- DMCU microcontroller registers: firmware address/checksum, ERAM/IRAM access, interrupt routing, scratch, master/slave communication registers, perfmon interrupt routing, and DPRX interrupt routing.
- DisplayPort link, main stream attributes, DPHY training/CRC/fast-training/HBR2 pattern registers, MSA timing override registers, secondary packet/audio timestamp/framing registers, and the beginning of MST MSE rate/SAT registers.

## Control Flow

There is no direct control flow in this chunk. Runtime behavior is created by other driver code that includes this header and uses these symbols in register read/write helpers.

Typical consuming control flow is expected to be:

- Select a display pipe, encoder, UNIPHY, or DP link instance.
- Resolve the appropriate generic or instance-specific `mm...` macro.
- Pass the constant offset to AMDGPU/DC register access macros or helper functions.
- Use companion bit mask and shift definitions from sibling generated headers to encode or decode register fields.

Because these are preprocessor constants, selection of generic versus instance-specific aliases occurs at compile time in consuming code or through local tables built elsewhere.

## State And Data Effects

- This chunk declares no storage and mutates no state by itself.
- The constants identify hardware state owned by the DCE display engine. Writes through these addresses can affect scanout, flips, cursor presentation, color transforms, audio/infoframe packetization, DMCU firmware communication, DisplayPort link training, and MST secondary packet scheduling.
- Read-oriented symbols expose status and debug state, including active surface addresses, CRC results, interrupt status, DFQ status, DP DPHY training status, MST CRC/status, DMCU status, and test/debug data windows.
- Several address pairs imply low/high 64-bit physical address programming, including graphics primary/secondary/compression/recovery surface addresses and cursor surface address high registers. Consumers must program those consistently.

## Dependencies

- The chunk depends on the broader header guard and license/header context at the top of `dce_11_2_d.h`, outside the requested range.
- Consumers depend on the naming convention used by AMDGPU display code: `mm` prefixes are register address symbols, while separate `_SHIFT`, `_MASK`, or field headers usually describe bit layout.
- Correct use depends on DCE 11.2 hardware register layout. These offsets are ASIC-specific and should not be mixed with other DCE/DCN generations unless compatibility has been explicitly established.
- Instance-specific aliases depend on stable pipe/link numbering. DCP macros cover six pipes (`DCP0..DCP5`), while DIG/DP macros cover nine front-end/link instances (`DIG0..DIG8`, `DP0..DP8`).
- Register access helpers elsewhere must know whether a given offset is valid for the active ASIC, display pipe count, link count, and power-gating state.

## Risks And Invariants

- The main invariant is address accuracy. Any single changed value can redirect a read/write to the wrong hardware register, with possible display corruption, failed modesets, bad link training, interrupt misrouting, or firmware communication failures.
- Generic aliases such as `mmGRPH_ENABLE`, `mmDIG_FE_CNTL`, and `mmDP_LINK_CNTL` map to instance 0. Code that intends to access another pipe/link must use the matching instance-specific macro or an established indexed register table.
- The repeated address strides are meaningful but not fully uniform across all banks. DCP3 starts at `0x4000` rather than continuing the low `0x200` stride after DCP2, and DIG/DP instance bases skip from `0x5400` to `0x5600`. Consumers should not infer instance offsets with ad hoc arithmetic unless that pattern is already validated for the register family.
- Reserved PHY ranges (`DCRX_PHY_MACRO_CNTL_RESERVED*`, `DPHY_MACRO_CNTL_RESERVED*`, and tail `UNIPHY_*_RESERVED*`) may still be required for generated completeness or low-level bring-up/debug flows. Renaming or pruning them can break code that references reserved address names for workarounds.
- Indexed debug/data registers (`DCP_TEST_DEBUG_INDEX/DATA`, `DIG_FE_TEST_DEBUG_INDEX/DATA`, `DMCU_TEST_DEBUG_INDEX/DATA`) require ordered access sequences outside this chunk; using the data register without setting the index can read/write unintended debug state.
- Interrupt status/control definitions in this chunk are only addresses. Correct clear, mask, and routing semantics are in field definitions and consuming code.
- DMCU communication registers imply host/uC mailbox state. Incorrect ordering around command/data/control registers could desynchronize firmware communication, but that protocol is outside this range.
- DisplayPort link-training and MST scheduling registers are tightly coupled to DP AUX/link state managed elsewhere. Address macros alone do not validate lane count, link rate, stream allocation, or timing constraints.

## Unresolved Cross-Chunk References

- Lines before 3031 contain the beginning of the `UNIPHY_MACRO_CNTL_RESERVED` block, including earlier reserved indices and the first line(s) for `RESERVED156`.
- Lines after 6044 continue the `DP_MSE_SAT0` instance list and define subsequent MST secondary allocation, status, and related DisplayPort registers.
- Bit field definitions for all registers in this chunk are outside this file/range, likely in sibling generated shift/mask headers.
- Register access wrappers and tables that consume these macros are outside this chunk, so actual call sites, locking, power sequencing, and hardware generation guards are unresolved here.
- Any generator or upstream source used to produce these register offsets is not visible in the requested range.


### chunk_21a11377cca4_0003 lines 6045-9071

# Chunk Research: chunk_21a11377cca4_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_2_d.h`
Line range: 6045-9071

## Scope

This chunk is a generated-style register definition slice from the AMD DCE 11.2 display register header. It contains 3,027 visible `#define` entries and no C declarations, functions, structs, enums, or executable statements.

The range starts in the middle of the DisplayPort Multi-Stream Encoder SAT register family and ends in the middle of the COMBOPHY TX lane register family. Most entries are `mm...` memory-mapped register offsets, with some `ix...` indexed-register/debug selector constants. Generic names usually alias instance 0, while instance-qualified names expose all hardware blocks present for this ASIC generation.

## APIs And Data Defined

- DisplayPort and AUX definitions cover remaining DP MSE SAT/update/status/debug registers for DP0-DP8, then AUX control/status/data/DPHY/GTC/debug registers for AUX0-AUX5.
- DVO and FBC definitions expose DVO output/control/CRC/debug registers and frame-buffer compression control, LUT, debug, status, alpha, and misc registers.
- FMT, LB, MVP, SCL, and SCLV definitions expose display pipe formatting, line-buffer, multi-view path, scaler, viewport, overscan, mode-change, coefficient RAM, CRC, dither, clamp, and debug registers. The main six-pipe blocks use instance offsets for 0-5; video/variant blocks such as `SCLV` and `LBV` use two instances.
- Color and surface pipeline definitions include `COL_MAN*`, input/output CSC matrices, prescale, denorm clamp, gamma correction LUT and PWL controls, `UNP*` surface address/pitch/viewport/update/CRC/rotation/debug registers, plus `PACK` and FIFO error registers.
- Legacy VGA definitions include sequencer, CRTC, graphics, attribute, DAC, VGA render/source/memory/cache/interrupt/debug registers, and indexed selectors such as `ixSEQ*`, `ixCRT*`, `ixGRA*`, and `ixATTR*`.
- Display memory interface and page generator definitions cover `DPG*`, `DMIF_PG*`, `DPGV*`, and `DMIFV_PG*` arbitration, watermark, urgency, stutter, P-state, repeater, debug, and DVMM-related registers.
- Audio definitions cover Azalia/HDA root, function, converter, pin, stream, endpoint, input endpoint, descriptor, CORB/RIRB, immediate command, wall-clock, payload, DTO, CRC, DMA, clock-gating, and memory-power registers. Several constants mirror HDA architectural offsets and intentionally share numeric values.
- Later display definitions cover blender (`BLND*`, `BLNDV*`), writeback/converter (`WB`, `CNV`), display front end (`DCFE*`, `DCFEV*`), hot-plug detect (`HPD0`-`HPD5`), display controller (`DCO`, `DISP`, `DIG`, `DPDBG`), I2C/DDC, CRTC video (`CRTCV*`), XDMA master/slave, and the start of COMBOPHY command-bus TX lane registers.

## Control Flow

There is no local control flow in this chunk. The preprocessor substitutes these constants into consuming AMD DRM display code at compile time.

Runtime control flow is external: driver code chooses a display engine, pipe, link, AUX channel, audio endpoint, HPD line, XDMA pipe, or PHY instance, then uses the matching `mm...` offset with register read/write helpers. Indexed `ix...` values are used with surrounding index/data register pairs such as debug, VGA, Azalia codec, sink-info, and audio descriptor interfaces.

## State And Data Effects

- This header mutates no state by itself. It names hardware state that consumers may read, write, poll, or use for interrupt handling.
- Writes through these offsets can affect display timing, scaling, line-buffer behavior, color conversion, gamma, underrun/underflow reporting, AUX/I2C transactions, audio codec configuration, HPD behavior, memory power, clock/reset state, XDMA transfers, and PHY programming.
- Many generic macros intentionally duplicate an instance-0 macro value, for example a base register such as `mmFMT_CONTROL` matching `mmFMT0_FMT_CONTROL`. Consumers must choose generic versus instance-qualified forms consistently.
- Some unrelated-looking HDA architectural registers intentionally share small offsets, such as CORB/RIRB pointer/control/status/size aliases and immediate command index/data aliases. In those cases, the access width or index/data protocol determines the semantic field, not the raw numeric value alone.

## Dependencies

- The values depend on the DCE 11.2 ASIC register map and are consumed by AMDGPU DRM display code that includes this generated header.
- Bitfield interpretation is outside this chunk, typically in companion shift/mask headers for the same ASIC family and in display engine source files that pair these offsets with `*_MASK`, `*_SHIFT`, `RREG32`, `WREG32`, indexed-register, or register-sequence helpers.
- Instance families must stay aligned with higher-level resource counts: DP0-DP8, AUX0-AUX5, FMT/LB/SCL/DMIF/BLND/DCFE pipe instances 0-5, video variants 0-1, HPD0-HPD5, XDMA pipes/channels 0-5, and COMBOPHYTXREGS instances 0-7.
- The `ix...` constants depend on consumers first selecting the correct index/data register window. Their small numeric values are not global MMIO offsets.

## Risks And Invariants

- This range is not syntactically or semantically standalone. It starts after earlier `DP_MSE_SAT0` definitions and ends while `CMD_BUS_TX_CONTROL_LANE2` instance definitions are still continuing.
- Register aliases are intentional. Deduplicating equal numeric constants or renaming generic macros to only instance-qualified names would break existing call sites and generated-register conventions.
- The `mm` and `ix` namespaces must not be mixed. Treating an `ix...` selector as an MMIO offset, or using an `mm...` index/data register without the correct selector, would target the wrong hardware state.
- Instance numbering encodes physical block layout. Off-by-one instance selection can program another display pipe, AUX engine, HPD line, audio endpoint, XDMA pipe, or PHY lane.
- Address values are hardware-contract data. Formatting-only edits are low value, while manual value changes are high risk unless validated against the ASIC register database.
- The chunk mixes modern display blocks with legacy VGA and HDA architectural offsets. Numeric collisions are expected in those local address spaces and should not be treated as duplicate-definition bugs without checking the access path.

## Unresolved Cross-Chunk References

- The preceding chunk contains the beginning of the DP MSE register family, including earlier `DP_MSE_RATE` and `DP_MSE_SAT0` entries.
- The next chunk contains the continuation of COMBOPHY TX lane definitions after `mmDC_COMBOPHYTXREGS2_CMD_BUS_TX_CONTROL_LANE2`.
- Register bit masks, shifts, reset values, and field semantics are not visible in this `_d.h` chunk.
- Actual read/write ordering, locking, polling timeouts, interrupt handling, and hardware sequencing live in AMD display driver source files outside this header.
- The generator or authoritative register database for `dce_11_2_d.h` is not present in this chunk, so value provenance cannot be verified locally.


### chunk_d35fd3aaba61_0004 lines 9072-10084

# Chunk Research: chunk_d35fd3aaba61_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_2_d.h`
Line range: 9072-10084

## Scope

This chunk is the final portion of the generated AMD DCE 11.2 register-address header. It contains 1,011 `#define` constants plus the terminating `#endif /* DCE_11_2_D_H */`. The range starts in the middle of the `CMD_BUS_TX_CONTROL_LANE2` address group and then covers the rest of the Display Core PHY, PLL, display PLL, and DisplayPort transmitter address aliases through the end of the file.

The file is declarative only. It does not define functions, structs, enums, inline helpers, runtime branches, or storage. Each macro maps a symbolic register name to a numeric MMIO/register index used by AMDGPU display code and related generated register-mask headers.

## APIs And Register Families

- COMBOPHY TX lane aliases: the beginning of the chunk completes `CMD_BUS_TX_CONTROL_LANE2`, then defines `CMD_BUS_TX_CONTROL_LANE3`, `MARGIN_DEEMPH_LANE0..3`, `CMD_BUS_GLOBAL_FOR_TX_LANE0..3`, and `TX_DISP_RFU0..12_LANE0..3`. Each logical lane register has a base alias such as `mmMARGIN_DEEMPH_LANE0` and per-PHY aliases `mmDC_COMBOPHYTXREGS0_*` through `mmDC_COMBOPHYTXREGS7_*`.
- COMBOPHY common aliases: `COMMON_MAR_DEEMPH_NOM`, `COMMON_LANE_PWRMGMT`, `COMMON_TXCNTRL`, `COMMON_TMDP`, `COMMON_LANE_RESETS`, `COMMON_ZCALCODE_CTRL`, and `COMMON_DISP_RFU1..7`, each mirrored across `mmDC_COMBOPHYCMREGS0_*` through `mmDC_COMBOPHYCMREGS7_*`.
- COMBOPHY PLL aliases: `FREQ_CTRL0..3`, `BW_CTRL_COARSE`, `BW_CTRL_FINE`, `CAL_CTRL`, `LOOP_CTRL`, `DEBUG0`, `VREG_CFG`, `OBSERVE0`, `OBSERVE1`, `DFT_OUT`, `PLL_WRAP_CNTRL1`, and `PLL_WRAP_CNTRL`, each mirrored across `mmDC_COMBOPHYPLLREGS0_*` through `mmDC_COMBOPHYPLLREGS7_*`.
- Display PLL aliases: `PPLL_VREG_CFG`, `PPLL_MODE_CNTL`, `PPLL_FREQ_CTRL0..3`, `PPLL_BW_CTRL_COARSE`, `PPLL_BW_CTRL_FINE`, `PPLL_CAL_CTRL`, `PPLL_LOOP_CTRL`, `PPLL_REFCLK_CNTL`, `PPLL_CLKOUT_CNTL`, `PPLL_DFT_CNTL`, `PPLL_ANALOG_CNTL`, `PPLL_POSTDIV`, `PPLL_DEBUG0`, `PPLL_OBSERVE0`, `PPLL_OBSERVE1`, `PPLL_UPDATE_CNTL`, `PPLL_OBSERVE0_OUT`, `PPLL_STATUS_DEBUG1`, `PPLL_DEBUG_MUX_CNTL`, `PPLL_DIV_UPDATE_DEBUG`, and `PPLL_STATUS_DEBUG0`, mirrored across `mmDC_DISPLAYPLLREGS0_*` through `mmDC_DISPLAYPLLREGS2_*`.
- DisplayPort transmitter aliases: `DPCSTX_PHY_CNTL`, `DPCSTX_TX_CLOCK_CNTL`, `DPCSTX_TX_CNTL`, `DPCSTX_CBUS_CNTL`, `DPCSTX_REG_ERROR_STATUS`, `DPCSTX_TX_ERROR_STATUS`, `DPCSTX_PLL_UPDATE_ADDR`, `DPCSTX_PLL_UPDATE_DATA`, `DPCSTX_INDEX_MODE_ADDR`, `DPCSTX_INDEX_MODE_DATA`, `DPCSTX_DEBUG_CONFIG`, and `DPCSTX_TEST_DEBUG_DATA`, mirrored across `mmDPCSTX0_*` through `mmDPCSTX7_*`.
- `mmCOMP_EN_CTL` is a single standalone address at `0x9dc0` between the display PLL and DPCSTX groups.

## Address Pattern

The aliasing pattern is the main semantic content of this chunk. For many groups, the unqualified macro equals instance 0. For example, `mmDPCSTX_PHY_CNTL` and `mmDPCSTX0_DPCSTX_PHY_CNTL` both resolve to `0x48d0`, and `mmPPLL_VREG_CFG` and `mmDC_DISPLAYPLLREGS0_PPLL_VREG_CFG` both resolve to `0x1700`.

The eight COMBOPHY/DPCSTX instances use a repeated address stride. Instance 0 is in the `0x48xx` region, instance 1 in `0x49xx`, and instances 2-7 in the `0x9a..0x9d` region, typically separated by `0xa0` between adjacent PHY instances. TX lane addresses also encode lane position inside each instance: lane 0 uses the lower subrange, lane 1 adds `0x10`, lane 2 adds `0x20`, and lane 3 adds `0x30` relative to lane 0 for the same register family.

The display PLL group has only three instances, with bases around `0x1700`, `0x172a`, and `0x1754`. These are separate from the eight COMBOPHY PLL instances.

## Control Flow

There is no executable control flow in this range. Runtime behavior arises when other driver code includes this header and passes these macro values to register access helpers. Typical downstream control flow is expected to select a PHY, PLL, lane, or DPCSTX instance, then use the matching macro in MMIO read/write or field-update operations.

The only preprocessor control flow visible in this chunk is the final close of the file include guard. The guard opening and macro name are outside the requested range, while the final line closes `DCE_11_2_D_H`.

## State And Data Effects

The chunk directly mutates no state. Its constants define the addresses used to access display hardware state:

- TX lane state for command bus controls, deemphasis/margin settings, global TX lane configuration, and reserved-for-future/display lane slots.
- Common COMBOPHY state for lane power management, resets, transmitter control, calibration code control, and common reserved fields.
- PLL state for frequency, bandwidth, calibration, loop control, observation/debug outputs, wrap control, and display PPLL update/status/debug registers.
- DPCSTX state for DisplayPort PHY control, TX clock/control, CBUS, error status, indexed access, PLL update access, and debug data.

Because these are preprocessor constants, a bad value affects all call sites compiled against the header; there is no runtime validation in this file.

## Dependencies

- Consumers depend on this header for DCE 11.2 register addresses and typically pair it with sibling generated headers that define bit masks, shifts, and field names for the same registers.
- The naming convention depends on AMD display register block taxonomy: `DC_COMBOPHYTXREGS`, `DC_COMBOPHYCMREGS`, `DC_COMBOPHYPLLREGS`, `DC_DISPLAYPLLREGS`, and `DPCSTX`.
- The header depends on the surrounding include guard and any generated-file ordering before this chunk. Since this range ends the file, any later consumer visibility is controlled by the guard opened earlier.
- Runtime users are outside this chunk and are expected to include Linux/AMDGPU register access wrappers that interpret these constants as register offsets or indices.

## Risks And Invariants

- The first line of the chunk is not a group boundary. It begins with `mmDC_COMBOPHYTXREGS3_CMD_BUS_TX_CONTROL_LANE2`; the base alias and instances 0-2 for `CMD_BUS_TX_CONTROL_LANE2` are immediately before the requested range.
- Macro values must preserve alias equality between the unqualified macro and instance 0. Many downstream tables and register access patterns rely on this generated convention.
- Instance stride consistency is critical. A single transposed hex digit can redirect writes to another PHY, PLL, lane, or status register.
- The `TX_DISP_RFU*` and `COMMON_DISP_RFU*` names are reserved/opaque. Their bit-level semantics are not visible here, so callers should rely on authoritative masks and ASIC documentation before using them.
- The DPCSTX indexed and PLL-update address/data pairs must remain paired correctly. Swapping address and data constants would compile cleanly but break hardware access sequencing.
- This header has no type safety. All macros expand to integer literals, so accidental use of a COMBOPHY TX constant where a DPCSTX or PPLL constant is expected will not be caught by the compiler.
- The final `#endif` belongs to the file-level guard. Removing or moving it would affect inclusion of the entire generated header, not only this chunk.

## Unresolved Cross-Chunk References

- The chunk starts inside the `CMD_BUS_TX_CONTROL_LANE2` group; lines before 9072 define the group base and instances 0-2.
- The include guard opening, file banner, ASIC version context, and earlier DCE register families are outside this chunk.
- Bit-field definitions for these registers are not present in this `_d.h` address header; they should be in companion `_mask.h` or related generated headers.
- Actual read/write call sites that use these macros are outside this file and must be inspected to determine which registers are active in specific display, link-training, clock, or power-management paths.
- The generator or source register database that produced these constants is not visible here, so hardware meaning beyond names and address layout cannot be verified from this chunk alone.

