# Research: sources/linux/tools/testing/selftests/splice/default_file_splice_read.c

## Purpose
This helper invokes a large splice from stdin to stdout to test default file splice read behavior.

## Important APIs/data structures
- Defines `_GNU_SOURCE`.
- Includes `<fcntl.h>` for `splice`.
- Calls `splice(0, 0, 1, 0, 1 << 30, 0)`.

## Control flow
`main` performs one splice from file descriptor 0 to file descriptor 1 for up to one gigabyte, ignores the return value, and exits zero.

## Dependencies
It depends on Linux `splice` and the caller setting stdin/stdout to the desired test endpoints.

## Integration points
`default_file_splice_read.sh` runs this helper with stdin redirected from `/dev/null` and counts stdout bytes.

## Risks
Because the helper ignores splice errors, the shell wrapper must infer correctness from output length. The large requested length is intentional but relies on the input endpoint returning EOF promptly.

## Test/build signals
Build signal is the generated helper binary. Runtime signal for the wrapper is zero bytes copied from `/dev/null`.
