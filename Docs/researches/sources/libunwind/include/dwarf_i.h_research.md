# Research: sources/libunwind/include/dwarf_i.h

## Purpose
This header provides the inline low-level DWARF data readers used by libunwind internals. It converts raw memory accessors into typed reads for fixed-width integers, LEB128 values, and encoded pointers.

## Important APIs/Data Structures
- External map: `dwarf_to_unw_regnum_map`.
- Packed helper union: `dwarf_misaligned_value_t`.
- Inline readers: `dwarf_reads8/16/32/64`, `dwarf_readu8/16/32/64`, `dwarf_readw`, `dwarf_read_uleb128`, `dwarf_read_sleb128`, `dwarf_read_encoded_pointer_inlined`.

## Control Flow
- Each helper advances an address cursor as it reads data from an `unw_addr_space_t` through `unw_accessors_t`.
- The fixed-width helpers handle aligned and misaligned access concerns.
- Higher-level readers decode variable-length LEB128 streams and then apply DWARF EH encoding semantics to reconstruct logical pointers.

## Dependencies
- Includes `dwarf.h` and `libunwind_i.h`.
- Depends on address-space accessor callbacks, target word size, and endianness definitions.

## Integration Points
- Called by DWARF table search and evaluation code declared in `dwarf.h`.
- Bridges generic libunwind memory accessors with DWARF wire encodings, so it matters for both local and remote unwinding.

## Risks
- Reader bugs cascade into nearly every DWARF path because all higher-level metadata parsing depends on these routines.
- Misaligned access and encoded-pointer rules are especially easy to mishandle on unusual architectures or remote targets.

## Test/Build Signals
- Signals are indirect through DWARF unwind correctness, especially on binaries with complex FDE/CIE encodings.
- These inline functions also affect compile-time optimization and warning behavior because they live in headers.
