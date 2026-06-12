# Research: sources/llvm-project/lldb/source/API/SBType.cpp

## Purpose

`SBType.cpp` implements the public type-introspection API plus related wrappers for type lists, fields, static fields, enum members, and member functions. It exposes compiler type properties, derived types, layout, templates, fields, bases, modules, and descriptions.

## Important APIs and Data Structures

- `SBType` stores a `TypeImplSP`, which wraps LLDB's `CompilerType`/type implementation.
- Type transformation APIs include pointer, pointee, reference, typedefed, dereferenced, array, vector element, unqualified, canonical, and enumeration integer types.
- Type property APIs include byte size/alignment, type class, basic type, type flags, completeness, aggregate/function/pointer/array/vector/reference/typedef/anonymous/scoped-enum checks, names, module, and template arguments.
- Member wrappers include `SBTypeMember`, `SBTypeStaticField`, `SBTypeMemberFunction`, `SBTypeList`, and enum-member list support.
- Value-producing APIs include static-field constant values and integral template argument values as `SBValue`.

## Control Flow

Most `SBType` methods validate `m_opaque_sp` and then delegate to `TypeImpl` or its `CompilerType`. Derived-type APIs construct new `TypeImpl` shared pointers from transformed compiler types. Field/base enumeration uses compiler callbacks and wraps each result with offsets and names. Template-value and static-field paths create scalar/data-backed `ValueObjectConstResult` objects for public `SBValue` return. List and member helper classes own private impl objects and expose copy/reset/ref helpers.

## Dependencies

The file depends on SB type/module/stream/value wrappers, `TypeImpl`, `CompilerType`, `CompilerDecl`, `TypeSystem`, `Mangled`, `ConstString`, `DataExtractor`, `Scalar`, `ValueObjectConstResult`, LLVM `APSInt`, optional/expected utilities, and instrumentation.

## Integration Points

`SBType` is returned by `SBTarget` type lookup, value inspection, frame variables, module debug info, and type formatter APIs. It feeds `SBTypeEnumMember`, `SBTypeList`, and formatter matching by exposing names, layouts, and compiler metadata.

## Risks

Type information may be incomplete or language-plugin dependent, so byte sizes, fields, template arguments, and member functions can fail or return empty wrappers. Offset units differ by API (`GetOffsetInBytes()` versus `GetOffsetInBits()`). Constant/template values need target byte order and address size to become meaningful `SBValue` objects. Many APIs return default values for invalid types, so client-side validity checks are critical.

## Test/Build Signals

Runtime signals include type lookup for C/C++/ObjC and other supported languages, field/base/template enumeration, enum-member extraction, static constants, member-function metadata, byte size/alignment, and incomplete-type handling. Build signals include compatibility with evolving `CompilerType`, `TypeImpl`, and value-object APIs.
