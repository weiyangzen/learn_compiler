# Research: sources/linux/drivers/net/bonding/bond_alb.c

## Purpose
Implements bonding adaptive transmit load balancing (TLB) and adaptive load balancing (ALB/RLB) behavior. It chooses transmit slaves by load or hash, maintains transmit and receive balancing tables, manipulates slave MAC addresses for ALB, sends learning packets, rewrites ARP behavior for receive load balancing, and monitors periodic rebalance/update work.

## Important APIs/data structures
Public entry points include `bond_alb_initialize()`, `bond_alb_deinitialize()`, `bond_tlb_xmit()`, `bond_alb_xmit()`, `bond_alb_monitor()`, `bond_alb_init_slave()`, `bond_alb_deinit_slave()`, `bond_alb_handle_link_change()`, `bond_alb_handle_active_change()`, `bond_alb_set_mac_address()`, and `bond_alb_clear_vlan()`. Important structures include `struct alb_bond_info`, `struct tlb_client_info`, `struct tlb_slave_info`, `struct rlb_client_info`, packed `struct learning_pkt`, and packed `struct arp_pkt`.

## Control flow
Initialization allocates the TLB hash table and, when RLB is requested, allocates/initializes receive-balancing state. TLB transmit selects a slave for unicast IP/IPv6 traffic using either dynamic load tracking or a stable usable-slave hash. ALB transmit adds protocol-specific decisions: ARP may be handled by RLB, IPv4/IPv6 multicast/broadcast/ND traffic avoids balancing, and eligible traffic is assigned by destination hash or usable-slave hash. `bond_do_alb_xmit()` rewrites the Ethernet source MAC when sending through a non-active slave and queues to the selected device. The monitor periodically sends learning packets, clears and preserves load history for rebalance, handles temporary promiscuity timeouts, rebalances RLB clients, and retries ARP updates. Slave/link/active changes clear affected hash-table entries, rebalance, swap or restore MAC addresses, and update clients.

## Dependencies
The file depends on bonding core APIs, `net/bond_alb.h`, skbuff/netdevice/etherdevice helpers, ARP, IPv6 neighbor discovery, VLAN awareness, timers, spinlocks, RCU, and RTNL-protected MAC address operations. It assumes bond private fields such as `mode_lock`, `curr_active_slave`, `usable_slaves`, `alb_info`, and load-balancing parameters are maintained by the bonding core.

## Integration points
The bonding transmit path calls `bond_tlb_xmit()` for TLB mode and `bond_alb_xmit()` for ALB mode. Bond lifecycle code calls initialization, deinitialization, slave attach/detach, link-change, active-change, MAC-address, VLAN-clear, and delayed monitor functions. `bond_debugfs.c` inspects the RLB hash table populated here. The code integrates with switches by sending learning packets after MAC changes so forwarding tables converge.

## Risks
MAC address swapping and ARP/RLB client updates are delicate and must run under the expected RTNL, RCU, and mode-lock contexts. Incorrect balancing of IPv6 neighbor discovery or duplicate-address-detection traffic can break address configuration, so those paths intentionally avoid balancing. Dynamic load tables must be cleared when slaves disappear or go down to avoid using stale devices. RLB depends on ARP behavior and may require temporary promiscuity on the active slave during transitions.

## Test/build signals
Build inclusion comes from `bonding/Makefile` via `bond_alb.o` in `bonding-objs`. Runtime signals include successful allocation of TLB/RLB tables, transmit selection through `bond_tlb_xmit()` or `bond_alb_xmit()`, monitor rebalancing, learning-packet emission, RLB client updates, and debugfs RLB table visibility when debugfs support is active. There are no in-file tests.
