# Research: sources/linux/drivers/net/ethernet/intel/e1000/e1000_param.c

## Purpose
`e1000_param.c` implements module-parameter declaration and validation for the legacy e1000 driver. It accepts per-adapter arrays of integer parameters, checks them against option-specific rules, fills adapter and hardware fields with either user-supplied values or defaults, and derives link policy for copper, fiber, and internal SerDes devices.

This file does not directly program hardware. Its output is configuration state that later probe, reset, link setup, interrupt moderation, checksum, and ring setup paths consume.

## Important APIs/data structures
The public entry point is `e1000_check_options(struct e1000_adapter *adapter)`. Probe calls it after software initialization and before the final reset/register path.

The module parameter macro `E1000_PARAM(X, desc)` declares an integer array, a count variable, a `module_param_array_named()` binding, and a `MODULE_PARM_DESC()`. Parameters defined here are `TxDescriptors`, `RxDescriptors`, `Speed`, `Duplex`, `AutoNeg`, `FlowControl`, `XsumRX`, `TxIntDelay`, `TxAbsIntDelay`, `RxIntDelay`, `RxAbsIntDelay`, `InterruptThrottleRate`, and `SmartPowerDownEnable`.

`struct e1000_option` describes validation policy. Its `type` can be `enable_option`, `range_option`, or `list_option`; it also carries a display name, error/default message, default value, and either a numeric range or an explicit list of accepted values.

`e1000_validate_option()` is the shared validator. It accepts unset values by replacing them with the option default, validates enabled/disabled, range, or list values, logs accepted list labels where present, logs invalid values, and returns `-1` after resetting invalid values to defaults.

The file writes configuration into `adapter->tx_ring[i].count`, `adapter->rx_ring[i].count`, `adapter->rx_csum`, `adapter->hw.fc`, `adapter->hw.original_fc`, interrupt delay fields, `adapter->itr`, `adapter->itr_setting`, `adapter->smart_power_down`, `adapter->hw.autoneg`, `adapter->fc_autoneg`, `adapter->hw.autoneg_advertised`, and `adapter->hw.forced_speed_duplex`.

## Control flow
`e1000_check_options()` first guards against board numbers outside the supported parameter-array range and then validates common options. Tx and Rx descriptor counts are range-checked with maximums that depend on `adapter->hw.mac_type`, aligned to required descriptor multiples, and copied across all configured queues. Checksum offload is validated as enabled/disabled. Flow control is selected from the list of none, Rx-only, Tx-only, full, or EEPROM/default.

Interrupt delay values are checked as 0 to 65535 in hardware time units. `InterruptThrottleRate` has special control values: `0` disables throttling, `1` enables dynamic mode and seeds `adapter->itr` to 20000, `3` enables dynamic conservative mode and also seeds 20000, `4` enables simplified 2000-to-8000 mode, and other values are range-checked between 100 and 100000 with low control bits cleared in `itr_setting`.

After common validation, the function branches by media type. Fiber and internal SerDes adapters ignore speed and duplex options, and only accept AutoNeg value `0x20` as meaningful. Copper adapters call `e1000_check_copper_options()`.

Copper flow validates `Speed` against 0, 10, 100, and 1000; validates `Duplex` against 0, half, and full; then either ignores AutoNeg when speed or duplex were explicitly provided, or validates the AutoNeg advertisement mask against all supported 10/100/1000 full/half combinations in the list. The final `switch (speed + dplx)` derives either autonegotiation advertisements or forced speed/duplex settings. It rejects 1000 half-duplex by falling into 1000 full autoneg-only behavior and validates MDI/MDI-X compatibility through `e1000_validate_mdi_setting()`.

## Dependencies
The file includes only `e1000.h`, relying on it for adapter/ring/hardware structures, descriptor limits, descriptor multiples, speed/duplex constants, advertisement masks, flow-control constants, media and MAC type enums, logging helpers, module macros, `ARRAY_SIZE()`, `ALIGN()`, and `e1000_validate_mdi_setting()`.

It depends on the kernel module-parameter API through `module_param_array_named()` and `MODULE_PARM_DESC()`. It also assumes a maximum of 32 configured NICs through `E1000_MAX_NIC`; board numbers beyond that get defaults.

The behavior depends on initialization order: `adapter->bd_number`, queue counts, ring arrays, `adapter->hw.mac_type`, and `adapter->hw.media_type` must already be valid before `e1000_check_options()` runs.

## Integration points
`e1000_check_options()` integrates with PCI probe in `e1000_main.c`, which calls it after work items and software state are initialized and before wake/reset/register completion. Ring counts set here drive later descriptor memory allocation in `e1000_setup_all_tx_resources()` and `e1000_setup_all_rx_resources()`.

Interrupt fields set here are consumed by Tx/Rx configuration and NAPI completion paths that program `TIDV`, `TADV`, `RDTR`, `RADV`, and `ITR`, and by dynamic interrupt moderation logic in `e1000_main.c`.

Link fields set here are consumed by hardware link setup and MII ioctl reset paths. `hw->autoneg`, `hw->autoneg_advertised`, `hw->forced_speed_duplex`, and `fc_autoneg` determine whether link setup advertises capabilities or forces speed and duplex.

Checksum and Smart Power Down settings integrate with receive configuration and PHY power management. Flow-control settings integrate with reset and hardware init, where `hw->original_fc` is restored and watermarks are programmed.

## Risks
Parameter validation uses per-board arrays and `adapter->bd_number`. Off-by-one errors in board numbering or parameter counts can silently select defaults or the wrong adapter's setting. Values for board numbers at or beyond `E1000_MAX_NIC` are ignored with a warning.

Descriptor counts are aligned after validation. A user-visible value near bounds can become a different effective ring size after `ALIGN()`, so downstream code must use the aligned ring count rather than the raw parameter.

The `speed + dplx` switch relies on speed constants and duplex constants not colliding in unintended ways. The file comments acknowledge this pattern indirectly in other code; if constants change, forced/autoneg link policy can break.

AutoNeg is ignored when speed or duplex is specified. That is deliberate, but it can surprise callers expecting an explicit advertisement mask to combine with forced constraints.

Invalid values are reset to defaults and logged, not treated as probe failures. This keeps devices usable but can hide misconfiguration in automated deployments unless logs are checked.

## Test/build signals
Build signals include successful compilation of all module-parameter declarations and no struct-field drift in `struct e1000_adapter`, `struct e1000_hw`, `struct e1000_tx_ring`, or `struct e1000_rx_ring`.

Runtime validation should test default probe with no parameters, valid and invalid descriptor counts for old and newer MAC types, checksum enable/disable, all flow-control list values, fixed and dynamic interrupt throttle settings including 0/1/3/4, SmartPowerDownEnable, fiber/SerDes rejection of speed and duplex, copper autoneg advertisement masks, copper forced 10/100 half/full, 1000 full autoneg-only behavior, and incompatible MDI/MDI-X combinations.

Observable signals are kernel log messages from `e_dev_info()` and `e_dev_warn()`, final ring counts used during descriptor allocation, programmed interrupt timer behavior, link speed/duplex results after reset, and whether Rx checksum offload and PHY power-down behavior match the selected options.
