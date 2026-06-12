# Research: sources/linux/drivers/net/ethernet/sfc/siena/enum.h

## Purpose
`enum.h` defines shared Siena enumerations and masks for loopback modes and reset types. These values are used by self-tests, port reconfiguration, ethtool naming, and reset scheduling.

## Important APIs/data structures
`enum efx_loopback_mode` enumerates no-loopback, internal datapath/MAC/serdes/PHY loopbacks, cross-port loopback, and wireside loopbacks. `LOOPBACK_TEST_MAX` limits self-test loopback iteration to `LOOPBACK_PMAPMD`, while `LOOPBACK_MAX` sizes name tables.

Loopback masks and predicates include `LOOPBACKS_INTERNAL`, `LOOPBACKS_WS`, `LOOPBACKS_EXTERNAL()`, `LOOPBACK_MASK()`, `LOOPBACK_INTERNAL()`, `LOOPBACK_EXTERNAL()`, `LOOPBACK_CHANGED()`, and `LOOPBACK_OUT_OF()`.

`enum reset_type` distinguishes reset methods and reset reasons, including datapath, all/world, disable, BIST, watchdog, interrupt/DMA errors, MC failure, and MCDI timeout/FLR.

## Control flow
The file does not execute code, but reset and loopback control flow depends on enum ordering. Reset methods are ordered by increasing scope up to `RESET_TYPE_MAX_METHOD`; `efx_siena_reset()` uses that ordering to clear covered pending reset bits. Loopback masks drive whether self-test and port reconfiguration treat a mode as internal or external.

## Dependencies
This header is consumed by `net_driver.h`, `efx_common.c`, `selftest.c`, ethtool code, and NIC-specific port logic. It does not include other headers beyond include guards.

## Integration points
`efx_common.c` provides string names matching these enum values. `selftest.c` loops through modes up to `LOOPBACK_TEST_MAX`. Port reconfiguration uses `LOOPBACK_INTERNAL()` to decide whether PHY transmit should be disabled. Ettool uses loopback names in test strings.

## Risks
The comment explicitly requires keeping loopback enum values aligned with related defines and name tables. Reordering reset methods can break pending-bit clearing semantics. Adding loopback modes beyond bit-width expectations can affect masks based on `1 << mode`.

## Test/build signals
Compilation catches missing enum names in switch/table users only partially; runtime signals include correct loopback names in ethtool self-tests, correct loopback mode behavior, and reset logs showing expected method names and scope handling.
