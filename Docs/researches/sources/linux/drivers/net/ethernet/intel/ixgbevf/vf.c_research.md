# Research: sources/linux/drivers/net/ethernet/intel/ixgbevf/vf.c

## Purpose
`vf.c` implements hardware/MAC operations for ixgbe virtual functions. It performs VF reset/start/stop, PF mailbox API negotiation, MAC/multicast/unicast/VLAN/MTU requests, queue/RSS queries, feature negotiation, link checks, and Hyper-V-specific variants.

## Important APIs/Data Structures
- Operation tables: `ixgbevf_mac_ops` and `ixgbevf_hv_mac_ops`.
- Board info exports: `ixgbevf_82599_vf_info`, X540/X550/X550EM/e610 and Hyper-V variants.
- Public helpers: `ixgbevf_get_queues()`, `ixgbevf_get_reta_locked()`, `ixgbevf_get_rss_key_locked()`.
- Reset/start/stop: `ixgbevf_reset_hw_vf()`, `ixgbevf_hv_reset_hw_vf()`, `ixgbevf_init_hw_vf()`, `ixgbevf_start_hw_vf()`, `ixgbevf_stop_hw_vf()`.
- PF-mediated operations: `ixgbevf_set_rar_vf()`, `ixgbevf_set_uc_addr_vf()`, `ixgbevf_update_mc_addr_list_vf()`, `ixgbevf_update_xcast_mode()`, `ixgbevf_set_vfta_vf()`, `ixgbevf_set_rlpml_vf()`, API and feature negotiation.

## Control Flow
Reset stops the adapter, resets the API version, initializes legacy mailbox params, writes `IXGBE_CTRL_RST`, waits for PF reset bits to clear, sends `IXGBE_VF_RESET`, polls for the permanent-address response, and records `perm_addr` and multicast filter type. Normal initialization starts hardware and copies the permanent MAC. Configuration calls compose mailbox messages, send them with `ixgbevf_write_msg_read_ack()`, mask off `CTS` when comparing results, and translate PF failures to ixgbe or Linux errno values. Link checks read `VFLINKS` for most devices, ask the PF for link state on e610/API 1.6+, and use mailbox CTS/reset status to decide whether the cached link is valid.

## Dependencies
- Includes `vf.h` and `ixgbevf.h`.
- Uses mailbox helpers from `mbx.c` and protocol constants from `mbx.h`.
- Uses register macros from `regs.h`, hardware bit definitions from `defines.h`, and kernel Ethernet helpers for MAC address validation/copying.
- Hyper-V reset path depends on `CONFIG_PCI_MMCONFIG`.

## Integration Points
- `ixgbevf_main.c` copies these op tables into `hw->mac.ops` during probe and invokes them under `adapter->mbx_lock` for PF-sensitive operations.
- `mbx.c` provides message transport and reset/ACK checks used by almost every non-Hyper-V operation.
- RSS query helpers support ethtool or driver RSS paths that need PF-owned RETA/key values for older devices.

## Risks
- PF mailbox responses must be compared after masking `CTS`; otherwise valid responses may be misclassified.
- Many operations are API-version gated. Calling newer requests on older PFs must return `-EOPNOTSUPP` or a harmless default.
- Hyper-V variants intentionally reject many PF-mailbox operations; shared callers must tolerate `-EOPNOTSUPP`.
- Queue counts returned by PF are sanitized, but mismatches can trigger queue reset in the main driver.
- Link state combines register, mailbox, and cached status; mailbox collisions can defer link updates.

## Test/Build Signals
- Compile verifies MAC op signatures and board-info exports referenced by `ixgbevf_main.c`.
- Runtime signals include successful reset/probe MAC assignment, API negotiation up to the best supported revision, PF feature bits, VLAN/MAC/filter changes, RSS query behavior, and link up/down transitions.
