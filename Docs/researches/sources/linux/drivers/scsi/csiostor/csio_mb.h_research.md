# Research: sources/linux/drivers/scsi/csiostor/csio_mb.h

## Purpose
`csio_mb.h` defines the mailbox module interface between the driver and Chelsio firmware. It describes mailbox object layout, mailbox manager state, command timeout/default sizing, firmware parameter helper macros, and function prototypes for constructing and processing all mailbox commands used by the csiostor slice.

## Important APIs/Data Structures
Core structures are `struct csio_mb`, which stores an 8-register firmware mailbox payload, callback, timeout, completion object, private pointer, and list node; and `struct csio_mbm`, which tracks request, callback, current-command, timer, interrupt index, and statistics state. Enums describe mailbox ownership, device mastership, and firmware initialization state.

Important macros include `CSIO_MB_MAX_REGS`, `CSIO_MAX_MB_SIZE`, `CSIO_MB_POLL_FREQ`, `CSIO_MB_DEFAULT_TMO`, `FW_PARAM_DEV()`, `FW_PARAM_PFVF()`, and `CSIO_INIT_MBP()`. The header declares helpers for HELLO, BYE, RESET, PARAMS, LDST, capabilities, port reads/writes, initialization, IQ/EQ allocation/free, FCoE link/VNP/FCF/resource/statistics commands, mailbox interrupts, issue/completion, timeout, and cancellation.

## Control Flow
The header itself does not execute. It defines the API pattern used throughout the driver: allocate a `struct csio_mb`, initialize command payload and metadata with a helper, call `csio_mb_issue()`, then either poll immediately or receive callback completion through the mailbox event path. The mailbox manager state declared here serializes outstanding commands and supports queued asynchronous commands.

## Dependencies
It depends on Linux timer and completion APIs, Chelsio firmware API headers, storage firmware API headers, and `csio_defs.h`. It forward-declares queue parameter structures to avoid depending directly on full work-request definitions in the header.

## Integration Points
`csio_mb.c` implements every declared helper. `csio_init.c` creates the mailbox mempool and initializes/exits the mailbox manager through common hardware init. `csio_lnode.c` uses FCoE command builders for link, VNP, FCF, and port statistics. `csio_isr.c` routes hardware mailbox interrupts into `csio_mb_isr_handler()`.

## Risks
`CSIO_INIT_MBP()` sets `mb_size` to `sizeof(*cmd_struct)` and clears exactly the hardware mailbox register area when requested; wrong command pointer type or clear flag can corrupt payloads, especially for cascaded IQ/EQ alloc+write commands. The `priv` pointer is a generic ownership channel and callbacks must cast it correctly. Timeout values are in milliseconds but synchronous polling requires at least `CSIO_MB_POLL_FREQ`.

## Test/Build Signals
Build should verify command helpers match firmware headers and all declarations have implementations. Runtime signals include mailbox statistics moving through request/response/timeout/cancel counters, callbacks receiving their original private context, queue allocation response IDs populated, FCoE command responses parsed correctly, and mailbox manager exit asserting no current or queued commands remain.
