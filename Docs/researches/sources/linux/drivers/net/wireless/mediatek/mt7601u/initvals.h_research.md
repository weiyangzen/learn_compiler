# Research: sources/linux/drivers/net/wireless/mediatek/mt7601u/initvals.h

## Purpose
This header stores static BBP and MAC register-value tables used to initialize MT7601U hardware.

## Important APIs/Data Structures
It defines `bbp_common_vals`, `bbp_chip_vals`, `mac_common_vals`, and `mac_chip_vals` as arrays of `struct mt76_reg_pair`. Entries cover BBP AGC/sync/RX/CCK controls, MAC basic rates, filters, retry/response/protection settings, PBF/FCE setup, and TX power-related defaults.

## Control Flow
There is no control flow. `init.c` passes these arrays to register-pair write helpers during hardware initialization.

## Dependencies
The header depends on `struct mt76_reg_pair` and MT7601U register macros available to the including translation unit.

## Integration Points
`mt7601u_init_bbp` and `mt7601u_write_mac_initvals` consume these tables as part of the probe initialization sequence.

## Risks
Register table values are hardware-tuning constants. Incorrect values can degrade RF sensitivity, break MAC timing, change filtering/protection behavior, or prevent packet flow.

## Test/Build Signals
Runtime validation is successful hardware initialization, stable RX/TX, expected basic rates/protection, and no BBP/MAC readiness failures.
