# Research: sources/linux/drivers/scsi/qla2xxx/qla_nx.c

## Purpose
`qla_nx.c` implements the qla2xxx ISP82xx/8xxx "NX" hardware support layer. It provides CRB/MMIO window translation, flash and firmware loading, PCI/doorbell setup, ring initialization, interrupt handling, inter-driver coordination state handling, reset/quiesce workflows, watchdog checks, FCoE context reset, option ROM read/write, minidump capture, and beacon control for 82xx-class adapters, with some branches delegating to 8044-specific helpers.

## Important APIs/Data Structures
- Register/window access: `qla82xx_rd_32()`, `qla82xx_wr_32()`, `qla82xx_idc_lock()`, `qla82xx_idc_unlock()`, CRB transform tables, `crb_128M_2M_map`, and memory read/write helpers.
- PCI and ring setup: `qla82xx_iospace_config()`, `qla82xx_pci_config()`, `qla82xx_reset_chip()`, `qla82xx_config_rings()`, `qla82xx_start_iocbs()`, and `qla82xx_init_flags()`.
- Firmware and flash APIs: `qla82xx_start_firmware()`, `qla82xx_load_risc()`, `qla82xx_read_optrom_data()`, `qla82xx_write_optrom_data()`, firmware blob/URI parsing helpers, ROM lock helpers, and flash protect/erase/write helpers.
- Interrupt APIs: `qla82xx_intr_handler()`, `qla82xx_msix_default()`, `qla82xx_msix_rsp_q()`, `qla82xx_poll()`, `qla82xx_enable_intrs()`, `qla82xx_disable_intrs()`, and `qla82xx_mbx_completion()`.
- IDC/reset APIs: `qla82xx_device_state_handler()`, `qla82xx_abort_isp()`, `qla82xx_set_reset_owner()`, `qla8xxx_dev_failed_handler()`, `qla82xx_fcoe_ctx_reset()`, `qla2x00_wait_for_fcoe_ctx_reset()`, and `qla82xx_chip_reset_cleanup()`.
- Diagnostics: `qla82xx_watchdog()`, `qla82xx_read_temperature()`, `qla82xx_md_prep()`, `qla82xx_md_collect()`, `qla82xx_md_free()`, `qla82xx_fw_dump()`, and many minidump entry processors.

## Control Flow
MMIO access begins by translating 128 MB CRB or memory addresses into the adapter's 2 MB PCI aperture. Directly mapped ranges are returned immediately; indirect ranges acquire CRB window locks, program the window register, read back for posting, access the target register, and release the semaphore. Memory reads and writes select DDR/QDR/OCM windows, use direct ioremap for unsupported boundaries, or use MIU test-agent registers for aligned 16-byte operations.

Firmware startup initializes CRB state from flash, tries loading firmware from adapter flash unless policy forces blob loading, validates either classic or unified ROM image blobs, writes bootloader/firmware into adapter memory, sets CAMRAM readiness magic, releases reset, and waits for command and receive PEG state transitions. `qla82xx_load_risc()` routes 82xx adapters through `qla82xx_device_state_handler()` and 8044 adapters through their corresponding state machine.

The IDC state machine uses hardware semaphores and CRB state registers to coordinate multiple PCI functions. On cold state it bootstraps firmware and sets ready. On need-reset it aborts local I/O, marks reset readiness, optionally collects a minidump, waits for other active functions, and forces cold/reinit. On need-quiescent it blocks I/O, acknowledges quiescence, waits for peers, and transitions to quiescent or ready on timeout. Failed state disables the board, aborts commands, and marks all devices lost.

Interrupt handling differs for legacy and MSI-X. Legacy code validates interrupt vector/state, clears target status, then dispatches host status types to mailbox completion, async event handling, or response queue processing. MSI-X default handles mailbox/async/response status, while MSI-X response-queue handler directly processes responses. Poll mode mirrors the same host-int/status dispatch without IRQ return semantics.

Watchdog flow polls device state, temperature, heartbeat, and halt registers. It schedules ISP abort, quiesce, or unrecoverable flags, logs PEG halt details, clears pending mailbox commands when firmware hangs, and sets the firmware-hung flag. Reset cleanup attempts graceful command aborts when firmware is alive and waits for pending commands before deeper reset handling.

Minidump collection validates a firmware template checksum and capture mask, iterates template entries, and dispatches each entry to CRB, OCM, mux, cache, queue, ROM, or memory processors. Successful capture stores data in `ha->md_dump`, marks `fw_dumped`, and posts a firmware dump uevent.

## Dependencies
- Includes `qla_def.h` plus Linux delay, PCI, rate-limit, vmalloc, 64-bit IO, and SCSI TCQ headers.
- Depends on many qla2xxx shared helpers for firmware request, mailbox commands, NVRAM config, loop resync, command abort/wait, response queue processing, IRQ setup, minidump template retrieval, and 8044-specific register/state helpers.
- Depends on hardware constants and structures defined in qla2xxx headers for CRB offsets, ROM/flash opcodes, PEG states, IDC states, minidump template entries, request/response queues, and device flags.

## Integration Points
- Supplies ISP82xx operation hooks used by the common qla2xxx probe, reset, interrupt, firmware, option-ROM, and diagnostic paths.
- Bridges PCI BAR mapping and qla request/response queues through `ha->nx_pcibase`, `ha->iobase`, `nxdb_*` doorbell pointers, and `init_cb_81xx`.
- Coordinates with other PCI functions through shared CRB driver-active, driver-state, device-state, IDC version, and hardware semaphore registers.
- Integrates firmware dump lifecycle with driver uevents, vmalloc/dma-coherent buffers, and the broader qla firmware dump retrieval path.
- Integrates with SCSI mid-layer by blocking/unblocking requests during flash writes, resets, quiesce, firmware dump, and FCoE context reset.

## Risks
- Address translation and window locking are highly hardware-specific; incorrect CRB map entries, missing locks, or skipped readbacks can corrupt unrelated registers.
- Flash update paths erase and rewrite sectors after unprotecting flash; interruption or bad bounds can damage option ROM/firmware contents.
- Firmware loading has multiple image formats and fallback paths; validation mistakes can boot incompatible firmware or reject valid firmware.
- IDC state handling coordinates multiple functions with timeouts. A stale active bit, lock leak, or incorrect owner decision can leave all functions waiting or repeatedly resetting.
- Watchdog false positives can force abort/reset and data-path disruption; false negatives can leave hung firmware with pending mailbox commands.
- Minidump processing walks firmware-provided templates and writes into preallocated buffers; checksum, capture-size, and entry-size validation are critical to avoid buffer misuse.
- Several paths explicitly branch to 8044 helpers, so 82xx changes can accidentally alter mixed-family behavior.

## Test/Build Signals
- Compile coverage should include 82xx and 8044 qla2xxx configurations so cross-family branches and helper prototypes type-check.
- Hardware bring-up signals include PCI BAR mapping logs, CRB init values found, firmware loaded from flash/blob, command/receive PEG initialization success, and device state transitions to ready.
- Runtime validation should cover mailbox completion interrupts, async events, response queue interrupts, poll mode, watchdog heartbeat failure, device need-reset and need-quiescent states, FCoE context reset, option ROM read/write, firmware dump/minidump allocation and collection, temperature panic handling, and beacon on/off mailbox commands.
