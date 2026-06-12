# Research: sources/linux/net/smc/smc_ism.c

## Purpose

`smc_ism.c` implements the SMC-D interface to ISM/DIBS devices. It registers the SMC-D client with DIBS, tracks SMC-D devices, manages VLAN ids and DMBs, handles ISM events and interrupts, supports SMCv2 system EID capability, and exposes SMC-D device state through generic netlink.

## Important APIs/data structures

- Global device list: `smcd_dev_list`, protected by `smcd_dev_list.mutex`.
- Capability state: `smc_ism_v2_capable` and `smc_ism_v2_system_eid`.
- DIBS client objects: `smc_client_ops` and `smc_dibs_client`.
- VLAN APIs: `smc_ism_get_vlan()` and `smc_ism_put_vlan()`.
- DMB APIs: `smc_ism_register_dmb()`, `smc_ism_unregister_dmb()`, `smc_ism_attach_dmb()`, `smc_ism_detach_dmb()`, and `smc_ism_support_dmb_nocopy()`.
- Connection mapping: `smc_ism_set_conn()` and `smc_ism_unset_conn()`.
- Device/event lifecycle: `smcd_register_dev()`, `smcd_unregister_dev()`, `smcd_handle_event()`, `smcd_handle_irq()`, `smc_ism_signal_shutdown()`, `smc_ism_init()`, and `smc_ism_exit()`.
- Netlink entry point: `smcd_nl_get_device()`.

## Control flow

Initialization clears v2 capability, creates a system EID, and registers `smc_dibs_client`. DIBS calls `smcd_register_dev()` for each device. Registration allocates an `smcd_dev`, stores it in DIBS private data, resolves pnetid, checks loopback or reserved VLAN support to mark SMC-Dv2 capable, and inserts the device into `smcd_dev_list` with loopback and no-pnetid devices ordered first.

For a connection, core registers VLAN ids through reference-counted `smc_ism_get_vlan()`, registers receive DMBs through device `register_dmb`, and maps SBA indexes to `struct smc_connection` for interrupt dispatch. IRQ handling finds the connection by DMB number under the device lock and schedules the receive tasklet. Asynchronous DIBS events are copied into an ordered workqueue; software shutdown events terminate matching link groups, and testlink requests are answered through `signal_event()`.

Device unregister marks the device going away, terminates all SMC-D link groups using it, removes it from the global list, destroys its event workqueue, and frees connection mapping memory.

## Dependencies

This file depends on VLAN helpers, spinlocks, mutexes, allocation, `linux/dibs.h`, `smc.h`, `smc_core.h`, `smc_ism.h`, `smc_pnet.h`, and `smc_netlink.h`. s390-specific CPU identification is used for system EID construction under `CONFIG_S390`.

## Integration points

- `smc_core.c` uses SMC-D device, VLAN, DMB, shutdown, and connection mapping APIs.
- DIBS device drivers call the registered add/delete/event/IRQ callbacks.
- `smc_diag.c` uses GID conversion helpers from the header for DMB diagnostics.
- Generic netlink exposes non-loopback SMC-D device metadata through `SMC_NETLINK_GET_DEV_SMCD`.

## Risks

- VLAN add/delete are refcounted under `smcd->lock`; hardware operation failures can leave software and hardware state divergent if not handled carefully.
- IRQ dispatch relies on `sba_idx` indexing into `smcd->conn`; invalid DMB indexes from a device would be dangerous if not constrained by the DIBS layer.
- Event handling allocates work in atomic context; allocation failure silently drops events.
- Device unregister must coordinate with queued events and active link groups; `going_away` suppresses new event handling.
- The emulated-ISM GID comparison differs from native devices because `gid_ext` is significant for emulated devices.

## Test/build signals

- Build with DIBS/ISM support and on non-s390 and s390 configurations to cover EID construction.
- Runtime tests should validate device registration ordering, pnetid reporting, VLAN reference counting, DMB register/unregister, no-copy attach/detach, and SMC-D interrupt receive scheduling.
- Fault tests should cover device removal with active link groups, shutdown software events, testlink responses, and allocation failures in event work creation.
