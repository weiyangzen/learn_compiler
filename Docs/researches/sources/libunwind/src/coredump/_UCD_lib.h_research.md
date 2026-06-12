# Research: sources/libunwind/src/coredump/_UCD_lib.h

## Purpose
Acts as a convenience umbrella header for libc, POSIX, and system interfaces used throughout the coredump backend.

## Important APIs/Data Structures
The file exports no functions or structs of its own. Its value is the stable inclusion set: file I/O, memory mapping, signals, polling, sockets, passwd/group lookup, syslog, and related utility headers.

## Control Flow
None directly. It reduces repeated include lists and standardizes the compilation environment for `_UCD_*` sources.

## Dependencies
Depends on the host C library and OS headers only.

## Integration Points
Included by most coredump implementation files before `_UCD_internal.h`. It indirectly affects feature visibility, macro availability, and portability of the subsystem.

## Risks
Broad umbrella headers can hide which source file actually needs which API and may increase accidental coupling to platform-specific declarations.

## Test/Build Signals
The main signal is clean compilation of the coredump backend across supported hosts. Header-order or missing-declaration regressions would surface quickly if this umbrella stops providing a needed symbol.
