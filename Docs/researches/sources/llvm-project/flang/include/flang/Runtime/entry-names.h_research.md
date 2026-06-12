# Research: sources/llvm-project/flang/include/flang/Runtime/entry-names.h

## Purpose
Defines the runtime symbol naming scheme used to keep Flang runtime entry points out of user namespace and to encode an ABI revision into external names.

## Important APIs/Data Structures
- `RTNAME(name)` expands to `_FortranA<name>` by default.
- `RTDECL(name)` and `RTDEF(name)` apply `RT_API_ATTRS` to declarations/definitions using `RTNAME`.
- `RTNAME_STRING(name)` stringifies the decorated symbol name.
- `NAME_WITH_PREFIX_AND_REVISION` performs token concatenation.

## Control Flow
No runtime control flow. The preprocessor decorates names at compile time.

## Dependencies
Includes `flang/Common/api-attrs.h` for `RT_API_ATTRS`.

## Integration Points
Every runtime public ABI header in this group uses these macros for entry-point declarations. The revision letter `A` is part of link compatibility between compiler-generated calls and runtime library symbols.

## Risks
Changing the revision or prefix is an ABI break unless all generated code and runtime libraries change together. Locally overriding `RTNAME`, `RTDECL`, or `RTDEF` can alter symbol names and should be tightly controlled.

## Test/Build Signals
Link tests are the key signal: generated code must resolve `_FortranA...` symbols. ABI/symbol-list tests should confirm expected decorated names for runtime entry points.
