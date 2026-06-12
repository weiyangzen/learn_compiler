# Research: sources/linux/arch/mips/include/uapi/asm/sysmips.h

## Purpose
Defines the remaining command numbers for the deprecated `sysmips(2)` syscall so kernel and user space agree on the legacy control interface.

## Important APIs/Data Structures
The exported command constants are `SETNAME`, `FLUSH_CACHE`, `MIPS_FIXADE`, `MIPS_RDNVRAM`, and `MIPS_ATOMIC_SET`.

## Control Flow
There is no executable flow; the header simply enumerates the subset of `sysmips` commands that Linux still supports and documents the syscall as deprecated.

## Dependencies
This header is self-contained but couples directly to the implementation of `sysmips(2)` in the MIPS syscall layer and to any remaining userspace utilities that issue those commands.

## Integration Points
Integrated by libc syscall wrappers, legacy administration tools, and kernel code paths that decode `sysmips` operations such as hostname updates or cache flush requests.

## Risks
The interface is deprecated but still ABI-visible. Removing or renumbering commands would strand existing software, while keeping them requires continued care around odd legacy semantics.

## Test/Build Signals
Build signal is trivial header inclusion. Runtime signal comes only from legacy `sysmips` callers and compatibility testing, since modern code generally avoids this syscall.
