# Research: sources/linux/drivers/net/ethernet/intel/iavf/iavf.h

## Purpose
This is the main private header for the iavf VF driver. It collects kernel and driver includes, core constants, adapter/VSI/vector/filter data structures, capability macros, state management helpers, and cross-file function prototypes.

## Important APIs/Data Structures
- Descriptor and queue constants define default/min/max descriptor counts, AdminQ sizes, queue limits, RSS array sizes, interrupt vector counts, and Mbps conversion values.
- `struct iavf_vsi` is a small compatibility wrapper around adapter/netdev/VSI ids and state bits.
- `struct iavf_q_vector` groups NAPI, RX/TX ring containers, interrupt moderation fields, and vector identity.
- Filter structures include `iavf_mac_filter`, `iavf_vlan`, `iavf_vlan_filter`, `iavf_cloud_filter`, Flow Director counters/list heads, and advanced RSS list state.
- `enum iavf_state_t` defines the driver lifecycle from startup through version/resource negotiation, extended capability negotiation, software init, reset, communication failure, down, testing, and running.
- `struct iavf_adapter` is the primary device object containing work items, rings, vectors, flags, AdminQ request flags, extended capability state, netdev/pci pointers, hardware struct, virtchnl resources, link state, RSS state, VLAN/QoS/PTP state, filters, and locks.
- Capability macros such as `RSS_PF`, `RSS_AQ`, `VLAN_ALLOWED`, `ADV_LINK_SUPPORT`, `FDIR_FLTR_SUPPORT`, `ADV_RSS_SUPPORT`, `QOS_ALLOWED`, `IAVF_RXDID_ALLOWED`, and `IAVF_PTP_ALLOWED` interpret PF-negotiated `vf_cap_flags`.
- Inline helpers include `iavf_state_str`, `iavf_change_state`, and Flow Director active-filter accounting helpers.
- Prototypes expose reset, config, AdminQ request scheduling, virtchnl operations, RSS, VLAN, channels, filters, PTP capability, and ethtool setup functions implemented across the driver.

## Control Flow
- The header itself does not execute device operations, but it encodes the driver state machine used by watchdog/reset/adminq workers.
- `iavf_change_state` records `last_state`, updates `state`, and logs transitions.
- `aq_required` bit flags are the queue by which control paths schedule virtchnl/AdminQ work for the adminq task.
- Extended capability flags document a send/receive sequence during `__IAVF_INIT_EXTENDED_CAPS`.

## Dependencies
- Pulls in Linux module, PCI, netdevice, interrupt, ethtool, VLAN/IP/TCP/SCTP/IPv6, workqueue, DMA, socket, traffic-control, and shaper headers.
- Depends on iavf local headers for hardware types, TX/RX, Flow Director, advanced RSS, and iavf-specific type definitions, plus Linux virtchnl ABI.

## Integration Points
- Included by most iavf implementation files as the shared private contract.
- Connects PF-negotiated virtchnl resources to VF runtime behavior across netdev operations, ethtool, AdminQ messaging, filter management, QoS, PTP, and reset handling.

## Risks
- `struct iavf_adapter` is large and shared; field semantic changes can affect multiple workers and asynchronous paths.
- Many flags are bit positions in `u32`, `u64`, or `unsigned long`; wrong width or duplicate bit use can lose requests or capabilities.
- State ordering is explicitly important; code that compares state ranges can break if enum order changes.
- Locking comments around filter lists and Flow Director counters must be respected by implementation code.

## Test/Build Signals
- Build failures often reveal missing prototypes, stale struct fields, or config-guard mismatches.
- Runtime signals include clean state transitions during probe/reset/remove, successful PF capability negotiation, AdminQ request processing, RSS/VLAN/filter operations, and no lockdep complaints around filter list access.
