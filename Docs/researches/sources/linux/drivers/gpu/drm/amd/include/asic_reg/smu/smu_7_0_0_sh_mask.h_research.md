# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_0_0_sh_mask.h

## Purpose

This header is the SMU 7.0.0 shift/mask register description for AMDGPU. It contains preprocessor constants that describe bit positions and bit masks for SMU, SMC, clock, PLL, power-management, thermal, fuse, DPM, and monitoring registers. The file has no executable logic; it is a compile-time data contract used by driver code that reads, writes, packs, or unpacks 32-bit hardware register values.

The file is protected by `SMU_7_0_0_SH_MASK_H` and includes only literal `#define` constants. It declares 3,815 macros across roughly 688 register-name groups. Each field is represented as a pair:

- `<REGISTER>__<FIELD>_MASK`
- `<REGISTER>__<FIELD>__SHIFT`

## Important APIs/Data Structures

There are no functions, structs, enums, or exported C symbols. The important API is the macro naming convention and the guarantee that consumers can combine each field's mask with its shift to extract or insert a value.

Major register families represented in the header include:

- `GCK_SMC_IND_INDEX`, `GCK_SMC_IND_DATA`, `SMC_IND_INDEX`, `SMC_IND_DATA`, and numbered `SMC_IND_INDEX_n`/`SMC_IND_DATA_n` windows for indirect SMC register access.
- `SMC_MESSAGE_n`, `SMC_RESP_n`, and `SMC_MSG_ARG_n` for host/SMC message, response, and argument register fields.
- `CG_DCLK_CNTL`, `CG_VCLK_CNTL`, `CG_ECLK_CNTL`, `CG_ACLK_CNTL`, `GCK_DFS_BYPASS_CNTL`, and `GCK_ADFS_CLK_BYPASS_CNTL1` for clock divider, dynamic clock control, and bypass fields.
- `CG_SPLL_FUNC_CNTL*`, `SPLL_CNTL_MODE`, `CG_SPLL_SPREAD_SPECTRUM*`, `PLL_TEST_CNTL`, and `GCK_PLL_TEST_CNTL*` for system PLL configuration, spread spectrum, bypass, lock/test, and update fields.
- `SMU_STATUS`, `SMU_FIRMWARE`, `SMU_INPUT_DATA`, and `SMU_MAIN_PLL_OP_FREQ` for SMU boot/status, firmware transfer, and operational frequency state.
- `CC_RCU_FUSES`, `CC_SMU_MISC_FUSES`, `CC_SCLK_VID_FUSES`, `PM_FUSES_1` through `PM_FUSES_65`, and related fuse/test groups for silicon capability, repair, voltage ID, thermal, and power-limit data.
- `DPM_TABLE_*`, `SMU_LCLK_DPM_STATE_*`, `SMU_LCLK_DPM_CNTL`, `SMU_LCLK_DPM_CURRENT_AND_TARGET_STATE`, and `GIO_PID_CONTROLLER_CNTL_*` for dynamic power-management table fields and LCLK state control.
- `FEATURE_STATUS`, `PM_CONFIG`, `PM_INTERVAL_CNTL_*`, `PKG_PWR_CNTL`, `PKG_PWR_STATUS`, `BAPM_*`, `TDC_*`, `PDM_*`, `AVS*`, and `SPMI*` for power-management feature state, polling intervals, package power, current limits, adaptive voltage scaling, and SPMI status.
- `CG_THERMAL_INT_*`, `TEMPERATURE_READ_ADDR`, `CURRENT_*_TEMP`, `HTC_CONFIG`, `SMU_HTC_STATUS`, and `AVS_*_TEMPERATURE_SENSOR` for thermal readings, interrupt thresholds, and thermal-control setup.
- `SCLK_PWRMGT_CNTL`, `SCLK_DEEP_SLEEP_CNTL*`, `LCLK_DEEP_SLEEP_CNTL*`, `CG_DISPLAY_GAP_CNTL*`, and `CG_ACPI_CNTL` for clock power management, deep-sleep entry/exit gating, display gaps, and ACPI low-power behavior.
- `SMU_PM_STATUS_0` through `SMU_PM_STATUS_127`, `EXT_API_IN_DATA_*`, `EXT_API_OUT_DATA_*`, and `SMU_MONITOR_PORT80_*` for broad status readback and firmware/diagnostic data movement.
- `LCAC_*` groups for local current/activity counter threshold, block/signal selection, and override registers.

