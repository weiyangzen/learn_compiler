# Research: sources/libunwind/include/tdep-s390x/libunwind_i.h

## Purpose
Defines libunwind's s390x internal target layer, including value-location support, signal-frame classification, and optional memory-validation initialization.

## Important APIs/Data Structures
- `struct unw_addr_space` stores accessors, atomic cache generation, dynamic cache fields, and debug-frame tracking.
- `struct cursor` embeds `dwarf_cursor`, tracks signal-frame type/address/SP/IP, validation state, and `ucontext_t *`.
- Location typing distinguishes memory, FP, register, and immediate-value locations via `DWARF_LOC_TYPE_MEM`, `FP`, `REG`, and `VAL`.
- Inline helpers implement `dwarf_getfp`, `dwarf_putfp`, `dwarf_get`, and `dwarf_put`; `dwarf_get` can return literal values directly for `DWARF_VAL_LOC`.
- `TDEP_DWARF_SP` overrides the generic SP register number to `4`.
- `tdep_init_mem_validate` supplements normal init.

## Control Flow
- `dwarf_get` branches among register, memory, and literal-value locations.
- Signal-frame classification distinguishes no signal frame, Linux `sigcontext`, and Linux RT `ucontext_t` frames.
- Local versus remote proc-info lookup and state access switch based on `UNW_LOCAL_ONLY`.

## Dependencies
- Includes `<libunwind.h>`, `<stdatomic.h>`, `elf64.h`, `mempool.h`, and `dwarf.h`.

## Integration Points
- Extends generic DWARF semantics with value locations and a target-specific SP-number override.
- Connects local `ucontext` access and remote address-space callbacks to a common cursor model.

## Risks
- The presence of literal-value locations means callers must not assume every DWARF location is writable memory or a register.
- Endianness is fixed big-endian.
- Signal-frame support is Linux-specific.

## Test/Build Signals
- Build signal: s390x objects compile with `init_mem_validate` and value-location support.
- Runtime signal: unwinding through standard, signal, and RT-signal frames yields correct SP/IP and literal/register recovery.
