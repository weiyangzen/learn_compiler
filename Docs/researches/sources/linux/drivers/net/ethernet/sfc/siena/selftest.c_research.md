# Research: sources/linux/drivers/net/ethernet/sfc/siena/selftest.c

## Purpose
`selftest.c` implements Siena driver ethtool self-tests: online PHY/NVRAM/interrupt/event-queue checks, offline chip/PHY/loopback tests, and delayed asynchronous interrupt verification. It also provides the loopback RX validation callback used by the receive path while `efx->loopback_selftest` is active.

## Important APIs/data structures
- `efx_siena_selftest()` is the main entry point. It fills `struct efx_self_tests`, honors `ETH_TEST_FL_OFFLINE`, detaches/reattaches the netdev for disruptive tests, and restores `phy_mode` and `loopback_mode`.
- `efx_siena_loopback_rx_packet()` validates received loopback frames against an `efx_loopback_payload` stored in `struct efx_loopback_state`.
- `efx_siena_selftest_async_init/start/cancel()` manage `efx->selftest_work` and event test generation.
- `struct efx_loopback_state` tracks flush mode, allocated SKBs, checksum-offload expectations, RX good/bad atomics, and the expected packet payload.
- `IRQ_TIMEOUT` and `LOOPBACK_TIMEOUT_MS` define the tolerance for slow interrupt delivery and loopback packet return.

## Control flow
Online self-test starts by cancelling async work, then runs PHY alive, NVRAM, direct interrupt, and per-channel event queue tests. If no online test failed and offline mode was not requested, it runs PHY tests and returns.

Offline self-test detaches the device, optionally invokes the NIC-type chip test, powers the PHY out of low-power mode, clears loopback, runs PHY tests, and iterates supported loopback modes. Loopback setup allocates one shared `efx_loopback_state`, reconfigures the port for each mode, waits for stable link, then transmits bursts on each TX queue of the selected test channel. The TX side holds extra SKB references so `efx_end_loopback()` can infer TX completions from reference counts, while RX path calls `efx_siena_loopback_rx_packet()` to validate payloads and increment atomics.

Asynchronous testing starts event tests on all channels and schedules delayed work. The delayed worker checks whether each channel reported an interrupt CPU and logs failures.

## Dependencies
This file depends on Siena common device control, channel, event, PHY, and TX helpers: `efx_siena_irq_test_start()`, `efx_siena_event_test_start()`, `efx_siena_stop_eventq()`, `efx_siena_start_eventq()`, `efx_siena_event_present()`, `efx_siena_mcdi_phy_*()`, `__efx_siena_reconfigure_port()`, `efx_device_detach_sync()`, `efx_enqueue_skb()`, and NIC-type callbacks such as `test_chip`, `test_nvram`, `monitor`, and `check_mac_fault`.

## Integration points
The ethtool self-test path consumes `struct efx_self_tests` from `selftest.h`. The RX path must call `efx_siena_loopback_rx_packet()` only while loopback self-test state may be installed. The main self-test interacts with the device reset path by scheduling `RESET_TYPE_DISABLE` if chip recovery fails, and with netdev queueing by detaching the device during offline tests.

## Risks
Loopback testing assumes no concurrent loopback self-test; it uses `BUG_ON(efx->loopback_selftest)` and a shared pointer visible to RX. Memory ordering is handled with barriers, but regressions here can cause stale payload observations. Interrupt and event tests are sensitive to scheduler and IRQ latency, so timeouts can be environmental. The loopback completion heuristic relies on SKB reference counts. The source snapshot also contains duplicated text in one logging block, which is a build/syntax risk if present in the compiled tree.

## Test/build signals
Successful online tests set scalar result fields to `1`; unsupported direct interrupt/NVRAM permissions may result in `0` or ignored `-EPERM`. Event queue failures return `-ETIMEDOUT` and set per-channel DMA/interrupt entries to `-1`. Offline failures return the first recorded error, except some PHY `-EPERM` cases are treated as non-fatal. A useful build signal is that this file references `efx_enqueue_skb()` from the Siena TX path and many NIC-type operations, so prototype drift in those areas breaks compilation.
