# Research: sources/linux/drivers/net/ethernet/brocade/bna/bna.h

## Purpose

`bna.h` is the internal BNA driver interface header. It gathers common macros, queue arithmetic, DMA address conversion, Rx mode helpers, resource-id lookup helpers, inline MAC lookup, and prototypes connecting BNA core, ENET/IOCETH, Tx, Rx, mailbox, BNAD callbacks, and firmware response handlers.

## Important APIs/Data Structures

Important macros include `BNA_SET_DMA_ADDR()`, `BNA_GET_DMA_ADDR()`, queue index/free/in-use helpers, `BNA_TXQ_WI_NEEDED()`, packet count update helpers, Rx mode state helpers, `GET_RXQS()`, `bna_tx_from_rid()`, `bna_rx_from_rid()`, and CAM free/del queue accessors. The inline `bna_mac_find()` searches a list for an Ethernet address. Public prototypes include BNA resource/init/uninit/stat APIs, mailbox handling, ethport Rx-start/stop callbacks, Tx/Rx module APIs, ENET enable/disable/pause/MTU/MAC APIs, IOCETH enable/disable, and BNAD callbacks.

## Control Flow

This header does not implement major control flow, but its macros shape control flow in `bna_enet.c` and sibling modules. Resource-id lookup macros scan active Tx/Rx queues to dispatch firmware responses. Callback macros clear callback pointers before invocation to prevent repeated completion. Queue macros perform ring wraparound and free-space calculations.

## Dependencies

It includes `bfa_defs.h`, `bfa_ioc.h`, `bfi_enet.h`, and `bna_types.h`. It depends on Linux list and Ethernet address helpers, BNA type definitions, BFI ENET structures, and BFA IOC types. `bna_enet.c` includes this file as its primary header.

## Integration Points

`bna_enet.c` implements many prototypes declared here and uses the RID lookup, DMA, and callback helpers. Tx/Rx modules outside the listed set use the same prototypes and macros to participate in ENET start/stop, firmware response dispatch, and CAM management. BNAD-facing driver code calls these APIs to allocate resources, initialize modules, enable hardware, configure ENET, and request stats.

## Risks

Macros perform nontrivial operations with side effects and little type checking. Ring helpers assume power-of-two queue depths. DMA address conversions rely on endian interpretation of `struct bna_dma_addr`. RID lookup scans active lists and silently returns NULL when a firmware response targets an inactive object; callers must handle that. Callback macros mutate callback state before invocation.

## Test/Build Signals

Build signals include all BNA modules agreeing on prototypes and types. Runtime signals include correct firmware response dispatch to active Tx/Rx objects, valid DMA addresses in firmware commands, stable queue wraparound, CAM list allocation/release correctness, and BNAD callbacks firing once per completion.
