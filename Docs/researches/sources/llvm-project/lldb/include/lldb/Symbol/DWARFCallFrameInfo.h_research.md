# Research: sources/llvm-project/lldb/include/lldb/Symbol/DWARFCallFrameInfo.h

## Purpose
Declares DWARF `.debug_frame` and `.eh_frame` call-frame information parsing and unwind-plan generation.

## Important APIs/Data Structures
`DWARFCallFrameInfo` implements CFI lookup with `Type` (`EH` or `DWARF`), `CIE` and `FDE` records, CIE maps, FDE range maps, flags, mutex-protected parse state, and public APIs for address-range lookup, unwind-plan retrieval, function address/size extraction, and FDE iteration. Private helpers parse CIE/FDE records, build FDE indexes, decode CFI data, and handle DWARF opcodes.

## Control Flow
Queries lazily parse CFI data and build an FDE index. For an address or set of ranges, the reader finds matching FDEs, resolves their CIEs, interprets common and extended DWARF unwind opcodes, and builds an `UnwindPlan`.

## Dependencies
Depends on map/mutex/optional, address ranges, DWARF constants, `ObjectFile`, `UnwindPlan`, `Flags`, `RangeMap`, and LLDB private declarations.

## Integration Points
Integrated by unwind-table logic and `FuncUnwinders` as the standard debug/exception frame unwind source.

## Risks
DWARF CFI parsing is encoding-heavy and target-dependent. EH-frame versus debug-frame differences, augmentation data, register numbering, and lazy parse synchronization are high-risk areas. Incorrect unwind plans can affect every stack trace.

## Test/Build Signals
Build signals come from LLDB symbol/unwind modules compiling against these declarations. Runtime signals include symbol lookup, source lookup, stack unwinding, variable resolution, line table queries, and debug-info parser tests.
