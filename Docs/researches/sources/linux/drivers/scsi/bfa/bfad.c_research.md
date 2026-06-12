# Research: sources/linux/drivers/scsi/bfa/bfad.c

## Purpose

`bfad.c` is the Linux PCI driver interface module for the QLogic/Brocade BFA Fibre Channel/FCoE SCSI driver. It binds supported PCI devices, loads firmware images, allocates BFA HAL memory, attaches and starts the BFA and FCS layers, configures interrupts, handles probe/remove, processes PCI error recovery, and exposes module parameters that tune driver resources and behavior.

The file is the bridge between Linux kernel PCI/module infrastructure and the BFA/FCS driver core.

## Important APIs and Data Structures

Global module parameters configure host metadata, resource counts, queue sizes, timeouts, logging, IOC recovery, FDMI, MSI-X behavior, debugfs, maximum transfer size, and rport login limits. Firmware globals cache CB, CT, and CT2 firmware images and sizes.

The central runtime object is `struct bfad_s`, allocated in `bfad_pci_probe` and stored as PCI driver data. This file initializes its trace module, AEN queues, PCI BAR mappings, BFA memory info, BFA/FCS objects, physical port, vport lists, locks, state machine, interrupt vectors, timer, and configuration data.

The BFAD driver state machine is implemented by `bfad_sm_uninit`, `bfad_sm_created`, `bfad_sm_initializing`, `bfad_sm_operational`, `bfad_sm_stopping`, `bfad_sm_failed`, and `bfad_sm_fcs_exit`. It reacts to create, init, init success/failure, HAL init failure, stop, FCS exit completion, and exit completion events.

Important public or externally used functions include BFA callbacks (`bfa_cb_init`, `bfad_hcb_comp`), FCS callbacks (`bfa_fcb_lport_new`, `bfa_fcb_rport_alloc`, `bfa_fcb_pbc_vport_create`), memory management (`bfad_hal_mem_alloc`, `bfad_hal_mem_release`), PCI setup/teardown (`bfad_pci_init`, `bfad_pci_uninit`), driver lifecycle (`bfad_drv_init`, `bfad_drv_start`, `bfad_fcs_stop`, `bfad_stop`, `bfad_start_ops`), interrupt handlers, PCI probe/remove, PCI EEH recovery callbacks, module init/exit, and firmware loading helpers.

## Control Flow

Module load begins in `bfad_init`. It logs the driver version, initializes the initiator module, sets supported FC4 roles, propagates IOC auto-recover and rport timeout/login parameters into BFA/FCS globals, and registers `bfad_pci_driver`.

Probe begins in `bfad_pci_probe`. It rejects function numbers that should not be claimed, allocates `struct bfad_s` and tracing state, initializes AEN queues, loads the firmware image matching the ASIC family, enables and maps the PCI device, assigns an instance number, initializes locks and lists, optionally creates debugfs nodes, allocates/attaches HAL memory with `bfad_drv_init`, and sends `BFAD_E_CREATE` into the BFAD state machine.

Driver initialization allocates the BFA memory plan from defaults plus module-parameter overrides, allocates KVA and coherent DMA segments, initializes persistent logging, calls `bfa_attach`, attaches FCS with `bfa_fcs_attach`, and marks the driver initialized. The BFAD state machine then sets up interrupts, starts BFA IOC initialization, optionally installs MSI-X handlers, starts the HAL timer, waits for `bfa_cb_init`, configures the physical port, and transitions into operational or failed states.

Operational startup in `bfad_start_ops` prepares FCS driver info, initializes or updates FCS configuration, allocates the physical SCSI host, probes initiator resources, starts IOC/FCS fabric modules, completes preboot-created vports, waits for remote ports online according to link-up delay policy, and logs device claim.

Interrupt control first asks BFA for an MSI-X vector map. `bfad_setup_intr` attempts MSI-X for supported ASICs unless disabled by module parameter, falls back to INTx on failure, and records flags. `bfad_intx` and `bfad_msix` call the BFA interrupt dispatcher under `bfad_lock`, dequeue completions, process callbacks outside the lock, and then free completion queue entries under the lock.

Removal in `bfad_pci_remove` stops any worker thread, sends `BFAD_E_STOP`, detaches BFA, releases HAL memory, removes debugfs state, removes the instance from the global list, unmaps/disables PCI resources, and frees allocations. State-machine stop handling first exits FCS, then stops IOC, removes interrupts and timers, undoes initiator probe, and unconfigures the physical port.

PCI error recovery uses `bfad_pci_error_detected`, `bfad_pci_mmio_enabled`, `bfad_pci_slot_reset`, and `bfad_pci_resume`. Non-fatal errors suspend IOC and request recovery; frozen channels stop FCS, remove interrupts, stop timers, and request reset; permanent failure defers cleanup to normal remove. Slot reset re-enables PCI, restores state, validates config access, restarts BFA, and resumes normal operation.

