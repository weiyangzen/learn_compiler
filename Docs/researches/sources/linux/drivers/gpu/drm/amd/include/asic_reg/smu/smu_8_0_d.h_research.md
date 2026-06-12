# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/smu/smu_8_0_d.h

## Purpose

`smu_8_0_d.h` is a generated-style AMDGPU SMU 8.0 register-address header. It gives C preprocessor names to the numeric addresses or register indices used by the SMU, thermal monitor, MP0/MP1 messaging, power-management, SPMI, DRAM-control, IOC, and graphics CAC register blocks. The file does not implement behavior; it is a hardware contract table that lets driver code refer to stable symbolic names instead of hard-coded literals.

## Important APIs/Data Structures

The public surface is entirely `#define` constants protected by `SMU_8_0_D_H`. The symbols are grouped by prefix and address space:

- `ixTHM_*`, `ixTMON*`, and `ixTHM_TCON_*` map thermal controller, thermal monitor, remote thermal monitor, local temperature controller, interrupt, GPIO PROCHOT, thermal-trip, and fuse registers.
- `mmMP0PUB_IND_*`, `mmMP_SMUIF*_MP0PUB_IND_*`, and numbered `mmMP0PUB_IND_INDEX_*` / `mmMP0PUB_IND_DATA_*` define indexed MP0 public indirect access pairs. The repeated even/odd register-index pattern represents channel-specific index/data windows.
- `mmMP0_MSP_MESSAGE_*`, `mmSMU_MP1_SRBM2P_MSG_*`, `mmSMU_MP1_SRBM2P_RESP_*`, and `mmSMU_MP1_SRBM2P_ARG_*` name message, response, and argument registers for firmware/host communication paths.
- `ixMP_*` names crossbar, SRBM/CRBBM access-violation, DRAM-control read/write request and return, IOC, software interrupt, and display timer registers.
- `mmPWRHW*_PWRHW_SMC_IND_*` defines power-hardware SMC indirect index/data windows.
- `ixCURRENT_*`, `ixUNBPM_*`, `ixSPR_*`, `ixPOWER*`, `ixCORE*`, and `ixSPMI_*` cover CPU/NB power state, fuse/product info, core power-management, SSB transfer, and SPMI control/status registers for CPU instances 0 and 1.
- `ixGENERAL_PWRMGT`, `ixSCLK_*`, `ixLCLK_*`, `ixPWR_*`, `ixPCIE_PGFSM*`, `ixVDDGFX_*`, `ixLCAC_*`, and `ixMISC_UNB_*` cover broad SMU power-management, clock/deep-sleep, client response/request, PCIe power-gating FSM, VDDGFX idle, leakage/CAC, and miscellaneous uncore power-management registers.
- `mmGC_CAC_*` and `ixGC_CAC_*` name graphics CAC leakage, weight, accumulator, and override registers.

The `mm` prefixes denote memory-mapped register indices used through AMD register access helpers, while `ix` prefixes denote indirect or internal-addressed registers. Consumers must pair these constants with the correct access method; the header itself does not encode access semantics beyond naming convention.

## Control Flow

There is no runtime control flow. At preprocessing time, the include guard prevents multiple expansion and each symbol is replaced with its literal address or register index. Runtime ordering is imposed by call sites that read, write, poll, or sequence these registers, not by this header.

The implied operational flows are hardware access patterns:

- Indirect register access writes an index register such as `mmMP0PUB_IND_INDEX` or `mmPWRHW_SMC_IND_INDEX`, then reads or writes the paired data register.
- SMU messaging writes argument/message registers, then observes response registers.
- Thermal and power-management paths read status registers, program thresholds/control registers, and enable or inspect interrupts.
- DRAM-control and IOC blocks use control/address/data/status groups that imply request/return sequencing in the consuming driver code.

## Dependencies

This header has no `#include` dependencies and depends only on the C preprocessor. It assumes AMDGPU register access infrastructure elsewhere understands the `mm` and `ix` naming conventions and the SMU 8.0 address map. The copyright and permission block indicates AMD-origin register documentation.

Because it exposes raw numeric hardware constants, it also depends on the surrounding ASIC-specific driver selection logic to include it only for compatible SMU 8.0 hardware.

## Integration Points

The file is intended to be included by AMDGPU SMU/PM/thermal code and possibly by register-field headers for the same ASIC family. Integration points include:

- Register read/write helpers that accept `mm*` register indices.
- Indirect register helpers that use `ix*` addresses through an index/data aperture.
- Thermal management paths that configure or sample `THM`/`TMON` registers.
- SMU firmware mailbox or SRBM-to-MP message paths using `SMU_MP1_SRBM2P_*` symbols.
- Power-management code that programs `GENERAL_PWRMGT`, clock sleep, PCIe power-gating, VDDGFX idle, and UNB/NB state registers.
- Diagnostic or debug paths that inspect access-violation logs, interrupt status, or CAC/leakage accumulators.

## Risks

The main risk is silent hardware misprogramming. A wrong literal, wrong prefix usage, or inclusion for the wrong ASIC can route a read/write to the wrong register. That can produce incorrect thermal readings, broken power-state transitions, missed interrupts, firmware mailbox failures, or hangs.

Alias-like definitions also require care. For example, common names and channel-specific names can share values; that is intentional for register windows, but tooling that assumes unique names per value could report false duplicates. The file provides addresses but not masks or bitfields, so call sites must combine it with the correct field definitions before modifying register contents.

Because the header appears generated, manual edits are risky unless they are synchronized with the authoritative register source. Formatting churn can obscure actual address changes in review.

## Test/Build Signals

Useful signals are compile-time and integration-oriented:

- Kernel or driver builds including this header should succeed without duplicate symbol or include-guard issues.
- Static checks can verify that all constants remain valid C preprocessor definitions and that the include guard matches `SMU_8_0_D_H`.
- Hardware-facing tests or boot logs on SMU 8.0 ASICs are the meaningful behavioral signal: thermal reporting, SMU mailbox communication, power-state transitions, and interrupt handling should continue to work.
- Register-access tests should confirm call sites use `mm*` constants with direct MMIO helpers and `ix*` constants with the appropriate indirect access path.
- Since this file has no executable logic, unit tests are unlikely to target it directly; regressions usually surface as build failures, bad register traces, firmware timeouts, or device initialization/power-management failures.
