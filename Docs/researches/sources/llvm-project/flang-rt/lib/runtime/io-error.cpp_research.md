# Research: sources/llvm-project/flang-rt/lib/runtime/io-error.cpp

## Purpose
Implements runtime I/O error handling: recording `IOSTAT`, formatting diagnostic messages, forwarding errors, and exposing `IOMSG` text.

## Important APIs/Data Structures
Methods implemented on `IoErrorHandler` include `SignalError(int,const char*,...)`, `SignalError(int)`, `Forward`, `SignalEnd`, `SignalEor`, `SignalPendingError`, `SignalErrno`, and `GetIoMsg`.

## Control Flow
`SignalError` records the first relevant status unless handler policy requires termination. It formats explicit messages or maps errno/iostat values to text. `Forward` propagates another handler's status/message. End-of-file, end-of-record, pending, and errno helpers normalize common status cases. `GetIoMsg` copies the stored message to caller storage.

## Dependencies
Uses `io-error.h`, runtime config/tools, magic iostat constants, errno, variadic formatting, and C string functions.

## Integration Points
Used throughout file, unit, and I/O statement code. Public I/O APIs use this state to implement `IOSTAT=`, `ERR=`, `END=`, `EOR=`, and `IOMSG=`.

## Risks
Only the right errors should terminate when no user handler is present. Message formatting must avoid overflow and preserve useful diagnostics. Errno values and Fortran iostat constants share the same integer channel, so classification must stay consistent.

## Test/Build Signals
Tests should cover errno forwarding, EOF/EOR/pending statuses, explicit format messages, handler-enabled versus terminating behavior, and `IOMSG` truncation/padding through public I/O statements.
