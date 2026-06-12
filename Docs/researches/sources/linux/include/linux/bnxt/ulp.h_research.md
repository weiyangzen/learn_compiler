# Research: sources/linux/include/linux/bnxt/ulp.h

## Purpose
This header defines the Broadcom NetXtreme-C/E upper-layer protocol interface used by the Ethernet driver to expose RDMA/RoCE and firmware-control auxiliary devices. It is the shared contract between the core bnxt network driver and upper-layer consumers that need MSI-X vectors, async firmware events, doorbell BAR metadata, and HWRM firmware messaging.

## Important APIs and Data Structures
- `enum bnxt_auxdev_type` identifies auxiliary device classes: RDMA and firmware control.
- `struct bnxt_aux_priv` wraps an `auxiliary_device`, the exported `bnxt_en_dev`, and an allocated id.
- `struct bnxt_msix_entry` carries vector, completion-ring index, and doorbell offset information for ULP interrupt setup.
- `struct bnxt_ulp_ops` is the callback table registered by a ULP. `ulp_async_notifier()` is explicitly non-sleeping because it runs in bottom-half context.
- `struct bnxt_fw_msg` describes firmware command buffers, response storage, and timeout.
- `struct bnxt_ulp` stores the registered ULP handle, RCU-protected ops pointer, async event bitmap, max event id, and requested MSI-X count.
- `struct bnxt_en_dev` is the exported device view: netdev, PCI device, MSI-X table, RoCE capability flags, doorbell BAR sizes and offsets, chip/port identifiers, ULP resources, state, BAR0 mapping, and `en_dev_lock`.
- Resource APIs include `bnxt_get_ulp_msix_num()`, `bnxt_set_ulp_msix_num()`, `bnxt_get_ulp_stat_ctxs()`, and related in-use/default helpers.
- Lifecycle APIs include `bnxt_ulp_stop()`, `bnxt_ulp_start()`, IRQ stop/restart, SR-IOV reconfiguration, aux-device add/delete/init/uninit, `bnxt_register_dev()`, and `bnxt_unregister_dev()`.

## Control Flow
The L2 bnxt driver initializes auxiliary devices and publishes a `bnxt_en_dev`. A ULP registers callbacks through `bnxt_register_dev()`, after which `bnxt_ulp_registered()` checks the RCU ops pointer. During device events, the core driver calls stop/start and IRQ callbacks, forwards async event completions via `bnxt_ulp_async_events()`, and sends ULP firmware messages through `bnxt_send_msg()`. Aux-device id allocation and free wrap the lifecycle of auxiliary-bus children.

## Dependencies
The header includes `linux/auxiliary_bus.h` and depends on kernel networking and PCI types through forward or indirect declarations (`net_device`, `pci_dev`, `bnxt`, `hwrm_async_event_cmpl`). It relies on RCU for the callback pointer, a mutex for operation serialization, and I/O memory annotations for BAR0.

## Integration Points
The primary integration is between the bnxt Ethernet driver, RDMA/RoCE driver, firmware-control auxiliary driver, auxiliary bus, PCI, and firmware HWRM messaging. RoCE resource limits use the MSI-X and statistic-context helpers. Suspend/resume paths can inspect `en_state`, while async events and IRQ restart paths bridge hardware state changes to ULP callbacks.

## Risks
ULP callbacks must respect context restrictions, especially `ulp_async_notifier()` in bottom-half context. `bnxt_ulp_registered()` assumes `edev->ulp_tbl` is valid when `edev` is non-NULL, so initialization ordering matters. MSI-X and statistic-context accounting must remain consistent across PF, VF, NPAR, and SR-IOV cases. RCU updates to `ulp_ops` require correct grace-period discipline in implementations.

## Test/Build Signals
Build coverage comes from bnxt Ethernet, RDMA/RoCE, and auxiliary-bus configurations. Runtime signals include successful auxiliary-device probing, RoCE capability detection, MSI-X allocation counts, async event delivery, firmware command completion, SR-IOV reconfiguration, and clean ULP unregister/driver unload paths.
