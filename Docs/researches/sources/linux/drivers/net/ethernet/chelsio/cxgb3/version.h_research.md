# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb3/version.h

## Purpose

`version.h` centralizes the cxgb3 driver identity string and the firmware major/minor/micro version constants expected by the driver. It is a lightweight shared header for module naming and firmware compatibility checks.

## Important APIs and data structures

The file exports preprocessor constants only:

- `DRV_DESC` is `"Chelsio T3 Network Driver"`.
- `DRV_NAME` is `"cxgb3"`.
- `FW_VERSION_MAJOR` is `7`.
- `FW_VERSION_MINOR` is `12`.
- `FW_VERSION_MICRO` is `0`.

There are no functions, structs, or enums.

## Control flow

There is no executable control flow. The constants influence control flow in users that compare discovered firmware versions against the compiled driver expectation. In the listed sources, `t3_hw.c` performs firmware version validation against `FW_VERSION_MAJOR` and `FW_VERSION_MINOR`.

## Dependencies

The header has no include dependencies and is protected by `__CHELSIO_VERSION_H`. It is coupled semantically to firmware image layout and version extraction macros used by hardware-management code.

## Integration points

- Driver/module code can use `DRV_NAME` and `DRV_DESC` for registration and logging.
- Firmware-management code uses the firmware constants as the compiled compatibility target.
- `t3_hw.c` reports old/new firmware mismatches relative to these constants and rejects incompatible old firmware.

## Risks

- Version constants must match the firmware/protocol expectations compiled into the driver. Incorrect values can reject valid firmware or accept firmware that lacks required behavior.
- Only major and minor are checked in the observed hardware code; micro version may be informational unless other files use it.
- Because the header is small, changes may look harmless but can affect adapter bring-up and firmware upgrade workflows.

## Test and build signals

- Build signals are limited to successful macro resolution wherever driver identity or firmware version constants are referenced.
- Runtime signals include `t3_check_fw_version()` accepting expected T3 firmware and warning or failing predictably for older/newer firmware.
- Firmware compatibility tests should verify behavior around major-version mismatches, minor-version older-than-required cases, and newer minor versions.
