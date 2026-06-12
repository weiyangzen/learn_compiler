# Research: sources/linux/drivers/net/fddi/skfp/fplustm.c

## Purpose
This file is the FORMAC+ tag-mode MAC driver. It initializes FORMAC registers and buffer memory, splits receive/transmit FIFO space, builds claim/beacon frames, updates MAC counters, handles FORMAC status interrupts, manages multicast filtering and receive modes, controls MAC online/offline behavior, and supports restricted-token monitoring.

## Important APIs/Data Structures
Public APIs include `init_fplus()`, `mac_update_counter()`, `set_formac_tsync()`, `formac_tx_restart()`, `mac2_irq()`, `mac3_irq()`, `config_mux()`, `sm_mac_check_beacon_claim()`, `sm_ma_control()`, `sm_mac_get_tx_state()`, `mac_clear_multicast()`, `mac_add_multicast()`, `mac_update_multicast()`, `mac_set_rx_mode()`, `rtm_irq()`, `rtm_set_timer()`, and `formac_reinit_tx()`.

Important structures are `smc->hw.fp` (`struct s_smt_fp`) for FORMAC mode values, FIFO layout, queues, multicast table, cached status, and error counters; `smc->mib.m[MAC0]` for MAC timers/counters/neighbors; and `smc->hw.mac_ct` for software restart/no-buffer counters. Local constants define interrupt masks and special frame buffer offsets for void, claim, beacon, directed beacon, and RX FIFO space.

## Control Flow
`init_fplus()` sets initial receive and multicast modes, calls OS-specific `init_driver_fplus()`, initializes status/counters/register pointers, applies PCI fixes, and calls `init_mac(all=1)`. `init_mac()` places FORMAC in init/memory mode, programs station address and timers, clears RAM on full initialization, splits FIFO memory, initializes TX/RX queues and RBC pointers, builds claim/beacon frames, configures thresholds and mode registers, starts RTM, and optionally resets BMUs and repairs descriptors for partial MAC reset.

`mac2_irq()` handles ring operational transitions, claim/beacon events, duplicate address detection, TRT expiration, missed frames, counter overflows, and error statistics, forwarding RMT events through `queue_event()`. `mac3_irq()` handles queue-2 receive overflow and parity faults. `sm_ma_control()` is RMT's MAC control surface for offline, reset, beacon online, directed beacon, and T-Req actions.

Multicast control maintains a small software CAM table, translates canonical addresses when requested, invalidates/reloads FORMAC CAM entries, and updates receive mode bits for promiscuous, all-multicast, and NSA reception.

## Dependencies
The file depends on `h/types.h`, `h/fddi.h`, `h/smc.h`, `h/supern_2.h`, Linux `bitrev8()` and `ether_addr_equal()`, and many FORMAC/BMU register macros. It calls driver/HWM hooks such as `init_driver_fplus()`, `llc_recover_tx()`, `llc_restart_tx()`, `mac_drv_repair_descr()`, `process_receive()`, `plc_config_mux()`, `mac_do_pci_fix()`, `hwt_quick_read()`, and `hwt_wait_time()`.

## Integration Points
RMT uses this file through `sm_ma_control()`, `sm_mac_check_beacon_claim()`, MAC interrupt events, and RTM timer control. CFM uses `config_mux()` after choosing a station path. ESS uses `set_formac_tsync()` and `formac_reinit_tx()` when synchronous bandwidth changes. OS/HWM transmit and receive rings use queue pointers and descriptor layout defined in `fplustm.h` and `hwmtm.h`.

## Risks
Hardware sequencing is fragile: MDR writes wait on `FM_SNPPND`, CAM writes wait on `FM_DONE`, and partial reinitialization resets HPI/BMUs before descriptor repair. FIFO split logic depends on compile-time descriptor counts and ESS MIB state; incorrect sizing can overlap queues. Multicast slot accounting separates permanent SMT entries from OS entries and can drift if duplicate additions/deletions are mishandled. Counter high-word emulation depends on status overflow bits and periodic `mac_update_counter()`.

## Test/Build Signals
Build with PCI/SUPERNET_3/tag-mode defaults and optionally with ESS. Runtime validation should cover full and partial MAC initialization, claim/beacon frame generation, ring up/down interrupt transitions, duplicate address and TRT events, multicast table full/duplicate/permanent entries, promiscuous/all-multicast/NSA receive modes, TSYNC programming, FIFO reinitialization on synchronous allocation, and RTM expiry forcing claim.
