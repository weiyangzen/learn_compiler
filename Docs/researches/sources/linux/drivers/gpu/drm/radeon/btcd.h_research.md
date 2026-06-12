# Research: sources/linux/drivers/gpu/drm/radeon/btcd.h

## Purpose

`btcd.h` defines BTC-family power-management, memory-controller, clock-gating, and PCIe register offsets plus bitfield helpers. It is a low-level hardware contract header consumed by BTC DPM code, especially `btc_dpm.c`, to read and write power state, ULV, memory timing, clock-gating handshake, current profile, and PCIe Gen2 control registers.

The file contains no functions or state. Its purpose is to name register addresses and provide masks, shifts, and field-construction macros so MMIO code can manipulate hardware fields consistently.

## Important APIs/Data Structures

- Power management registers include `GENERAL_PWRMGT` with fields such as `GLOBAL_PWRMGT_EN`, `STATIC_PM_EN`, `VOLT_PWRMGT_EN`, `ENABLE_GEN2PCIE`, `BACKBIAS_PAD_EN`, `DYN_SPREAD_SPECTRUM_EN`, and `AC_DC_SW`.
- `TARGET_AND_CURRENT_PROFILE_INDEX` plus `CURRENT_PROFILE_INDEX_MASK` and `CURRENT_PROFILE_INDEX_SHIFT` let DPM status code extract the active low/medium/high profile index.
- `CG_BIF_REQ_AND_RSP` and `MC_SEQ_CG` define client/clock-gating request and response bitfields for BIF and memory sequence clock-gating handshakes.
- `SCLK_PSKIP_CNTL`, `CG_ULV_CONTROL`, and `CG_ULV_PARAMETER` support SCLK power skipping and ultra-low-voltage control.
- Memory-controller timing registers include `MC_ARB_DRAM_TIMING`, `MC_ARB_DRAM_TIMING2`, `MC_ARB_RFSH_RATE`, `MC_ARB_BURST_TIME`, `MC_SEQ_RAS_TIMING`, `MC_SEQ_CAS_TIMING`, `MC_SEQ_MISC_TIMING`, read/write control registers, and low-power `_LP` alternatives.
- Memory power-management command registers include `MC_PMG_CMD_EMRS`, `MC_PMG_CMD_MRS`, `MC_PMG_CMD_MRS1`, and their low-power sequence forms.
- `MC_SEQ_STATUS_M` and `PMG_PWRSTATE` expose memory power-management status.
- `LB_SYNC_RESET_SEL` and its mask/shift support SMC stop sequencing in `btc_dpm.c`.
- PCIe control is represented by `PCIE_LC_SPEED_CNTL` and fields including `LC_GEN2_EN_STRAP`, `LC_TARGET_LINK_SPEED_OVERRIDE_EN`, `LC_FORCE_EN_HW_SPEED_CHANGE`, `LC_CURRENT_DATA_RATE`, `LC_HW_VOLTAGE_IF_CONTROL()`, `LC_CLR_FAILED_SPD_CHANGE_CNT`, `LC_OTHER_SIDE_EVER_SENT_GEN2`, and `LC_OTHER_SIDE_SUPPORTS_GEN2`.

## Control Flow

- BTC DPM code reads and writes these macros through register accessors. The header itself does not enforce sequencing, but it enables these major flows:
- DPM enable/disable toggles power-management features through `GENERAL_PWRMGT` and PCIe Gen2 fields in `PCIE_LC_SPEED_CNTL`.
- Power-state reporting reads `TARGET_AND_CURRENT_PROFILE_INDEX` and extracts `CURRENT_PROFILE_INDEX` to select low, medium, or high power levels.
- ULV setup writes `CG_ULV_CONTROL` and `CG_ULV_PARAMETER`, then uses memory timing and burst/refresh fields to prepare low-power DRAM timing.
- Dynamic memory timing code maps standard MC sequence registers to corresponding `_LP` registers, writes MRS/EMRS command variants, and marks entries valid when data differs between timing table rows.
- SMC stop logic polls `LB_SYNC_RESET_SEL` before stopping the SMC.

## Dependencies

- This header depends only on preprocessor constants and bit operations; it does not include other files.
- Runtime use depends on register access helpers from the Radeon driver, such as `RREG32`, `WREG32`, `WREG32_P`, `RREG32_PCIE_PORT`, and `WREG32_PCIE_PORT`, which are not defined here.
- `btc_dpm.c` is the primary consumer in the listed files and uses these definitions for PCIe Gen2 control, clock-gating request programming, ARB timing capture/restore, ULV timing, current profile reporting, and MC register table generation.

## Integration Points

- The register names are integration points between BTC DPM policy and ASIC hardware. Any code that programs BTC power management must use the same offsets and masks to avoid conflicting field interpretation.
- The memory-controller register definitions integrate AtomBIOS timing data with SMC memory-controller tables by providing both normal and low-power address encodings.
- PCIe macros integrate BTC DPM with link-speed management by allowing the driver to advertise, enable, disable, and clear failed Gen2 speed-change state.
- The current-profile macros integrate hardware status with debugfs and clock-query functions in `btc_dpm.c`.

## Risks

- All offsets and bit masks are raw hardware definitions. A single incorrect value can affect unrelated registers or fields, and the header provides no runtime validation.
- Field macros generally shift the caller-provided value without masking it first. Callers must provide values within the field width before OR-ing into a register.
- The `LC_SPEED_CHANGE_ATTEMPTS_ALLOWED_SHIFT` macro is defined as `3` while the mask is `(0x3 << 8)`, which is suspicious if the shift is expected to match the mask position. This should be treated carefully before use.
- Many definitions are tightly coupled to BTC-era hardware behavior and should not be assumed valid for unrelated Radeon families.

## Test/Build Signals

- Build signal: consumers should compile without duplicate macro conflicts and should resolve all register names used in BTC DPM code.
- Runtime signal: successful DPM enable, PCIe Gen2 toggling, ULV setup, memory timing updates, and current-profile reporting are indirect validation that offsets and masks match hardware expectations.
- Debug signal: reading `TARGET_AND_CURRENT_PROFILE_INDEX` should produce profile indices 0, 1, or 2 during normal operation.
- Failure signal: hangs around SMC stop, invalid performance profile reports, failed PCIe speed changes, or memory instability during clock switching can point back to incorrect use of these register definitions.
