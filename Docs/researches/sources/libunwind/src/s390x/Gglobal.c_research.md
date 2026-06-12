# Research: sources/libunwind/src/s390x/Gglobal.c

## Purpose
Owns one-time S390X backend initialization and the DWARF-to-libunwind register-number map. The map is slightly nonobvious because the FPR ordering follows S390X DWARF numbering rather than numeric register order.

## Important APIs/Data Structures
Important items are `define_lock(s390x_lock)`, `atomic_bool tdep_init_done`, `dwarf_to_unw_regnum_map[]`, and `tdep_init()`.

## Control Flow
`tdep_init()` fills the signal mask, acquires the lock, skips duplicate work, runs `mi_init()` and `dwarf_init()`, initializes memory validation and the local address space in non-remote-only builds, marks init complete, and unlocks.

## Dependencies
Depends on `config.h`, `unwind_i.h`, `dwarf_i.h`, and local init helpers from `Ginit.c`.

## Integration Points
Every S390X init path depends on this file because register translation and local accessor setup start here.

## Risks
Main risk is stale mapping, especially for FPR numbering, which is easy to misread and silently corrupt.

## Test/Build Signals
Build signal is strong because many architecture constants participate in the table. Runtime signal is correct DWARF register decoding and thread-safe one-time init.
