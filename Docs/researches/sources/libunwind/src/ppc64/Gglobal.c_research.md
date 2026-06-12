# Research: sources/libunwind/src/ppc64/Gglobal.c

## Purpose
Owns PPC64 backend global initialization, including the one-time init lock/flag and the DWARF-to-libunwind register-number map.

## Important APIs/Data Structures
Important items are `define_lock(ppc64_lock)`, `atomic_bool tdep_init_done`, `dwarf_to_unw_regnum_map[]`, and `tdep_init()`. The map covers GPRs, FPRs, CR fields, vector registers, and PPC64-specific specials.

## Control Flow
`tdep_init()` fills the signal mask, acquires the backend lock, skips duplicate initialization, runs `mi_init()` and `dwarf_init()`, initializes the local address space in non-remote-only builds, marks init complete, and releases the lock.

## Dependencies
Depends on `unwind_i.h`, `dwarf_i.h`, libunwind locking/atomic helpers, and `ppc64_local_addr_space_init()`.

## Integration Points
Every PPC64 init path depends on this file because register translation and local accessor setup are rooted here.

## Risks
Main risk is stale register mapping or incomplete one-time initialization if backend dependencies change.

## Test/Build Signals
Strong build signal because the mapping uses many architecture constants. Runtime signal is correct DWARF register decoding and thread-safe one-time init.
