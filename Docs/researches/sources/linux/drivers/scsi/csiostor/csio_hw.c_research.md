# Research: sources/linux/drivers/scsi/csiostor/csio_hw.c

## Purpose

`csio_hw.c` is the core hardware-management module for the Chelsio FCoE driver. It initializes adapter hardware, coordinates firmware discovery/upgrade/configuration, manages the hardware state machine, enables/disables interrupts, handles slow global error interrupts, dispatches firmware/mailbox/dev-loss events, and initializes/exits hardware submodules.

## Important APIs and Data Structures

- Module-level tunables/state include `csio_dbg_level`, `csio_port_mask`, `csio_evtq_sz`, `csio_msi`, and `dev_num`.
- `csio_t5_fcoe_adapters[]` maps adapter type IDs to model and description strings.
- Hardware state functions include `csio_hws_uninit`, `csio_hws_configuring`, `csio_hws_initializing`, `csio_hws_ready`, `csio_hws_quiescing`, `csio_hws_quiesced`, `csio_hws_resetting`, `csio_hws_removing`, and `csio_hws_pcierr`.
- Public lifecycle helpers include `csio_hw_init()`, `csio_hw_start()`, `csio_hw_stop()`, `csio_hw_reset()`, `csio_hw_exit()`, `csio_is_hw_ready()`, and `csio_is_hw_removing()`.
- Firmware and flash helpers include VPD reads, serial flash read/write/erase, firmware version reads, firmware download, firmware compatibility checks, filesystem firmware loading, and configuration-file loading.
- Event queues use `struct csio_evt_msg` entries split between `evt_free_q` and `evt_active_q`, processed by `csio_evtq_worker()`.
- Management timeout state is represented by `struct csio_mgmtm`, its active queue, callback queue, and `mgmt_timer`.
- Interrupt handling uses `struct intr_info` tables with `csio_handle_intr_status()` and per-block handlers for TP, SGE, CIM, ULP, PM, CPL switch, LE, MPS, memory, MA, SMB, NCSI, XGMAC, PL, and PCIe.

## Control Flow

`csio_hw_init()` initializes the hardware state object to uninit, sets locks and lists, reads PCI vendor/device IDs, sets model description, configures chip operations, initializes mailbox/work-request/SCSI-management modules, preallocates firmware event entries, and assigns a device number. `csio_hw_start()` posts `CSIO_HWE_CFG`; the state machine synchronously attempts configuration and initialization, then reports success only if the state reaches ready.

Configuration starts in `csio_hw_configure()`. It validates device readiness and PF identity, reads chip revision and flash parameters, adjusts PCIe completion timeout, sets the memory window, reads firmware version, performs HELLO, reads VPD, checks or upgrades firmware for master PFs, verifies firmware version, loads/uses a firmware configuration file when supported, reads device parameters, validates FCoE capabilities, initializes SGE, and posts `CSIO_HWE_INIT`. Initialization in `csio_hw_initialize()` may issue `FW_INITIALIZE_CMD`, reads FCoE resource info, configures queues, sets port module defaults, enables ports for master PFs, and posts `CSIO_HWE_INIT_DONE`.

Firmware upgrade flow loads the expected firmware image from the filesystem, reads the card firmware header from flash, checks interface compatibility against driver-compiled header expectations, optionally halts firmware, erases flash sectors, writes the image with checksum and first-page safeguards, restarts firmware, and updates cached versions. Configuration-file flow optionally loads a host config file, writes it into firmware-provided memory, or falls back to flash/embedded config, then validates capabilities and marks the driver as using soft parameters.

Ready-state quiesce flow handles reset, firmware download, suspend, PCI remove, and PCI error. It cleans outstanding SCSI I/O, disables interrupts, cancels mailbox activity, stops event queueing, notifies lnodes, flushes pending events, cleans management requests, and then transitions based on the original event. Reset destroys queues and performs a reset before reconfiguration; PCI remove destroys queues and sends BYE; suspend enters quiesced; PCI error waits for slot reset.

