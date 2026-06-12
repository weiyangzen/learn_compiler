# Research: sources/llvm-project/compiler-rt/lib/asan/asan_scariness_score.h

## Purpose
`asan_scariness_score.h` defines a lightweight heuristic score used in ASan reports to summarize how severe or suspicious an error appears.

## Important APIs/Data Structures
- `ScarinessScoreBase` stores an integer score and a fixed-size description buffer.
- `Clear()` resets score and description.
- `Scare(int add_to_score, const char *reason)` appends a reason string separated by dashes and adds to the score.
- `GetScore()`, `GetDescription()`, `Print()`, and `PrintSimple()` expose score data.
- `ScarinessScore` is a default-constructing subclass that starts cleared.

## Control Flow
Error-description code builds a score by calling `Scare()` for features such as access size, write/read type, or memory category. During report printing, `Print()` emits `SCARINESS: score (description)` only when the score is nonzero and `print_scariness` is enabled.

## Dependencies
The header depends on ASan flags for `print_scariness`, sanitizer printing, and sanitizer libc string concatenation helpers.

## Integration Points
- `asan_errors` stores or computes `ScarinessScore` values consumed by `asan_report.cpp`.
- `__asan_get_report_description()` can return the score description for non-generic current errors.

## Risks
- The description buffer is fixed at 1024 bytes; excessive feature strings would be truncated by `internal_strlcat`.
- The score is heuristic and intended for diagnostics, not programmatic severity decisions.

## Test/Build Signals
- Report tests with `print_scariness=1` should include the score line.
- Error tests should verify composed descriptions remain stable enough for user-facing diagnostics.
- Header-only compilation should stay lightweight because many report/error files can include it.
