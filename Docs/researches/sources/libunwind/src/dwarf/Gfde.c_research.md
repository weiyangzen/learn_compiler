# Research: sources/libunwind/src/dwarf/Gfde.c

## Purpose
Parses CIE and FDE records from `.eh_frame` and `.debug_frame` and extracts unwind procedure metadata for a given frame descriptor.

## Important APIs/Data Structures
Exports `dwarf_extract_proc_info_from_fde()`. Internal helpers include `is_cie_id()` and `parse_cie()`. Main data structure produced is `struct dwarf_cie_info`, later stored in `pi->unwind_info`.

## Control Flow
The parser reads the frame record length in 32-bit or 64-bit DWARF form, resolves the associated CIE, parses augmentation strings and encodings, then reads the FDE’s start IP, range, optional LSDA and signal-frame ABI markers, and instruction bounds. It supports both `.eh_frame` relative encoding and `.debug_frame` absolute-base rules.

## Dependencies
Depends on `dwarf_i.h`, generic DWARF readers, and `dwarf_read_encoded_pointer()` from `Gpe.c`.

## Integration Points
Used by both unwind-table search (`Gfind_proc_info-lsb.c`) and state-machine construction (`Gparser.c`). It is the bridge from raw frame sections to `unw_proc_info_t`.

## Risks
This parser carries multiple ABI subtleties: augmentation strings, mixed 32/64-bit formats, signal-frame markers, and section-relative pointer semantics. A parsing bug here cascades into wrong CFA computation later.

## Test/Build Signals
Coverage should include `.eh_frame` and `.debug_frame`, 32-bit and 64-bit records, signal-frame augmentations, LSDA pointers, and malformed CIE/FDE rejection.
