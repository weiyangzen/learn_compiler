# Research: sources/gcc/libgo/go/log/syslog/syslog_c.c

## Purpose
This file provides the C shim that lets Go's `log/syslog` package call the C `syslog` varargs API from gccgo builds. It exists because Go cannot directly represent C varargs functions in this integration layer.

## Important APIs/Data Structures
The exported function is `syslog_c(intgo priority, const char *msg)`, mapped to Go symbol `log_1syslog.syslog__c`. The important data types are `intgo` from `runtime.h` and a C string message pointer.

## Control Flow
`syslog_c` simply calls `syslog(priority, "%s", msg)`. The wrapper hardcodes the format string so Go passes only a plain message pointer rather than managing C varargs itself.

## Dependencies
The file depends on `<syslog.h>` and `runtime.h`, plus a target platform that provides the C syslog facility. It also depends on the gccgo ABI and Go symbol prefix conventions.

## Integration Points
Go's `log/syslog` package uses this wrapper when sending messages to the system logger. It is a narrow but essential FFI boundary translating Go runtime values into a safe C varargs call shape.

## Risks
If the message pointer is not a properly terminated C string, syslog can read invalid memory. Platform availability also varies, so this wrapper is only valid where libc exposes compatible syslog semantics.

## Test/Build Signals
The comment at the top explicitly explains the need for a C wrapper around a varargs function, which is the main design signal. The one-line implementation and exported symbol mapping show that this is a pure interop shim, not business logic.
