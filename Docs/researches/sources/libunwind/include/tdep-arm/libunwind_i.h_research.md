# Research: sources/libunwind/include/tdep-arm/libunwind_i.h

## Purpose
Defines the internal ARM-specific cursor model, fast-frame metadata, EHABI integration hooks, and DWARF location access helpers used by libunwind.

## Important APIs/Data Structures
- `unw_tdep_frame_type_t` identifies syscall, standard, sigreturn, other, and guessed frames.
- `unw_tdep_frame_t` caches CFA base and saved `r7`, `lr`, and `sp` offsets.
- `struct unw_addr_space` stores accessors, endianness, atomic cache generation, dynamic cache state, and debug frame tracking.
- `struct cursor` embeds `dwarf_cursor`, frame cache data, signal-context classification, signal frame addresses, and a validation flag.
- The header includes `ex_tables.h`, tying ARM EHABI command decoding into the target layer.
- Local and remote `dwarf_get*`/`dwarf_put*` helpers implement register and memory access.
- `tdep_*` macros wire ARM-specific proc-info search, unwind table search, register access, frame stash, and tracing into the generic engine.

## Control Flow
- Generic unwind code calls the inline DWARF access helpers to materialize register or memory values.
- Signal-frame handling is steered by `sigcontext_format`, which distinguishes Linux old/new RT and non-RT formats plus FreeBSD cases.
- Procedure lookup can route through ARM-specific helpers (`arm_find_proc_info`, `arm_find_proc_info2`) and an ARM-specific unwind-table search hook.

## Dependencies
- Includes `<libunwind.h>`, `<stdatomic.h>`, `elf32.h`, `mempool.h`, `dwarf.h`, and `ex_tables.h`.
- Depends on ARM register numbering and libunwind accessors/proc-info types.

## Integration Points
- Bridges generic DWARF and EHABI logic with ARM-specific stack-frame recognition.
- Supports both local and remote unwinding via either direct `ucontext` access or callback-based accessors.
- Cooperates with dynamic unwind caches and debug-frame lists held in `unw_addr_space`.

## Risks
- Multiple legacy Linux and FreeBSD signal-frame formats increase the chance of misclassification.
- Floating-point values are reconstructed by paired 32-bit memory accesses, making layout assumptions explicit.
- Frame-type guessing is cacheable metadata; bad guesses can poison tracing optimizations.

## Test/Build Signals
- Build signal: ARM sources compile with EHABI and DWARF support together.
- Runtime signal: unwinding succeeds through normal frames, syscalls, and Linux/FreeBSD signal trampolines, with correct SP/LR restoration.
