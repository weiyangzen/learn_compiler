# Research: sources/linux/drivers/scsi/FlashPoint.c

## Purpose

`FlashPoint.c` contains the BusLogic FlashPoint SCCB Manager, guarded by `CONFIG_SCSI_FLASHPOINT`. Its job is to drive FlashPoint/Harpoon SCSI host adapters for the BusLogic driver: probe and initialize the adapter, translate host requests into SCCBs, manage target negotiation and queues, drive bus-master data transfer, handle SCSI phases, and return completed commands through callbacks.

The file is a combined vendor code drop adapted for Linux. The active implementation is compiled only when FlashPoint support is enabled; otherwise the file contributes external prototypes for the BusLogic-facing functions.

## Important APIs/data structures

- `struct sccb_mgr_info` is the adapter information block filled during probe. It carries I/O base address, host SCSI ID, firmware revision, per-target negotiation bitmaps, feature flags, card model, and BIOS translation data.
- `struct sccb` is the manager command block. It overlaps with BusLogic CCB layout through wrappers near the end of the file and stores CDB bytes, data/sense pointers, target/lun, host and target status, callback, transfer accounting, queue links, tag, and internal SCSI phase/message state.
- `struct sccb_mgr_tar_info` stores per-card/per-target state: select queue head/tail, LUN busy map, disconnect queue indices, tag queue count, EEPROM-derived negotiation settings, sync register value, and target status flags.
- `struct sccb_card` stores per-adapter runtime state: current SCCB, `sccb_mgr_info`, I/O port, command and disconnect queue counters, scan index, global flags, host ID, optional NVRAM pointer, and disconnect queue table.
- Static global tables include `FPT_sccbMgrTbl[MAX_CARDS][MAX_SCSI_TAR]`, `FPT_BL_Card[MAX_CARDS]`, `FPT_scamInfo[MAX_SCSI_TAR]`, and `FPT_nvRamInfo[MAX_MB_CARDS]`.
- The BusLogic-facing API is the seven-function set `FlashPoint_ProbeHostAdapter`, `FlashPoint_HardwareResetHostAdapter`, `FlashPoint_ReleaseHostAdapter`, `FlashPoint_StartCCB`, `FlashPoint_AbortCCB`, `FlashPoint_InterruptPending`, and `FlashPoint_HandleInterrupt`.
- Inline wrappers `FlashPoint__*` convert BusLogic-visible `struct fpoint_info` and `struct blogic_ccb` arguments to the internal SCCB manager structures while avoiding type conflicts.

## Control flow

Probe starts in `FlashPoint_ProbeHostAdapter()`. It validates Harpoon vendor/device registers, initializes global tables once, detects prior BIOS/chip initialization, reads NVRAM or EEPROM settings, fills the adapter info block, configures termination, extracts BIOS translation data from ARAM, initializes the phase dispatch table, and marks the adapter present.

Hardware reset continues in `FlashPoint_HardwareResetHostAdapter()`. It finds or allocates a `struct sccb_card`, initializes bus-master and crossbow hardware, programs host SCSI ID and parity/termination, optionally resets the SCSI bus, applies global behavior flags, initializes per-target disconnect and negotiation state, and marks the SCCB manager present in the hardware semaphore.

Command submission enters through `FlashPoint_StartCCB()`. It validates target/lun, initializes manager fields with `FPT_sinits()`, marks the manager active, handles BIOS or interrupt-disabled windows by queueing, and otherwise either starts immediate selection with `FPT_ssel()` or queues the SCCB by target/LUN constraints.

Interrupt handling is centered in `FlashPoint_HandleInterrupt()`. It disables manager interrupts, samples bus-master extended status, loops over relevant Harpoon interrupt bits, and dispatches exceptional interrupts, command completion, target disconnect, reselection, data phase start, unknown/program-halt cases, transfer count zero, bus free, and tickle events. When work remains it searches queues and starts another selection.

SCSI phase control uses `FPT_phaseDecode()` and `FPT_s_PhaseTbl`. Data-in/out phases call `FPT_dataXferProcessor()` to start normal or scatter/gather bus-master transfers. Command, status, message-out, message-in, illegal, FIFO-check, and bus-free helpers advance automation or recover state.

Negotiation and message handling are implemented by `FPT_sdecm()`, `FPT_shandem()`, `FPT_sisyncn()`, `FPT_stsyncn()`, `FPT_sisyncr()`, `FPT_siwidn()`, `FPT_stwidn()`, `FPT_siwidr()`, and `FPT_sssyncv()`. They handle message reject, synchronous transfer negotiation, wide negotiation, target reset/abort messages, and sync register programming.

