# Research: sources/linux/lib/glob.c

## Purpose

This file implements small shell-style glob matching for kernel users that need whole-string pattern checks, especially device denylist-style matching. It is intentionally non-recursive and does not implement pathname-specific shell behavior.

## Important APIs/Data Structures

- `glob_match(const char *pat, const char *str)` is the sole exported API.
- Supported pattern metacharacters are `?`, `*`, `[ ... ]`, and backslash escaping.
- Character classes support `!` inversion, ranges with `-`, and `]` as the first class character.
- Backtracking state is held in `back_pat` and `back_str`, representing the most recent `*` retry point.

## Control Flow

The matcher walks pattern tokens and string bytes in a single loop. `?` consumes any non-NUL byte. `*` records a backtracking point and optimizes a trailing star as an immediate match. Character classes scan spans until `]`, compare the current string byte against each span, and account for inversion. Literal mismatches jump to the backtracking path, which retries from the last star one byte later in the string. If there is no star or the string is exhausted, matching fails. A literal NUL match returns true, which enforces whole-string matching.

## Dependencies

- Includes `<linux/glob.h>` for declaration and `<linux/export.h>` for symbol export.
- Includes `<linux/module.h>` because the implementation can be built as a module when a dependent subsystem is modular.
- Uses `__pure` annotation and `fallthrough`.

## Integration Points

- Exported as `glob_match` for kernel subsystems that need pattern matching without pulling in heavier pathname glob logic.
- Module metadata declares dual MIT/GPL licensing and a short description.

## Risks

- The implementation deliberately does not treat `/` or leading `.` specially, so it is not a full shell pathname matcher.
- It supports glob-style `!` class inversion but not regex-style `^`; callers must document accepted pattern syntax.
- Malformed classes without a closing bracket are treated as literal `[`, which is lenient but may hide configuration mistakes.
- Runtime is bounded but can be quadratic for star-heavy patterns against long strings.

## Test/Build Signals

- Build signal is the exported symbol and optional module metadata.
- Useful runtime tests include whole-string matches, trailing `*`, escaped metacharacters, inverted classes, malformed classes, and worst-case backtracking examples.
- There is no in-file test harness.
