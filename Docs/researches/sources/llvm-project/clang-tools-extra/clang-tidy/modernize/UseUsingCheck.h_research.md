# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/UseUsingCheck.h

## Purpose
Declares `UseUsingCheck`, a C++11 modernize check that replaces typedefs with using aliases.

## Important APIs/Data Structures
Important state includes options `IgnoreMacros` and `IgnoreExternC`, source locations for prior replacements, tag declaration ranges, and cached first typedef type/name for grouped declarations.

## Control Flow
The check follows clang-tidy callback flow: options are stored, matchers registered, and each matched declaration processed with state from prior related matches.

## Dependencies
Depends on `ClangTidyCheck` and LLVM containers via declarations in the included clang headers.

## Integration Points
Integrated through the modernize module and C++11 language gating.

## Risks
Stateful handling of grouped typedefs means matcher visitation order is an important assumption.

## Test/Build Signals
Build/test signals include option serialization and grouped typedef rewrite tests.
