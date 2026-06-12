# Research: sources/gcc/libgomp/affinity-fmt.c

## Purpose
This file implements the OpenMP affinity-formatting API: it stores the active affinity format string and renders runtime values such as team number, thread number, host name, native thread id, and CPU place lists into printable text.

## Important APIs/Data Structures
Public entry points are `omp_set_affinity_format`, `omp_get_affinity_format`, `omp_capture_affinity`, and `omp_display_affinity`; internal helpers include `gomp_display_affinity`, `gomp_display_hostname`, and the `affinity_types[]` table that maps long names like `{team_num}` to single-character specifiers.

## Control Flow
Formatting walks the user string one `%` directive at a time, parses width/justification modifiers, normalizes long-form names, and dispatches each directive to an integer, string, hostname, native-thread-id, or place-rendering helper. `omp_display_affinity` uses a stack buffer first and retries with heap storage if the rendered output is larger.

## Dependencies
It depends on libgomp thread/team state (`gomp_thread`, `gomp_thread_self`, `gomp_affinity_format_var`), generic allocation helpers, and optional platform calls such as `gethostname`, `uname`, and `getpid`.

## Integration Points
The `%A` path calls `gomp_display_affinity_place`, so this file is tightly coupled to the platform-specific affinity implementation in `affinity.c` or `config/*/affinity.c`. The `omp_get_team_num` and `omp_get_num_teams` aliases let the formatter share the same exported runtime symbols as the rest of libgomp.

## Risks
Malformed format strings are fatal, not recoverable. The code also has explicit overflow checks while accumulating output length, so incorrect size handling would surface as a runtime abort in affinity capture paths.

## Test/Build Signals
Signals include successful compilation with optional `unistd.h`, `inttypes.h`, and `uname` support, correct rendering of long and short directives, and fallback behavior when platform hostname or thread-id helpers are missing.
