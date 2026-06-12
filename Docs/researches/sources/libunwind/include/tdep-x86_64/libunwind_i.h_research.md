# Research: sources/libunwind/include/tdep-x86_64/libunwind_i.h

## Purpose
Defines libunwind's x86_64 internal target layer, including fast frame-shape caching, packed local `as_arg` handling, signal-frame classification, and DWARF access helpers.

## Important APIs/Data Structures
- `unw_tdep_frame_type_t` classifies aligned, standard, sigreturn, other, and guessed frames.
- `unw_tdep_frame_t` caches frame layout details such as CFA base, offsets, and terminal-frame state.
- `struct unw_addr_space` stores accessors, cache-generation state, dynamic cache state, and debug-frame tracking.
- `struct cursor` embeds `dwarf_cursor`, cached frame info, and signal-frame classification including Linux, FreeBSD, and Solaris cases.
- `AS_ARG_*` macros and helpers `dwarf_get_uc`, `dwarf_get_validate`, `dwarf_set_validate`, and `dwarf_build_as_arg` pack a `ucontext_t *` and one validation bit into `as_arg`.
- Location typing includes memory, FP, register, and literal-value states.
- `dwarf_getfp` and `dwarf_putfp` abort, signaling unsupported FP-location access through this path.
- `tdep_*` macros bind x86_64-specific init, mem-validation init, frame fetch/cache/stash/trace hooks, and register accessors.

## Control Flow
- Local-only mode expects `cursor->as` to equal `unw_local_addr_space` and unpacks `as_arg` into `ucontext` and validation bits.
- Generic `dwarf_get` and `dwarf_put` branch among register, memory, and literal-value locations.
- Linux builds enable target-specific `fetch_frame`, `cache_frame`, and `reuse_frame`; non-Linux builds stub those operations out.
- Signal-frame classification steers how special frames are recognized and unwound.

## Dependencies
- Includes `<stdint.h>`, `<stdlib.h>`, `<stdatomic.h>`, `<libunwind.h>`, `elf64.h`, `mempool.h`, and `dwarf.h`.
- Depends on `unw_local_addr_space`, x86_64 context-access helpers, and generic DWARF/proc-info infrastructure.

## Integration Points
- Central bridge between generic DWARF unwinding and x86_64-specific fast tracing and signal-frame handling.
- Validation-bit packing makes this header important for local safety checks and frame-cache policy.

## Risks
- FP accessors abort instead of handling FP locations, so callers must avoid this path for x86_64 FP-state retrieval.
- Packed `as_arg` usage relies on pointer alignment assumptions.
- OS-specific fast-frame support diverges between Linux and non-Linux builds, increasing behavior differences.

## Test/Build Signals
- Build signal: x86_64 local and remote unwind code compiles, including Linux-only fast-frame hooks.
- Runtime signal: unwinding through standard frames and Linux/FreeBSD/Solaris signal frames yields correct IP/SP/CFA values and frame-cache reuse on Linux.
