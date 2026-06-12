# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_1_offset.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_33d0f3c6c410_0001: lines 1-2585
- chunk_0c8754ede6b6_0002: lines 2586-5136
- chunk_f9e59302e8b6_0003: lines 5137-6193

## Synthesized Findings

### chunk_33d0f3c6c410_0001 lines 1-2585

# Chunk Research: chunk_33d0f3c6c410_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_1_offset.h`
Line range: 1-2585

## Scope

This chunk is the opening slice of the DCN 2.0.1 ASIC register offset header. It contains the copyright/license block, the include guard start, and generated-style preprocessor macros mapping display hardware register names to MMIO register offsets and base-address segment indexes.

The visible content is declarative only. It defines 1,199 register offset macros and 1,199 matching `_BASE_IDX` macros. The chunk starts at the top of the file and ends inside the `dce_dc_dpp2_dispdec_dscl_dispdec` address block, so it is not a complete standalone header; the guard close and later DCN register blocks are outside this requested range.

## APIs And Data Defined

- Header guard:
  - `_dcn_2_0_1_OFFSET_HEADER` is introduced at lines 22-23.
- Register address macros:
  - Each hardware register is exported as `mm<REGISTER_NAME>` with a hexadecimal offset.
  - Each register has a paired `mm<REGISTER_NAME>_BASE_IDX` macro, whose value is the segment index passed through consumer-side `BASE(...)` macros.
- Address-block comments organize the data by generated IP block and base address. Blocks visible in this range include:
  - DCCG clocking and timing registers: `dce_dc_dccg_dccg_dispdec` and `dce_dc_dccg_dccg_dfs_dispdec`, including `DPPCLK_DTO_CTRL`, `DCCG_GATE_DISABLE_CNTL`, audio DTO, VSYNC latch/count, DISPCLK, DPPCLK, DSCCLK, GTC, and DTO control registers.
  - DMU/RBBMIF status and timeout registers.
  - HDA/Azalia display audio registers, including misc, endpoint, controller, root, and input endpoint blocks.
  - DCHUBBUB return path and hubbub arbitration, watermark, timer, clock, CRC, and debug registers.
  - Four HUBP instances, `HUBP0` through `HUBP3`, each with hubp, hubpreq, hubpret, and cursor register groups. These include surface config, viewport, pitch, address, meta-address, flip, TTU/QoS, prefetch, vblank/flip/nominal timing parameters, memory power, cursor, and DMDATA registers.
  - DPP instance groups for `DPP0`, `DPP1`, and the beginning of `DPP2`: DPP top, CNVC config, CNVC cursor, DSCL scaler, and color-management (`CM`) blocks for DPP0 and DPP1.
- Base-index distribution in this slice:
  - DCCG clock-generator macros use base index `1`.
  - Most display, audio, hubbub, HUBP, and DPP macros visible here use base index `2`.
- Instance pattern:
  - HUBP instance base comments advance by `0x370`: instance 0 at `0x0`, instance 1 at `0x370`, instance 2 at `0x6e0`, and instance 3 at `0xa50`.
  - DPP instance base comments advance by `0x5ac`: instance 0 at `0x0`, instance 1 at `0x5ac`, and instance 2 at `0xb58`.

## Control Flow

There is no executable control flow in this chunk. Runtime use is indirect through C preprocessor expansion in DCN 2.0.1 display code.

Consumers include this header and build register tables with macros such as:

- `SR(reg_name)`, which expands to `BASE(mm ## reg_name ## _BASE_IDX) + mm ## reg_name`.
- Indexed variants such as `SRI`, `SRII`, and related macros in `dcn201_resource.c` and `irq_service_dcn201.c`, which compose names like `mmHUBP0_DCSURF_SURFACE_CONFIG` or `mmDPP_TOP0_DPP_CONTROL`.

