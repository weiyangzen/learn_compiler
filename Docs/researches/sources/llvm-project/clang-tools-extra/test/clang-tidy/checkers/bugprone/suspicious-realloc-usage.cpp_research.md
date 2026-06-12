# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/suspicious-realloc-usage.cpp

## Purpose
This fixture tests `bugprone-suspicious-realloc-usage`, warning when the result of `realloc` is assigned back to the original pointer before preserving the old value.

## Important APIs/Data Structures
The file declares global `realloc`, `std::realloc`, namespace aliases, pointer wrapper structs `P`, `P1`, templated `P2`, `getPtr`, and global `g_p`.

## Control Flow
Template and non-template functions assign `realloc` results to raw pointers, member pointers, references, and globals. No-warning functions show safe copies before reallocation, unrelated pointer updates, and null-child cases.

## Dependencies
The RUN line invokes `%check_clang_tidy %s bugprone-suspicious-realloc-usage %t`.

## Integration Points
It validates function-name matching across namespaces, assignment-target identity, member-expression tracking, template instantiation, pre-existing copy detection, and pointer alias shapes.

## Risks
Pointer identity analysis can be conservative or over-eager. False positives are possible when a safe copy exists but is not recognized; false negatives occur if member or reference assignments are missed.

## Test/Build Signals
Passing means warnings appear for assignments that overwrite the only known pointer and are suppressed for cases with a preserved copy or different target.
