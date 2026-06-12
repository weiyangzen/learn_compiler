# Research: sources/libunwind/src/riscv/Gglobal.c

## Purpose
Owns one-time RISC-V backend initialization and the DWARF-to-libunwind register-number map. The map intentionally follows the psABI DWARF ordering directly.

## Important APIs/Data Structures
Important items are `define_lock(riscv_lock)`, `atomic_bool tdep_init_done`, `dwarf_to_unw_regnum_map[]`, and `tdep_init()`.

## Control Flow
`tdep_init()` fills the signal mask, acquires the lock, skips duplicate work, runs `mi_init()` and `dwarf_init()`, initializes memory validation and the local address space in non-remote-only builds, marks init complete, and unlocks.

## Dependencies
Depends on `unwind_i.h`, `dwarf_i.h`, and local init helpers from `Ginit.c`.

## Integration Points
Every RISC-V initialization path depends on this file because register translation and local accessor setup start here.

## Risks
Main risk is stale register mapping if the psABI numbering or modeled register set changes.

## Test/Build Signals
Build signal is strong because many architecture constants appear in the map. Runtime signal is correct DWARF register decoding and thread-safe one-time init.
