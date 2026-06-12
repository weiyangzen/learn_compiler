# Research: sources/linux/drivers/net/ethernet/intel/ice/virt/virtchnl.h

## Purpose

This header defines the ICE VF virtchnl operation table, constants, and public virtualization helpers used by PF-side SR-IOV code. It is the contract between the mailbox dispatcher, feature handlers, and code that needs to notify or manage VFs.

## Important APIs/Data Structures

- Constants: `ICE_MAX_VLAN_PER_VF`, quanta bounds, `ICE_MAX_MACADDR_PER_VF`, `ICE_FLEX_DESC_RXDID_MAX_NUM`, `ICE_RXDID_PRIO`, and the guest-visible static `ICE_VF_VSI_ID`.
- `struct ice_virtchnl_ops` contains function pointers for version/resource negotiation, reset, MAC, queues, RSS, stats, promiscuous mode, VLAN legacy/v2, FDIR, QoS, and PTP operations.
- Public helpers under `CONFIG_PCI_IOV`: ops selection, VF/link/reset notifications, mailbox send/receive processing, interrupt enabling, VLAN promiscuous helpers, and VSI ID validation.
- Stub implementations return no-op or `-EOPNOTSUPP` when PCI IOV is disabled.

## Control Flow

The header itself has no runtime flow, but it shapes dispatch: each VF stores an `ice_virtchnl_ops` pointer selected by `ice_virtchnl_set_dflt_ops()` or `ice_virtchnl_set_repr_ops()`. `ice_vc_process_vf_msg()` uses that table to route opcodes.

## Dependencies

It includes Linux type/bit/ethernet headers, `<linux/avf/virtchnl.h>`, and `ice_vf_lib.h`. It refers to ICE PF/VF/VSI, mailbox event, and VLAN types that are defined in surrounding ICE headers.

## Integration Points

`virtchnl.c` provides most implementations for this interface. `queues.c`, `rss.c`, and FDIR code provide handlers referenced by the ops tables. Other ICE code can call the notification and process functions to interact with VFs without knowing individual opcode implementations.

## Risks

The ops table is broad and positional initialization by field name must remain complete in both default and representor tables. Adding an operation requires updating this header, both ops tables, the dispatcher switch, and any stubs needed for non-IOV builds. The static `ICE_VF_VSI_ID` deliberately hides hardware VSI indexes; code must not assume the VF-visible ID is a hardware ID.

## Test/Build Signals

Compile with and without `CONFIG_PCI_IOV` to validate both real declarations and stubs. Any new opcode support should be checked against the operation table, dispatcher, and representor table so missing initializers are caught by warnings or functional tests.
