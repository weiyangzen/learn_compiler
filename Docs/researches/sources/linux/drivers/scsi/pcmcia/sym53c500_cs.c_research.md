# Research: sources/linux/drivers/scsi/pcmcia/sym53c500_cs.c

## Purpose
`sym53c500_cs.c` is a PCMCIA SCSI driver for Symbios Logic 53c500-based cards, especially New Media Bus Toaster variants. It implements both PCMCIA binding and the controller command/interrupt path, including PIO data transfers, SCSI phase handling, sysfs tuning for fast PIO, and host reset.

## Important APIs/Data Structures
- Register macros define 53c500 register sets, chip commands, default config images, PIO FIFO state, and DMA-count programming.
- `struct scsi_info_t` links PCMCIA device, host, and manufacturer ID.
- `struct sym53c500_data` stores the current command and fast-PI0 setting.
- `struct sym53c500_cmd_priv` stores per-command status, message, and phase.
- `sym53c500_driver_template` binds queue, reset, BIOS geometry, info, sysfs groups, and command-private size.
- Sysfs attribute `fast_pio` exposes runtime toggling of fast string-I/O mode.

## Control Flow
Probe allocates `scsi_info_t`, sets PCMCIA config flags, and calls `SYM53C500_config()`. Configuration loops I/O configs, enables the device, applies legacy manufacturer quirks, initializes the chip, allocates a host, requests a shared IRQ, fills host fields, stores default fast PIO mode, adds the host, and scans. Detach/release removes the host, frees IRQ and region, disables the card, and drops references.

Queueing sets `current_SC`, initializes command-private state, selects register set 0, writes destination ID and CDB bytes into the SCSI FIFO, and issues `SELECT_NO_ATN`. `SYM53C500_intr()` locks the host, reads PIO/status/interrupt registers, handles reset, PIO, parity, gross-error, and disconnect events, then dispatches on SCSI phase. DATA OUT/IN phases flush FIFO, load max count, start `TRANSFER_INFO | DMA_OP`, and iterate scatterlists through PIO helpers. STATUS and MESSAGE IN/OUT phases accept or reject messages and collect status/message before command completion on disconnect.

## Dependencies
The file depends on Linux PCMCIA, SCSI, interrupt, ioport, spinlock, bitops, and architecture I/O APIs. It does not delegate to a separate core driver; the 53c500 register protocol is implemented locally.

## Integration Points
PCMCIA integration is through the `sym53c500_cs` `pcmcia_driver` and product ID table. SCSI integration is through the host template, command-private data, `scsi_add_host()`, `scsi_scan_host()`, `scsi_done()`, and BIOS geometry callback. Runtime tuning integrates with SCSI host sysfs groups.

## Risks
- The interrupt handler assumes `current_SC` is valid before deriving command-private state; spurious interrupts without a command would be hazardous.
- Data transfers use PIO loops over `sg_virt()` and do not update residuals, so correctness depends on controller counts and command completion semantics.
- Message handling rejects SAVE POINTERS and DISCONNECT messages, limiting disconnect/reconnect behavior.
- Comments flag manufacturer-ID code as probably inherited and potentially removable.
- Fast PIO can be disabled via sysfs because the source notes possible lockups on some systems.

## Test/Build Signals
Build success requires PCMCIA/SCSI/HAS_IOPORT support. Runtime signals include successful product ID match, chip initialization, IRQ allocation, host scan, working `fast_pio` sysfs read/write, clean command completion through disconnect with status/message, and host reset success.
