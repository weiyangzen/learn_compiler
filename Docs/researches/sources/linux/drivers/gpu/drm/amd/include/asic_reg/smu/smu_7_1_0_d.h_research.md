# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_0_d.h

## Purpose

This generated AMDGPU SMU 7.1.0 register documentation header defines symbolic addresses for SMU, SMC, clock, power-management, thermal, fuse, GPIO, DPM table, memory-controller table, firmware-status, and ROM access registers. It is an address-only contract: driver code can include it to avoid hard-coded numeric register constants when talking to SMU 7.1.0 hardware.

The file does not define bit fields, accessor functions, or register payload layouts. It maps register names to offsets or indirect-address values and relies on companion generated headers or driver code for field packing and access semantics.

## Important APIs/Data Structures

There are no functions or runtime data structures. The interface is macro-only and guarded by `SMU_7_1_0_D_H`.

Important macro groups:

- `mmGCK_*_SMC_IND_INDEX` and `mmGCK_*_SMC_IND_DATA` define GCK SMC indirect index/data windows for instances 0 through 3.
- `mmSMC_IND_INDEX*`, `mmSMC_IND_DATA*`, `mmSMC_IND_ACCESS_CNTL`, `mmSMC_MESSAGE_*`, `mmSMC_RESP_*`, and `mmSMC_MSG_ARG_*` define the SMC indirect aperture and message/response/argument mailboxes. Message and response slots cover 0 through 11, while argument slots also cover 0 through 11.
- `ixSMC_SYSCON_*`, `ixSMC_PC_C`, and `ixSMC_SCRATCH9` define SMC internal system-control, program-counter, and scratch locations in the `0x80000000` address range.
- `mmGPIOPAD_*` and `mmCG_FPS_CNT` expose GPIO pad control/status and a frame-per-second count register in the MMIO-style `mm` namespace.
- `ixRCU_*`, `ixCC_*_FUSES`, `ixSMU_*`, and `ixSMU_EFUSE_0` define reset/control-unit, fuse, SMU status/firmware/input, and efuse addresses.
- `ixDPM_TABLE_1` through `ixDPM_TABLE_506` define a dense 32-bit dynamic-power-management table window from `0x3f000` through `0x3f7e4`.
- `ixFIRMWARE_FLAGS`, `ixTDC_*`, `ixFEATURE_STATUS`, and `ixENTITY_TEMPERATURES_1` provide firmware, current-limit, feature, and temperature status locations following the DPM table window.
- `ixMCARB_DRAM_TIMING_TABLE_*`, `ixMC_REGISTERS_TABLE_*`, `ixFAN_TABLE_*`, `ixSOFT_REGISTERS_TABLE_*`, `ixPM_FUSES_*`, and `ixSMU_PM_STATUS_*` define table-like SMU RAM/register windows for DRAM timing, memory-controller settings, fan data, soft registers, power-management fuses, and PM status.
- `ixCG_*`, `ixSCLK_*`, `ixLCLK_*`, `ixGENERAL_PWRMGT`, `ixCNB_PWRMGT_CNTL`, and `ixLCAC_*` cover clock generation, deep-sleep, profile, low-voltage, power-management, and leakage/acoustic-control style registers.
- `ixCG_THERMAL_*`, `ixTHM_*`, `ixCG_FDO_*`, `ixCG_TACH_*`, and `ixCC_THM_STRAPS0` define thermal interrupt/control, thermal monitor data, fan drive, tachometer, and thermal strap addresses.
- `mmROM_*_SMC_IND_INDEX`, `mmROM_*_SMC_IND_DATA`, `ixROM_*`, and `ixROM_SW_DATA_1` through `ixROM_SW_DATA_64` define ROM indirect access, ROM control/status, and ROM software data slots.

## Control Flow

The header has no executable control flow. Its effective flow is preprocessing:

1. Include the header in SMU 7.1.0-aware driver code.
2. Choose a macro for the hardware block or SMU table entry being accessed.
3. Pass that constant to the appropriate direct or indirect register-access helper.
4. Use matching shift/mask definitions or firmware-table knowledge outside this file to encode or decode register contents.

For indirect paths, the naming establishes a conventional sequence: write an `*_IND_INDEX` register with an `ix...` address, then read or write the matching `*_IND_DATA` register. For mailbox paths, code writes an argument register such as `mmSMC_MSG_ARG_*`, writes a command to `mmSMC_MESSAGE_*`, and polls or reads the corresponding `mmSMC_RESP_*`.

## Dependencies

The header has no includes and uses only preprocessor definitions. It depends on AMDGPU generated-register naming conventions:

- `mm...` names identify directly addressed MMIO-style register offsets.
- `ix...` names identify indirect or internal register addresses used through an index/data aperture or another block-specific access path.
- Repeated numeric suffixes identify dense firmware/table windows where code may map C table indices to hardware words.

It also depends conceptually on companion SMU 7.1.0 field-definition headers and on SMU/SMC driver code that knows which address space each macro belongs to.

## Integration Points

This file integrates with AMDGPU SMU firmware communication through the SMC mailbox registers, indirect index/data apertures, and SMU table windows. It is relevant to clock management, dynamic power management, thermal monitoring, fan/tach control, firmware status, fuse discovery, ROM access, and memory-controller timing setup for SMU 7.1.0 hardware.

The dense table ranges are especially important integration points: `ixDPM_TABLE_*` can back firmware DPM configuration, `ixMCARB_DRAM_TIMING_TABLE_*` and `ixMC_REGISTERS_TABLE_*` can back memory-controller programming, and `ixSMU_PM_STATUS_*` can expose firmware power-management telemetry. The ROM section provides a separate bridge for firmware/BIOS ROM reads and software-command data exchange.

## Risks

- The file is address-only; using a valid macro with the wrong accessor path can still target the wrong hardware address space.
- Many ranges are dense and sequential, but not all named windows have the same length. Code that token-pastes suffixes or assumes uniform table sizes can overrun a defined range or skip required special registers.
- Several index/data windows share low direct offsets such as `0x80` and `0x81` under different block prefixes. The prefix matters because it documents the intended hardware aperture, even when numeric values match.
- `mmSMC_MSG_ARG_11` is defined at `0x91`, outside the otherwise ascending `mmSMC_MSG_ARG_0` through `mmSMC_MSG_ARG_10` sequence. Sequential mailbox loops must account for this layout.
- The `ix...` addresses span several high address regions, including `0x80000000`, `0xc0...`, and `0xe0...`; truncation, signed interpretation, or using a 16-bit offset type would corrupt accesses.
- Generated register headers are tightly coupled to ASIC version. Reusing these constants for a different SMU version can create silent hardware misprogramming rather than compile errors.

## Test/Build Signals

Build signals are successful preprocessing and compilation of AMDGPU SMU 7.1.0 code that references these macros. Since the file contains no functions or static assertions, compile coverage mainly validates symbol spelling and include-guard behavior.

Runtime signals would be successful SMC message/response traffic, valid DPM and PM status table reads, correct firmware flags and thermal telemetry, functional fan/tach control, stable clock/power transitions, and successful ROM data access on matching hardware. Failures would likely appear as SMU command timeouts, invalid telemetry, bad thermal/fan behavior, or incorrect firmware/ROM reads.
