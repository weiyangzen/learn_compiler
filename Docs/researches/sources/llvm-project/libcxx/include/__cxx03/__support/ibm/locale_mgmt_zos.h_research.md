# Research: sources/llvm-project/libcxx/include/__cxx03/__support/ibm/locale_mgmt_zos.h

## Purpose
Provides z/OS-specific locale management types and wrappers for libc++ when POSIX xlocale APIs are not directly available in the expected form.

## Important APIs/Data Structures
When `__MVS__` is defined, declares locale category mask macros and defines `locale_struct`/`locale_t` as a pointer to a structure containing a category mask plus one `std::string` per locale category. It declares `newlocale`, `freelocale`, and `uselocale` hooks with signatures compatible with libc++ locale abstraction expectations.

## Control Flow
There is no function body in this header. It establishes the data layout and C-linkage declarations used by the z/OS support implementation. The declared functions are intended as single-thread-mode workarounds for z/OS lacking `newlocale`, `freelocale`, and `uselocale`.

## Dependencies
Relies on IBM platform C library locale support and libc++ configuration macros. The file is intentionally narrow to z/OS support.

## Integration Points
Selected by libc++ locale support layers for IBM builds and used by locale-sensitive functions in string conversion, numerics, and time formatting/parsing.

## Risks
Locale lifetime and global-versus-thread-local semantics are the main risks. The `locale_t` representation embeds C++ strings inside a C-linkage declaration block, so ABI and allocation behavior must match its implementation. It must remain isolated to `__MVS__` z/OS builds.

## Test/Build Signals
z/OS build tests plus locale smoke tests for create/duplicate/switch/free are needed. Integration tests should cover numeric and character classification behavior under non-C locales.