Firmware event flow begins in `csio_fwevtq_handler()`, which processes the firmware event ingress queue with `csio_process_fwevtq_entry()`. CPL firmware messages or payloads are copied into event entries, queued, and later processed by `csio_evtq_worker()`. The worker serializes mailbox firmware events, FCoE firmware events, mailbox/error callbacks, and dev-loss callbacks, then returns entries to the free queue.

Slow interrupt handling begins in `csio_hw_slow_intr_handler()`, which reads `PL_INT_CAUSE_A`, filters global interrupt bits, dispatches to per-block handlers, clears processed causes, and reports whether an interrupt was handled. Fatal block-level errors call `csio_hw_fatal_err()`, disabling global SGE operation and hardware interrupts while preserving firmware state for diagnostics.

## Dependencies

- Local csiostor headers provide `struct csio_hw`, chip ops, mailbox APIs, work-request queues, SCSI manager, lnode/rnode notifications, event definitions, firmware constants, and register access macros.
- Chelsio cxgb4 headers are supplied by the Makefile include path and provide T5/T6 register, firmware command, port capability, and chip definitions.
- Kernel PCI, firmware loader, timer, workqueue, list, DMA, delay, and locking APIs are central to operation.
- Firmware files and configuration files are requested at runtime using `request_firmware()`.
- The mailbox module, work-request module, SCSI module, lnode/rnode modules, and chip-specific operations are linked through other csiostor objects in the Makefile.

## Integration Points

- `csio_hw_start()`, `csio_hw_stop()`, `csio_hw_reset()`, `csio_hw_init()`, and `csio_hw_exit()` are called by driver initialization, PCI probe/remove, reset, suspend/resume, and error-recovery paths outside this file.
- FC attribute/vport code calls `csio_is_hw_removing()`, `csio_enqueue_evt()`, and hardware lock-protected helpers.
- Interrupt service code calls `csio_hw_slow_intr_handler()` and `csio_fwevtq_handler()` to process non-data and firmware event queues.
- Mailbox completions and firmware events bridge to `csio_mb_fwevt_handler()` and `csio_fcoe_fwevt_handler()`.
- SCSI and node layers are notified of hardware readiness, stop, reset, and removal with `csio_notify_lnodes()` and SCSI cleanup calls.

## Risks

- Locking is delicate: many firmware and configuration paths run under `hw->lock` but deliberately drop it around sleeps, firmware loading, queue configuration, or completion callbacks.
- Firmware upgrade and flash writes can leave the adapter unusable if interrupted or if force paths are misused; the code uses checksum validation and delayed version write to reduce this risk.
- Master/slave PF coordination depends on HELLO state, PCIE firmware registers, and timeout/retry loops. Changes can break multi-function adapter initialization.
- Event queue shutdown must prevent new firmware events while draining pending work; missed `CSIO_HWF_FWEVT_PENDING` handling can drop or hang events.
- `csio_sge_intr_handler()` invokes `csio_handle_intr_status()` on `SGE_INT_CAUSE3_A` twice, which may affect logging/clearing behavior and should be considered carefully before edits.
- `csio_hw_flash_erase_sectors()` returns zero even after logging a nonzero erase error, which may hide flash erase failures from callers.
- Management cleanup and event flush loops wait up to repeated two-second sleeps; teardown paths can be slow under stuck firmware or outstanding requests.

## Test and Build Signals

- Build requires the full csiostor object set, Chelsio register/firmware headers, PCI, firmware loader, SCSI, and FC attributes.
- Startup signals include successful hardware state transition from uninit to ready, logged firmware revision, successful HELLO, VPD read, FCoE capability validation, queue configuration, and port enable.
- Firmware/configuration tests should cover missing filesystem firmware, incompatible card firmware, firmware upgrade, missing host config fallback to flash/embedded config, bad config checksum, unsupported T6 firmware, and non-master PF waiting.
- Reset/error tests should cover HBA reset retry limits, suspend/resume, PCI error detected/slot reset, PCI remove, mailbox timeout cleanup, event queue drain, and dev-loss event dispatch.
- Interrupt tests should inject or simulate each slow interrupt block, verify fatal/nonfatal classification, cause clearing, and global fatal shutdown behavior.
