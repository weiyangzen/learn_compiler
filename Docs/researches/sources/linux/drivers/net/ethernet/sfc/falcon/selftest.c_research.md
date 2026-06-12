# Research: sources/linux/drivers/net/ethernet/sfc/falcon/selftest.c

## Purpose
Provides Falcon driver ethtool self-tests: online PHY/NVRAM/interrupt/event-queue checks, offline chip/PHY/loopback tests, loopback packet generation and validation, and asynchronous interrupt-test work used during interface bring-up.

## Important APIs/data structures
- `struct ef4_loopback_payload` defines the synthetic Ethernet/IP/UDP packet used to exercise RSS-capable loopback paths.
- `struct ef4_loopback_state` stores active loopback test state: flush mode, packet count, transmitted SKBs, checksum-offload mode, RX good/bad counters, and current payload.
- `ef4_selftest()` is the synchronous ethtool entry point.
- `ef4_loopback_rx_packet()` is called from RX code to validate packets while `efx->loopback_selftest` is active.
- `ef4_selftest_async_start()`, `ef4_selftest_async_cancel()`, and `ef4_selftest_async_work()` manage delayed interrupt-test reporting.

## Control flow
Online testing starts by cancelling async work, then runs PHY-alive, NVRAM, direct interrupt, and event-queue interrupt/DMA tests. Interrupt tests trigger hardware test events and wait up to `IRQ_TIMEOUT`, using exponential sleep intervals and per-channel event state.

Offline testing detaches the device, optionally runs chip memory/register tests through `efx->type->test_chip`, forces the PHY out of low power and loopback, runs PHY offline tests, then runs loopback modes advertised by `efx->loopback_modes`. Loopback setup installs `efx->loopback_selftest` in flush mode, reconfigures the port to each loopback mode, waits for stable link, and sends traffic through each enabled TX queue on the selected channel.

Each loopback iteration creates a payload, sends a small-to-larger burst, waits for RX completion, counts TX completions by SKB reference state, and updates `struct ef4_loopback_self_tests`. RX validation checks Ethernet header, exact packet length, IP header, payload text, and iteration number. After tests, original PHY mode and loopback mode are restored and the netdev is reattached.

## Dependencies
- Driver internals: `net_driver.h`, `efx.h`, `nic.h`, `selftest.h`, `workarounds.h`.
- TX path API `ef4_enqueue_skb()` is used to force packets through specific TX queues.
- RX path calls `ef4_loopback_rx_packet()` while loopback state is active.
- PHY and NIC operation tables provide `test_alive`, `run_tests`, `test_nvram`, `test_chip`, `monitor`, and `check_mac_fault`.
- Linux ethtool flags distinguish online and offline testing.

## Integration points
- Ettool test results are written into `struct ef4_self_tests` fields defined in `selftest.h`.
- Loopback test manipulates `efx->loopback_mode`, `efx->phy_mode`, and `efx->mac_lock`, then calls `__ef4_reconfigure_port()`.
- Interrupt/event tests use NIC hooks such as `ef4_nic_irq_test_start()`, `ef4_nic_event_test_start()`, `ef4_nic_event_present()`, and CPU-reporting helpers.
- The network device is detached during disruptive tests to avoid normal TX and watchdog interference.

## Risks
- Loopback self-test is globally stored on `efx`; the comments note only one loopback test may execute concurrently.
- The RX loopback validator intentionally normalizes source IP and checksum when checksum offload is active, so mistakes in offload-state handling can create false failures or false passes.
- Event queue testing temporarily stops and starts event queues while inspecting state; races with NAPI/interrupt processing are expected and partly tolerated.
- Offline tests must restore PHY and loopback state even after failures; early chip-test recovery failure schedules device disable.
- Timeouts are intentionally long to avoid blaming hardware for OS scheduling latency, but this can hide marginal interrupt behavior.

## Test/build signals
- Success/failure is encoded as `1`, `-1`, or `0` in `struct ef4_self_tests`; loopback subtests count packets and completions.
- Logs report interrupt CPU, event queue DMA/interrupt status, link wait failure, packet corruption details, and loopback completion deficits.
- Offline execution is gated by `ETH_TEST_FL_OFFLINE`; PHY tests may convert `-EPERM` to non-fatal skip.
- Async self-test work logs per-channel interrupt trigger results after `IRQ_TIMEOUT`.
