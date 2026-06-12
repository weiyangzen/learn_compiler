# Research: sources/linux/arch/x86/kernel/module.c

## Purpose
This file provides x86 architecture-specific module relocation and post-load finalization. It applies ELF relocations for 32-bit and 64-bit modules, optionally clears relocations for livepatch, and performs x86 text post-processing such as alternatives, retpolines, call thunks, IBT sealing, SMP lock alternatives, and ORC unwind registration.

## Important APIs/data structures
- 32-bit relocation path: `apply_relocate()`.
- 64-bit relocation path:
  - `__write_relocate_add()`
  - `write_relocate_add()`
  - `apply_relocate_add()`
  - `clear_relocate_add()` under `CONFIG_LIVEPATCH`
- `module_finalize()`: scans sections by name and applies architecture fixups.
- `module_arch_cleanup()`: removes SMP alternatives state and ITS resources.

## Control flow
During module load, the generic loader calls either `apply_relocate()` or `apply_relocate_add()` depending on architecture and relocation format. The 64-bit path computes each relocation value from symbol plus addend, validates size/overflow constraints, and writes the relocated value either via plain `memcpy` for early/unformed modules or via `text_poke` under `text_mutex` for live runtime patching, synchronizing CPUs afterward. Once relocations are in place, `module_finalize()` scans section headers for x86-specific metadata sections and applies fineIBT, retpolines, return thunk patching, call thunk patching, alternatives, ENDBR sealing, SMP lock alternatives, and ORC unwind metadata registration in the appropriate order.

## Dependencies
- ELF relocation formats and module loader interfaces.
- x86 runtime patching via `text_poke` and `text_mutex`.
- Alternatives, retpoline, call thunk, IBT, ITS, and ORC unwind subsystems.
- Optional `CONFIG_LIVEPATCH`, stack protector/Clang GOTPCREL workaround logic.

## Integration points
- Called directly by the generic module loader.
- Feeds x86 hardening and patching subsystems with section ranges harvested from the loaded module.
- Cleanup path reverses the alternative SMP registration and ITS allocations on unload.

## Risks
- Runtime relocation writes are strict about targets being zero before apply and matching expected values before clear; unexpected contents cause module load failure.
- The code assumes module sections with specific names have expected formats; malformed inputs can fail late in module load.
- Incorrect relocation overflow handling would create subtle runtime corruption, especially for 32-bit-width relocations on x86_64.

## Test/build signals
- Module load/unload success across x86_32 and x86_64 is the primary signal.
- Hardened builds should exercise retpoline, IBT, call-thunk, and ORC section handling.
- Livepatch builds additionally rely on `clear_relocate_add()` behavior.
