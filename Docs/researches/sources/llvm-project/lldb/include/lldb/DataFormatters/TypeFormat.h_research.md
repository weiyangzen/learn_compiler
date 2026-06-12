# Research: sources/llvm-project/lldb/include/lldb/DataFormatters/TypeFormat.h

## Purpose
Defines type format providers that render a `ValueObject`'s value using a specific LLDB format or enum type.

## Important APIs/Data Structures
`TypeFormatImpl` defines cascade, skip-pointer, skip-reference, non-cacheable flags, pointer match depth, revision, `Type` kind, `FormatObject`, and `GetDescription`. `TypeFormatImpl_Format` stores an `lldb::Format`. `TypeFormatImpl_EnumType` stores an enum type name and caches compiler types.

## Control Flow
Formatter lookup returns a `TypeFormatImpl`; value printing calls `FormatObject` with a live `ValueObject` to produce the display string. Match flags determine whether formatter applies through typedef/pointer/reference stripping.

## Dependencies
Uses `ValueObject`, `ConstString`, `CompilerType`, LLDB format/type-option enums, and standard function/string/map utilities.

## Integration Points
Used by type format commands, `FormatManager`, `TypeCategoryImpl`, and `ValueObjectPrinter`.

## Risks
Enum type caching is keyed by raw pointers and must not outlive relevant type-system assumptions. Format flags must align with `FormattersMatchCandidate::IsMatch`.

## Test/Build Signals
Tests should cover scalar formats, enum-name lookup, skip/cascade flags, pointer depth, non-cacheable behavior, and description output.
