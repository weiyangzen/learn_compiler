# Research: sources/libunwind/include/tdep-loongarch64/libunwind_i.h

## Purpose
Defines LoongArch64's internal libunwind target interface, including address-space caching state, signal-context tracking, and DWARF access helpers.

## Important APIs/Data Structures
- `unw_tdep_frame_t` is empty, meaning there is no LoongArch64-specific fast trace cache in this header.
- `struct unw_addr_space` stores accessors, caching policy, atomic cache generation, dynamic cache state, and a debug-frame list.
- `struct cursor` embeds `dwarf_cursor` and tracks signal-context format, signal frame addresses, validation state, and a `ucontext_t *`.
- `dwarf_get_uc` retrieves the local `ucontext_t`.
- Local and remote `dwarf_get*`/`dwarf_put*` helpers implement state access.
- The file explicitly marks LoongArch64 FPU access helpers as `FIXME`.
- `tdep_*` macros bind initialization, proc-info lookup, ELF helpers, register accessors, and trace behavior.

## Control Flow
- Generic DWARF code reads and writes locations via the inline helper family.
- Local unwinding treats locations as direct pointers derived from `tdep_uc_addr`; remote unwinding uses accessor callbacks.
- Signal-context classification distinguishes ordinary frames from Linux RT signal frames.

## Dependencies
- Includes `<libunwind.h>`, `elf64.h`, `mempool.h`, and `dwarf.h`.
- Depends on atomic support for cache-generation tracking.

## Integration Points
- Connects generic DWARF unwinding to LoongArch64 `ucontext` register access and remote accessors.
- Participates in global cache invalidation through `cache_generation` and `dyn_generation`.

## Risks
- Floating-point helpers are stubs or placeholders, so FPU state handling is incomplete.
- Only little-endian operation is supported.
- Signal handling coverage is limited to Linux RT signal frames.

## Test/Build Signals
- Build signal: LoongArch64 local and remote unwind code compiles, including `init_mem_validate`.
- Runtime signal: integer-register unwinding through normal and RT signal frames works; FP-intensive cases remain a risk area because of the `FIXME`s.
