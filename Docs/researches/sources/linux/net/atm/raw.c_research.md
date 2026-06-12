# Research: sources/linux/net/atm/raw.c

## Purpose
`raw.c` provides raw ATM AAL0, AAL3/4, and AAL5 transport callback setup. It supplies generic receive queueing, transmit completion accounting, and AAL0-specific header authorization before delegating to device send hooks.

## Important APIs/Data Structures
The public functions are `atm_init_aal0`, `atm_init_aal34`, and `atm_init_aal5`. Internal callbacks are `atm_push_raw`, `atm_pop_raw`, and `atm_send_aal0`. They operate on `struct atm_vcc`, `struct sock`, `struct sk_buff`, and `ATM_SKB` accounting metadata.

## Control Flow
When a VCC connects, common code calls the selected `atm_init_aal*` function. Each initializer installs the raw push/pop callbacks, clears OAM handling, and chooses either `dev->ops->send_bh` or `dev->ops->send` as the send path. AAL0 instead installs `atm_send_aal0`, which validates that unprivileged senders do not forge VPI/VCI bits in the ATM cell header before sending.

## Dependencies
The file depends on ATM device APIs, skbuff queues, capability checks, memory accounting helpers from ATM headers, and declarations in `common.h` and `protocols.h`.

## Integration Points
`common.c` invokes these initializers from `__vcc_connect` and selects the corresponding device stats bucket. Device drivers receive outgoing raw PDUs through their send hooks. Higher-level backends such as PPPoATM can replace `push/pop` after the raw AAL5 VCC is connected.

## Risks
Receive-side `atm_push_raw` only queues skb and wakes readers, so any higher-level parsing must be installed by a backend. TX completion must call `atm_return_tx` exactly once and wake writers. AAL0 security depends on correct VPI/VCI bit masking and `CAP_NET_ADMIN` checks.

## Test/Build Signals
Build signals include `atm_init_aal5` export resolution and compile coverage for all AAL initializers. Runtime signals include raw AAL5 send/receive, AAL0 unprivileged header rejection, TX buffer credit returning on `pop`, and socket readers waking on received skbs.
