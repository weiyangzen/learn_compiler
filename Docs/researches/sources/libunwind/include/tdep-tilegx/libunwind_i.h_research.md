# Research: sources/libunwind/include/tdep-tilegx/libunwind_i.h

## Purpose
Defines libunwind's TileGX target-dependent internals, including ABI/endian address-space state and a no-floating-point execution model.

## Important APIs/Data Structures
- `unw_tdep_frame_t` is empty.
- `struct unw_addr_space` stores accessors, `big_endian`, `tilegx_abi_t abi`, `addr_size`, and cache-generation state.
- `struct cursor` embeds `dwarf_cursor` and records signal-context address, SP, and PC.
- `tilegx_reg_t` is the local register storage type.
- `dwarf_getfp` and `dwarf_putfp` abort in both local and remote modes because TileGX is treated as having no FP state.
- `dwarf_get` and `dwarf_put` handle integer register and memory access.
- `tdep_needs_initialization` is an extra target macro alongside normal init hooks.

## Control Flow
- Local mode dereferences register locations directly; remote mode dispatches through accessor callbacks.
- Any attempted FP access deliberately logs and aborts.
- Proc-info lookup, ELF-image lookup, and tracing bind through the usual `tdep_*` macro layer.

## Dependencies
- Includes `<libunwind.h>`, `<stdatomic.h>`, `elf64.h`, `mempool.h`, and `dwarf.h`.

## Integration Points
- Connects generic DWARF unwinding to a TileGX-specific no-FP model and address-space configuration.
- Participates in cache invalidation and dynamic unwind state through standard address-space fields.

## Risks
- The abort-on-FP behavior is safe only if no code path ever expects floating-point register access.
- Typos in debug strings (`Tielgx`) reinforce that this code path may be lightly exercised.
- Signal-frame support is minimal and generic.

## Test/Build Signals
- Build signal: TileGX code compiles with no-FP assumptions.
- Runtime signal: integer-only unwinding works; any FP-related path should fail loudly rather than silently misbehaving.
