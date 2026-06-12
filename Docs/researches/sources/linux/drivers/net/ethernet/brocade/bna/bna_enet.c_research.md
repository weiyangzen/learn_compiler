# Research: sources/linux/drivers/net/ethernet/brocade/bna/bna_enet.c

## Purpose

`bna_enet.c` implements the BNA Ethernet control plane: firmware response dispatch, ethport state, ENET state, IOCETH lifecycle, common module attachment, resource sizing, MAC CAM pool setup, stats retrieval, and BNAD-facing core APIs.

## Important APIs/Data Structures

Externally visible APIs include `bna_mbox_handler()`, `bna_ethport_cb_rx_started()`, `bna_ethport_cb_rx_stopped()`, `bna_enet_mtu_get()`, `bna_enet_enable()`, `bna_enet_disable()`, `bna_enet_pause_config()`, `bna_enet_mtu_set()`, `bna_enet_perm_mac_get()`, `bna_ioceth_enable()`, `bna_ioceth_disable()`, `bna_res_req()`, `bna_mod_res_req()`, `bna_init()`, `bna_mod_init()`, `bna_uninit()`, queue count setters, CAM handle helpers, and `bna_hw_stats_get()`. Key FSMs are `bna_ethport`, `bna_enet`, and `bna_ioceth`. Firmware command storage uses `bfi_enet_*` request structures embedded in BNA objects.

## Control Flow

Mailbox interrupts enter `bna_mbox_handler()`, which routes errors to IOC error handling and mailbox events to the IOC mailbox ISR. MSGQ ENET responses enter `bna_msgq_rsp_handler()`, which dispatches by `msghdr->msg_id` to Tx/Rx handlers, ethport handlers, pause, attr, stats, link AEN, port AEN, and bandwidth AEN paths. Ethport moves between stopped/down/up-response/down-response/up/last-response states based on admin, loopback, Rx-started, and firmware events. ENET initializes pause settings, starts/stops child ethport/Tx/Rx modules, sequences MTU changes by stopping/restarting Rx, and coalesces repeated pause/MTU requests. IOCETH enables IOC, waits for IOC ready, queries ENET attributes, starts ENET/stats, handles fail/reset/disable, and calls BNAD callbacks.

## Dependencies

The file includes `bna.h`, which brings in BFI ENET formats, BFA IOC interfaces, and BNA type definitions. It depends on MSGQ APIs from `bfa_msgq.c`, hardware interrupt macros from `bna_hw_defs.h`, IOC functions from BFA code, CEE/flash helpers, Tx/Rx module APIs, BNAD callbacks, and Linux byte-order/list helpers.

## Integration Points

This is the main integration point for the listed subset. It attaches IOCETH, CEE, flash, and MSGQ; registers `BFI_MC_ENET` response handling; uses BFI ENET opcodes and layouts; uses BNA hardware interrupt macros; exposes BNAD-facing control APIs; and coordinates Tx/Rx modules declared in `bna.h`. It reads firmware attributes to size later module resources and uses stats DMA layout from `bfi_enet.h`.

## Risks

The nested FSMs are sensitive to asynchronous firmware responses, IOC failures, and user-triggered stop/config events. Some callbacks are invoked from state-entry paths, so duplicate or missing events can produce missed completions. `bna_bfi_stats_get_rsp()` assumes the stats DMA buffer layout matches `struct bfi_enet_stats` and scatters RxF/TxF data according to masks. Attribute query completion controls resource sizing; using defaults before query completion limits queues. Response dispatch ignores unknown messages, which can hide firmware/API drift.

## Test/Build Signals

Build signals include all declared BNA APIs resolving and all BFI ENET message ids present. Runtime signals include IOCETH ready/failed/disabled BNAD callbacks, successful ENET enable/disable, link AEN callbacks, pause response handling, MTU change completion after Rx restart, stats success/busy/fail paths, and correct Tx/Rx response routing by RID. Failure tests should cover IOC heartbeat failure, disable while attribute/pause responses are pending, and port enable/disable AEN ordering.
