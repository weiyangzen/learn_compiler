# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_3_d.h

## Purpose

`smu_7_1_3_d.h` is a generated-style AMD SMU 7.1.3 register address definition header. It exposes symbolic names for memory-mapped (`mm...`) and indirect-indexed (`ix...`) registers used by SMU, SMC, GCK, RCU, clock/power, firmware table, ROM, CAC, GPIO, and fuse-related hardware blocks. The file does not implement behavior; it is a numeric address contract for code that reads, writes, or indexes these ASIC registers.

## Important APIs/Data Structures

- Include guard: `SMU_7_1_3_D_H` prevents duplicate macro definitions in translation units that include multiple AMD ASIC register headers.
- Direct register macros: `mmGCK_SMC_IND_INDEX`, `mmSMC_MESSAGE_0`, `mmSMC_RESP_0`, `mmSMC_MSG_ARG_0`, `mmGPIOPAD_*`, `mmSMU_IND_INDEX_*`, `mmSMU_IND_DATA_*`, and `mmGC_CAC_*` provide register offsets suitable for direct MMIO accessor macros elsewhere.
- Indirect register macros: `ixGCK_MCLK_FUSES`, `ixCG_*`, `ixSMC_SYSCON_*`, `ixRCU_*`, `ixCC_*`, `ixSMU_*`, `ixMCARB_DRAM_TIMING_TABLE_*`, `ixDPM_TABLE_*`, `ixPWR_*`, `ixLCAC_*`, `ixROM_*`, and `ixGC_CAC_*` provide addresses to be used through SMC/SMU/GCK/ROM indirect index/data windows.
- Indexed window families: repeated `INDEX`/`DATA` pairs for `SMC`, `SMU`, `GCK`, and `ROM` expose several instances or channels, typically spaced by two offsets.
- Large table ranges: `ixMCARB_DRAM_TIMING_TABLE_1` through `ixMCARB_DRAM_TIMING_TABLE_96`, `ixDPM_TABLE_1` onward, and `ixROM_SW_DATA_1` through `ixROM_SW_DATA_64` represent contiguous dword-sized register windows.

## Control Flow

There is no executable control flow. Runtime control flow is implied by the register access pattern encoded by the names:

1. Driver code selects an indirect register by writing an `ix...` address into an `mm..._IND_INDEX` register.
2. Driver code reads or writes the matching `mm..._IND_DATA` register.
3. For SMC messaging, code writes arguments to `mmSMC_MSG_ARG_*`, sends a command through `mmSMC_MESSAGE_*`, and observes completion or response through `mmSMC_RESP_*`.
4. For table-style state, code iterates over numbered macros such as `ixMCARB_DRAM_TIMING_TABLE_N`, `ixDPM_TABLE_N`, or `ixROM_SW_DATA_N`, relying on the fixed four-byte stride visible in the values.

## Dependencies

This header has no `#include` dependencies and defines only preprocessor constants. It depends on consumers knowing the AMD register access convention for `mm` versus `ix` names and on companion field-mask headers for bit layout when individual register fields are needed. The values are ASIC-specific; using them with a different SMU generation would target the wrong hardware addresses.

## Integration Points

- AMD GPU power-management and firmware-control paths can use the SMC message, response, and argument macros to communicate with the system management controller.
- Clock-management paths can combine the `ixCG_*`, `ixSPLL_*`, `ixMPLL_*`, `ixTHM_*`, and `ixMISC_CLK_CTRL` addresses with bitfield definitions from companion headers.
- Memory and DPM initialization paths can use the `ixMCARB_DRAM_TIMING_TABLE_*` and `ixDPM_TABLE_*` ranges as register-backed tables.
- ROM and firmware paths can use `mmROM_SMC_IND_*`, `ixROM_*`, and `ixROM_SW_DATA_*` to drive software ROM access.
- Power and telemetry code can use `ixPWR_*`, `ixCURRENT_PG_STATUS`, `ixPWR_SVI2_STATUS`, `ixTDC_*`, `ixFEATURE_STATUS`, and `ixENTITY_TEMPERATURES_1`.

## Risks

- The macros are raw numeric hardware contracts; a single incorrect address can cause silent register corruption, failed firmware handshakes, or unstable power/clock behavior.
- Several names alias the same offsets, such as `mmSMC_IND_INDEX`, `mmGCK_SMC_IND_INDEX`, and channel-specific variants. Consumers must choose the name that matches the block they are operating on, even when the numeric value is shared.
- The file mixes address spaces: low `mm` offsets, high indirect addresses such as `0xc050...`, SMC system addresses such as `0x80000000`, and table offsets such as `0x3f000`. Accessor choice is therefore part of the contract.
- Numbered table macros assume the generated ordering and stride remain intact. Hand edits or partial regeneration could break loops that derive ranges from first/last entries.
- The header does not encode field masks, register permissions, timing requirements, or sequencing constraints, so misuse can still compile cleanly.

## Test/Build Signals

- Compile signal: any consumer including this header should build without additional includes because the file contains only macros and an include guard.
- Static validation signal: duplicate macro names, malformed hex constants, or include-guard drift would be caught by normal C preprocessing.
- Hardware/driver validation signal: meaningful tests are register-access integration tests on matching SMU 7.1.3 hardware or emulation, especially SMC message/response paths, DPM table programming, ROM access, and power status reads.
- Regression signal: generated address tables should be compared against the authoritative ASIC register database or neighboring generated headers before changing values.
