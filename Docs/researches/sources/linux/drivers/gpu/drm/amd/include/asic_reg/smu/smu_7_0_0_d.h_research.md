# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_0_0_d.h

## Purpose

`smu_7_0_0_d.h` is an AMDGPU SMU 7.0.0 register address header. It exports raw register constants for SMC mailbox access, clock-generation control, firmware/SMU status, DPM tables, soft registers, LCLK DPM state tables, power/thermal telemetry, fuse tables, package-power controls, and LCAC registers. The file is an address map, not an implementation unit.

The file is guarded by `SMU_7_0_0_D_H` and contains only macro definitions. A local census shows 714 `#define` lines: 84 `mm*` register offsets, 629 `ix*` indexed/absolute register addresses, and the include guard macro.

## Important APIs/Data Structures

The API is a macro namespace of register addresses:

- `mmGCK_*`, `mmSMC_*`, and `mmSMU_*` define low MMIO offsets for indirect index/data ports and SMC message/response/argument mailboxes.
- `ixCG_*`, `ixSPLL_*`, `ixTHM_*`, and `ixMISC_*` define higher-address clock and PLL control registers.
- `ixSMC_SYSCON_*`, `ixSMC_PC_C`, and `ixSMC_SCRATCH9` define SMC system-control and scratch/PC locations.
- `ixDPM_TABLE_1..191`, `ixSOFT_REGISTERS_TABLE_1..21`, and `ixSMU_PM_STATUS_0..127` expose contiguous firmware table/status windows.
- `ixSMU_LCLK_DPM_STATE_*` and related LCLK controls describe multiple DPM state records and threshold registers.
- `ixPM_FUSES_1..65`, `ixCC_*_FUSES`, and `ixSMU_EFUSE_0` expose fuse-related locations.
- `ixFIRMWARE_FLAGS`, temperature, telemetry, package power, BAPM, AVS, SPMI, HTC, PDM, and external API data registers expose SMU firmware state and control surfaces.
- `ixLCAC_*` defines LCAC SX, memory-controller, and CPL control/override registers.

The file does not define bitfields; those live in generation-specific shift/mask headers elsewhere in the register include tree.

## Control Flow

There is no executable control flow. Preprocessor flow is limited to the include guard:

1. Define `SMU_7_0_0_D_H` once per translation unit.
2. Make the register-address macros available to callers.
3. Let driver code expand the selected macros into constants used by register access helpers.

Runtime control flow belongs to AMDGPU callers. Typical flows include writing an SMC message argument, sending a command through `mmSMC_MESSAGE_*`, polling a response register, or selecting an indirect address before reading/writing a data port. Firmware-table and status-register loops can use the contiguous table macros as named anchors, but this header itself provides no iteration helpers.

## Dependencies

The header has no `#include` directives and no typed dependencies. Its practical dependencies are:

- SMU 7.0.0 hardware and firmware register layout.
- AMDGPU MMIO and indirect-register access helpers.
- Matching SMU 7.0.0 bitfield mask/shift headers for callers that need to compose register fields.
- ASIC-family selection logic that prevents these addresses from being used on SMU 6.0 or other incompatible hardware.

The table-like macro ranges assume the firmware and hardware expose the documented contiguous locations. The C compiler does not validate that relationship.

## Integration Points

This file integrates with AMDGPU power-management and SMU communication paths for SMU 7.0.0 hardware.

Important integration surfaces include:

- SMC mailbox and arguments: `mmSMC_MESSAGE_0..11`, `mmSMC_RESP_0..11`, and `mmSMC_MSG_ARG_0..11`.
- Multiple indirect index/data aliases: `mmGCK*_GCK_SMC_IND_*`, `mmSMC*_SMC_IND_*`, and `mmSMU*_SMU_SMC_IND_*`.
- Clock/PLL programming: `ixCG_*CLK_*`, `ixCG_SPLL_FUNC_CNTL*`, `ixSPLL_CNTL_MODE`, spread-spectrum, clkpins, and PLL test controls.
- Firmware and DPM state: `ixSMU_STATUS`, `ixSMU_FIRMWARE`, `ixDPM_TABLE_*`, `ixSOFT_REGISTERS_TABLE_*`, and `ixSMU_PM_STATUS_*`.
- LCLK and NB DPM configuration: `ixSMU_LCLK_DPM_STATE_*`, `ixSMU_LCLK_DPM_CNTL`, current/target state, thermal throttling, and `ixNB_DPM_CONFIG_*`.
- Telemetry and protection: temperature registers, package power registers, BAPM status/parameters, HTC/AVS/SPMI/PDM controls, TDC status, and entity power registers.
- Fuse and strap data: `ixCC_*_FUSES`, `ixPM_FUSES_*`, and test ID/fuse controls.
- LCAC controls: `ixLCAC_SX0_*`, `ixLCAC_MC0..3_*`, and `ixLCAC_CPL_*`.

## Risks

The main risk is using raw register values on the wrong ASIC generation or through the wrong access path. SMU 7.0.0 contains many full 32-bit `ix` addresses and low `mm` offsets; confusing them can lead to invalid MMIO, failed SMC commands, or unintended firmware table access.

Other risks:

- The dense numbered ranges for DPM tables, PM status registers, PM fuses, and message channels make off-by-one or generation-drift errors hard to see in review.
- This address header does not document field layouts, so callers must include and use matching shift/mask headers when modifying partial fields.
- Some mailbox aliases overlap by value but use different prefixes (`GCK`, `SMC`, `SMU`), so code clarity depends on choosing the prefix that matches the hardware block being addressed.
- Hardware-facing register constants are not type-safe; compile success cannot prove that a selected register is available on a particular SKU or firmware revision.

## Test/Build Signals

Useful validation signals are:

- Successful compilation of AMDGPU SMU 7.0.0 paths that include this register header.
- Static comparison against the generated register database or vendor register documentation, especially for the large contiguous ranges.
- Runtime tests that exercise SMC mailbox command/response flow, indirect register reads/writes, DPM table access, firmware status reads, thermal/power telemetry, and clock/power-management transitions on SMU 7.0.0 hardware.
- Driver logs or debugfs/register-dump paths that confirm expected values are read from the named status and telemetry registers.

Because the file is macro-only, syntax-level build success is necessary but insufficient. The meaningful signal is correct behavior in the hardware paths that consume these constants.
