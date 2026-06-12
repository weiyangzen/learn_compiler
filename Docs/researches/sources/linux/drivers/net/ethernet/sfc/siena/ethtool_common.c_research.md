# Research: sources/linux/drivers/net/ethernet/sfc/siena/ethtool_common.c

## Purpose
`ethtool_common.c` implements shared Siena ethtool support for driver info, message level, pause parameters, self-test formatting and execution, statistics, link settings, FEC parameters, RX classification filters, RSS hash configuration, reset, and module EEPROM access.

## Important APIs/data structures
Public functions match declarations in `ethtool_common.h`, including `efx_siena_ethtool_get_drvinfo()`, `efx_siena_ethtool_self_test()`, pauseparam getters/setters, string/stat getters, link/FEC operations, RX NFC getters/setters, RSS getters/setters, reset, and module EEPROM/info accessors.

`struct efx_sw_stat_desc` describes software stats by name, source object type, offset, and reader function. `efx_sw_stat_desc[]` covers TX queue counters, NIC atomic errors, channel RX error/XDP counters, and optional RFS stats. Self-test formatting uses `struct efx_self_tests` and loopback names from `efx_common.c`.

RX classification translates between ethtool flow specs and `struct efx_filter_spec`, supporting IPv4/IPv6 TCP/UDP, user IP flows, Ethernet flows, VLAN TCI extension, drop rules, and optional RSS context.

## Control flow
Stats string/count functions compute a consistent count from NIC stats, software stats, per-queue stats, XDP TX queue stats, and PTP stats. Stats retrieval locks `stats_lock`, asks the NIC type to update hardware stats, accumulates software descriptors, then appends per-queue and PTP values.

Self-test execution allocates result storage, opens the netdevice if needed to provide RX buffers and interrupts, calls `efx_siena_selftest()`, closes the device if it opened it, formats results into the ethtool data array, and marks failure flags on error.

Pause/link/FEC/module operations take `mac_lock` around MCDI PHY or MAC operations. RX NFC get paths enumerate or retrieve manual filters; set paths validate masks and ring cookies, build filter specs, insert filters, or remove safe IDs. RSS get pulls hardware config, reports Toeplitz hash settings, and set pushes an indirection table/key if the hash function is supported.

## Dependencies
The file depends on `net_driver.h`, `mcdi.h`, `nic.h`, `selftest.h`, `rx_common.h`, `ethtool_common.h`, and `mcdi_port_common.h`. It also depends on filter wrappers declared in `efx.h` through included headers and on Linux ethtool, netdevice, Ethernet, IPv4/IPv6, and synchronization APIs.

## Integration points
`ethtool.c` references these helpers from the Siena ethtool ops table. `selftest.c` provides diagnostic execution. NIC-type callbacks provide hardware stats, RSS push/pull, filter table behavior, reset flag mapping, and PHY module EEPROM operations. `efx_common.c` supplies MAC reconfiguration and flow-control helpers.

## Risks
Self-test string count and data fill must stay exactly consistent; this file deliberately uses one filler to avoid drift. RX filter translation only accepts full masks for supported fields and rejects partial masks, so user-facing errors are expected for unsupported ethtool patterns. Stats descriptor offsets rely on compile-time type checks but still depend on structure field stability. RSS setters assume Toeplitz-only hardware. Pause configuration rejects TX-only flow control and autoneg when advertising is disabled.

## Test/build signals
Runtime signals include `ethtool -i`, `-S`, `--show-pause/--pause`, `-t`, `-n/-N`, `-x/-X`, link settings, FEC settings, reset requests, and module EEPROM reads. Build signals include successful compilation with and without `CONFIG_RFS_ACCEL` and correct string counts for `ETH_SS_STATS` and `ETH_SS_TEST`.
