# Research: sources/linux/drivers/net/ethernet/intel/igbvf/vf.h

## Purpose
This header defines the VF hardware abstraction for `igbvf`: supported PCI device IDs, descriptor formats, MAC type enum, VF statistics layout, operation tables, mailbox structures, device-specific VF state, and the top-level `struct e1000_hw`.

## Important APIs/Data Structures
Important descriptor types are `union e1000_adv_rx_desc`, `union e1000_adv_tx_desc`, and `struct e1000_adv_tx_context_desc`, along with advanced Tx command bits. `enum e1000_mac_type` identifies VF hardware variants. `struct e1000_vf_stats` stores base, last, and accumulated VF counters.

Operation contracts are `struct e1000_mac_operations` and `struct e1000_mbx_operations`. `struct e1000_mac_info`, `struct e1000_mbx_info`, and `struct e1000_hw` compose the hardware state used by the rest of the driver. The declared functions are `e1000_rlpml_set_vf` and `e1000_init_function_pointers_vf`.

## Control Flow
This file has no executable flow. It defines callback tables that `vf.c` and `mbx.c` populate and `netdev.c` invokes. The descriptor definitions determine how Tx/Rx paths program and interpret ring memory.

## Dependencies
It includes Linux PCI, delay, interrupt, and Ethernet headers, plus local `regs.h` and `defines.h`. It includes `mbx.h` after defining the hardware and operation structures needed by mailbox declarations.

## Integration Points
`igbvf.h` embeds `struct e1000_hw` in `struct igbvf_adapter`. `vf.c` fills MAC operation callbacks and uses descriptor/message constants. `mbx.c` fills mailbox callbacks. `netdev.c` and `ethtool.c` read/write registers and call operations through these structures.

## Risks
Descriptor layout and operation signatures must match both hardware and users in `netdev.c`; mistakes can break DMA ring programming or callback dispatch. `struct e1000_hw` is intentionally small for VF use and does not expose PF-only resources, so callers must not assume full physical-function capabilities. Header include ordering is delicate because mailbox definitions depend on hardware structures and vice versa.

## Test/Build Signals
Build coverage should catch missing fields or callback signature drift. Runtime signals include correct descriptor Tx/Rx behavior, VF counter accumulation, mailbox callback initialization, MAC operation dispatch, and support for both 82576 VF and I350 VF PCI IDs.
