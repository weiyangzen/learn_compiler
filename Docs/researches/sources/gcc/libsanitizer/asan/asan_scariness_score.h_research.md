# Research: sources/gcc/libsanitizer/asan/asan_scariness_score.h

## Purpose
`asan_scariness_score.h` defines a small heuristic scoring utility used to classify how severe or “scary” an ASan error report should appear. It is not part of memory checking itself; it is presentation/report-enrichment logic.

## Important APIs/data structures
- `ScarinessScoreBase`
  - `Clear()`: resets accumulated description and numeric score.
  - `Scare(int add_to_score, const char *reason)`: appends a reason token and increments the score.
  - `GetScore()`, `GetDescription()`: accessors.
  - `Print()`: conditionally emits the score if `flags()->print_scariness` is enabled.
  - `PrintSimple(int, const char *)`: one-shot helper.
- `ScarinessScore`: trivial derived type whose constructor calls `Clear()`.
- Internal storage: `int score` plus `char descr[1024]`.

## Control flow
Users of this header construct `ScarinessScore`, call `Scare()` one or more times to add weighted attributes such as access size or bug class, then call `Print()` or read back the aggregate values. `Scare()` concatenates reason fragments with `-` separators, so the final description is built incrementally in the order features are added.

## Dependencies
- `asan_flags.h` for `flags()->print_scariness`.
- `sanitizer_common/sanitizer_common.h` and `sanitizer_libc.h` for printing and safe internal string concatenation.

## Integration points
- Error-reporting code can attach human-readable severity metadata without duplicating formatting logic.
- Because the API is header-only and lightweight, it can be embedded directly in report generation paths with minimal linkage overhead.

## Risks
- The description buffer is fixed at 1024 bytes, so many concatenated reason strings can truncate output.
- Scores are heuristic and manually chosen; they can drift from user expectations if new bug categories are added without rebalancing.
- `Print()` depends on runtime flags, so report consumers should not assume scariness text is always emitted.

## Test/build signals
- This is header-only logic, so build validation mostly comes from successful inclusion and from report formatting tests that enable `print_scariness`.
- The file comment documents representative outputs such as `4-byte-read-heap-buffer-overflow`, which signals the intended shape of downstream report strings.