Firmware loading is lazy and global per ASIC family. `bfad_load_fwimg` selects CB, CT, or CT2 firmware and calls `bfad_read_firmware` once per image; module exit frees any cached images.

## Dependencies

The file depends on Linux kernel module, PCI, firmware, DMA, interrupt, timer, completion, kthread, list, mutex, spinlock, and SCSI transport infrastructure. It includes `bfad_drv.h`, `bfad_im.h`, `bfa_fcs.h`, `bfa_defs.h`, and `bfa.h`.

It depends on BFA core APIs such as `bfa_attach`, `bfa_detach`, `bfa_iocfc_init`, `bfa_iocfc_start`, `bfa_iocfc_stop`, `bfa_intx`, `bfa_msix`, `bfa_msix_getvecs`, `bfa_msix_init`, `bfa_cfg_get_default`, `bfa_cfg_get_meminfo`, and BFA memory/trace/log helpers.

It depends on FCS and initiator APIs such as `bfa_fcs_attach`, `bfa_fcs_init`, `bfa_fcs_exit`, `bfa_fcs_fabric_modstart`, `bfa_fcs_vport_create`, `bfa_fcs_vport_start`, `bfa_fcs_pbc_vport_create`, `bfad_im_module_init`, `bfad_im_probe`, `bfad_im_probe_undo`, SCSI host allocation/free helpers, and FC vport creation.

## Integration Points

The Linux module interface is defined by `module_init`, `module_exit`, `MODULE_DEVICE_TABLE`, module parameters, and firmware declarations. The PCI integration point is `bfad_pci_driver`, with probe/remove and error handlers.

BFA core integration occurs through callbacks. `bfa_cb_init` completes asynchronous HAL initialization and can wake the BFAD worker after delayed HAL recovery. `bfad_hcb_comp` completes generic HAL commands. FCS integration occurs through lport, rport, and PBC vport callbacks that allocate BFAD-side objects and SCSI hosts.

Interrupt integration is split between Linux IRQ handlers and BFA completion queues. Timer integration uses `bfad_bfa_tmo` to drive BFA timer beats and process completed callbacks at `BFA_TIMER_FREQ`.

Firmware integration uses `MODULE_FIRMWARE` names `cbfw-3.2.5.1.bin`, `ctfw-3.2.5.1.bin`, and `ct2fw-3.2.5.1.bin`, selected by ASIC ID helpers.

## Risks

Probe error unwinding is complex. Each failure label frees only resources initialized before it, so changes to probe ordering must update unwind paths to avoid leaks, stale global instance counts, dangling debugfs state, or unmapped BAR access.

Interrupt setup has multiple modes and partial installation paths. MSI-X handler installation failure frees earlier vectors and disables MSI-X, while setup can fall back to INTx. Incorrect flag handling may leak IRQs or double-free them during remove/error recovery.

Firmware handling has a likely sharp edge: `bfad_read_firmware` calls `release_firmware(fw)` at `out` even when `request_firmware` failed and `fw` may not be initialized. Any change here should preserve correct release semantics.

The BFAD state machine mixes synchronous waits, kthread startup, interrupt setup, timers, and FCS/IOC lifecycle. Races are possible if remove or PCI error recovery arrives during initialization or while callbacks are queued.

PCI error recovery deliberately defers cleanup for permanent failure to the PCI remove path. Changing this could create inconsistent state if remove later operates on already-freed resources.

Module parameters directly affect resource sizing and operational policy. Invalid or extreme values are partially clamped in `bfad_update_hal_cfg` and `bfad_start_ops`, but interactions with firmware limits, memory pressure, and SCSI host setup remain important.

## Test and Build Signals

Build signals include successful compilation of the `bfad` PCI module, no missing firmware declarations, valid PCI error handler signatures, and no type warnings around DMA addresses, IRQ handlers, module parameters, or state-machine callbacks.

Runtime probe signals include firmware image load success, PCI enable and BAR mapping success, coherent DMA allocation success, BFA attach/init completion, interrupt setup in MSI-X or INTx mode, physical SCSI host allocation, FCS fabric start, and final `bfa device claimed` log.

Runtime removal and recovery signals include clean `rmmod` or PCI remove without leaked IRQs/timers/memory, successful fallback from MSI-X to INTx when MSI-X allocation fails, correct handling of missing firmware, successful PCI slot reset recovery, and stable behavior when probe fails at each intermediate allocation/setup step.

Functional signals include base port creation, rport allocation after FCS PLOGI, preboot vport creation, link-up delay behavior, debugfs creation/removal when enabled, and correct propagation of module-parameter resource values into sysfs-visible configuration.
