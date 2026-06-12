# Research: sources/linux/drivers/net/ethernet/sfc/siena/selftest.h

## Purpose
`selftest.h` declares the Siena self-test result structures and public self-test functions used by ethtool, device bring-up, and receive-loopback integration.

## Important APIs/data structures
- `struct efx_loopback_self_tests` holds per-TX-queue sent/completed counters plus aggregate good/bad RX counts for one loopback mode.
- `EFX_MAX_PHY_TESTS` fixes the size of `phy_ext[]`.
- `struct efx_self_tests` aggregates online results (`phy_alive`, `nvram`, `interrupt`, `eventq_dma`, `eventq_int`) and offline results (`memory`, `registers`, `phy_ext`, `loopback`).
- Declared APIs: `efx_siena_loopback_rx_packet()`, `efx_siena_selftest()`, and async self-test init/start/cancel helpers.

## Control flow
This header has no executable control flow. It defines the contract used by `selftest.c`: result fields are populated in stages as online and offline tests run, and RX loopback validation is exposed for receive processing.

## Dependencies
It includes `net_driver.h` for `struct efx_nic`, queue/channel sizing constants, and loopback mode limits such as `LOOPBACK_TEST_MAX`.

## Integration points
The structure layout is consumed by ethtool reporting code and by chip-specific tests that set `memory` and `registers`. The loopback array indexes by `enum efx_loopback_mode`, so it must stay consistent with driver loopback definitions.

## Risks
Changing array sizes or result semantics can break ethtool output formatting and any code that treats `1`, `0`, and `-1` as pass, not-run, and fail. `EFX_MAX_PHY_TESTS` must remain large enough for firmware PHY test output.

## Test/build signals
Build failures here usually indicate missing `net_driver.h` types or constants. Runtime signals are the ethtool self-test result vectors produced through `efx_siena_selftest()`.
