# Research: sources/linux/drivers/nfc/s3fwrn5/phy_common.c

## Purpose

This file provides shared GPIO-based power, wake, and mode helpers for S3FWRN5 I2C and UART transports.

## Important APIs/Data Structures

- `s3fwrn5_phy_set_wake` drives the firmware wake GPIO and waits after assertion.
- `s3fwrn5_phy_power_ctrl` performs common mode transition sequencing for cold, NCI, and firmware modes.
- `s3fwrn5_phy_set_mode` wraps power control with the PHY mutex.
- `s3fwrn5_phy_get_mode` returns the current mode under the PHY mutex.
- All helpers operate on `struct phy_common` from `phy_common.h`.

## Control Flow

Wake changes lock the PHY mutex, drive `gpio_fw_wake`, wait when waking, and unlock. Power control exits early if the requested mode is already active, records the new mode, asserts enable, clears wake, asserts wake for firmware mode, and for non-cold modes delays, deasserts enable, and delays again. The set-mode wrapper serializes this sequence; the get-mode wrapper serializes reads of the cached mode.

## Dependencies

The file depends on GPIO descriptor APIs, mutexes, delay helpers, module export support, and S3FWRN5 mode definitions.

## Integration Points

I2C and UART PHY ops reference these helpers directly or wrap them. The shared core calls them through `struct s3fwrn5_phy_ops` when opening, closing, entering firmware update mode, and returning to cold mode.

## Risks

GPIO sequencing is hardware-sensitive; swapping enable/wake timing can prevent booting into NCI or firmware mode. `s3fwrn5_phy_power_ctrl` itself does not lock, so callers must either use `s3fwrn5_phy_set_mode` or hold the same mutex. Returning `false` for no-op transitions is used by the I2C transport to decide whether to skip an IRQ.

## Test/Build Signals

Build signals include exported symbols resolving for transport modules. Runtime signals include stable transitions among cold, NCI, and firmware modes, correct wake timing before NCI commands, and no unexpected IRQ reads after mode changes.
