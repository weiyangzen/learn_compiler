# Research: sources/linux/include/linux/power/sbs-battery.h

## Purpose
Defines minimal platform data for SBS-compliant smart battery gas-gauge drivers.

## Important APIs/data structures
`struct sbs_platform_data` has two retry counters: `i2c_retry_count` for I2C I/O failures and `poll_retry_count` for retrying status polling after an external change notification.

## Control flow
Platform or board code passes retry policy to the SBS battery driver during probe. The driver uses those counts around failed bus transactions and delayed status availability.

## Dependencies
Includes `linux/power_supply.h` and `linux/types.h`; the actual smart-battery register access is outside this header.

## Integration points
Used by SBS battery platform/board data and the SBS gas-gauge driver’s retry behavior.

## Risks
Overlarge retry counts can delay probe or change handling; underlarge counts can make transient I2C/status failures look permanent. The header has no units beyond counts, so policy must be documented by the driver.

## Test/build signals
Build the SBS battery driver. Runtime signals include successful probe despite transient I2C failures and bounded retry behavior after external change notifications.
