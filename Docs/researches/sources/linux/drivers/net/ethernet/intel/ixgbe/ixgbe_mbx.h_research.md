# Research: sources/linux/drivers/net/ethernet/intel/ixgbe/ixgbe_mbx.h

## Purpose
`ixgbe_mbx.h` defines the PF/VF mailbox protocol contract for ixgbe SR-IOV. It names mailbox register offsets, mailbox status bits, message type flags, VF request opcodes, API revision values, feature negotiation bits, and the operation table used by mailbox implementations.

## Important APIs and Data Structures
- `IXGBE_VFMAILBOX_SIZE` fixes the mailbox payload to 16 32-bit words.
- `IXGBE_PFMAILBOX_*` and `IXGBE_MBVFICR_*` describe PF/VF ownership, status, ACK, reset, request, and ACK interrupt bits.
- `IXGBE_VT_MSGTYPE_ACK`, `IXGBE_VT_MSGTYPE_NACK`, `IXGBE_VT_MSGTYPE_CTS`, `IXGBE_VT_MSGINFO_SHIFT`, and `IXGBE_VT_MSGINFO_MASK` define message metadata encoding in mailbox word 0.
- `enum ixgbe_pfvf_api_rev` preserves version ordering for PF/VF API negotiation from 1.0 through 1.7 plus unknown.
- `IXGBE_VF_*` constants define mailbox commands such as reset, MAC/VLAN/multicast programming, API negotiation, queue discovery, RETA/RSS key reads, xcast mode, IPsec operations, link-state queries, and feature negotiation.
- `struct ixgbe_mbx_operations` is the backend vtable for initialization, read/write, posted read/write, and event checks.

## Control Flow
This header has no executable control flow, but it defines the protocol state machine used by `ixgbe_mbx.c` and `ixgbe_sriov.c`. VFs send `IXGBE_VF_*` opcodes to the PF; the PF replies by OR-ing ACK or NACK and generally CTS into word 0. API negotiation selects which newer opcodes the VF may use. Feature negotiation masks requested features against `IXGBE_SUPPORTED_FEATURES`.

## Dependencies
The header includes `<linux/types.h>` and forward declares `struct ixgbe_hw`. It requires `BIT()` through kernel headers for feature bits. Its operation table binds to implementation functions in `ixgbe_mbx.c`, and many opcode constants are consumed by `ixgbe_sriov.c`.

## Integration Points
This is the shared mailbox ABI between PF and VF code. `mbx_ops_generic` is declared here and defined in `ixgbe_mbx.c`. SR-IOV code dispatches on these opcodes and uses the API revision enum to gate behavior. The VF driver must match these numeric values, so the comment requiring new enum entries at the end is an ABI constraint.

## Risks
- Message opcode and API enum values are ABI-like; renumbering would break VF compatibility.
- `IXGBE_SUPPORTED_FEATURES` currently exposes only IPsec support, while `IXGBEVF_PF_SUP_ESX_MBX` is defined but not enabled.
- The mailbox info bits share word 0 with command opcodes; bad masking can misroute or reject valid commands.
- Conditional declaration of `ixgbe_init_mbx_params_pf` under `CONFIG_PCI_IOV` means non-IOV builds must not call it.

## Test and Build Signals
Build coverage should include `CONFIG_PCI_IOV=y` and disabled configurations. Runtime validation comes from VF API negotiation across supported versions, reset response contents with `IXGBE_VF_PERMADDR_MSG_LEN`, and per-command ACK/NACK behavior for MAC, VLAN, queue, RSS, xcast, IPsec, and link-state messages.