Queueing is handled by `FPT_queueAddSccb()`, `FPT_queueSearchSelect()`, `FPT_queueSelectFail()`, `FPT_queueDisconnect()`, `FPT_queueFindSccb()`, `FPT_queueCmdComplete()`, `FPT_queueFlushSccb()`, and `FPT_queueFlushTargSccb()`. Completion computes final status, restores auto-sense CDBs, updates residuals when requested, powers down green-PC adapters when idle, clears disconnect slots, invokes the SCCB callback, and requests another queued command.

## Dependencies

- Kernel port I/O primitives are used through local macros wrapping `inb`, `inw`, `inl`, `outb`, `outw`, and `outl`.
- SCSI protocol constants and messages such as `COMMAND_COMPLETE`, `MESSAGE_REJECT`, `EXTENDED_SDTR`, `EXTENDED_WDTR`, `REQUEST_SENSE`, `SAM_STAT_CHECK_CONDITION`, and CDB opcodes are expected from the surrounding BusLogic/SCSI include context.
- The wrapper boundary depends on BusLogic-visible `struct fpoint_info`, `struct blogic_ccb`, and `struct blogic_sg_seg` definitions from the including driver context.
- The code is selected by `CONFIG_SCSI_FLASHPOINT`, which is configured in `Kconfig` as an add-on to `SCSI_BUSLOGIC`.
- It assumes PCI I/O-port mapped FlashPoint/Harpoon hardware registers and EEPROM/NVRAM layout defined by the many `hp_*`, `EE_*`, and model constants in this file.

## Integration points

- The BusLogic driver calls the seven `FlashPoint_*` entry points for probe, reset, release, CCB start/abort, interrupt polling, and interrupt service.
- `Kconfig` exposes this code as `SCSI_FLASHPOINT`, dependent on `SCSI_BUSLOGIC && PCI && HAS_IOPORT`; the help text states FlashPoint support is part of the BusLogic driver.
- `Makefile` builds `BusLogic.o` for `CONFIG_SCSI_BUSLOGIC`, with no separate `FlashPoint.o`, so this file is intended to be included or compiled through the BusLogic driver path rather than linked as an independent object.
- Completion is callback based via `SccbCallback`, making the SCCB manager a lower-level engine beneath the Linux SCSI host driver.
- Scatter/gather integration uses BusLogic SG entries pointed to by `DataPointer`; residual commands rewrite `DataLength` to the remaining byte count.

## Risks

- The file is hardware-register heavy and contains many busy-wait loops without scheduler interaction; incorrect status assumptions can hang interrupt or reset paths.
- Several casts reinterpret external BusLogic structures as internal SCCB manager structures. Layout drift between `struct blogic_ccb`/`struct fpoint_info` and the internal definitions would corrupt command processing.
- Queue, tag, LUN, and disconnect accounting are hand-maintained across interrupt, abort, reset, and completion paths; missed counter or slot updates can leak commands or complete the wrong SCCB.
- Scatter/gather pointer arithmetic is subtle and uses element-size constants plus casts to `struct blogic_sg_seg`; off-by-one errors affect residuals and restart after `RESTORE_POINTERS`.
- Error recovery touches bus-master abort, SCSI reset, target reset, renegotiation, and queue flushing; behavior depends on precise Harpoon timing and may be difficult to validate without real hardware.
- `MAX_CARDS`, `MAX_SCSI_TAR`, `MAX_LUN`, and `QUEUE_DEPTH` are fixed static limits; invalid target/lun submission is rejected, but stale hardware or NVRAM data still has to fit those assumptions.

## Test/build signals

- A build with `CONFIG_SCSI_BUSLOGIC=y|m` and `CONFIG_SCSI_FLASHPOINT=y` should compile this implementation and its BusLogic wrapper types without type or layout conflicts.
- A build with `CONFIG_SCSI_FLASHPOINT=n` should see only the external prototypes from the `#else` branch and should not compile the SCCB manager body.
- Useful compile diagnostics include undefined SCSI message/opcode constants, missing BusLogic structures, and pointer-cast or packed-layout warnings around the inline wrappers.
- Runtime signals are hardware-specific: successful probe returns `0`, reset returns a non-`FAILURE` card handle, `FlashPoint_InterruptPending()` reflects `INT_ASSERTED`, and completions invoke the SCCB callback with `SCCB_SUCCESS`, `SCCB_ERROR`, or `SCCB_ABORT`.
- No standalone tests are present in the listed file; validation is mainly kernel build coverage plus BusLogic/FlashPoint hardware or emulator exercise of probe, reset, queued I/O, abort, reset, disconnect/reselect, and residual paths.
