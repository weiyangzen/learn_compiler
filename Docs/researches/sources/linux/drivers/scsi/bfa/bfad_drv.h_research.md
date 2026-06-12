# Research: sources/linux/drivers/scsi/bfa/bfad_drv.h

## Purpose
`bfad_drv.h` is the central BFAD driver header. It defines driver identity, configuration defaults, flags, trace IDs, core per-adapter/port/vport/VF data structures, BSG FCXP buffer structures, shared completion wrappers, logging macro, driver lifecycle prototypes, and global module parameters.

## Important APIs/Data Structures
- Driver identity macros: `BFAD_DRIVER_NAME`, `BFAD_DRIVER_VERSION`, `BFAD_PROTO_NAME`, and `BFAD_IRQ_FLAGS`.
- State flags include `BFAD_MSIX_ON`, `BFAD_HAL_INIT_DONE`, `BFAD_DRV_INIT_DONE`, `BFAD_PORT_ONLINE`, `BFAD_RPORT_ONLINE`, `BFAD_EEH_BUSY`, and `BFAD_EEH_PCI_CHANNEL_IO_PERM_FAILURE`.
- `struct bfad_s` is the root object for one PCI function, containing BFA/FCS objects, PCI resources, completions, physical port, memory config, instance number, locks, worker thread, module config, MSI-X table, names, timer, IM pointer, trace/log buffers, debugfs state, AEN queues, and vport list.
- `struct bfad_port_s`, `struct bfad_vport_s`, and `struct bfad_vf_s` model physical/vport/VF lports.
- `struct bfad_fcxp` and `struct bfad_buf_info` support FC ELS/CT pass-through buffer management in `bfad_bsg.c`.
- `struct bfad_hal_comp` wraps a BFA status plus Linux completion for synchronous waits.
- Prototypes cover vport/VF creation, physical port config, driver start/stop, interrupt setup/removal, HAL memory, PCI init/uninit, worker/timer, debugfs, PCI probe/remove, rport wait, and MSI-X handler installation.

## Control Flow
- Probe code allocates and initializes a `struct bfad_s`, configures PCI resources, initializes HAL/FCS, creates the physical port, sets up interrupts, and attaches IM state through functions declared here.
- Port and vport operations move through `struct bfad_port_s` and `struct bfad_vport_s`, carrying `struct bfa_fcs_lport_s` or `struct bfa_fcs_vport_s` objects plus IM-specific `bfad_im_port_s`.
- BSG and debugfs operations reach the adapter through the `bfad_s` graph and share `bfad_lock` for hardware/HAL operations.
- Completion-based commands pass `struct bfad_hal_comp` to BFA APIs, then wait until common callback `bfad_hcb_comp()` completes the operation.

## Dependencies
- Pulls in Linux PCI, DMA, IDR, interrupt, char-device, fs, delay, vmalloc, workqueue, bitops, SCSI, FC transport, BSG FC, and devinfo headers.
- Includes BFA module/FCS/definition headers: `bfa_modules.h`, `bfa_fcs.h`, `bfa_defs_fcs.h`, `bfa_plog.h`, and `bfa_cs.h`.
- Exposes globals defined in other BFAD source files, including module parameters and `bfad_mutex`.

## Integration Points
- Included by `bfad_attr.c`, `bfad_bsg.c`, `bfad_debugfs.c`, and `bfad_im.c`.
- Supplies the object model consumed by SCSI host allocation, FC transport callbacks, BSG command handling, debugfs, interrupt setup, and PCI lifecycle.
- Global module parameters declared here control queue depth, IO resources, MSI-X behavior, debugfs enablement, linkup delay, logging, and FCS/FDMI capabilities.

## Risks
- `struct bfad_s` is a large shared mutable root object; lifetime and lock ownership must be consistent across PCI remove, vport teardown, BSG, debugfs, and SCSI error handling.
- Some flags reuse values in different scopes, such as adapter flags versus port-delete flags; consumers must use the correct field.
- Numerous globals create configuration coupling between module parameters, host templates, HAL memory sizing, and runtime behavior.
- Debugfs state and register-read buffers live in the root object and can be accessed asynchronously.
- Header changes can create wide rebuild and ABI effects because many BFAD files depend on this file.

## Test/Build Signals
- Build coverage should catch struct/prototype drift across all BFAD compilation units.
- Runtime validation should inspect probe/remove, suspend/stop, interrupt mode setup, debugfs init/exit, IM probe/probe_undo, and vport creation/deletion.
- Lockdep and KASAN/KCSAN are useful for validating lifetime and concurrency around `bfad_s`, `bfad_port_s`, and `bfad_fcxp` users.