The resulting numeric addresses are then used by the display driver register helper layer for reads and writes during clock programming, resource construction, IRQ handling, hubbub/HUBP setup, DPP/scaler/color programming, cursor setup, flip handling, and audio setup. The actual branching, sequencing, register access, and synchronization logic live outside this header.

## State And Data Effects

- This chunk defines preprocessor constants only. It allocates no storage, mutates no state, and performs no MMIO by itself.
- At compile time, these macros determine the register addresses embedded in DCN 2.0.1 register tables.
- At runtime, those addresses affect hardware state only when used by downstream code that reads or writes registers. A wrong offset or base index in this header would redirect those accesses to the wrong MMIO address.
- The paired offset/base-index relationship is a key state invariant for consumers: offsets such as `mmDCCG_GATE_DISABLE_CNTL` are not complete physical addresses until combined with the appropriate `BASE(mmDCCG_GATE_DISABLE_CNTL_BASE_IDX)`.

## Dependencies

- Direct consumers found in this tree:
  - `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn201/dcn201_resource.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn201/dcn201_clk_mgr.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn201/irq_service_dcn201.c`
- These consumers include companion generated headers:
  - `dcn/dcn_2_0_1_sh_mask.h` for field shifts and masks.
  - `cyan_skillfish_ip_offset.h` for the segment-base macros used by `BASE(...)`.
  - Other IP-specific offset/mask headers such as DPCS, CLK, MMHUB, and NBIO headers.
- The macro names must align with register-list macros from DC display component headers, including DCCG, HUBP, DPP, audio, timing generator, IRQ, and resource construction lists. Missing or renamed macros would fail compilation where `SR(...)`-style macros paste the expected names.
- Register field programming depends on separate mask/shift definitions; this offset header only gives address locations, not bit layouts.

## Risks And Invariants

- Generated-header integrity is the main risk. The values are hardware ABI data for a specific ASIC revision; manual edits can silently send register reads/writes to unrelated hardware registers.
- Every visible register macro is expected to have a matching `_BASE_IDX` macro. In this chunk the count is balanced at 1,199 and 1,199; breaking this pairing would usually surface as compile errors in register-list expansion, but an incorrect base-index value could compile and still misaddress hardware.
- Instance spacing must stay consistent. HUBP and DPP blocks repeat with predictable base offsets and mostly identical register names with instance numbers substituted. A copied value from the wrong instance would be difficult to detect by type checking.
- The chunk cuts through the header mid-block. Lines after 2585 continue the `DPP2 DSCL` register group, including additional line-buffer, memory-power, and output-buffer registers. Treating this slice as a complete file would lose required macros and the final `#endif`.
- Some generated address comments show per-block base addresses, while the actual macros hold flattened offsets plus a base index. Consumers rely on the generated offset scheme, not just the comments.
- The DPP2 top block in this slice has fewer visible top-register macros than DPP0/DPP1 because the generated contents differ at this point; this should not be normalized manually without checking the ASIC source data and downstream register lists.

## Unresolved Cross-Chunk References

- The remainder of `dcn_2_0_1_offset.h` after line 2585 continues DPP2 and later display blocks, and contains the include guard close.
- Companion field definitions in `dcn_2_0_1_sh_mask.h` are outside this chunk and are required to understand the bit-level meaning of each register.
- Segment-base definitions in `cyan_skillfish_ip_offset.h` are outside this chunk and are required to resolve `_BASE_IDX` values to final MMIO addresses.
- The register-list macros that consume these names are scattered across DCN 2.0.1 resource, clock, IRQ, DCCG, HUBP, DPP, audio, and helper headers; this chunk only exposes the pasted macro names and values.
- Hardware sequencing constraints, locking, timing, power-state rules, and register read/write side effects are not present here; they must be researched in the consumer implementation chunks.


### chunk_0c8754ede6b6_0002 lines 2586-5136

# Chunk Research: chunk_0c8754ede6b6_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_1_offset.h`  
Line range: 2586-5136

