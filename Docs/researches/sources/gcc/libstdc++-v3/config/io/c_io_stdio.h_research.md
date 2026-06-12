# Research: sources/gcc/libstdc++-v3/config/io/c_io_stdio.h

## Purpose
Defines the low-level libc I/O types that the stdio-backed file layer uses, including the mutex type chosen for ABI compatibility.

## Important APIs/Data Structures
Typedefs `__c_lock` to either `__GTHREAD_LEGACY_MUTEX_T` or `__gthread_mutex_t`, and typedefs `__c_file` to `FILE`.

## Control Flow
The only decision is a compile-time branch on `__GTHREAD_LEGACY_MUTEX_T`, which preserves the historic layout of `basic_filebuf::_M_lock` even though the member is no longer actively used.

## Dependencies
Depends on `<cstdio>` and `<bits/gthr.h>` for the `FILE` and gthread mutex types.

## Integration Points
Included by `basic_file_stdio.h` and therefore by the file-stream implementation. The legacy mutex branch is specifically about avoiding unnecessary ABI layout changes after GCC 13 altered `__gthread_mutex_t`.

## Risks
This file is small but ABI-sensitive: changing `__c_lock` can change internal object layout even if the lock is unused. That is why the legacy typedef exists.

## Test/Build Signals
Build signal: used whenever the stdio-backed file layer is built. Test signal: successful ABI-preserving builds and iostream binary compatibility checks are the relevant confirmation.
