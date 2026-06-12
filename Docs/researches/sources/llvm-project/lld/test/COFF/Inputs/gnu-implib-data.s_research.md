# Research: sources/llvm-project/lld/test/COFF/Inputs/gnu-implib-data.s

## Purpose
Defines the data-import member of a GNU-style import library for symbol `data`. It exercises lld's ability to consume MinGW/GNU import archive members that provide `__imp_` data pointers rather than function thunks.

## Important APIs/Data Structures
Important constructs are global symbol `__imp_data`, `.idata$4`, `.idata$5`, `.idata$6`, and `.idata$7` sections, `.rva` relocations to `.Lhint_name` and `_head_test_lib`, and the hint/name string `data`.

## Control Flow
The object contributes IAT and INT entries for `data`; the `.idata$7` relocation pulls in the archive header and trailer members. During linking, lld orders `$`-suffixed idata sections and builds the import descriptor for the DLL named by the companion head/tail objects.

## Dependencies
Depends on companion `gnu-implib-head.s` and `gnu-implib-tail.s`, COFF `.idata$N` sorting, and import library archive extraction based on relocations and undefined references.

## Integration Points
Integrated in import library tests that assemble the GNU import members, archive them, and link a client requiring `__imp_data` or imported data semantics.

## Risks
The object deliberately uses a seemingly unnecessary `.idata$7` relocation; removing it may prevent archive extraction of header/trailer members. Pointer-width assumptions and section ordering are sensitive to the target triple used by the assembling test.

## Test/Build Signals
Expected signals are assembly success, archive extraction of head/data/tail members, and linked import tables containing a hint/name import named `data`.

