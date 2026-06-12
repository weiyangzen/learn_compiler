# Research: sources/libunwind/src/dwarf/Gpe.c

## Purpose
Provides the out-of-line wrapper for encoded-pointer decoding used across DWARF frame and EH metadata parsing.

## Important APIs/Data Structures
Exports `dwarf_read_encoded_pointer()`, which forwards directly to `dwarf_read_encoded_pointer_inlined()`.

## Control Flow
There is no independent decoding logic here; the function is a thin wrapper that preserves a linkable symbol for callers that do not use the inline helper directly.

## Dependencies
Depends on `dwarf_i.h`, `libunwind_i.h`, and the inline implementation provided elsewhere in DWARF internals.

## Integration Points
Called by `Gfde.c`, `Gfind_unwind_table.c`, and `Gfind_proc_info-lsb.c` whenever EH frame metadata encodes addresses relative to PC, data base, or text base.

## Risks
Minimal local risk, but the symbol is widely used. Any ABI mismatch between the wrapper and inline helper would affect most DWARF parsing paths.

## Test/Build Signals
Build success and successful parsing of encoded EH-frame pointers indirectly validate this wrapper.