## Scope

This chunk is a generated-style AMD DCN 2.0.1 register-offset header slice. It contains preprocessor constants only: `#define mm... <offset>` register-address macros and matching `#define mm..._BASE_IDX <base-index>` macros. There are no C functions, structs, enums, variables, branches, loops, or executable statements in this range.

The requested range contains 2,416 `#define` lines: 1,208 register-offset macros and 1,208 matching `_BASE_IDX` macros. Every visible `_BASE_IDX` value is `2`. The visible offsets start at `mmDSCL2_LB_MEMORY_CTRL` (`0x0fdc`) and end at `mmDC_I2C_TRANSACTION2` (`0x1eb0`), though the register map is grouped into non-contiguous address blocks.

## APIs And Entry Points

The public API surface is macro-only. Any C file including this header can refer to the generated symbolic register offsets and their base-index selectors. Typical AMDGPU/DC code consumes these names through generated register lists or register-access helpers that combine an `mm...` offset with its `mm..._BASE_IDX` constant and companion shift/mask definitions from related headers.

Major visible register groups:

- Tail of DPP2 scaler definitions: `mmDSCL2_LB_MEMORY_CTRL` through `mmDSCL2_OBUF_MEM_PWR_CTRL`.
- DPP2 color-management block `dce_dc_dpp2_dispdec_cm_dispdec`: `mmCM2_*` controls for input CSC, gamut remap, degamma, blend gamma, output CSC, shaper, 3D LUT, and test/debug registers.
- DPP3 display pipe blocks: `mmDPP_TOP3_*`, `mmCNVC_CFG3_*`, `mmCNVC_CUR3_*`, `mmDSCL3_*`, and `mmCM3_*`.
- MPC/MPCC blocks: `mmMPCC0_*` through `mmMPCC4_*`, `mmMPC_*` configuration and output CSC macros, and `mmMPCC_OGAM0_*` through `mmMPCC_OGAM4_*` output-gamma RAM controls.
- OPP output blocks for instances 0 and 1: `mmFMT0_*`, `mmDPG0_*`, `mmOPPBUF0_*`, `mmOPP_PIPE0_*`, `mmOPP_PIPE_CRC0_*`, and the corresponding instance-1 variants, plus `mmOPP_TOP_CLK_CONTROL`.
- OPTC blocks: `mmODM0_*`, `mmODM1_*`, full `mmOTG0_*` and `mmOTG1_*` timing/CRC/update/GSL/DRR register sets, and misc `mmDWB_SOURCE_SELECT`, `mmGSL_SOURCE_SELECT`, `mmOPTC_CLOCK_CONTROL`.
- Beginning of DIO I2C block: `mmDC_I2C_CONTROL` through `mmDC_I2C_TRANSACTION2`.

## Control Flow

There is no runtime control flow in this chunk. Preprocessor control flow is also absent inside the requested range; the file-level include guard is opened earlier and closed later outside this slice.

The effective compile-time flow is linear macro publication:

1. `// addressBlock:` and `// base address:` comments group the generated register constants by hardware block.
2. Each register offset macro is immediately followed by its `_BASE_IDX` macro.
3. Consumer code later selects a macro pair and passes it to SOC15/DC register access machinery; this chunk itself performs no reads, writes, validation, or address arithmetic.

## State And Side Effects

This chunk has no mutable state and no runtime side effects. Its only side effect is preprocessor namespace population with `mm...` and `mm..._BASE_IDX` macro names.

The macro values encode hardware state addresses rather than software state. Correctness depends on preserving the generated one-to-one pairing between each symbolic register name and its base-index selector. All visible base-index selectors are `2`, so consumers are expected to route these registers through the same DCN display register base segment.

## Dependencies

This chunk depends on the file-level license and include guard defined before the requested range. It also depends on generated naming conventions shared across AMD display headers:

- Register access helpers expect the `mm` prefix and `_BASE_IDX` suffix conventions.
- Companion DCN 2.0.1 shift/mask headers define bitfield layout for many of these same registers.
- Driver register tables and macros may use token-pasting or fixed symbolic names, so the macro names are part of the ABI-like source contract.
- The `// addressBlock:` comments mirror hardware block metadata from AMD's register generator. They do not affect compilation, but they are useful for mapping register names to display pipeline components.

The functional consumers are outside this header, primarily AMDGPU DCN display code that programs DPP color/scaler state, MPC composition state, OPP output formatting, OPTC timing generation, and DIO I2C/DDC transactions.

## Risks And Edge Cases

- The file is generated-style data. Manual edits to names, offsets, or `_BASE_IDX` values can silently redirect MMIO accesses to the wrong register.
- Macro names are API-significant. Changing instance numbers such as `CM2` versus `CM3`, `OTG0` versus `OTG1`, or `MPCC_OGAM4` versus another output-gamma block can break token-pasted register lists even if the numeric value appears plausible.
- The one-to-one offset/base-index pairing is an important invariant. This chunk happens to contain balanced pairs, but it starts and ends inside larger hardware blocks, so block-level completeness cannot be inferred from the line range.
- All visible `_BASE_IDX` values are `2`; a single inconsistent value would likely select the wrong SOC15 register base while leaving the offset unchanged.
- Several blocks are repeated hardware instances with similar register names and shifted offsets. Copy/paste mistakes across instance suffixes would be hard to detect by type checking because all entries are simple integer macros.
- Address-block comments are not enforced by the compiler. If a macro is moved under the wrong comment, generated documentation or human audits may be misled even though the C preprocessor still accepts it.

## Unresolved Cross-Chunk References

- The chunk begins inside the DPP2 DSCL block. Earlier lines contain the start of `dce_dc_dpp2_dispdec_dscl_dispdec`, including `mmDSCL2_OTG_V_BLANK`, `mmDSCL2_RECOUT_START`, `mmDSCL2_RECOUT_SIZE`, `mmDSCL2_MPC_SIZE`, and `mmDSCL2_LB_DATA_FORMAT`.
- The chunk ends inside `dce_dc_dio_dout_i2c_dispdec`. The next lines continue with `mmDC_I2C_TRANSACTION3`, `mmDC_I2C_DATA`, `mmDC_I2C_EDID_DETECT_CTRL`, `mmDC_I2C_READ_REQUEST_INTERRUPT`, and then later DIO/HPD blocks.
- The file-level include guard and the final `#endif` are outside this range.
- Consumers and semantic meaning for individual bitfields are not visible here; they require companion shift/mask headers and AMDGPU/DC source files that perform the actual register reads and writes.


### chunk_f9e59302e8b6_0003 lines 5137-6193

# Chunk Research: chunk_f9e59302e8b6_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_1_offset.h`
Line range: 5137-6193

## Scope

This chunk is the final large section of the DCN 2.0.1 ASIC register offset header. It contains C preprocessor constants only: memory-mapped register offsets named with `mm...`, their companion `..._BASE_IDX` constants, and indirect/indexed Azalia audio codec offsets named with `ix...`.

The range starts inside the preceding `dce_dc_dio_dout_i2c_dispdec` block at the tail of the DC I2C register list and then covers DIO miscellaneous registers, HPD blocks 0-1, DP AUX blocks 0-1, DIG/HDMI/AFMT blocks 0-1, DP blocks 0-1, DCIO/DCIO chip GPIO and PHY registers, Azalia output endpoints 0-1, Azalia input endpoints 0-1, and the file-closing `#endif`.

## APIs And Data Defined

