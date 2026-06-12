# Research: sources/linux/drivers/scsi/initio.c

## Purpose
Implements the Linux low-level SCSI host driver for Initio INI-9X00U/UW PCI SCSI adapters. The file owns PCI probe/remove, host-adapter initialization from serial EEPROM, SCSI command block construction, scatter/gather DMA mapping, command queueing, interrupt handling, Tulip/Jasmin register sequencing, SCSI phase/message negotiation, command completion, abort/reset recovery, and BIOS geometry reporting.

## Important APIs/Data Structures
Driver entry points are registered through `initio_pci_driver` and `initio_template`. Important callbacks include `initio_probe_one`, `initio_remove_one`, `i91u_queuecommand_lck` via `DEF_SCSI_QCMD`, `i91u_bus_reset`, `i91u_biosparam`, `i91u_intr`, and `i91uSCBPost`.

The main runtime structures are `struct initio_host`, `struct scsi_ctrl_blk`, `struct target_control`, `struct sg_entry`, `NVRAM`, and per-command `struct initio_cmd_priv` from `initio.h`. `initio_host` stores the I/O base, IRQ, SCSI ID, per-target negotiation state, SCB lists, active command, spinlocks, and PCI device. `scsi_ctrl_blk` is the driver's firmware-facing command block, including target/lun, CDB, transfer lengths, SG list, sense pointer, status fields, tag fields, and completion callback.

Important static data includes `i91udftNvRam`, the default EEPROM image, `i91unvram`/`i91unvramp`, the shared EEPROM decode buffer, and `initio_rate_tbl`, the synchronous transfer period table. SCB status flags (`SCB_RENT`, `SCB_PEND`, `SCB_BUSY`, `SCB_DONE`), transfer flags (`SCF_SG`, `SCF_DIN`, `SCF_DOUT`, `SCF_SENSE`), host status values, and SCSI phase/register constants are defined in the paired header.

## Control Flow
Probe starts in `initio_probe_one`: enable the PCI device, read BIOS segment metadata, require a 32-bit DMA mask, allocate `Scsi_Host`, reserve the 256-byte I/O port window, allocate an SCB array, initialize host queues and locks, call `initio_init`, request the shared IRQ, add the SCSI host, and scan for devices. Removal reverses the host registration, IRQ, I/O region, host allocation, and PCI enablement.

Initialization in `initio_init` reads EEPROM through `initio_read_eeprom`, derives maximum targets, SCSI ID, parity, termination, per-target flags, BIOS geometry, and queue counters, resets the chip, programs SCSI ID/configuration/timeouts, optionally resets the SCSI bus, then enables Tulip SCSI interrupts. The EEPROM layer bit-bangs the serial EEPROM through `TUL_NVRAM`, verifies `INI_SIGNATURE` and checksum, and rewrites defaults with `initio_se2_update_all` if stored contents are invalid.

Normal I/O starts when `i91u_queuecommand_lck` allocates an SCB from the available list, `initio_build_scb` maps sense and data buffers, fills CDB/target/tag/SG fields, and `initio_exec_scb` appends it to the pending queue. If the adapter semaphore is free, `initio_exec_scb` temporarily masks hardware interrupts, runs `tulip_main`, and unmasks interrupts.

`tulip_main` repeatedly calls `tulip_scsi`, drains completed SCBs from the done queue, handles queue-full tag throttling, performs automatic REQUEST SENSE on check condition when sense is enabled, posts final completions, and starts more pending work unless hardware or an active command requires waiting for an interrupt. `tulip_scsi` services pending hardware interrupts first, dispatching bus reset, reselection, timeout, disconnect, and function-complete events. If no command is active, it selects the next eligible pending SCB, programs target registers, negotiates WDTR/SDTR if needed, and issues the appropriate selection command.

The SCSI phase state machine is driven by `initio_next_state`. States 1 and 2 complete selection and attention handling, move SCBs from pending to busy, and send identify/tag/negotiation bytes. State 3 sends the CDB or handles early message/status phases. State 4 starts data transfer or handles no-data/status/message transitions. State 5 reconciles DMA completion, residual counts, partial SG progress, and phase changes. State 6 handles post-data status/message or pads unexpected overrun data. State 7 drains FIFO residue. State 8 performs a bus device reset.

Data transfers are initiated by `initio_xfer_data_in` and `initio_xfer_data_out`, which program SCSI counters, DMA counters, DMA address or SG-list address, issue `TAX_X_*` or `TAX_SG_*`, set `next_state` to 5, and return to wait for an interrupt. `wait_tulip`, `initio_wait_disc`, and `initio_wait_done_disc` are synchronous polling helpers used by phase/message transitions and polled commands.

Message handling is split across `initio_msgin`, `initio_msgin_extend`, `initio_msgin_sync`, `wdtr_done`, `initio_sync_done`, `initio_msgout_reject`, `initio_msgout_abort_targ`, and `initio_msgout_abort_tag`. It accepts common messages, rejects unknown messages, handles disconnect and command-complete, negotiates synchronous and wide transfers, and sends abort messages when reselection cannot be matched to a valid busy SCB.

