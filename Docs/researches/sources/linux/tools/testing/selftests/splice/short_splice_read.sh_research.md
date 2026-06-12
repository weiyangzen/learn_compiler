# Research: sources/linux/tools/testing/selftests/splice/short_splice_read.sh

## Purpose
This shell test checks splice behavior on selected procfs pseudo-files, especially that unsupported seq/special files fail rather than returning misleading short reads.

## Important APIs/data structures
- Defines helpers `expect_success`, `expect_failure`, `do_splice`, and `test_splice`.
- Uses generated `splice_read` helper.
- Compares full file content from `cat` and two-character prefixes against spliced output.
- Tests `/proc/$$/limits` and `/proc/$$/comm` through `expect_failure`.

## Control flow
`expect_failure` runs `test_splice` for each target and records failure if the splice path unexpectedly succeeds. `test_splice` reads the file normally, derives the expected full and two-byte outputs, and asks `do_splice` to compare helper output for 4096-byte and 2-byte splice requests.

## Dependencies
The script depends on procfs, shell utilities `cat`, `grep`, and `cut`, and the `splice_read` helper in the same directory.

## Integration points
The splice Makefile registers this script as a kselftest and builds `splice_read`.

## Risks
The comments note that splice fallback removal changed expectations: many pseudofile splice cases now should fail. Output comparisons can be affected by procfs content changes between normal read and splice attempt.

## Test/build signals
Runtime success is exit code 0 after both procfs cases correctly fail. Diagnostics are printed to stderr with `ok`, `FAIL`, and comparison details.