- The chunk defines about 592 register offset symbols and 404 `..._BASE_IDX` symbols. Every visible `..._BASE_IDX` value is `2`.
- The first lines complete I2C constants from the previous block: `mmDC_I2C_TRANSACTION3`, `mmDC_I2C_DATA`, `mmDC_I2C_EDID_DETECT_CTRL`, and `mmDC_I2C_READ_REQUEST_INTERRUPT`.
- `dce_dc_dio_dio_misc_dispdec` defines DIO scratch, memory power, clock, soft-reset, HDMI RX status timer, and generic interrupt registers such as `mmDIO_SCRATCH0..7`, `mmDIO_MEM_PWR_CTRL*`, `mmDIO_CLK_CNTL*`, `mmDIG_SOFT_RESET`, and `mmDIO_GENERIC_INTERRUPT_*`.
- `dce_dc_dio_hpd0_dispdec` and `dce_dc_dio_hpd1_dispdec` define five hot-plug-detect registers per instance: interrupt status/control, HPD control, fast-train control, and toggle filter control.
- `dce_dc_dio_dp_aux0_dispdec` and `dce_dc_dio_dp_aux1_dispdec` define 14 AUX-channel registers per instance for AUX control, software control/status/data, link-service status/data, interrupt control, arbitration, and DPHY TX/RX controls/status.
- `dce_dc_dio_dig0_dispdec` and `dce_dc_dio_dig1_dispdec` define matching DIG stream-encoder register banks. The visible families include front-end/back-end control, output CRC, clock/test/random patterns, FIFO status, HDMI control/status/audio/ACR/VBI/infoframe/generic-packet controls, AFMT audio metadata/status/CRC/ramp registers, TMDS controls, lane enable, and packet control 5.
- `dce_dc_dio_dp0_dispdec` and `dce_dc_dio_dp1_dispdec` define matching DisplayPort register banks. The visible families include link control, pixel format, MSA colorimetry/timing/misc/VBID, video stream timing/N/M, link framing, DPHY training/symbol/8b10b/PRBS/scrambler/CRC/fast-training controls, secondary-data-packet controls, MST MSE rate/SAT/link timing/status registers, DSC controls, DB control, metadata transmission, and DSC bytes-per-pixel.
- `dce_dc_dcio_dcio_dispdec` defines common DCIO and UNIPHY controls such as `mmDC_GENERICA`, `mmUNIPHYA_*`, `mmUNIPHYB_*`, `mmDCIO_WRCMD_DELAY`, `mmDC_PINSTRAPS`, `mmDCIO_CLOCK_CNTL`, and `mmDCIO_SOFT_RESET`.
- `dce_dc_dcio_dcio_chip_dispdec` defines DDC1/DDC2 GPIO mask/A/en/Y registers, HPD GPIO mask/A/en/Y registers, pad strength, AUX PHY control, AUX GPIO controls 1-5, and `mmAUXI2C_PAD_ALL_PWR_OK`.
- `azf0endpoint0_endpointind` and `azf0endpoint1_endpointind` define duplicated output-audio endpoint indirect offsets for converter parameters/controls, pin parameters/controls, audio descriptors, sink info, channel-status overrides, LPIB snapshots, coding/format/wireless/keepalive controls, and audio enable/disable/format-change interrupt status.
- `azf0inputendpoint0_inputendpointind` and `azf0inputendpoint1_inputendpointind` define duplicated input-audio endpoint indirect offsets for input converter controls, input pin controls, channel allocation, hot-plug, unsolicited response, configuration default, LPIB snapshots, input status control, and infoframe.

## Control Flow

There is no executable control flow in this chunk. It is a generated-style register map that contributes constants used by other AMD display driver code.

Runtime control flow reaches these values when DCN201 display code includes this header and expands register-list macros. For example, DCN201 resource construction includes this header alongside `dcn_2_0_1_sh_mask.h`; IRQ service code builds register addresses with macros of the form `BASE(mm..._BASE_IDX) + mm...`; clock-manager code uses similar `SR(reg_name)` expansion for offset-table registers. HPD interrupt entries, AUX/DDC operations, stream encoder programming, DP link setup, HDMI/AFMT packet programming, GPIO translation, and audio endpoint programming are handled by consuming modules, not by this header.

