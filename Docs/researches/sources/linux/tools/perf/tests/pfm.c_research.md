# Research: sources/linux/tools/perf/tests/pfm.c

## Purpose
Tests parsing of libpfm4 event strings and event groups through perf's `--pfm-events` option parser.

## Important APIs/Data Structures
Under `HAVE_LIBPFM`, local tests call `parse_libpfm_events_option()`, `count_pfm_events()`, and `evlist__nr_groups()` against new evlists. The test cases are `test__pfm_events()` and `test__pfm_group()`.

## Control Flow
Each table entry creates an evlist, parses a libpfm event expression, counts generated evsels, checks group count, then deletes the evlist. Inputs cover empty strings, valid events, duplicate events, invalid names, partial invalid lists, empty groups, repeated groups, and malformed braces.

## Dependencies
Requires perf built with libpfm support. Without `HAVE_LIBPFM`, both subtests return `TEST_SKIP`.

## Integration Points
Registered as `Test libpfm4 support` with explicit skip reasons for not-compiled-in support.

## Risks
Expected counts encode parser recovery behavior for invalid tokens; intentional parser behavior changes must update the table. The test does not open events on hardware.

## Test/Build Signals
`TEST_ASSERT_EQUAL()` validates event and group counts. Passing means parser output shape matches expected libpfm integration behavior.