Completion flows through `i91uSCBPost`, which translates driver host status into SCSI midlayer result codes, unmaps DMA resources through `i91u_unmap_scb`, calls `scsi_done`, and returns the SCB to the available list. Error recovery paths include `initio_abort_srb`, `int_initio_busfree`, `int_initio_scsi_rst`, `int_initio_resel`, `int_initio_bad_seq`, `initio_bad_seq`, `initio_post_scsi_rst`, and `i91u_bus_reset`.

## Dependencies
This file depends directly on Linux module, PCI, interrupt, I/O port, DMA mapping, spinlock, jiffies, delay, slab, and SCSI midlayer headers. It uses PIO accessors from `asm/io.h`, SCSI constants and helpers from `scsi/scsi*.h`, PCI device IDs, `scsi_host_template`, `scsi_cmnd`, `scsi_device`, `scsi_dma_map`, `scsi_for_each_sg`, `scsi_done`, and `DEF_SCSI_QCMD`.

The paired `initio.h` supplies all Tulip/Jasmin register offsets, bit masks, SCSI message/control constants, NVRAM layout, SCB/host/target structures, and command-private accessor. Runtime behavior depends on real Initio/Domex PCI hardware exposing the expected I/O-port register map, serial EEPROM format, interrupt semantics, and 32-bit DMA addressing.

Optional compile-time behavior is controlled by debug macros such as `DEBUG_i91u`, `DEBUG_QUEUE`, `DEBUG_STATE`, `DEBUG_BIOSPARAM`, `CHK_PARITY`, and architecture-sensitive layout under `ALPHA`.

## Integration Points
Kernel integration is through the PCI driver table for Initio and Domex device IDs, `module_pci_driver`, the SCSI host template, shared IRQ registration, and PCI driver data storing the `Scsi_Host`. The SCSI midlayer calls the queue, bus reset, and BIOS geometry hooks; completions return through `scsi_done`.

Hardware integration is the I/O-port register contract defined by `initio.h`: selection commands are written to `TUL_SCmd`, phases and interrupts are read from `TUL_SStatus*` and `TUL_SInt`, DMA is controlled through `TUL_X*` registers, SCSI FIFO accesses use `TUL_SFifo`, and EEPROM access toggles `TUL_NVRAM` under `TUL_GCTRL_EEPROM_BIT`.

The file also integrates with per-command DMA metadata through `initio_priv(cmd)`. Sense-buffer mappings and SG-list mappings are saved in `struct initio_cmd_priv` and released only in `i91u_unmap_scb`, so the build-time `cmd_size` contract in `initio_template` is part of the driver ABI.

## Risks
The highest-risk code is the hand-written SCSI phase state machine. It assumes precise hardware phase transitions, uses many busy waits with no timeout, and resets the bus on unexpected phases. A stuck controller or missing interrupt can spin in `wait_tulip`, EEPROM write completion loops, DMA abort loops, or reset waits.

Queue ownership is subtle: SCBs move between available, pending, busy, done, and active states, while `act_tags`, `max_tags`, and per-target `TCF_BUSY` gate dispatch. Incorrect unlinking or active-state transitions can double-complete, leak, or orphan commands. `initio_bus_device_reset` releases the active reset SCB before using `scb->target`, which is safe only because `initio_release_scb` does not free memory.

DMA handling is legacy and 32-bit oriented. The code requires a 32-bit DMA mask, casts DMA addresses into `u32`, maps the internal SG list separately, and has a `BUG_ON` for negative `scsi_dma_map` results rather than graceful error handling. It sets `sg_tablesize` to `TOTAL_SG_ENTRY` at runtime but the template advertises `SG_ALL`, so the runtime override is important.

EEPROM access uses global `i91unvram` state and is documented as non-reentrant. `initio_init` must remain single-threaded for the adapter. Invalid EEPROM contents cause default data to be written back to hardware, which is operationally significant.

There are resource-lifetime concerns: `initio_remove_one` does not free `s->scb`, while probe failure paths do free it. Any analysis or modernization should verify whether this is an intentional historical omission or a memory leak in module unload.

## Test/Build Signals
Build signals include successful compilation of `initio.c` with `initio.h`, no missing SCSI midlayer APIs, no section or module metadata conflicts, and command-private storage sized by `.cmd_size = sizeof(struct initio_cmd_priv)`. Warnings worth tracking include pointer-to-`u32` DMA truncation on non-32-bit paths, unchecked DMA map failures, and duplicate `MODULE_LICENSE` declarations.

Runtime signals require hardware or emulation. Probe should reserve the I/O region, allocate SCBs, read or repair EEPROM, print PCI base/IRQ/BIOS/SCSI ID, request IRQ, register the SCSI host, and scan targets. Command tests should cover no-data commands, inbound and outbound SG DMA, tagged and untagged queueing, check-condition auto REQUEST SENSE, queue-full tag throttling, selection timeout, disconnect/reselect, SDTR and WDTR negotiation, bus reset, device reset, and module removal.

Fault-injection or hardware-debug tests should specifically watch for infinite busy waits, correct DMA unmapping on all completions, no double completion after reset/abort, recovery from unexpected bus free, and cleanup of allocated SCB memory on remove.