## State And Data Effects

- The chunk creates compile-time constants only. It allocates no storage, mutates no runtime state, and does not directly touch hardware.
- The constants are state-critical indirectly: consumers use them as hardware register addresses or indirect indices. A wrong value can cause writes to the wrong display, audio, GPIO, PHY, interrupt, or link-training register.
- The repeated `..._BASE_IDX 2` values tie these offsets to the correct SOC15 base-address segment in consumers that compute addresses via `BASE(mmREG_BASE_IDX) + mmREG`.
- The duplicated instance blocks encode per-instance state separation: DIG0/DP0/HPD0/AUX0 and DIG1/DP1/HPD1/AUX1 have parallel register names and offset ranges, with instance 1 using later offsets or explicit base-address comments.
- The `ixAZF0...` symbols are not memory-mapped `mm` offsets. They are endpoint-indirect codec indices and must be used through the Azalia indirect access path expected by the audio code.

## Dependencies

- The header depends on its surrounding include guard, which closes with the visible `#endif` at line 6193.
- Consumers depend on matching shift/mask definitions from `dcn_2_0_1_sh_mask.h`; this chunk supplies offsets but not field masks or shifts.
- DCN201 code includes this file in at least `display/dc/resource/dcn201/dcn201_resource.c`, `display/dc/irq/dcn201/irq_service_dcn201.c`, and `display/dc/clk_mgr/dcn201/dcn201_clk_mgr.c`.
- Address computation depends on SOC base constants such as `DMU_BASE__INST0_SEG...` and the driver `BASE(...)`, `SR(...)`, or `SRI(...)` macros outside this chunk.
- Functional users are spread across display subsystems: DCE/DCN AUX and I2C helpers, GPIO translation, link encoder/stream encoder code, IRQ service code, clock/power management, and audio/Azalia handling.
- The register names and offset layout must remain synchronized with the hardware specification for DCN 2.0.1 and with any generated register-list macros that paste block, instance, and register names together.

## Risks And Invariants

- The chunk begins mid-block. Lines 5137-5144 are the tail of `dce_dc_dio_dout_i2c_dispdec`; the block comment and earlier I2C registers are outside the requested range.
- The `mm` and `ix` namespaces have different access semantics. Treating `ixAZF0...` endpoint indices as direct MMIO offsets would be a serious bug.
- Register instance symmetry is an important invariant. DIG0/DIG1, DP0/DP1, AUX0/AUX1, HPD0/HPD1, and Azalia endpoint 0/1 blocks are intentionally parallel; accidental edits to only one side can break one connector path while leaving the other functional.
- The `_BASE_IDX` constants must stay paired with their matching offset symbols. Consumers often paste names mechanically, so missing or mismatched base-index macros can produce compile failures or wrong address generation.
- Many offsets are non-contiguous. Gaps are hardware-defined and should not be collapsed by formatters or regenerators.
- Several names are reused across older DCE/DCN generations with different numeric offsets. Including the wrong generation header can compile but program incorrect registers.
- Because this looks generated from an ASIC register database, manual changes are high risk unless validated against the generator or hardware register specification.

## Unresolved Cross-Chunk References

- The beginning of the `dce_dc_dio_dout_i2c_dispdec` address block is before line 5137, so the full I2C register group must be merged with the previous chunk.
- Field-level semantics for each register are outside this file and require `dcn_2_0_1_sh_mask.h` plus the consuming code paths.
- The actual register-list macros that select these symbols for link encoders, stream encoders, AUX/I2C, GPIO, IRQ, and audio are outside this range.
- The hardware base-address tables used by `BASE(mm..._BASE_IDX)` are defined outside this header.
- The generation source for these offsets is not visible in this chunk.

