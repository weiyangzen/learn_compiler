# Research: sources/linux/drivers/scsi/qla4xxx/ql4_bsg.h

## Purpose
This header defines qla4xxx vendor-specific BSG command IDs and diagnostic subcommand IDs used by `ql4_bsg.c`.

## Important APIs/data structures
The file defines `QLISCSI_VND_*` command numbers for flash read/update, ACB state, NVRAM read/update, restore defaults, ACB read, and diagnostic tests. It also defines `QL_DIAG_CMD_*` subcommands for memory, NVRAM, flash, loopback, DMA, and self-test diagnostics.

## Control flow
There is no runtime control flow in the header. The command values drive the switch statements in `qla4xxx_process_vendor_specific()` and `qla4xxx_execute_diag_test()`.

## Dependencies
It has only include guards and numeric macros. The values are ABI-facing because user-space BSG tools use them when forming qla4xxx vendor requests.

## Integration points
`ql4_bsg.c` includes this header and maps each command to a mailbox, flash, NVRAM, or diagnostic handler. User-space management applications must match these command IDs to the driver's dispatch table.

## Risks
Changing values breaks user-space compatibility. Adding a command requires synchronized validation and handling in `ql4_bsg.c`, plus care around privilege, payload length, reset state, and hardware-family support.

## Test/build signals
Build signals are clean compilation of `ql4_bsg.c`. Runtime signals include expected dispatch for all command IDs and `-ENOSYS`/`DID_ERROR` for unknown vendor commands or diagnostic subcommands.
