# Research: sources/linux/drivers/s390/char/diag_ftp.c

## Purpose
`diag_ftp.c` implements the z/VM backend for HMC drive FTP services using DIAGNOSE X'2C4'. It transfers files or directory data between a guest and an assigned HMC drive when the system runs under z/VM.

## Important APIs/Data Structures
The exported backend functions are `diag_ftp_startup()`, `diag_ftp_shutdown()`, and `diag_ftp_cmd()`. `struct diag_ftp_ldfpl` is the packed load-file parameter list passed to the diagnose instruction, containing the DMA buffer address, length, offset, transferred bytes, file size, failure address, and file identifier.

Static state includes `diag_ftp_rx_complete` for completion and `diag_ftp_subcode` for the service status returned by the external interrupt handler.

## Control Flow
Startup registers `diag_ftp_handler()` for `EXT_IRQ_CP_SERVICE` and enables the service-signal IRQ subclass. `diag_ftp_cmd()` allocates a DMA-capable parameter page, copies the filename, fills offset/length/buffer physical address, executes DIAG X'2C4' through `diag_ftp_2c4()`, then waits unconditionally for the completion interrupt because the operation cannot be cancelled. The handler filters FTP service subcodes, stores status, and completes the wait.

Completion status is translated to byte count, file size, `-EPERM`, `-EBUSY`, `-ENOENT`, or `-EIO`.

## Dependencies
This file depends on s390 diagnose instruction helpers, external interrupt registration, control-register IRQ subclass management, DMA-capable page allocation, completions, and the HMC FTP command specification from `hmcdrv_ftp.h`.

## Integration Points
`hmcdrv_ftp.c` selects this backend from `hmcdrv_ftp_startup()` when `machine_is_vm()` is true. `hmcdrv_dev.c` and other exported HMC FTP users reach it through the generic HMC FTP layer and cache wrapper.

## Risks
The header notes that these functions are not reentrant; the generic FTP layer must serialize users. `diag_ftp_cmd()` cannot cancel a running diagnose operation, so hung firmware/service behavior can block the caller. Filename copying must fit the fixed LDFPL identifier. External interrupt filtering must avoid completing unrelated service interrupts.

## Test/Build Signals
Build signals include z/VM diagnose and external IRQ support plus HMC drive objects. Runtime validation should cover startup/shutdown IRQ registration, successful directory/get requests, correct file-size reporting, handling of busy/no-media/permission failures, and no reuse races under serialized callers.
