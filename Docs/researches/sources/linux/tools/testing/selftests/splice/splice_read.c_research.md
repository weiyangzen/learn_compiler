# Research: sources/linux/tools/testing/selftests/splice/splice_read.c

## Purpose
This helper opens a file and splices either a requested byte count or the file's size to stdout.

## Important APIs/data structures
- Uses `open`, `fstat`, `splice`, `close`, `perror`, and standard exit codes.
- Parses optional byte count with `atol`.
- Guards implicit file-size mode against `statbuf.st_size > INT_MAX`.

## Control flow
`main` validates arguments, opens the input file read-only, chooses a splice size from argv or `fstat`, invokes `splice(fd, NULL, STDOUT_FILENO, NULL, size, SPLICE_F_MOVE)`, reports errors, closes the fd, and exits success if splice succeeded.

## Dependencies
It depends on Linux `splice`, ordinary file open/stat behavior, and stdout being a suitable splice target.

## Integration points
`short_splice_read.sh` uses this helper to compare spliced output against ordinary reads for procfs paths.

## Risks
`atol` provides minimal validation, and a successful short splice is not checked against the requested size by this helper. Scripts must validate content and length.

## Test/build signals
Build signal is the `splice_read` helper. Runtime signal is stdout containing the spliced bytes or a nonzero exit with an error printed by `perror`.
