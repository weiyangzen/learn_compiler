# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/vpe/vpe_6_1_0_offset.h

## Purpose

`vpe_6_1_0_offset.h` is an AMDGPU ASIC register-offset contract for VPE 6.1.0 hardware. It maps symbolic register names to MMIO register offsets and pairs every register macro with a matching `_BASE_IDX` macro. Driver code can include this header to address the VPE command processor, VPE pixel/display pipeline blocks, color-management units, output formatter, CRC, clock/power controls, and performance counters without hard-coding numeric offsets at each call site.

The file is generated-style data, not executable logic. Its correctness depends on the hardware register specification: register names, offset values, address-block grouping, and base-index values must match the VPE 6.1.0 IP block.

## Important APIs/Data Structures

The public interface is the preprocessor macro set guarded by `_vpe_6_1_0_OFFSET_HEADER`.

- The file defines 731 register offset macros and 731 matching `_BASE_IDX` macros, for 1,462 `reg*` macros total.
- Offset macros use names such as `regVPEC_DEC_START`, `regVPEC_QUEUE0_RB_CNTL`, `regVPCNVC_SURFACE_PIXEL_FORMAT`, `regVPDSCL_MODE`, `regVPCM_CONTROL`, `regVPMPCC_MCM_SHAPER_CONTROL`, `regVPFMT_CONTROL`, and `regPERFMON_LOW`.
- Each offset macro is followed by a `*_BASE_IDX` macro. In this file all observed base-index values are `0`.
- The main command-processor address block, `vpe_vpedec`, has base address `0x46000` and covers `regVPEC_DEC_START` at `0x0000` through `regVPEC_QUEUE7_PREEMPT` at `0x0325`.
- Display-pipeline blocks mostly declare base address `0x0`, while `vpe_vpep_vpcdc_vpcdc_dcperfmon_dc_perfmon_dispdec` declares base address `0x3a708`.

Address-block inventory:

| Address block | Base | Register count | Range |
| --- | ---: | ---: | --- |
| `vpe_vpedec` | `0x46000` | 394 | `regVPEC_DEC_START=0x0000` to `regVPEC_QUEUE7_PREEMPT=0x0325` |
| `vpe_vpep_vpdpp0_dispdec_vpcnvc_cfg_dispdec` | `0x0` | 25 | `regVPCNVC_SURFACE_PIXEL_FORMAT=0x0744` to `regVPCNVC_PRE_REALPHA=0x075d` |
| `vpe_vpep_vpdpp0_dispdec_vpdscl_dispdec` | `0x0` | 32 | `regVPDSCL_COEF_RAM_TAP_SELECT=0x0768` to `regVPDSCL_MEM_PWR_STATUS=0x0787` |
| `vpe_vpep_vpdpp0_dispdec_vpcm_dispdec` | `0x0` | 63 | `regVPCM_CONTROL=0x07b8` to `regVPCM_TEST_DEBUG_DATA=0x07f7` |
| `vpe_vpep_vpdpp0_dispdec_vpdpp_top_dispdec` | `0x0` | 6 | `regVPDPP_CONTROL=0x0738` to `regVPHOST_READ_CONTROL=0x073d` |
| `vpe_vpep_vpmpc_vpmpcc0_dispdec` | `0x0` | 13 | `regVPMPCC_TOP_SEL=0x0dc0` to `regVPMPCC_STATUS=0x0dcc` |
| `vpe_vpep_vpmpc_vpmpc_cfg_dispdec` | `0x0` | 11 | `regVPMPC_CLOCK_CONTROL=0x0f8c` to `regVPMPC_PENDING_STATUS_MISC=0x0f98` |
| `vpe_vpep_vpmpc_vpmpcc_ogam0_dispdec` | `0x0` | 47 | `regVPMPCC_OGAM_CONTROL=0x0e14` to `regVPMPC_GAMUT_REMAP_C33_C34_A=0x0e42` |
| `vpe_vpep_vpmpc_vpmpcc_mcm0_dispdec` | `0x0` | 83 | `regVPMPCC_MCM_SHAPER_CONTROL=0x1059` to `regVPMPCC_MCM_TEST_DEBUG_DATA=0x10ac` |
| `vpe_vpep_vpmpc_vpmpc_ocsc_dispdec` | `0x0` | 13 | `regVPMPC_OUT0_MUX=0x0fcc` to `regVPMPC_OUT0_CSC_C33_C34_A=0x0feb` |
| `vpe_vpep_vpopp_vpfmt0_dispdec` | `0x0` | 10 | `regVPFMT_CLAMP_COMPONENT_R=0x12b0` to `regVPFMT_CLAMP_CNTL=0x12b9` |
| `vpe_vpep_vpopp_vpopp_pipe0_dispdec` | `0x0` | 1 | `regVPOPP_PIPE_CONTROL=0x12e8` |
| `vpe_vpep_vpopp_vpopp_pipe_crc0_dispdec` | `0x0` | 5 | `regVPOPP_PIPE_CRC_CONTROL=0x12ee` to `regVPOPP_PIPE_CRC_RESULT2=0x12f2` |
| `vpe_vpep_vpopp_vpopp_top_dispdec` | `0x0` | 1 | `regVPOPP_TOP_CLK_CONTROL=0x13c2` |
| `vpe_vpep_vpcdc_cdc_dispdec` | `0x0` | 18 | `regVPEP_MGCG_CNTL=0x0600` to `regVPEP_RBBMIF_TIMEOUT_DIS=0x0611` |
| `vpe_vpep_vpcdc_vpcdc_dcperfmon_dc_perfmon_dispdec` | `0x3a708` | 9 | `regPERFCOUNTER_CNTL=0x0682` to `regPERFMON_LOW=0x068a` |

