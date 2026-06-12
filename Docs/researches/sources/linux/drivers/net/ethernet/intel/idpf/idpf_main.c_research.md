# Research: sources/linux/drivers/net/ethernet/intel/idpf/idpf_main.c

## Purpose
`idpf_main.c` is the PCI driver entry point for the IDPF module. It detects PF versus VF devices, initializes adapter-level resources, maps BAR regions needed for mailbox and reset status, creates workqueues, schedules deferred driver-load initialization, and handles PCI remove/shutdown.

## Important APIs/Data Structures
The file defines module metadata, the PCI ID table `idpf_pci_tbl`, and `struct pci_driver idpf_driver`. Important functions are `idpf_get_device_type()`, `idpf_dev_init()`, `idpf_cfg_hw()`, `idpf_probe()`, `idpf_remove()`, and `idpf_shutdown()`.

Adapter setup uses `struct idpf_adapter`, `struct idpf_hw`, device-specific ops initialized by `idpf_dev_ops_init()` or `idpf_vf_dev_ops_init()`, static register region descriptions, reset-register callbacks, and delayed work items for init, service, mailbox, stats, and virtchnl events.

## Control Flow
Probe allocates the adapter, defaults to requested split Tx/Rx queue models, enables the PCI device, requests BAR0, enables PCIe PTM opportunistically, sets a 64-bit coherent DMA mask, sets bus mastering, stores driver data, allocates five workqueues, initializes message level, initializes PF/VF device ops, maps mailbox and reset-status BAR subregions, initializes mutexes and delayed work, initializes reset registers, sets the driver-load hard-reset bit, and queues `vc_event_task`.

Device type detection for class-code matched devices maps the VF admin receive queue low-address register, writes a test value, and treats a successful readback as VF; otherwise it uses PF ops. Remove marks removal in progress, cancels reset work, disables VFs, deinitializes virtchnl core, triggers function reset, tears down the default mailbox, unregisters/frees stale netdevs, destroys workqueues, frees vport configuration/netdev arrays and the virtchnl transaction manager, destroys locks, clears PCI driver data, and frees the adapter. Shutdown cancels service/reset work, deinitializes virtchnl/mailbox state, and sets D3hot on system poweroff.

## Dependencies
This file depends on `idpf.h`, `idpf_devids.h`, `idpf_lan_vf_regs.h`, and `idpf_virtchnl.h`. It uses Linux PCI managed device enablement/resource reservation, DMA mask APIs, workqueues, mutexes, module PCI registration, and optional PCIe PTM.

## Integration Points
`idpf_probe()` is the source of adapter lifetime and schedules the reset/event machinery implemented in `idpf_lib.c`. Device-specific ops selected here determine register mappings, reset operations, mailbox operations, PTP register initialization, and IDC initialization. `idpf_remove()` calls teardown helpers from `idpf_lib.c` and `idpf_virtchnl` paths. `idpf_sriov_configure()` is installed into the PCI driver but implemented in `idpf_lib.c`.

## Risks
Deferred initialization means many resources are partially initialized when probe returns; remove and shutdown must cancel work in the right order. The PF/VF detection routine writes into a mapped BAR location and assumes readback behavior is safe for class-code matched devices. Error unwind must destroy only allocated workqueues; the label order does that but is sensitive to future edits. Remove frees netdevs directly for stale cases, so it must remain coordinated with vport teardown paths to avoid double free.

## Test/Build Signals
Build signals include successful module registration and no unresolved PF/VF device-op symbols. Runtime signals include successful `probe`, creation of workqueues, mailbox/reset BAR mapping, deferred creation of netdevs, clean `remove` under normal load and during reset recovery, VF/PF detection on class-code devices, and clean shutdown transition to D3hot on poweroff.
