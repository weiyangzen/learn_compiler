# Research: sources/llvm-project/lldb/include/lldb/API/SBType.h

## Purpose
`SBType.h` exposes LLDB type information. It defines `SBTypeMember`, `SBTypeMemberFunction`, `SBTypeStaticField`, `SBType`, and `SBTypeList` for fields, methods, static data, type transformations, enum members, templates, functions, and lists.

## Important APIs/Data Structures
`SBType` includes byte size/alignment, kind predicates, pointer/reference/typedef/canonical/array/vector transformations, field/base/member function/static field queries, enum member access, template argument APIs, function argument/return types, `GetDisplayTypeName`, `GetTypeClass`, `GetFlags`, `GetModule`, and equality. Helper classes expose member offsets, bitfields, method signatures, and static field constant values.

## Control Flow
Targets, modules, values, and symbol contexts return types. Clients inspect structure, derive related types, enumerate members/functions/templates, or use types to cast/create values.

## Dependencies
Includes `SBDefines.h`; uses values, modules, targets, type lists, enum member lists, streams, and private type/member implementations.

## Integration Points
Integrated with `SBValue`, `SBTarget` type lookup/basic types, `SBModule` type lookup, formatter APIs, and scripting bridges.

## Risks
Type information depends on debug info quality and language plugins. Recursive, incomplete, anonymous, typedef, and template types need careful validity checks.

## Test/Build Signals
Tests should cover primitive/composite types, pointers/references/arrays/vectors, fields/base classes/bitfields, enum members, member functions, templates, canonical/typedef behavior, and cross-module type equality.
