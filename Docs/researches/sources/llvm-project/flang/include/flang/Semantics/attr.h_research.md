# Research: sources/llvm-project/flang/include/flang/Semantics/attr.h

## Purpose
Defines the semantic attribute enumeration and attribute-set wrapper used by Flang semantic analysis to represent Fortran declaration/procedure attributes.

## Important APIs/Data Structures
- `Attr` enum includes attributes such as `ABSTRACT`, `ALLOCATABLE`, `BIND_C`, `INTENT_IN`, `POINTER`, `PUBLIC`, `PURE`, `RECURSIVE`, `SAVE`, `TARGET`, `VALUE`, and others.
- `Attrs` derives from `common::EnumSet<Attr, Attr_enumSize>`.
- Convenience predicates: `HasAny` and `HasAll`.
- Validation API: `CheckValid(const Attrs &allowed)`.
- Formatting APIs: `AttrToString`, `operator<<(Attr)`, and `operator<<(Attrs)`.

## Control Flow
Semantic code constructs and combines `Attrs` sets, checks them against allowed sets for a context, and formats them for diagnostics or dumps. `HasAny` and `HasAll` are constexpr bitset-style checks.

## Dependencies
Includes `enum-set.h`, `idioms.h`, `<cinttypes>`, and `<string>`, with `llvm::raw_ostream` forward-declared.

## Integration Points
Used by symbol and declaration semantic analysis to record and validate attributes. Formatting integrates with LLVM output streams and user-facing Fortran spelling through `AttrToString`.

## Risks
Adding or renaming attributes must stay synchronized with parser/name-resolution behavior and diagnostic spelling. `CheckValid` reports internal errors if disallowed attributes appear, so allowed-set construction must be correct for each context.

## Test/Build Signals
Tests should cover attribute parsing, invalid attribute combinations, access/procedure attributes, string formatting, and stream output. Build signals include enum-set compatibility when attributes are added.
