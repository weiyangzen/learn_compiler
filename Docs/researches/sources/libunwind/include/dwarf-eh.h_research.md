# Research: sources/libunwind/include/dwarf-eh.h

## Purpose
This header defines the compact `.eh_frame_hdr` layout and associated constants used when libunwind consumes DWARF exception-handling metadata. It complements the larger DWARF model in `dwarf.h` with the wire-format header structure needed for fast lookup.

## Important APIs/Data Structures
- Constant `DW_EH_VERSION`.
- Packed structure `dwarf_eh_frame_hdr`.
- Includes `dwarf.h` and `libunwind_i.h` to align EH parsing with libunwind’s internal types and pointer-reading helpers.

## Control Flow
- No executable control flow lives here.
- The important semantic flow is structural: code that parses unwind tables reads a `dwarf_eh_frame_hdr`, then uses the encoding fields to locate the FDE table and supporting metadata.

## Dependencies
- Depends on `dwarf.h` enums/macros and internal types from `libunwind_i.h`.
- Uses packing attributes to match on-disk/in-memory EH frame header layout.

## Integration Points
- Consumed by DWARF unwind-table readers in the machine-independent unwind implementation.
- Works with `dwarf_read_encoded_pointer` and related helpers declared elsewhere.

## Risks
- Layout correctness is critical; padding or packing mismatches would corrupt unwind-table interpretation.
- EH header handling is architecture-independent but still sensitive to endianness and encoded-pointer policy defined in surrounding DWARF code.

## Test/Build Signals
- Signals are indirect: successful unwind-table discovery and correct exception/unwind behavior on binaries that publish `.eh_frame_hdr`.
- Header-only changes would primarily show up through compile success and DWARF-related test execution.
