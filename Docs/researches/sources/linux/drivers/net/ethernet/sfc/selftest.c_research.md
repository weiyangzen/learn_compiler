# Research: sources/linux/drivers/net/ethernet/sfc/selftest.c

## Purpose
`selftest.c` implements online and offline diagnostics for the non-Siena-path SFC driver. It verifies PHY liveness, optional NVRAM, interrupt delivery, event queue DMA/interrupt behavior, PHY extended tests, and loopback packet transmission/reception. The file also provides delayed asynchronous interrupt/event sanity checks used after device open.

## Important APIs/data structures
The public entry points are `efx_selftest()`, `efx_loopback_rx_packet()`, `efx_selftest_async_init()`, `efx_selftest_async_start()`, and `efx_selftest_async_cancel()`. Results are written into `struct efx_self_tests` from `selftest.h`.

`struct efx_loopback_payload` is a packed Ethernet/IP/UDP test packet with a changing `iteration` and a fixed message. `struct efx_loopback_state` tracks flush state, sent SKBs, checksum-offload expectations, and atomic good/bad RX counts while one loopback test is active through `efx->loopback_selftest`.

The test code calls NIC-specific hooks through `efx->type`, including `test_nvram`, `test_chip`, `monitor`, and `check_mac_fault`, and uses shared helpers such as `efx_nic_irq_test_start()`, `efx_nic_event_test_start()`, `efx_enqueue_skb()`, `__efx_reconfigure_port()`, and MCDI PHY test helpers.

## Control flow
`efx_selftest()` cancels any pending async test, runs non-disruptive tests first, and returns early on online failure. Without `ETH_TEST_FL_OFFLINE`, it only adds PHY extended tests. With offline testing, it detaches the netdevice, optionally runs chip tests, clears low-power PHY state and loopback mode, runs PHY tests, executes supported loopback modes, restores prior PHY/loopback state, then reattaches if no reset is pending.

Interrupt testing starts a direct IRQ test and exponentially backs off until `IRQ_TIMEOUT`; unsupported direct tests are reported as skipped. Event queue testing records event read pointers for every channel, starts event tests, temporarily stops/starts event queues while checking whether DMA and interrupt signals arrived, and stores per-channel pass/fail values.

Loopback testing allocates one active state object, moves the port through each supported loopback mode up to `LOOPBACK_TEST_MAX`, waits for link stability, and transmits bursts on enabled TX queue types. `efx_loopback_rx_packet()` validates received loopback frames against Ethernet, IP, payload, length, and iteration fields and updates atomic counters.

## Dependencies
This file depends on `net_driver.h`, `efx.h`, `efx_common.h`, `efx_channels.h`, `nic.h`, `mcdi_port_common.h`, `selftest.h`, and `workarounds.h`. It also depends on Linux networking, PCI, ethtool, scheduler, delay, and SKB APIs.

## Integration points
Ettool self-tests call `efx_selftest()` and present `struct efx_self_tests` fields to users. RX packet processing calls `efx_loopback_rx_packet()` when `efx->loopback_selftest` is active. Device open can schedule `efx_selftest_async_start()` to check whether channels trigger interrupts after startup.

## Risks
The loopback path assumes only one loopback test runs at a time and uses `BUG_ON(efx->loopback_selftest)` to enforce it. Offline tests deliberately alter port state and detach the device, so failure paths must restore PHY mode and loopback mode or schedule a reset. Timing-sensitive IRQ/event tests can fail under severe latency even though `IRQ_TIMEOUT` is intentionally generous. Loopback packet validation tolerates checksum offload by normalizing fields, but payload layout changes must preserve packed alignment assumptions.

## Test/build signals
Build coverage comes from compiling the SFC driver with self-test support and all referenced NIC hooks available. Runtime signals are `ethtool -t` online/offline results, per-channel `eventq.dma` and `eventq.int` outcomes, loopback `tx_sent`, `tx_done`, `rx_good`, and `rx_bad` counters, and kernel log messages for timeouts, corrupt frames, or link-not-up conditions.
