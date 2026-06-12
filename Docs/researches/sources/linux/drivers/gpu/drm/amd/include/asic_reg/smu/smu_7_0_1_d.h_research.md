# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_0_1_d.h

## Purpose
This header is the SMU 7.0.1 register-address definition file for the AMD DRM driver. It gives driver code symbolic names for SMU, SMC, clock, PLL, GPIO, thermal, power-management, ROM, firmware, and table registers without embedding numeric offsets at use sites. The file is declarative: it contains licensing text, an include guard, and register `#define` constants only.

## Important APIs/Data Structures
- The public surface is a set of preprocessor constants, not functions or C data structures.
- `mm*` constants describe memory-mapped register indices used through direct MMIO-style register helpers. Repeated aliases such as `mmSMC_IND_INDEX`, `mmSMC0_SMC_IND_INDEX`, and `mmSMC_IND_INDEX_0` map different naming conventions onto the same low register offsets.
- `ix*` constants describe indirect or indexed register addresses, including SMU/SMC internal blocks and firmware-visible tables.
- SMC access and messaging constants include index/data pairs, `mmSMC_MESSAGE_0` through `mmSMC_MESSAGE_11`, `mmSMC_RESP_0` through `mmSMC_RESP_11`, and `mmSMC_MSG_ARG_0` through `mmSMC_MSG_ARG_11`.
- Clock and PLL definitions cover DCLK, VCLK, ECLK, ACLK, SPLL, clock-pin, bypass, spread-spectrum, and deep-sleep controls.
- Large sequential table regions include `ixDPM_TABLE_1` through `ixDPM_TABLE_510`, `ixMCARB_DRAM_TIMING_TABLE_1` through `ixMCARB_DRAM_TIMING_TABLE_144`, `ixMC_REGISTERS_TABLE_1` through `ixMC_REGISTERS_TABLE_113`, fan and soft-register tables, PM fuse slots, and `ixSMU_PM_STATUS_0` through `ixSMU_PM_STATUS_127`.
- Peripheral groups include GPIO pad registers, RCU and fuse registers, thermal monitor registers, LCAC override registers, ROM SMC/index/data registers, and ROM software data registers.

## Control Flow
There is no runtime control flow in this file. Its effective flow is compile-time substitution: consumers include the header, pass these symbolic constants to AMDGPU register access macros or helpers, and the preprocessor replaces names with hardware addresses. Runtime sequencing is imposed by the caller, especially for indirect register operations that must write an index register before reading or writing the paired data register.

## Dependencies
- The file has no `#include` directives and depends only on the C preprocessor.
- It is protected by `SMU_7_0_1_D_H`, so it can be included by multiple AMDGPU compilation units without duplicate-definition issues.
- Semantic dependencies are external: callers must know whether a constant is used as a direct MMIO offset, an indirect SMU/SMC address, a message mailbox slot, or a firmware table address.
- The companion bitfield/mask headers for this ASIC family are likely required by users that need to interpret register contents; this file supplies addresses, not field layouts.

## Integration Points
- AMDGPU power-management and SMU code can use the SMC index/data aliases to access firmware-controlled registers and SRAM-like table areas.
- SMC mailbox definitions integrate with command paths that place arguments in `mmSMC_MSG_ARG_*`, submit command IDs through `mmSMC_MESSAGE_*`, and poll or read `mmSMC_RESP_*`.
- Clock, PLL, deep-sleep, and power-management constants integrate with dynamic power management, clock gating, display gap handling, ULV, and profile-selection logic.
- Thermal and fan-control constants integrate with temperature sensing, thermal interrupt handling, tachometer reads, and fan output control.
- DPM, memory-controller timing, soft-register, fuse, and PM-status tables provide stable symbolic names for firmware data blocks shared between driver and SMU firmware.
- ROM constants integrate with indexed ROM access and software command/data windows.

## Risks
- Address constants are hardware contracts. A single incorrect value can cause the driver to read or write the wrong SMU register, which can break power management, clocks, firmware communication, thermal handling, or ROM access.
- Several aliases intentionally share the same numeric value. Automated deduplication or renaming could remove compatibility names that other generated headers or driver code expect.
- The large sequential table blocks are easy to damage with off-by-one or stride mistakes. Most entries advance by four bytes, so accidental insertion, deletion, or renumbering can shift later symbolic names away from their intended firmware layout.
- The header provides addresses only. Callers still need the correct field masks, access method, polling rules, and firmware protocol; using an `ix*` constant through the wrong access path is a plausible integration bug.
- Numeric style is mostly lowercase hex, but one value uses uppercase hex digits. Formatting-only rewrites should avoid changing generated-file provenance or obscuring diffs against vendor register databases.

## Test/Build Signals
- Successful compilation of AMDGPU code that includes this header is the primary build signal; there are no local tests or executable assertions in the file.
- Preprocessor sanity is provided by the include guard and by the absence of dependencies on other headers.
- Useful review checks include confirming that expected aliases still resolve to the same offsets, sequential table blocks retain four-byte spacing, and mailbox groups still have matching message, response, and argument registers.
- Runtime validation would come from hardware-specific AMDGPU bring-up, SMU firmware messaging, DPM table access, thermal/fan behavior, and suspend/resume or power-profile tests on SMU 7.0.1 hardware.
