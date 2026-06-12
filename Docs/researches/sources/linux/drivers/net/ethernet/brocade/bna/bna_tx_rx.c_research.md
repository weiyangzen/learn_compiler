# Research: sources/linux/drivers/net/ethernet/brocade/bna/bna_tx_rx.c

## Purpose
`bna_tx_rx.c` implements the BNA hardware-abstraction control path for transmit objects, receive objects, receive filters, queue resource sizing, firmware message construction, interrupt-block coalescing, and dynamic interrupt moderation. It is below the Linux `bnad` netdev glue and above the firmware message queue/BFI command layer.

## Important APIs/Data Structures
- RX filter APIs: `bna_rx_ucast_set`, `bna_rx_ucast_listset`, `bna_rx_mcast_add`, `bna_rx_mcast_listset`, `bna_rx_mcast_delall`, `bna_rx_vlan_add`, `bna_rx_vlan_del`, `bna_rx_vlan_strip_enable`, `bna_rx_vlan_strip_disable`, `bna_rx_mode_set`, and `bna_rx_vlanfilter_enable`.
- RX lifecycle APIs: `bna_rx_res_req`, `bna_rx_create`, `bna_rx_destroy`, `bna_rx_enable`, `bna_rx_disable`, `bna_rx_cleanup_complete`, `bna_rx_mod_init`, `bna_rx_mod_start`, `bna_rx_mod_stop`, `bna_rx_mod_fail`, and firmware responses `bna_bfi_rx_enet_start_rsp`/`bna_bfi_rx_enet_stop_rsp`.
- TX lifecycle APIs: `bna_tx_res_req`, `bna_tx_create`, `bna_tx_destroy`, `bna_tx_enable`, `bna_tx_disable`, `bna_tx_cleanup_complete`, `bna_tx_mod_init`, `bna_tx_mod_start`, `bna_tx_mod_stop`, `bna_tx_mod_fail`, `bna_tx_coalescing_timeo_set`, and firmware responses `bna_bfi_tx_enet_start_rsp`/`bna_bfi_tx_enet_stop_rsp`.
- Core structures are defined in `bna_types.h`: `struct bna_rxf`, `struct bna_rx`, `struct bna_rxp`, `struct bna_rxq`, `struct bna_cq`, `struct bna_tx`, `struct bna_txq`, `struct bna_tcb`, `struct bna_rcb`, `struct bna_ccb`, `struct bna_tx_mod`, and `struct bna_rx_mod`.
- Resource contracts are carried through `struct bna_res_info`, with indexed resource arrays from `enum bna_tx_res_req_type` and `enum bna_rx_mem_type`.
- Firmware interface state uses `struct bfa_msgq_cmd_entry` and BFI payload unions embedded in TX/RX/RXF objects.

## Control Flow
- RX filter (`RXF`) is a finite state machine with stopped, config-wait, started, and last-response-wait states. Pending unicast, multicast, promiscuous, allmulti, VLAN, VLAN-strip, and RSS work is serialized by `bna_rxf_cfg_apply`; each firmware response advances to the next pending operation.
- RX object start calls `bna_bfi_rx_enet_start`, waits for `bna_bfi_rx_enet_start_rsp`, posts receive buffers through the driver callback, starts RXF configuration, then enters started state and starts interrupt blocks. Stop/fail paths stop RXF, stop interrupt blocks, send RX clear requests, and defer cleanup through callbacks.
- TX object start calls `bna_bfi_tx_enet_start`, maps firmware doorbells on response, starts interrupt blocks, and resumes the driver TX queue through callbacks. Stop/fail paths stall TX, stop interrupt blocks, send TX clear requests, then call the driver cleanup callback before returning to stopped.
- TX bandwidth/priority changes are modeled as `TX_E_BW_UPDATE`; if a TX object is active, the FSM stops and cleans it up, then restarts with updated priority state.
- Resource sizing functions compute page-table, software page-table, page, context, unmap, and interrupt requirements. Creation functions consume those resources, wire queue page tables, configure callbacks, allocate free-list objects, and populate driver-facing control blocks.
- Dynamic interrupt moderation uses `bna_napi_dim_vector` and `bna_rx_dim_update` to choose interrupt coalescing based on small/large packet rates.

## Dependencies
- Includes `bna.h` and `bfi.h`; relies on BFA FSM macros, wait counters, message queue helpers, BFI ENET command/response layouts, DMA address helpers, queue index macros, Ethernet address helpers, and Linux list primitives.
- Calls into firmware-message helpers such as `bfi_msgq_mhdr_set`, `bfa_msgq_cmd_set`, `bfa_msgq_cmd_post`, and `bfa_msgq_rsp_copy`.
- Uses callbacks supplied by `bnad.c` at TX/RX object creation to connect BNA state transitions to Linux queue/NAPI cleanup and setup.

## Integration Points
- `bnad_setup_tx` and `bnad_setup_rx` call `bna_tx_res_req`/`bna_rx_res_req`, allocate the requested resources, then call `bna_tx_create`/`bna_rx_create`.
- `bnad_set_rx_mode`, VLAN hooks, MAC address changes, and broadcast setup call the exported RX filter APIs here.
- Firmware response dispatch outside this file must call `bna_bfi_*_rsp` functions with the correct `struct bna_tx`, `struct bna_rx`, or `struct bna_rxf` object.
- BNA module start/stop is driven by ENET/ethport code through `bna_tx_mod_start/stop/fail` and `bna_rx_mod_start/stop/fail`.

## Risks
- RXF pending queues and active queues are sensitive to ordering: delete operations run before add operations to maintain CAM capacity, and hard cleanup sends firmware deletes while soft cleanup only rebuilds local pending state.
- `bna_rx_mode_set` enforces global mutual exclusion between promiscuous/default modes using `bna->promisc_rid` and `bna->default_mode_rid`; stale rid state would block later mode changes.
- Resource index arithmetic must stay aligned with `enum bna_*_res_*` values and `bnad` allocations; mismatches cause queue memory corruption.
- The TX/RX FSMs assume callbacks are mandatory where marked. Missing cleanup/post/resume callbacks would deadlock state transitions.
- RSS/RIT and VLAN pending bitmasks are replayed after reset; partial firmware failure can leave software and hardware temporarily divergent until the next config sequence.

## Test/Build Signals
- Build signals: compile with the BNA driver enabled and ensure all BFI structure sizes and enum indexes still match command payload use.
- Runtime signals: interface open/stop, IRQ allocation mode changes, MAC/multicast/VLAN updates, ethtool coalescing changes, MTU changes, and link up/down should not hang completions or leave queues stopped.
- Fast-path health: TX/RX packet counters, per-queue doorbell indexes, RXF firmware responses, and dynamic coalescing updates should advance under traffic.
- Error-path tests should force CAM exhaustion, firmware response errors, MSI-X fallback to INTx, RX allocation failures, and cleanup while queues are active.
