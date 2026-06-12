# Research: sources/linux/drivers/net/ethernet/brocade/bna/bfi_enet.h

## Purpose

`bfi_enet.h` defines the Ethernet firmware ABI: Tx/Rx descriptor formats, completion entries, queue configuration messages, Rx filtering/RSS/VLAN commands, port/pause/loopback commands, attribute queries, and hardware statistics layout.

## Important APIs/Data Structures

Descriptor structures include `bfi_enet_txq_entry`, `bfi_enet_rxq_entry`, and `bfi_enet_cq_entry`; control-path queue structures include `bfi_enet_q`, `bfi_enet_txq`, `bfi_enet_rxq`, `bfi_enet_cq`, `bfi_enet_ib_cfg`, and `bfi_enet_ib`. Command enums `bfi_enet_h2i_msgs` and `bfi_enet_i2h_msgs` define all request/response/AEN ids. Request and response structures cover Tx/Rx config, RIT, RSS, unicast/multicast MACs, VLAN blocks, pause, loopback, attributes, and stats. `struct bfi_enet_stats` aggregates MAC, BPC, RAD, RLB, FC Rx/Tx, RxF, and TxF counters.

## Control Flow

The header provides message contracts consumed by `bna_enet.c` and other BNA modules. Driver code fills command structures, sets `bfi_msgq_mhdr` fields and `num_entries`, posts through MSGQ, and handles matching I2H messages. AENs for link up/down, port enable/disable, and bandwidth update are asynchronous firmware events dispatched by message id.

## Dependencies

It includes `bfa_defs.h` and `bfi.h`. It depends on common message headers, `BIT()`, `ETH_ALEN`, packed layout support, and DMA address types. `bna_enet.c` depends heavily on its request/response structures and message ids; `bna.h` exposes these structures to Tx/Rx and BNAD-facing APIs.

## Integration Points

`bna_msgq_rsp_handler()` in `bna_enet.c` dispatches every major I2H opcode defined here. ENET pause, ethport admin/loopback, attribute, and stats commands are built directly from these structures. Tx/Rx modules outside this listed set use the queue config, descriptor, filter, RSS, VLAN, and completion definitions. `bna_hw_defs.h` mirrors many descriptor constants for datapath use.

## Risks

All values are expected in firmware-defined endian form, and the file explicitly warns to write big-endian values. The stats layout is copied as arrays of 64-bit counters, so any ABI drift corrupts statistics interpretation. Queue config arrays are bounded by firmware maxima; caller-side resource sizing must respect those limits. Message-id changes can silently break `bna_msgq_rsp_handler()` dispatch.

## Test/Build Signals

Build signals are structure and enum availability to ENET, Tx, Rx, and BNAD code. Runtime signals include successful Tx/Rx config responses, link AEN delivery, pause response handling, accurate attribute query values, and stats DMA data that converts cleanly from big endian. ABI tests should verify descriptor sizes and selected command sizes against MSGQ `num_entries` calculations.
