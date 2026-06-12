# Research: sources/linux/drivers/net/ethernet/sfc/selftest.h

## Purpose
`selftest.h` defines the result structures and public functions for SFC driver diagnostics. It is the contract between diagnostic producers in `selftest.c`, diagnostic consumers such as ethtool code, and RX paths that need to hand loopback packets to the active self-test.

## Important APIs/data structures
`struct efx_loopback_self_tests` stores per-TX-queue loopback sent/completed counts plus aggregate good and bad RX counts. `struct efx_self_tests` groups online diagnostics (`phy_alive`, `nvram`, `interrupt`, per-channel event queue DMA and interrupt tests) and offline diagnostics (`memory`, `registers`, PHY extended tests, and per-loopback-mode loopback results).

`EFX_MAX_PHY_TESTS` caps the PHY extended-test result array at 20. Non-counter result fields use the documented convention: `1` success, `-1` failure, and `0` not run.

Public functions are `efx_loopback_rx_packet()`, `efx_selftest()`, `efx_selftest_async_init()`, `efx_selftest_async_start()`, and `efx_selftest_async_cancel()`.

## Control flow
The header does not implement control flow, but it encodes the lifecycle expected by callers. A NIC structure is initialized with `efx_selftest_async_init()`, async tests can be scheduled or cancelled around device open/close, ethtool or internal callers invoke `efx_selftest()`, and RX handling reports loopback packets through `efx_loopback_rx_packet()`.

## Dependencies
The header includes `net_driver.h` for `struct efx_nic`, channel/queue sizing constants such as `EFX_MAX_CHANNELS` and `EFX_MAX_TXQ_PER_CHANNEL`, and loopback definitions such as `LOOPBACK_TEST_MAX`.

## Integration points
`selftest.c` fills these structures. Ettool common code formats them into `ETH_SS_TEST` strings and data. RX paths call `efx_loopback_rx_packet()` during active loopback tests.

## Risks
The structure layout is part of an internal cross-file API: adding test fields requires keeping ethtool string counts and fill order consistent. `EFX_MAX_PHY_TESTS` must remain large enough for MCDI PHY test names returned by firmware helpers. Result semantics mix booleans and counters, so consumers must not treat every field as a pass/fail value.

## Test/build signals
Compilation verifies that all referenced constants and structures are available from `net_driver.h`. Runtime validation is visible through ethtool self-test output matching the number and order of test fields filled from `struct efx_self_tests`.
