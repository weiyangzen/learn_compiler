# Research: sources/libunwind/src/ptrace/_UPT_access_mem.c

## Purpose
Implements remote memory reads and writes for the ptrace backend so libunwind can inspect a stopped process address space.

## Important APIs/Data Structures
Main API is `_UPT_access_mem(...)`. Important data structures are `struct UPT_info` for the target PID and, on FreeBSD-style hosts, `struct ptrace_io_desc`.

## Control Flow
Validates `arg`, then uses either `PTRACE_PEEKDATA/POKEDATA` or `PT_IO` depending on host support. On 32-bit hosts with 64-bit `unw_word_t`, the Linux-style path splits the transfer into two 32-bit pieces and repacks them according to host byte order.

## Dependencies
Depends on `_UPT_internal.h`, ptrace APIs, and host byte-order rules.

## Integration Points
All remote unwind-table reads, instruction fetches, and stack/register-memory dereferences ultimately depend on this accessor.

## Risks
Risks include 32-bit/64-bit packing bugs, endian mistakes, and ptrace error interpretation. A bad result here corrupts almost every remote unwind path.

## Test/Build Signals
Build signal is the selected ptrace capability branch. Runtime signal is correct remote memory reads across both 32-bit and 64-bit host ptrace ABIs.
