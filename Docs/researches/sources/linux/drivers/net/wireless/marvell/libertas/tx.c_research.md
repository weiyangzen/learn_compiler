# Research: sources/linux/drivers/net/wireless/marvell/libertas/tx.c

## Purpose
`tx.c` prepares Linux SKBs for firmware transmission. It builds firmware `txpd` descriptors, handles normal and monitor-mode transmit formats, coordinates shared queues between base and mesh devices, and reports monitor-mode TX feedback.

## Important APIs/data structures
The main API is `lbs_hard_start_xmit`, installed as `ndo_start_xmit` for both base and mesh netdevices. `lbs_send_tx_feedback` is exported for transports that receive firmware retry indications. `convert_radiotap_rate_to_mv` maps monitor-mode radiotap rates to Marvell fixed-rate values.

## Control flow
Transmit locks `driver_lock`, rejects surprise removal and invalid SKB lengths, stops both base and mesh queues, and checks `tx_pending_len` to avoid concurrent shared-buffer use. It fills `priv->tx_pending_buf` with a zeroed `txpd`, derives destination address from Ethernet or 802.11 header, sets packet length/location, applies mesh descriptor tags, copies payload after the descriptor, updates stats, and wakes the main thread.

In monitor mode, the original SKB is retained as `currenttxskb`; later `lbs_send_tx_feedback` writes retry count into the radiotap header, injects the SKB back with `netif_rx`, clears `currenttxskb`, and wakes queues.

## Dependencies
The file depends on Linux netdevice/SKB APIs, cfg80211 interface type, and local `host.h`, `radiotap.h`, `decl.h`, `defs.h`, `dev.h`, and `mesh.h`.

## Integration points
`main.c` registers `lbs_hard_start_xmit` and its main thread eventually calls transport `hw_host_to_card` with `MVMS_DAT`. `mesh.c` marks TX descriptors through `lbs_mesh_set_txpd`. USB event handling calls `lbs_send_tx_feedback` when firmware encodes retry information in indications.

## Risks
`tx_pending_buf` is a single shared buffer for all netdevices, so queue stopping and `tx_pending_len` handling are critical. Monitor-mode code assumes the SKB starts with `struct tx_radiotap_hdr` and that enough bytes remain for the 802.11 header. TX feedback must arrive to release retained monitor SKBs.

## Test/build signals
Build signal is netdevice ops linkage and `EXPORT_SYMBOL_GPL(lbs_send_tx_feedback)`. Runtime signals include queue stop/wake behavior, increasing TX stats, firmware download completion calling `lbs_host_to_card_done`, mesh TX descriptor tagging, and monitor-mode retry feedback.
