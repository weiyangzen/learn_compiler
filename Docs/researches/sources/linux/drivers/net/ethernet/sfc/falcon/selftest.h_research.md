# Research: sources/linux/drivers/net/ethernet/sfc/falcon/selftest.h

## Purpose
Declares Falcon self-test result structures and the public functions used by the RX path, ethtool test path, and asynchronous interrupt-test work.

## Important APIs/data structures
- `struct ef4_loopback_self_tests` records per-TX-queue sent/completed packet counts plus RX good and bad packet counts.
- `EF4_MAX_PHY_TESTS` reserves result slots for PHY-specific extended tests.
- `struct ef4_self_tests` groups online results, offline chip/PHY results, and per-loopback-mode loopback results.
- `ef4_loopback_rx_packet()` is the RX-side callback for loopback packet validation.
- `ef4_selftest()` runs synchronous tests; `ef4_selftest_async_*()` manages delayed interrupt test work.

## Control flow
The header does not implement control flow, but it defines the shape consumed by `selftest.c`: online fields are populated first, offline fields only when requested, and loopback results are indexed by loopback mode through `LOOPBACK_TEST_MAX + 1`.

## Dependencies
- Includes `net_driver.h` for `EF4_TXQ_TYPES`, `EF4_MAX_CHANNELS`, loopback limits, `struct ef4_nic`, and related driver types.
- Uses Linux `struct work_struct` for asynchronous work declarations.

## Integration points
- RX code calls `ef4_loopback_rx_packet()` when `efx->loopback_selftest` is non-null.
- Ettool-facing code passes `struct ef4_self_tests` into `ef4_selftest()` for result collection.
- NIC bring-up/shutdown code can start or cancel asynchronous self-test work through the declared helpers.

## Risks
- Result semantics are integer conventions rather than an enum: non-counter fields use `1` success, `-1` failure, and `0` skipped. Callers must preserve this convention.
- Array sizes are tied to compile-time driver constants; mismatches with loopback or queue enum growth would affect result indexing.

## Test/build signals
- Successful build confirms the header matches struct and function definitions in `selftest.c`.
- Runtime signals are indirect: users inspect populated `struct ef4_self_tests` fields through ethtool/self-test reporting paths.
