# Research: sources/llvm-project/flang-rt/include/flang-rt/runtime/io-error.h

## Purpose

`io-error.h` defines `IoErrorHandler`, the runtime mechanism for recording, prioritizing, forwarding, and reporting Fortran I/O errors according to statement control-list recovery options.

## Important APIs/Data Structures

- `IoErrorHandler` derives from `Terminator`.
- Flag setters record presence of `IOSTAT=`, `ERR=`, `END=`, `EOR=`, `IOMSG=`, and `REC=`.
- Error APIs include `SignalError`, `SignalErrno`, `SignalEnd`, `SignalEor`, `SignalPendingError`, `Forward`, `GetIoStat`, and `GetIoMsg`.
- Internal state stores flags, current `ioStat_`, optional message, and `pendingError_`.

## Control Flow

I/O statement setup marks which recovery specifiers exist. Operations signal errors as they occur; recoverable errors are recorded for later return, while unrecoverable ones can terminate through `Terminator`. Pending setup errors are delayed until the statement knows its recovery options.

## Dependencies

It depends on IOSTAT constants, runtime memory ownership for messages, and terminator diagnostics. Variadic error reporting requires implementation support outside this header.

## Integration Points

All I/O statement state classes inherit from or contain `IoErrorHandler` through `IoStatementBase`. File, buffer, format, and internal/external unit code report failures through it.

## Risks

Fortran error priority and recovery behavior are nuanced, especially EOF/EOR versus generic errors and early pending errors. Message storage must remain valid until `IOMSG=` retrieval.

## Test/Build Signals

Tests should cover each recovery flag, fatal versus recoverable errors, `IOMSG=` copying, errno forwarding, EOF and EOR handling, and pending errors from failed statement initialization.
