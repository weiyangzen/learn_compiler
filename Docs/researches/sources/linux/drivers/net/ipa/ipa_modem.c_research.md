# Research: sources/linux/drivers/net/ipa/ipa_modem.c

## Purpose
`ipa_modem.c` implements the Linux network device representing the AP-to-modem IPA data path and handles modem subsystem restart notifications. It starts/stops the rmnet-style netdev after QMI readiness and performs crash cleanup before the modem restarts.

## Important APIs/Data Structures
Public functions are `ipa_modem_start()`, `ipa_modem_stop()`, `ipa_modem_skb_rx()`, `ipa_modem_suspend()`, `ipa_modem_resume()`, `ipa_modem_config()`, and `ipa_modem_deconfig()`. `enum ipa_modem_state` serializes stopped/starting/running/stopping transitions. `struct ipa_priv` stores IPA, TX endpoint, RX endpoint, and delayed queue wake work for the netdev.

The netdev ops are `ipa_open()`, `ipa_stop()`, and `ipa_start_xmit()`. The netdev is RAWIP, QMAP-oriented, has no hardware header, supports scatter-gather, and advertises MTU bounded by `IPA_MTU`.

## Control Flow
`ipa_modem_config()` registers an SSR notifier for `"mpss"`. QMI readiness calls `ipa_modem_start()`, which atomically transitions state, allocates/registers a netdev, binds AP modem TX/RX endpoints to it, and marks the modem running. Opening the netdev runtime-resumes IPA, enables TX then RX endpoints, and starts the TX queue. Transmit validates SKB length and QMAP protocol, coordinates runtime PM with netdev queue stop/wake, submits through `ipa_endpoint_skb_tx()`, and updates stats or drops.

On RX, endpoint code calls `ipa_modem_skb_rx()`, which stamps QMAP protocol and delivers through `netif_receive_skb()`. Runtime suspend/resume suspend/resume endpoints and queue a PM work item to wake TX only after resume completes. SSR shutdown invokes crash cleanup: disable setup-ready IRQ, power IPA, pause modem endpoints, clear HOLB, reset tables and hash caches, reset modem exception endpoints, stop netdev, and zero modem memory.

## Dependencies
Dependencies include Linux netdev/SKB/rmnet APIs, runtime PM, Qualcomm remoteproc SSR notifier APIs, IPA endpoint, memory, SMP2P, table, and microcontroller helpers.

## Integration Points
`ipa_qmi.c` starts the modem netdev after AP/modem/UC readiness. `ipa_endpoint.c` calls RX delivery and TX helper paths. `ipa_power.c` calls suspend/resume wrappers. `ipa_main.c` configures/deconfigures the SSR notifier and stops the modem during remove.

## Risks
Runtime PM and netdev queue ordering is subtle; queue stop before `pm_runtime_get()` prevents transmit wake races. State transitions use atomics and memory barriers; concurrent start/stop can return success or `-EBUSY`. Crash cleanup assumes setup completed and IPA can be powered. Failed modem stop during remove can leak resources intentionally.

## Test/Build Signals
Runtime signals include netdev registration, TX/RX statistics, queue wake behavior after resume, SSR event logs, and errors from endpoint disable/stop, table flush, exception reset, or modem memory zeroing. Build signals include netdev ops and remoteproc notifier linkage.
