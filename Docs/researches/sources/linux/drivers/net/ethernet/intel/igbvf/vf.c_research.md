# Research: sources/linux/drivers/net/ethernet/intel/igbvf/vf.c

## Purpose
This file implements VF hardware operations for `igbvf`. It initializes MAC and mailbox operation tables, performs VF reset negotiation with the PF, reads link information, programs MAC/unicast/multicast/VLAN filters through mailbox commands, sets receive large-packet length, and checks link/PF communication state.

## Important APIs/Data Structures
The exported functions are `e1000_init_function_pointers_vf` and `e1000_rlpml_set_vf`. Static operation callbacks include `e1000_init_mac_params_vf`, `e1000_get_link_up_info_vf`, `e1000_reset_hw_vf`, `e1000_init_hw_vf`, `e1000_update_mc_addr_list_vf`, `e1000_set_vfta_vf`, `e1000_rar_set_vf`, `e1000_read_mac_addr_vf`, `e1000_set_uc_addr_vf`, and `e1000_check_for_link_vf`.

It operates on `struct e1000_hw`, especially `hw->mac`, `hw->mbx`, and `hw->dev_spec.vf`. Mailbox message payloads are fixed-size arrays using opcodes from `mbx.h`.

## Control Flow
`e1000_init_function_pointers_vf` installs MAC and mailbox parameter initialization callbacks. MAC parameter initialization sets VF counts and assigns reset, init, link, address, multicast, unicast, VLAN, and MAC-read operations. VF reset asserts `E1000_CTRL_RST`, waits for PF reset indications to clear, activates mailbox timeout, sends `E1000_VF_RESET`, waits, reads the PF reply, and stores the assigned permanent MAC address on ACK.

Runtime filter changes are mailbox commands. Multicast programming hashes up to 30 addresses into the mailbox payload. VLAN changes send `E1000_VF_SET_VLAN` with add/remove indication and treat NACK as failure. MAC address programming sends `E1000_VF_SET_MAC_ADDR` and falls back to the permanent address if rejected. Unicast filter add/clear uses subcommands and returns `-ENOSPC` on NACK. Link checks combine PF reset status, VF `STATUS` link bit, mailbox reads, CTS/NACK state, and sticky timeout state.

## Dependencies
The file depends on Linux Ethernet address helpers and the local `vf.h`/`mbx.h` definitions. It uses register macros from `regs.h` through `vf.h`, status/control constants from `defines.h`, and mailbox commands from `mbx.h`.

## Integration Points
`netdev.c` invokes these operations through `adapter->hw.mac.ops` during probe, reset, open/up, link watchdog, MTU changes, VLAN callbacks, multicast/unicast filter updates, and MAC address changes. `mbx.c` provides the transport callbacks used by every PF-mediated operation.

## Risks
The VF can only request many operations; PF policy can NACK MAC, VLAN, or filter changes. Reset depends on PF readiness and mailbox timeout state, so PF reloads can look like local MAC init errors. Multicast programming truncates to 30 hash entries per command. Link status is inferred partly from potentially stale hardware status and mailbox CTS behavior, so transient mailbox collisions are intentionally not treated as immediate hard failures.

## Test/Build Signals
Build signals include correct operation-table signatures. Runtime validation should cover PF-assigned MAC retrieval, random MAC fallback when none assigned, MAC change acceptance/rejection, VLAN add/remove, multicast list programming, MTU/LPE mailbox command, link up/down reporting, PF reset, and mailbox timeout recovery.
