# Research: sources/llvm-project/lldb/unittests/DataFormatter/FormattersContainerTest.cpp

## Purpose
This file unit-tests `TypeMatcher`, the matching component used by LLDB data formatter containers to decide whether a formatter applies to a candidate type name.

## Important APIs/Data Structures
`CandidateFromTypeName` builds a minimal `FormattersMatchCandidate` from a `ConstString`, empty `TypeImpl`, and default flags. `TypeMatcher` is constructed either from an exact `ConstString` or an `llvm::RegularExpression`. The file also defines `exact_name_prefixes`, the set of C/C++ tag prefixes exact matching strips: no prefix, `class`, `struct`, `union`, and `enum`.

## Control Flow
The exact-name test loops over all prefixes and checks that exact matchers ignore tag prefixes on both matcher and candidate while still rejecting partial or whitespace-altered names. Regex tests split anchored full-match behavior from substring-search behavior. The remaining tests validate `GetMatchString` and `CreatedBySameMatchString`, including equivalence between exact and regex matchers with identical underlying text.

## Dependencies
The test depends only on `lldb/DataFormatters/FormattersContainer.h`, `FormatClasses.h`, LLVM regular expressions via LLDB headers, and GoogleTest. It does not initialize debugger or host subsystems.

## Integration Points
Formatter categories, summaries, synthetic providers, and related containers use this matching layer to associate user-provided formatter rules with actual type names. Prefix stripping is especially important for Clang-derived C++ names.

## Risks
The file documents one inconsistency: anchored regex matching does not strip `class ` while exact matching does. Consumers relying on regex and exact matchers interchangeably may see different behavior. The final prefix-specific `CreatedBySameMatchString` test has limited assertions and mainly guards self-equivalence rather than cross-prefix equivalence.

## Test/Build Signals
Passing tests indicate stable exact and regex type-name matching semantics, stable match-string reporting, and predictable duplicate-detection behavior for formatter rule registration.
