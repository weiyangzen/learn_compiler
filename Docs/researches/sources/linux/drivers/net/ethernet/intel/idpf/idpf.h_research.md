# Research: sources/linux/drivers/net/ethernet/intel/idpf/idpf.h

## Purpose

This is the central private IDPF driver header. It defines adapter, vport, queue/vector resource, user configuration, capability, register, and helper interfaces shared across the driver.

## Important APIs/Data Structures

- Core state: `enum idpf_state`, `enum idpf_flags`, `enum idpf_vport_state`, `enum idpf_vport_flags`, and `enum idpf_vport_reset_cause`.
- Main structures: `struct idpf_adapter`, `struct idpf_vport`, `struct idpf_netdev_priv`, `struct idpf_vport_config`, `struct idpf_q_vec_rsrc`, `struct idpf_dev_ops`, and `struct idpf_reg_ops`.
- Capability helpers and masks: `enum idpf_cap_field`, `IDPF_CAP_RSS`, `IDPF_CAP_RSC`, checksum capability masks, `idpf_is_cap_ena()`, and `idpf_is_rdma_cap_ena()`.
- Register/MMIO helpers: `idpf_get_mbx_reg_addr()`, `idpf_get_rstat_reg_addr()`, and `idpf_get_reg_addr()`.
- Netdev/vport helpers: `idpf_netdev_to_vport()`, `idpf_netdev_to_adapter()`, lock helpers, queue-model helpers, and feature checks.
- External prototypes for init, service, mailbox, interrupt, ethtool, SR-IOV, IDC, and flow steering paths.

## Control Flow

The header mostly defines data layout and inline helpers. Runtime flow is shaped by the adapter state machine, reset flags, workqueue fields, vport control locks, and callback tables. Inline helpers read negotiated capabilities, translate netdev pointers to driver state, locate MMIO regions, and detect reset conditions.

## Dependencies

It includes Linux PCI, networking, ethtool netlink, GRO, SCTP, AER, IIDC RDMA, `virtchnl2.h`, `idpf_txrx.h`, and `idpf_controlq.h`. Many structures use virtchnl2 negotiated capability layouts and kernel synchronization primitives.

## Integration Points

Nearly all IDPF source files include this header to access `struct idpf_adapter` and `struct idpf_vport`. `idpf_dev.c` fills the `dev_ops` callbacks declared here. Control queue code uses `struct idpf_hw` through `idpf_controlq.h`, which is embedded in `struct idpf_adapter`.

## Risks

Because this header is widely included, structure or inline-helper changes have broad rebuild and ABI-internal effects. `idpf_get_reg_addr()` deliberately calls `BUG()` if an offset is not in a mapped LAN region, so incorrect register-region negotiation can panic. Capability offsets depend on `struct virtchnl2_get_capabilities` layout. Conditional single-queue behavior depends on `CONFIG_IDPF_SINGLEQ` and can affect hot paths.

## Test/Build Signals

Full IDPF build coverage is the main compile signal. Runtime signals include successful virtchnl capability negotiation, reset detection, MMIO region mapping, vector allocation, vport creation, XDP/XSK paths, IDC/RDMA registration, and netdev operations using the helper conversions and locks.
