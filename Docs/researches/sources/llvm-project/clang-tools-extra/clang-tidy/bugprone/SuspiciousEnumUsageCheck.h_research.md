# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/SuspiciousEnumUsageCheck.h

## Purpose
Finds suspicious enum operations, especially mixing values from different enum types and non-power-of-two enum constants used as bitmask values in strict mode. This header is the declaration boundary for that behavior.

## Important APIs/Data Structures
`SuspiciousEnumUsageCheck` stores `StrictMode`; helper structures/functions compute enum value ranges, enum length, non-power-of-two literal counts, and bitmask-likeness. Header-level state and overrides are the important API surface. Includes visible here: `../ClangTidyCheck.h`. Declared classes include `SuspiciousEnumUsageCheck`.

## Control Flow
Runtime control flow is implemented in the corresponding `.cpp`; this header fixes which hooks clang-tidy may call, such as constructors, `storeOptions`, `registerMatchers`, `check`, traversal-kind, and language-version overrides when declared.

## Dependencies
Depends primarily on the local clang-tidy base header included by this declaration and the forward-declared AST matcher types used by the virtual method signatures. Includes visible here: `../ClangTidyCheck.h`. Declared classes include `SuspiciousEnumUsageCheck`.

## Integration Points
This declaration is consumed by the check registration code elsewhere in clang-tidy and by its corresponding implementation file. It keeps option/state members private to the check class where present.

## Risks
Header changes can break the check ABI within clang-tools-extra or desynchronize the `.cpp` implementation. Bitmask detection is heuristic and range-based; enums with deliberate aggregate constants or overlapping ranges can be noisy; empty enums require special handling.

## Test/Build Signals
Build signals are constructor/override signature consistency, include completeness, and successful linkage with the corresponding implementation. Signals include strict-mode option storage, disjoint-range suppression, non-power-of-two diagnostics, and note emission at bitmask use sites.
