# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/fw/api/system.h

## Purpose

`system.h` defines small system-level firmware commands for SoC configuration and feature disabling. These commands communicate platform properties such as discrete-device mode, low-latency needs, LTR apply delay, and feature-disable masks to firmware.

## Important APIs and Data Structures

- `SOC_CONFIG_CMD_FLAGS_DISCRETE` marks discrete SoC/device configuration.
- `SOC_CONFIG_CMD_FLAGS_LOW_LATENCY` asks firmware to use low-latency behavior.
- `SOC_FLAGS_LTR_APPLY_DELAY_*` constants encode latency-tolerance-reporting apply delays.
- `iwl_soc_configuration_cmd` contains `flags` and `latency`, the latter described as the time needed by the SoC to ensure stable power and crystal behavior.
- `iwl_system_features_control_cmd` carries a bitmap of firmware features to disable.

## Control Flow

The driver sends SoC configuration early in firmware initialization after it knows platform properties. Feature control can be sent to disable selected firmware features before dependent behavior is enabled. This header defines command payloads only; response semantics are defined by the broader command transport.

## Dependencies

The file depends on `BIT()` and kernel endian types. The meaning of feature bits is external to this header, so callers must coordinate with firmware capability and command group definitions elsewhere.

## Integration Points

System configuration integrates with firmware bring-up, platform power management, latency policy, LTR programming, and feature gating. It is a low-level dependency for later MAC, PHY, scan, RX, and TX behavior because it can affect firmware operating mode globally.

## Risks

Incorrect platform flags can put firmware into a mode that does not match hardware integration, causing power or latency regressions. Feature-disable masks are especially risky because this file does not define the feature namespace; callers must ensure masks match the running firmware.

## Test and Build Signals

Build signals are simple: consumers should compile with the expected flag names and structure layouts. Runtime signals include successful firmware init, no SoC configuration command rejection, correct low-latency/LTR behavior, and expected feature availability after applying the disable mask.
