# Research: sources/llvm-project/libunwind/src/EHHeaderParser.hpp

## Purpose

`EHHeaderParser.hpp` parses ELF `.eh_frame_hdr` sections and uses their sorted lookup table to find the FDE for a program counter. It provides the faster indexed lookup path that avoids linearly scanning the full `.eh_frame` section when an ELF object has a usable frame header.

## Important APIs/Data Structures

- `template <typename A> class EHHeaderParser`: parser parameterized by the address-space type.
- `EHHeaderInfo`: decoded header state containing `eh_frame_ptr`, `fde_count`, table start address, and table encoding.
- `decodeEHHdr(A&, pint_t ehHdrStart, pint_t ehHdrEnd, EHHeaderInfo&)`: validates and decodes the fixed header and encoded pointers.
- `findFDE<R>(A&, R::link_hardened_reg_arg_t pc, pint_t ehHdrStart, uint32_t sectionLength, FDE_Info*, CIE_Info*)`: binary-searches the header table and decodes the candidate FDE.
- `decodeTableEntry(...)`: decodes one table entry and delegates full FDE decoding to `CFI_Parser`.
- `getTableEntrySize(uint8_t tableEnc)`: computes fixed-size table-entry stride from the low nibble of the DWARF pointer encoding.

## Control Flow

`decodeEHHdr` checks that the section has at least four bytes, validates version `1`, reads the encodings for the `.eh_frame` pointer, FDE count, and table entries, then decodes `eh_frame_ptr` and optional `fde_count`. The remaining address becomes the start of the binary-search table.

`findFDE` computes the header end from `sectionLength`, decodes the header, rejects empty FDE tables, computes the table-entry stride, and performs a lower-bound-style binary search over sorted PC starts. It decodes the candidate table entry through `decodeTableEntry`, then verifies that the target PC is inside the decoded FDE range before returning success.

`decodeTableEntry` consumes the table's initial-location field, reads the FDE pointer, then calls `CFI_Parser<A>::decodeFDE` to obtain the full PC range, LSDA, CIE, and FDE instruction metadata. `getTableEntrySize` rejects variable-length LEB128 encodings because binary search requires fixed-size entries.

## Dependencies

- Includes `libunwind.h` and `DwarfParser.hpp`.
- Depends on address-space `get8` and `getEncodedP`.
- Uses DWARF pointer encoding constants such as `DW_EH_PE_omit`, `DW_EH_PE_udata4`, and `DW_EH_PE_sdata8`.
- Uses libunwind logging and abort macros through included configuration.
- Depends on `CFI_Parser<A>::FDE_Info`, `CIE_Info`, and `decodeFDE`.

## Integration Points

- Used by ELF unwind-section discovery to resolve a PC to an FDE through `.eh_frame_hdr`.
- Hands successful candidates to the same `CFI_Parser`/`DwarfInstructions` flow as linear `.eh_frame` scanning.
- Complements `FrameHeaderCache.hpp`: the cache helps locate unwind sections for DSOs, and this file searches the header inside a located section.
- The decoded `eh_frame_ptr` can guide fallback or validation logic outside this header, even though `findFDE` primarily uses the table.

## Risks

- The binary search assumes table entries are sorted by starting PC and use fixed-size encodings.
- `getTableEntrySize` aborts on variable-length encodings or unknown encodings rather than falling back to linear search.
- `decodeEHHdr` does not deeply validate every later table read; it relies on `getEncodedP` and the header end limit.
- `sectionLength` is `uint32_t`, so callers must ensure section sizing has already been normalized safely for the target.
- A candidate found by binary search can still fail if the table start is before the target PC but the decoded FDE range does not contain it.

## Test/Build Signals

- Tests should cover empty headers, short non-empty headers, unsupported versions, omitted FDE counts, and fixed table encodings for 2-, 4-, and 8-byte data.
- Lookup tests should include exact PC-start hits, PCs inside a range, PCs at the exclusive end boundary, PCs before the first range, and PCs between adjacent FDEs.
- Malformed-FDE tests should verify that `decodeTableEntry` returns false and emits debug logging without reporting a match.
- ELF-target builds with `.eh_frame_hdr` enabled are the primary build signal; non-ELF platforms may not instantiate this path.
