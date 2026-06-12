# Research: sources/linux/drivers/net/ipa/ipa_modem.h

## Purpose
`ipa_modem.h` declares the modem-facing IPA netdev and SSR lifecycle API. It lets QMI, endpoint, power, and main driver code interact with modem data-path state without depending on netdev implementation details.

## Important APIs/Data Structures
The header forward-declares `struct ipa`, `struct net_device`, and `struct sk_buff`. It declares modem netdev start/stop, RX delivery, runtime suspend/resume hooks, and SSR notifier config/deconfig functions.

## Control Flow
QMI readiness calls `ipa_modem_start()`. Driver removal and modem crash cleanup call `ipa_modem_stop()`. Endpoint RX completion calls `ipa_modem_skb_rx()`. Runtime PM endpoint suspend/resume paths call the modem suspend/resume wrappers when a modem netdev is present.

## Dependencies
The header has minimal dependencies and intentionally avoids including Linux netdevice or SKB headers. The implementation depends on netdev, rmnet, runtime PM, endpoint, SMP2P, table, memory, and SSR APIs.

## Integration Points
`ipa_qmi.c`, `ipa_endpoint.c`, `ipa_power.c`, and `ipa_main.c` are the primary consumers. This API is the boundary between hardware endpoint management and Linux network-device presentation.

## Risks
Callers must respect readiness state. Starting before endpoints are initialized or stopping during another state transition can fail or be ignored. RX delivery assumes SKBs contain QMAP payloads expected by the modem netdev.

## Test/Build Signals
Compile signals catch mismatched signatures across QMI, endpoint, power, and main code. Runtime signals are netdev creation/removal, packet stats, and suspend/resume queue behavior.
