# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb3/cxgb3_ctl_defs.h

## Purpose

`cxgb3_ctl_defs.h` defines control operation IDs and data payloads used by T3 offload clients to query or configure lower-layer driver resources. It is a contract between `cxgb3` and upper-layer protocols such as iSCSI and RDMA.

## Important APIs/data structures

The operation enum includes generic queries such as `GET_MAX_OUTSTANDING_WR`, `GET_TX_MAX_CHUNK`, `GET_TID_RANGE`, `GET_STID_RANGE`, `GET_RTBL_RANGE`, `GET_L2T_CAPACITY`, `GET_MTUS`, `GET_WR_LEN`, `GET_IFF_FROM_MAC`, `GET_DDP_PARAMS`, `GET_PORTS`, `GET_RX_PAGE_INFO`, `GET_ISCSI_IPV4ADDR`, and `GET_EMBEDDED_INFO`. It also includes iSCSI and RDMA operations such as `ULP_ISCSI_GET_PARAMS`, `ULP_ISCSI_SET_PARAMS`, `RDMA_GET_PARAMS`, `RDMA_CQ_OP`, `RDMA_CQ_SETUP`, `RDMA_CQ_DISABLE`, `RDMA_CTRL_QP_SETUP`, `RDMA_GET_MEM`, and `RDMA_GET_MIB`.

Payload structures include `tid_range`, `mtutab`, `iff_mac`, `iscsi_ipv4addr`, `ddp_params`, `adap_ports`, `ulp_iscsi_info`, `rdma_info`, `rdma_cq_op`, `rdma_cq_setup`, `rdma_ctrlqp_setup`, `ofld_page_info`, and `ch_embedded_info`.

## Control flow

The header has no executable control flow. Control flow is implied by callers passing one of the enum operation IDs and an appropriately typed payload to the lower-layer control interface, which fills or consumes the structure fields.

## Dependencies

The header forward declares `struct net_device` and `struct pci_dev`, uses fixed-width and endian-aware kernel types such as `u16`, `u8`, `u32`, and `__be32`, and is protected by `_CXGB3_OFFLOAD_CTL_DEFS_H`.

## Integration points

The definitions integrate `cxgb3` with offload stack components. TID/STID/route/L2T queries support connection management; MTU and page information support protocol segmentation and DDP; iSCSI and RDMA payloads expose adapter memory windows, queues, doorbells, and PCI device identity.

## Risks

These structures are cross-module ABI-like contracts inside the kernel driver stack. Field size or semantic changes can break upper-layer protocols even if the driver still compiles. Pointer fields require same-kernel address-space use and are not safe as external user ABI. RDMA memory bounds and doorbell addresses must be accurate to avoid memory corruption.

## Test/build signals

Build validation comes from all offload users compiling against the same operation IDs and payload structures. Runtime signals include successful offload device registration, valid TID/STID ranges, correct MTU and page information, iSCSI parameter exchange, RDMA CQ setup/disable operations, and firmware/TP version reporting through `ch_embedded_info`.
