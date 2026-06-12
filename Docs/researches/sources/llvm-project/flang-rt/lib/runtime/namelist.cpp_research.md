# Research: sources/llvm-project/flang-rt/lib/runtime/namelist.cpp

## Purpose
`namelist.cpp` implements formatted NAMELIST input/output. It emits group syntax, parses group headers/items, handles subscripts, substrings, components, storage-sequence extensions, and cooperates with list-directed I/O.

## Important APIs/Data Structures
Public APIs include `IODEF(OutputNamelist)`, `IODEF(InputNamelist)`, and `IsNamelistNameOrSlash`. Important helpers include `GetLowerCaseName`, `GetSubscriptValue`, `HandleSubscripts`, `HandleSubstring`, `HandleComponent`, `StorageSequenceExtension`, `SkipNamelistGroup`, and `HasDefinedIoSubroutine`. Key data structures are `NamelistGroup`, `NamelistGroup::Item`, `Descriptor`, `DescriptorAddendum`, `StaticDescriptor`, `typeInfo::DerivedType`, `typeInfo::Component`, and `NonTbpDefinedIoTable`.

## Control Flow
Output writes `&GROUP`, each item name and value, then `/`, using descriptor I/O or derived-type defined I/O. Input searches for a matching `&` or `$` group header, finds item names, builds temporary pointer descriptors for sections/components/substrings, consumes `=`, and delegates value transfer to descriptor or derived-type input. It stops at `/` or the next group header and resets list-directed slash state.

## Dependencies
The file depends on NAMELIST declarations, descriptor I/O, encoded output, I/O statement state, type-info support, and the public I/O API. It also uses algorithm/string/limits utilities.

## Integration Points
NAMELIST is layered on list-directed formatted input/output through `IoStatementState`. Derived-type support integrates with type-bound and non-type-bound defined I/O lookup. Descriptor section creation links NAMELIST parsing to the descriptor runtime.

## Risks
Parsing is stateful and error-prone around repeated names, comments/extensions, decimal comma separators, `nan(...)` ambiguity, component arrays, substring bounds, and storage-sequence extension behavior. Temporary descriptor addenda must be preserved when descriptor shape is rewritten.

## Test/Build Signals
Tests should cover output formatting, group search/skip, unknown items, array sections/triplets, substrings, derived components, defined formatted I/O, decimal comma separators, slash termination, EOF, long identifiers, and malformed subscripts.
