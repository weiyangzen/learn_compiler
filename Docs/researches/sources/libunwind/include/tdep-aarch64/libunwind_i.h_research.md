# Research: sources/libunwind/include/tdep-aarch64/libunwind_i.h

## Purpose
Holds the internal AArch64 target-dependent definitions shared between libunwind's generic engine and AArch64-specific implementations, including cursor state, frame classification, and DWARF access helpers.

## Important APIs/Data Structures
- `unw_tdep_frame_type_t` classifies frames as standard, sigreturn, other, or guessed.
- `unw_tdep_frame_t` caches frame-shape metadata such as CFA base, saved FP/LR/SP offsets, and whether the frame is terminal.
- `aarch64_loc_t` differs between local and remote builds.
- `struct unw_addr_space` stores accessors, endianness, caching policy, atomic cache generation, dynamic unwind cache state, and debug frame list.
- `struct cursor` extends `dwarf_cursor` with frame cache info, signal-context bookkeeping, validation state, and `ucontext_t *uc`.
- Inline helpers implement `dwarf_get_uc`, `dwarf_getfp`, `dwarf_putfp`, `dwarf_get`, and `dwarf_put` with different local/remote behaviors.
- `tdep_*` macros bind the generic unwind engine to AArch64-specific hooks such as `tdep_access_reg`, `tdep_access_fpreg`, `tdep_trace`, and `tdep_stash_frame`.

## Control Flow
- Generic DWARF code calls the inline `dwarf_get*` and `dwarf_put*` helpers to read/write registers or memory locations.
- Local builds treat DWARF locations as direct addresses into the current `ucontext_t`.
- Remote builds route register and memory access through `unw_accessors`.
- Higher-level unwind code uses `tdep_*` macros to dispatch initialization, procedure lookup, ELF image access, and tracing behavior.

## Dependencies
- Includes `<libunwind.h>`, `<stdatomic.h>`, `elf64.h`, `mempool.h`, and `dwarf.h`.
- Depends on AArch64 register numbering and broader libunwind cursor/proc-info types.

## Integration Points
- Serves as the central AArch64 bridge between generic DWARF machinery and arch-specific runtime helpers.
- Uses `ucontext_t` during local unwinding and `unw_accessors` during remote unwinding.
- Cooperates with dynamic unwind info caches via `cache_generation`, `dyn_generation`, and `global_cache`.

## Risks
- Signal-frame handling is encoded as a small enum, so unsupported kernel/context layouts will not decode correctly.
- Location accessors assume floating-point values can be pieced together from memory in fixed-width chunks.
- Validation behavior is arch-specific and relies on downstream code correctly setting `validate`.

## Test/Build Signals
- Build signal: AArch64 local and remote objects compile with both `UNW_LOCAL_ONLY` and generic modes.
- Runtime signal: stack walking through standard frames and Linux RT signal frames returns correct CFA, LR, SP, and IP values.
