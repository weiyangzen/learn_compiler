# Research: sources/linux/drivers/scsi/initio.h

## Purpose
Defines the hardware, protocol, and in-memory data contracts used by the Initio INI-9X00U/UW SCSI host driver. The header maps Tulip/Jasmin PCI, SCSI, DMA, interrupt, EEPROM, and control registers; defines command, status, phase, negotiation, and error bits; describes serial NVRAM layout; and declares the driver's SCB, target, host, SG, and command-private structures.

## Important APIs/Data Structures
`i91u_config` is a small base/IRQ pair for adapter configuration. `struct sg_entry` is the two-field hardware SG descriptor containing a 32-bit data pointer and length. `struct scsi_ctrl_blk` is the central driver command block, with queue linkage, state, mode, SG progress, transfer lengths, DMA-visible addresses, opcode, flags, target/lun, CDB bytes, sense pointer, callback, SCSI command pointer, and an inline `TOTAL_SG_ENTRY` SG table.

`struct target_control` records per-target flags, negotiated period/register state, driver flags, and BIOS geometry heads/sectors. `struct initio_host` records adapter identity, register base, BIOS address, IRQ, SCSI ID, max targets, active phase/status bytes, message buffer, SCB queues, active target/SCB, tag accounting arrays, per-target controls, spinlocks, and the `pci_dev`.

`NVRAM_SCSI` and `NVRAM` describe the 64-byte serial EEPROM image, including signature, model, BIOS configuration, two channel configuration blocks, per-target target flags, reserved bytes, and checksum. `struct initio_cmd_priv` stores DMA addresses for the autosense buffer and mapped internal SG list; `initio_priv` retrieves this private area from a `struct scsi_cmnd`.

Important constants include `TOTAL_SG_ENTRY`, `MAX_SUPPORTED_ADAPTERS`, `MAX_OFFSET`, `MAX_TARGETS`, all `TUL_*` register offsets, `TSC_*` SCSI command/control bits, `TSS_*` SCSI status and interrupt bits, `DATA_OUT`/`DATA_IN`/`CMD_OUT`/`STATUS_IN`/`MSG_OUT`/`MSG_IN` phase codes, `TAX_*` DMA commands, `SCB_*` queue states, `SCF_*` transfer flags, `TCF_*` target flags, `HCC_*` host configuration bits, `HCF_*` expected-disconnect flags, EEPROM defaults, and legacy SCSI abort/reset return codes.

## Control Flow
This header does not execute logic by itself. Its definitions drive the control flow in `initio.c` by giving symbolic names to hardware phases, interrupt causes, state flags, and queue ownership. SCBs start with allocation status, are marked pending, become selected/busy during hardware selection, and eventually become done before release. The `next_state`, `phase`, `jsstatus*`, and `jsint` fields bridge hardware interrupt decoding into the driver's phase-state machine.

Register definitions organize the hardware flow: PCI configuration offsets identify the device and base address, SCSI sequencer registers handle selection, message, CDB, status, FIFO, and phase transitions, DMA registers handle address/count/command/status, and global/EEPROM registers gate NVRAM access. Command and status bit definitions let the C file express Tulip operations such as select with ATN, command complete, FIFO transfer, DMA transfer, abort DMA, reset chip, reset bus, message accept, and reselection.

The NVRAM structures define how initialization flows from EEPROM bytes into `initio_host` and `target_control`: channel SCSI ID and config become host SCSI ID, parity, termination, and reset policy, while per-target bytes become disconnect, sync, wide-negotiation, geometry, and spin-up policy.

## Dependencies
The header includes `linux/types.h` and uses Linux integer typedefs such as `u8`, `u16`, and `u32`. Near the end it refers to `dma_addr_t`, `struct scsi_cmnd`, and `scsi_cmd_priv`, so it relies on users including Linux DMA and SCSI command declarations before or alongside this header. In practice `initio.c` includes the needed Linux and SCSI headers before `initio.h`.

Most constants are tightly coupled to Initio Tulip/Jasmin hardware semantics and SCSI protocol message/status values made available by the SCSI headers included by the C file. The structures are layout-sensitive because some fields appear to mirror firmware or hardware command-block layouts; the `ALPHA` conditional changes the reserved area in `struct scsi_ctrl_blk`.

## Integration Points
`initio.c` consumes nearly every definition in this header. Probe and initialization use `NVRAM`, `INI_SIGNATURE`, `NCC1_*`, `NTC_*`, `HCC_*`, and target/host structures. Queueing and completion use `struct scsi_ctrl_blk`, `SCB_*`, `SCF_*`, host status codes, target status codes, and `initio_priv`. Interrupt and state handling use `TUL_*`, `TSS_*`, `TSC_*`, SCSI phase constants, `HCF_*`, and DMA commands.

The SCSI midlayer integration point is `struct initio_cmd_priv` plus `initio_priv`, which assumes the host template allocates enough command-private storage. The hardware integration point is the register namespace: every `inb`, `outb`, `inl`, and `outl` in the C file combines `initio_host.addr` with offsets from this header.

NVRAM integration ties the driver to the EEPROM's exact byte layout. The default image in `initio.c` must match the `NVRAM` and `NVRAM_SCSI` structures here, including signature and checksum behavior.

## Risks
The header encodes legacy hardware layout assumptions with 32-bit physical/DMA addresses in `struct sg_entry` and `struct scsi_ctrl_blk`. That is consistent with the driver's 32-bit DMA mask, but unsafe if reused without that constraint. Several structures use plain `u32` for bus addresses rather than `dma_addr_t`.

Structure layout drift is risky. Comments show fixed offsets inside `struct scsi_ctrl_blk` and `struct initio_host`; changing field order, padding, or conditional reserved sizes may break controller expectations or driver pointer arithmetic. The `ALPHA` conditional is a sign that architecture-specific layout has mattered historically.

Many constants overlap by register alias or phase semantics: for example read and write meanings share offsets, and status bits reuse numeric values in different registers. Misusing a `TSS_*`, `TSC_*`, or `TUL_*` symbol in the wrong register context can produce valid-looking but wrong hardware I/O.

The legacy abort/reset result macros duplicate SCSI-layer-style names. If this driver is updated against newer SCSI APIs, these local definitions can hide semantic mismatches with current midlayer expectations.

The inline `initio_priv` has no independent bounds check; correctness depends on the SCSI host template's `.cmd_size` matching `sizeof(struct initio_cmd_priv)`.

## Test/Build Signals
Build signals include successful compilation wherever `initio.h` is included after the required Linux DMA and SCSI command declarations, no type-size warnings for `dma_addr_t` storage in command private data, and no structure-offset regressions if compiled for architectures affected by padding or the `ALPHA` conditional.

Runtime validation comes indirectly through `initio.c`: EEPROM decode should accept a valid `INI_SIGNATURE` and checksum, default EEPROM construction should still be 64 bytes, `TOTAL_SG_ENTRY` should match the SCSI host's runtime `sg_tablesize`, target arrays should cover `MAX_TARGETS`, and all register offsets should produce working probe, interrupt, selection, transfer, reset, and completion behavior on supported adapters.

Focused checks should exercise tagged and untagged SCB state flags, per-target negotiation flags, expected-disconnect flags, all SCSI phase constants in the state machine, SG descriptors at the 32-entry limit, and command-private DMA address storage/unmapping.
