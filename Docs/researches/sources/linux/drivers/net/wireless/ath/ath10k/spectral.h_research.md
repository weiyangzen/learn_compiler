# Research: sources/linux/drivers/net/wireless/ath/ath10k/spectral.h

## Purpose
Declares ath10k spectral scan configuration, mode enum, and public spectral hooks, with no-op stubs when spectral support is not built.

## Important APIs/Data Structures
`struct ath10k_spec_scan` stores manual scan count and FFT size. `enum ath10k_spectral_mode` distinguishes disabled, background, and manual modes. Public APIs cover FFT processing, startup initialization, vif shutdown, debugfs/relay creation, and destruction.

## Control Flow
The header uses preprocessor control flow: when `CONFIG_ATH10K_SPECTRAL` is enabled, real functions are declared; otherwise inline stubs return success or false-equivalent behavior so callers do not need feature-specific conditionals.

## Dependencies
Includes `spectral_common.h` for sample limits and TLV formats. Function signatures depend on ath10k core/vif types and WMI PHY error report types provided by other ath10k headers.

## Integration Points
MAC/core setup and teardown can call spectral hooks unconditionally. PHY error paths can pass FFT reports through this API while build configuration decides whether data reaches relayfs.

## Risks
The stub behavior returns success for create/start/vif_stop and drops FFT samples, so tests must account for configuration. Struct fields are compact `u8`; user-provided counts or FFT sizes must be validated in implementation before programming firmware.

## Test/Build Signals
Both `CONFIG_ATH10K_SPECTRAL=y/m` and disabled builds should compile. Runtime signals when enabled are debugfs spectral files and relay output; when disabled, absence of those interfaces is expected.
