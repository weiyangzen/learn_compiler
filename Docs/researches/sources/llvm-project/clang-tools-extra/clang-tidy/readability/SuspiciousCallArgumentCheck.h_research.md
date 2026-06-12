# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/SuspiciousCallArgumentCheck.h

## Purpose
Declares the readability check that flags likely swapped call arguments using name-similarity heuristics.

## Important APIs/Data Structures
The class derives from `ClangTidyCheck`. It defines `Heuristic` and `BoundKind` enums, `SmallVectorSize`, `HeuristicCount`, configuration fields for minimum identifier length, applied heuristics, bounds, and abbreviations, plus runtime vectors for argument and parameter names/types.

## Control Flow
The implementation reads options, registers call matchers, populates runtime vectors per call, checks pair comparability, detects swapped names, and emits diagnostics.

## Dependencies
Depends on `../ClangTidyCheck.h`, `llvm/ADT/StringSet.h`, and `<optional>`.

## Integration Points
Implemented by `SuspiciousCallArgumentCheck.cpp` and registered as `readability-suspicious-call-argument`.

## Risks
Runtime state is stored on the check object and cleared/refilled per matched call. The heuristic count depends on the enum layout ending at `Dice`.

## Test/Build Signals
Build verifies enum/static count consistency and helper declarations. Runtime tests should exercise every heuristic and option.
