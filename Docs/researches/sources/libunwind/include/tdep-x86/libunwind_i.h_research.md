# Research: sources/libunwind/include/tdep-x86/libunwind_i.h

## Purpose
Defines libunwind's 32-bit x86 internal target layer, including signal-frame classification, value-location support, and DWARF access helpers.

## Important APIs/Data Structures
- `unw_tdep_frame_t` is empty.
- `struct unw_addr_space` stores accessors, cache-generation state, and debug-frame tracking.
- `struct cursor` embeds `dwarf_cursor`, tracks multiple Linux and FreeBSD signal-frame formats, a validation flag, and `ucontext_t *uc`.
- Location typing includes memory, FP, register, and literal-value kinds.
- `dwarf_get_uc` retrieves the local context from `cursor->as_arg`.
- Inline `dwarf_getfp`, `dwarf_putfp`, `dwarf_get`, and `dwarf_put` implement typed access.
- `TDEP_DWARF_SP` overrides the stack-pointer register number to `4`.
- `tdep_*` macros bind x86 init, proc-info lookup, ELF image helpers, and accessors.

## Control Flow
- Signal-frame control distinguishes several Linux and FreeBSD legacy frame formats.
- `dwarf_get` branches among register, memory, and value locations.
- Local mode dereferences `tdep_uc_addr`-derived addresses directly; remote mode uses accessors.
- Proc-info lookup dispatches differently for local-only versus generic builds.

## Dependencies
- Includes `<libunwind.h>`, `<stdatomic.h>`, `elf32.h`, `mempool.h`, and `dwarf.h`.

## Integration Points
- Connects generic DWARF logic with x86-specific signal trampolines and context access.
- Uses target-specific SP numbering override to keep generic cursor code aligned with x86 conventions.

## Risks
- Many legacy FreeBSD signal-frame variants increase maintenance burden.
- Literal-value DWARF locations require care because they are readable but not writable storage.
- No x86-specific fast-trace caching is present in this header.

## Test/Build Signals
- Build signal: x86 local and remote unwind code compiles.
- Runtime signal: unwinding succeeds through ordinary frames plus Linux and FreeBSD signal/syscall trampolines, with correct SP/IP recovery.
