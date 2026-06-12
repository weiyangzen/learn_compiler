# Research: sources/linux/drivers/net/ethernet/intel/i40e/i40e_virtchnl_pf.h

## Purpose
This header defines the PF-side VF state model and exported interfaces used by the i40e driver to manage SR-IOV VFs and virtchnl traffic. It is the contract between the large PF virtchnl implementation and the rest of the i40e driver.

## Important APIs/Data Structures
- Constants define VF VLAN limits, VLAN bit masks, supported queue types, promisc flag limits, and reset/state wait counts.
- `enum i40e_queue_ctrl` names queue control operations used elsewhere in the driver for enable/disable/check variants.
- `enum i40e_vf_states` defines lifecycle and mode bits such as `INIT`, `ACTIVE`, `RDMAENA`, `DISABLED`, promisc bits, `PRE_ENABLE`, `RESETTING`, and `RESOURCES_LOADED`.
- `enum i40e_vf_capabilities` tracks PF-local privilege, L2, and RDMA capability bits.
- `struct i40evf_channel` records ADq channel VSI ids, queue counts, and maximum TX rate.
- `struct i40e_mdd_vf_events` stores VF malicious-driver-detection counters.
- `struct i40e_vf` is the main per-VF object, tying together PF pointer, VF id, virtchnl version/caps, default MAC, port VLAN, LAN VSI ids, queue counts, MDD stats, state/capability bitmaps, trust/spoof/link policy, ADq channels/cloud filters, and RDMA qvlist state.
- Prototypes expose SR-IOV allocation/free/configure, VF reset, virtchnl message processing, VFLR processing, link/reset notifications, VF netdev operations, MSI restore, and stats retrieval.

## Control Flow
- This header has no executable flow, but its state bits define the sequencing used by `i40e_virtchnl_pf.c`: VFs are allocated, reset into `INIT`, negotiate resources into `ACTIVE`/`RESOURCES_LOADED`, and may be temporarily marked `RESETTING` or `DISABLED`.
- Netdev VF operations and AdminQ virtual-channel handlers use the exported prototypes to enter PF control flow.

## Dependencies
- Includes the Linux virtchnl ABI, netdevice definitions, and i40e hardware type definitions.
- Relies on i40e constants such as `I40E_MAX_VF_VSI` from included driver headers.

## Integration Points
- Included by the PF virtchnl implementation and by other i40e modules that need to call VF lifecycle, reset, notification, netdev VF, and stats helpers.
- Provides the per-VF data layout used by PF service tasks, SR-IOV setup/teardown, and netlink-visible VF configuration.

## Risks
- `struct i40e_vf` is broad shared state; adding fields or changing semantics can affect reset, virtchnl validation, ADq, RDMA, and host netlink operations.
- State bits are synchronization-sensitive. Reusing or reordering meanings without updating all checks in implementation code can cause VF operations during resets or after resources are freed.
- ADq channel array bounds are tied to `I40E_MAX_VF_VSI`; mismatches with virtchnl TC limits would affect queue mapping.

## Test/Build Signals
- Compile failures in users of this header usually indicate mismatched virtchnl types, missing i40e definitions, or stale function prototypes.
- Runtime validation comes from SR-IOV enablement, VF reset/resource negotiation, `ip link set dev PF vf N ...` operations, and VF stats/link notification behavior.
