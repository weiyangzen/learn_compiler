# Research: sources/linux/tools/testing/selftests/splice/default_file_splice_read.sh

## Purpose
This shell test verifies that default file splice read from `/dev/null` does not leak bytes.

## Important APIs/data structures
- Runs `./default_file_splice_read </dev/null | wc -c`.
- Stores the byte count in `n`.
- Uses a simple string comparison against `0`.

## Control flow
The script counts helper output bytes. If the count is zero it exits success; otherwise it reports the leaked byte count and exits failure.

## Dependencies
It depends on the generated helper, `/dev/null`, shell, and `wc`.

## Integration points
The splice Makefile registers this as a kselftest script and builds the helper it invokes.

## Risks
The test assumes it is run from the directory containing `default_file_splice_read`. Any nonzero helper output is treated as a kernel regression.

## Test/build signals
Runtime success is exit code 0 with no diagnostic. Failure prints `default_file_splice_read broken: leaked <n>`.
