# Research: sources/linux/include/linux/net/intel/iidc_rdma_ice.h

## Purpose
This header defines ICE-specific RDMA integration structures and service calls layered on the common IIDC RDMA interface. It covers RDMA qset management, QoS export, VSI filtering, reset requests, and RDMA MSI-X vector allocation.

## Important APIs/Data Structures
- `IIDC_MAX_USER_PRIORITY` and `IIDC_DSCP_PFC_MODE` define ICE RDMA QoS constants.
- `struct iidc_rdma_qset_params` carries TEID, RDMA-provided qset handle, vport ID, and traffic class.
- `struct iidc_rdma_qos_info` and `struct iidc_rdma_qos_params` expose TC context, bandwidth, priority type, virtual user priorities, UP-to-TC mapping, PFC mode, and DSCP map.
- `struct iidc_rdma_priv_dev_info` exposes PF ID, vport ID, netdev, QoS information, and MMIO base.
- Functions include `ice_add_rdma_qset()`, `ice_del_rdma_qset()`, `ice_rdma_request_reset()`, `ice_rdma_update_vsi_filter()`, `ice_alloc_rdma_qvector()`, and `ice_free_rdma_qvector()`.

## Control Flow
An RDMA driver receives common core device info whose private data matches `struct iidc_rdma_priv_dev_info`. It can add qsets to traffic classes, remove them using the returned TEID, request function/device reset, toggle VSI filtering, and allocate/free RDMA interrupt vectors.

## Dependencies
The header depends on `linux/dcbnl.h` for DCB/traffic-class constants and relies on the common IIDC RDMA definitions being visible to callers.

## Integration Points
It integrates ICE LAN scheduling, DCB QoS, vport/VSI state, MMIO access, and interrupt-vector allocation with the RDMA driver.

## Risks
Qset `teid` is returned by add and required for delete, so lost or stale qset state can leak scheduler resources. QoS arrays are bounded by IEEE TC and DSCP constants; callers must avoid out-of-range indexing. Reset and filter operations can race with netdev/vport teardown if not serialized by the implementation.

## Test/Build Signals
Build signals include ICE RDMA integration users. Runtime tests should cover qset add/delete per TC, reset request paths, VSI filter enable/disable, MSI-X vector allocation/free, and QoS propagation after DCB changes.