## Control Flow

There is no runtime control flow. The preprocessor include guard prevents duplicate definition, and the rest of the file is a linear list of macro definitions grouped by hardware address block.

Consumers supply the control flow. Typical AMDGPU register access code combines a `reg...` offset macro and its `reg..._BASE_IDX` macro with register access helpers, then performs MMIO reads, writes, polling, or field updates according to the relevant VPE programming sequence. The repeated queue register layout implies client code can configure VPE queues 0 through 7 by selecting queue-specific macros for ring-buffer control, scheduling, read/write pointers, doorbell offsets, IB/CMDIB state, CSA addresses, context status, and preemption.

## Dependencies

This header has no C includes and no type dependencies. Its direct dependencies are external to the C compiler:

- The VPE 6.1.0 hardware register specification that defines names, offsets, address blocks, and base addresses.
- AMDGPU register-access conventions that expect `regFOO` and `regFOO_BASE_IDX` macro pairs.
- Companion generated headers, especially VPE 6.1.0 shift/mask definitions, for code that needs field-level encoding rather than only register addresses.

The file depends on consumers using the correct ASIC/IP-version-specific header. Using these offsets with a different VPE version can silently program the wrong registers.

## Integration Points

The header integrates at the AMDGPU hardware abstraction layer boundary. It is meant to be included by VPE driver code, firmware setup paths, queue/ring management, display-pipeline configuration, debugging paths, and performance-monitor paths that need stable symbolic names for VPE MMIO registers.

Important integration surfaces include:

- VPE command/control registers: `regVPEC_CNTL`, clock and power controls, watchdog and timestamp registers, microcode address/data/version/checksum registers, interrupt/status/error registers, and scratch RAM.
- Queue programming: eight queue groups (`QUEUE0` through `QUEUE7`) with ring-buffer base/pointers, doorbell/doorbell offset, IB/CMDIB registers, CSA address registers, context status, and preempt controls.
- Pixel/display pipeline setup: VPCNVC format conversion and color-keying, VPDSCL scaler coefficients and ratios, VPCM color/gamma controls, VPDPP top controls, VPMPC blend/color-management controls, VPFMT output formatting, VPOPP pipe/CRC controls, and VPCDC front-end/back-end/global-sync controls.
- Diagnostics and validation: CRC registers, performance counters, status registers, hang-status registers, busy flags, and debug index/data pairs.

## Risks

- Offset drift is high impact. A single wrong macro value can cause writes to the wrong MMIO register, producing hangs, corrupted output, incorrect color conversion, broken queue operation, or hard-to-debug GPU faults.
- The file provides offsets only. Field masks, legal values, sequencing rules, and required delays/polls live elsewhere; using the offset macros without the matching field definitions and hardware programming sequence is unsafe.
- The queue layout is repetitive but not abstracted. Copy/paste mistakes in consumer code can mix registers from different queue numbers.
- All `_BASE_IDX` values are `0` in this header. If future generated files introduce multiple base indices, assumptions that ignore `_BASE_IDX` may fail.
- Address-block comments are descriptive metadata, not C constants. Build tooling will not validate that consumers apply base addresses correctly.
- Dummy, test-debug, CRC, and performance-monitor registers may have side effects or access restrictions on hardware; direct access should stay within documented debug paths.

## Test/Build Signals

Useful signals for this file are compile-time and hardware-oriented rather than unit-test-oriented:

- Header syntax check: the include guard and macro-only contents should compile under C preprocessing without additional includes.
- Pairing check: every non-`_BASE_IDX` register macro in the file has a matching `_BASE_IDX` macro; this file contains 731 such pairs.
- Integration build: AMDGPU VPE users should compile with this header selected for VPE 6.1.0.
- Generated-header consistency: compare the macro set and offsets against the authoritative VPE 6.1.0 register database or generated source.
- Runtime smoke signals on matching hardware: successful VPE firmware/microcode setup, queue creation, doorbell operation, command execution, status/interrupt handling, CRC/perf-counter reads, and clean suspend/resume or power-gating transitions.