## Control Flow

This header has no runtime control flow. Its effective flow is at compile time:

1. A C source or another generated register header includes this file.
2. The preprocessor exposes constants for each supported SMU 7.0.0 register field.
3. Driver code reads a 32-bit register value or prepares one for write.
4. The code masks and shifts the value with the corresponding `*_MASK` and `*__SHIFT` constants.
5. The resulting packed or unpacked value is passed to the lower-level MMIO, indirect register, or SMC-message access path.

The constants are especially important for register-modify-write sequences. A consumer typically clears a field with `~FIELD_MASK`, shifts the new field value by `FIELD__SHIFT`, masks it with `FIELD_MASK`, and writes the merged register word.

## Dependencies

The header has no include dependencies and requires no type definitions. It depends only on the C preprocessor and on consistency with the matching SMU 7.0.0 register-address header and the hardware/firmware register specification that generated these constants.

The practical dependency is semantic rather than textual: these masks are meaningful only when paired with the correct ASIC generation, register offsets, access method, and firmware ABI. For example, a `SMC_MESSAGE_n__SMC_MSG_MASK` constant describes the bit layout of a message register but not the register's address or the legal message IDs.

## Integration Points

This file integrates with AMDGPU register access code as a bitfield companion to SMU 7.0.0 address definitions. It is intended for use by code that controls or observes:

- SMU and SMC mailbox communication through message, response, and argument registers.
- Indirect SMC/SMU register windows, including auto-increment behavior.
- Clock and PLL setup for SCLK, DCLK, VCLK, ECLK, ACLK, LCLK, display clocks, and bypass/test paths.
- Dynamic power-management tables for graphics, UVD, VCE, ACP, SAMU, GIO, and LCLK states.
- Firmware loading/status, soft-register tables, and status windows.
- Thermal, voltage, current, package-power, BAPM, TDC, PDM, AVS, and HTC policy registers.
- Feature enable/status reporting through `FEATURE_STATUS` and `PM_CONFIG`.
- Deep-sleep and idle/busy masks used to decide whether SCLK or LCLK can enter lower-power states.

Because the header defines only field masks and shifts, consumers must get register addresses, register accessors, locking rules, and sequencing from other code. The closest integration contract is the shared `<REGISTER>__<FIELD>` naming scheme, which lets higher-level driver code reference hardware fields without embedding magic bit constants.

## Risks

- The constants are hardware-generation-specific. Reusing them for another SMU version can silently corrupt register programming even when the code compiles.
- There is no type safety. Every value is a preprocessor literal, so the compiler cannot ensure that a mask belongs to the register being modified.
- Many fields cover full 32-bit words with `0xffffffff` masks and shift `0`; consumers must know whether the value is raw data, signed data, an address, a frequency, or firmware-defined payload.
- The file contains many repeated and numbered patterns, such as `DPM_TABLE_*`, `SMU_PM_STATUS_*`, and `CG_FREQ_TRAN_VOTING_*`. Mechanical edits can introduce off-by-one register/field mismatches that are hard to detect in review.
- Field names such as `*_MASK_MASK` appear where the hardware field itself includes `MASK` in its name. These are valid generated symbols but are easy to confuse with the suffix convention.
- Reserved fields are explicitly named in several registers. Writing nonzero values to reserved bits can cause undefined hardware behavior unless consumers preserve existing values or follow the hardware spec.
- The header does not encode register access side effects. Some fields may be write-one-to-clear, update toggles, firmware-owned status, or latch controls; incorrect read/modify/write sequences can break firmware or power-management state.

## Test/Build Signals

- A basic build signal is successful preprocessing and compilation of AMDGPU code that includes this header. The include guard and standalone macro-only content make it safe to include without additional prerequisites.
- Compile failures would usually indicate a missing include path, a misspelled macro name in consumer code, or a mismatch with the corresponding register-address header.
- Runtime validation requires hardware or driver tests that exercise SMU register programming, SMC messaging, DPM state changes, thermal interrupt configuration, firmware loading, and power-management telemetry.
- Since this file contains constants only, unit tests are unlikely to target it directly. The strongest checks are generated-header consistency checks, comparison against the source register specification, and integration tests that confirm expected register readback after writes using these masks and shifts.
