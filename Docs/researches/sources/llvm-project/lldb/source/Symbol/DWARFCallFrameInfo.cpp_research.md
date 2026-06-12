# Research: sources/llvm-project/lldb/source/Symbol/DWARFCallFrameInfo.cpp

## Purpose
`DWARFCallFrameInfo.cpp` parses `.eh_frame` and `.debug_frame` call-frame information and builds LLDB `UnwindPlan` objects. It indexes FDEs by function address, parses CIE/FDE instructions lazily, and converts DWARF CFA opcodes into unwind rows.

## Important APIs/data structures
- `DWARFCallFrameInfo` is constructed with an `ObjectFile`, section, and type (`EH` or `DWARF`).
- `GetUnwindPlan()` returns an `UnwindPlan` for one address or a set of ranges.
- `GetAddressRange()`, `GetFirstFDEEntryInRange()`, `GetFunctionAddressAndSizeVector()`, and `ForEachFDEEntries()` expose FDE index information.
- `GetCFIData()` lazily reads section contents; `GetFDEIndex()` builds and sorts the address-to-FDE map.
- `ParseCIE()` parses common frame metadata, augmentation strings, pointer encodings, and initial instructions.
- `ParseFDE()` parses one frame description entry and produces FDE range, signal-trap flag, return-address register, and rows.
- `HandleCommonDwarfOpcode()` handles shared DWARF CFA opcodes for CIE and FDE parsing.
- Local helpers `GetGNUEHPointer()` and `IsCIEMarker()` decode EH pointer encodings and distinguish CIEs from FDEs.

## Control flow
`GetUnwindPlan()` first verifies that the searched address belongs to the same object file, creates a compiler-sourced plan, and loops over requested ranges. For each range it finds the first intersecting FDE, parses it, slides rows relative to the requested start address, appends rows, records valid ranges, and returns null if no rows were found. `GetFDEIndex()` reads CFI data once, scans records by length, parses and caches CIEs, converts FDE start and length through the CIE pointer encoding, clears ARM/Thumb bit zero, appends entries, and sorts the map. `ParseFDE()` translates EH relative CIE ids, decodes range base/length, skips FDE augmentation data, initializes the row from the CIE, and interprets row-creation, restore, remember/restore-state, val-offset, and common CFA opcodes until the FDE ends.

## Dependencies
The file depends on `ObjectFile`, `Section`, `Module`, `DataExtractor`, `AddressRange`, `UnwindPlan`, DWARF constants, `ArchSpec`, `RegisterContext`, `Thread`, LLDB logging/timers, and `Debugger::ReportError()`. It uses LLVM DWARF constants and EH pointer encodings.

## Integration points
`FuncUnwinders` asks `UnwindTable` for `.eh_frame` and `.debug_frame` providers and caches the resulting plans for call-site and non-call-site unwinding. Symbol discovery can use the FDE address/size vector to identify function ranges. The unwind rows generated here interact with ABI defaults, assembly augmentation, symbol-file unwind plans, and compact unwind fallback.

## Risks
Invalid lengths, CIE offsets, or unsupported CFI versions clear or reject the index. Encrypted sections are ignored. Pointer-encoding handling is subtle; PC-relative, data-relative, signed, aligned, and DWARF32/DWARF64 paths must keep offsets correct. Some DWARF opcodes are ignored or only partially handled, so unusual producer output may produce incomplete plans. `ParseFDE()` asserts that the CIE exists after index construction. State-stack underflow is logged but parsing continues. The code treats `.debug_frame` as not reliably valid at all instructions despite the theoretical model.

## Test/build signals
Tests should cover `.eh_frame` and `.debug_frame`, DWARF32 and DWARF64 lengths, CIE versions through 4, augmentation strings containing `z`, `L`, `P`, `R`, and `S`, pointer encodings, ARM/Thumb address-bit clearing, malformed offsets, empty rows, row sliding for nonzero range starts, remember/restore state, CFA expressions, and fallback behavior in `FuncUnwinders`.
