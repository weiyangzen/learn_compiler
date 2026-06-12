# Research: sources/libunwind/src/ppc64/Ginit.c

## Purpose
Builds the PPC64 local address-space backend. It maps PPC64 registers into `ucontext_t`, implements local memory/register/fpreg accessors, resolves local procedure names, and initializes the singleton local address space.

## Important APIs/Data Structures
Important APIs are `tdep_uc_addr()`, `ppc64_local_addr_space_init()`, `access_mem()`, `access_reg()`, `access_fpreg()`, `get_dyn_info_list_addr()`, and `get_static_proc_name()`. Key structures are `ucontext_t` and `struct unw_addr_space`.

## Control Flow
`uc_addr()` dispatches GPRs, FPRs, vector registers, and special registers to Linux or FreeBSD `ucontext` fields. Accessors read or write through those addresses, rejecting mismatched register classes. `ppc64_local_addr_space_init()` zeroes the singleton, sets byte order and ABI, installs callbacks, and flushes caches.

## Dependencies
Depends on `<stdlib.h>`, `<string.h>`, `ucontext_i.h`, `unwind_i.h`, local ELF name lookup helpers, and OS-specific `ucontext` layouts.

## Integration Points
This is the integration center for local PPC64 unwinding: cursor init, stepping, resume, and symbol lookup all route through the accessor table created here.

## Risks
Risks include OS-layout dependency, raw local memory dereference, and special handling for vector registers when `v_regs` is null or absent.

## Test/Build Signals
Build signal is successful compilation across Linux/FreeBSD branches and linkage to helper symbols. Runtime signal is correct local backtracing and register access on PPC64.
