# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_2_d.h

## Purpose
This header is the SMU 7.1.2 register-address map for the AMD DRM driver. It gives C code symbolic names for SMU, SMC, clock, PLL, GPIO, fuse, firmware table, thermal, power-management, LCAC, ROM, and power-gating status registers. The file is declarative only: after the AMD license block and include guard, it consists of `#define` constants that bind register names to numeric offsets or indirect addresses.

## Important APIs/Data Structures
- The exported API is a preprocessor namespace, not functions, structs, or enums.
- `mm*` constants represent low register offsets for direct MMIO-style access windows. Important groups include `mmGCK_SMC_IND_INDEX/DATA`, `mmSMC_IND_INDEX/DATA`, `mmSMC_MESSAGE_*`, `mmSMC_RESP_*`, `mmSMC_MSG_ARG_*`, `mmGPIOPAD_*`, `mmSMU_IND_INDEX_*`, `mmSMU_IND_DATA_*`, and `mmROM_SMC_IND_INDEX/DATA`.
- `ix*` constants represent indexed or indirect register addresses for internal SMU/SMC blocks and firmware-visible tables. These include clock generator controls, SPLL controls, SMC syscon registers, RCU and fuse registers, SMU firmware/status registers, thermal monitor data, power-management registers, ROM registers, and `ixCURRENT_PG_STATUS`.
- Several aliases intentionally share the same value. Examples include generic and instance-specific SMC windows such as `mmSMC_IND_INDEX`, `mmSMC0_SMC_IND_INDEX`, and `mmSMC_IND_INDEX_0`, plus equivalent GCK, SMU, and ROM SMC aliases.
- Large sequential blocks are part of the interface: `ixDPM_TABLE_1` through `ixDPM_TABLE_490`, `ixMCARB_DRAM_TIMING_TABLE_1` through `ixMCARB_DRAM_TIMING_TABLE_96`, `ixMC_REGISTERS_TABLE_1` through `ixMC_REGISTERS_TABLE_81`, `ixFAN_TABLE_1` through `ixFAN_TABLE_9`, and `ixSOFT_REGISTERS_TABLE_*`.
- Hardware functional areas visible from the names include display/video/audio clocks, SPLL and bypass controls, SMC mailbox communication, GPIO pad control and interrupts, RCU reset/fuse state, SMU firmware tables, memory-controller timing, thermal monitor readout, power profiles, deep sleep, VDDGFX idle control, LCAC overrides, and ROM software data windows.

## Control Flow
There is no runtime control flow in the header. The effective flow is compile-time substitution: code includes this file, names a register symbol, and the preprocessor replaces it with the numeric address. Runtime ordering is owned by callers. For indirect access patterns, callers must write an index register such as `mmSMC_IND_INDEX_*`, `mmSMU_IND_INDEX_*`, or `mmROM_SMC_IND_INDEX` before reading or writing the matching data register. For mailbox paths, callers stage arguments in `mmSMC_MSG_ARG_*`, write a command through `mmSMC_MESSAGE_*`, and interpret or poll the corresponding `mmSMC_RESP_*` register.

## Dependencies
- The file has no `#include` directives and depends only on the C preprocessor.
- The include guard is `SMU_7_1_2_D_H`.
- Semantic dependencies are external to this file: users must know the correct access method for `mm*` versus `ix*` symbols, required bitfield masks, polling rules, firmware command protocol, and which ASIC family actually exposes these addresses.
- This address header is normally paired with companion SMU 7.1.2 mask/shift and enum headers when consumers need to interpret register contents rather than just select an address.

## Integration Points
- AMDGPU power-management and SMU code can use the SMC mailbox constants to send firmware commands and read responses.
- Clock and PLL definitions integrate with code that configures DCLK, VCLK, ECLK, ACLK, SPLL, spread spectrum, clock pins, DFS bypass, and deep-sleep behavior.
- DPM, memory-controller timing, MC register, fan, soft-register, firmware flag, TDC, feature-status, and temperature table addresses integrate with firmware-owned data blocks.
- GPIO pad registers integrate with strap, interrupt, mask, pull-up, pull-down, output, and receiver-select handling.
- Thermal monitor constants integrate with sensor readout, interrupt data, debug, and status paths.
- ROM index/data and software command/data windows integrate with ROM access and boot/firmware handoff paths.
- `ixCURRENT_PG_STATUS` and `ixCURRENT_PG_STATUS_APU` provide status addresses for power-gating state checks on discrete and APU-style mappings.

## Risks
- These constants are hardware contracts. An incorrect value can make the driver read or write the wrong register, affecting firmware communication, clocks, voltage/power behavior, thermal management, memory timing, ROM access, or power gating.
- Alias symbols that share values are intentional compatibility surfaces. Deduplicating them can break code that expects a particular generated name.
- Sequential table ranges are vulnerable to off-by-one errors. Most entries advance by four bytes, so missing or shifted entries can corrupt the implied firmware table layout.
- The file does not encode field widths, valid values, side effects, or access ordering. Consumers can still misuse a correct address by applying the wrong mask or using direct access where indexed access is required.
- Formatting looks generated and includes a few nonuniform details such as uppercase hex digits and tabbed alignment around `mmSMC_IND_INDEX_11`. Cosmetic regeneration can produce noisy diffs and obscure real address changes.

## Test/Build Signals
- The main build signal is successful compilation of AMDGPU code that includes this header.
- Preprocessor sanity comes from the include guard and the absence of external header dependencies.
- Useful static review checks include preserving duplicate-value aliases, confirming four-byte strides in large table blocks, and verifying that each index/data or message/response family remains paired.
- Runtime validation requires SMU 7.1.2 hardware or emulation paths: SMC message transactions, DPM table access, clock and power profile changes, thermal/fan reporting, ROM reads, and suspend/resume or power-gating status checks.
