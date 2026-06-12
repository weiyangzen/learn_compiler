# Research: sources/linux/tools/bootconfig/test-bootconfig.sh

## Purpose
This shell script is the regression test suite for the `bootconfig` command. It validates basic CLI behavior, initrd append/delete mechanics, parser limits, same-key semantics, quoting, whitespace handling, error locations, and sample-file expectations.

## Important APIs/Data Structures
The script uses `xpass` and `xfail` wrappers to count success and failure cases in `NG` and `NO`. Test files are created with `mktemp`: `INITRD`, `TEMPCONF`, and `OUTFILE`. `BOOTCONF` points at the built binary, optionally under the output directory passed as `$1`.

## Control Flow
The script sets cleanup traps, runs basic show/delete checks, creates a dummy initrd, applies a config, verifies size alignment, tests repeated apply and delete, checks noisy output, stresses node and file-size limits, validates append and override same-key modes, checks quote preservation and trailing-space behavior, verifies parse-error line/column reporting, and finally loops over `samples/bad-*` and `samples/good-*`.

## Dependencies
It depends on POSIX shell tools plus `dd`, `wc`, `expr`, `awk`, `base64`, `grep`, `diff`, and sample files under `tools/bootconfig/samples`. It requires the `bootconfig` binary to exist.

## Integration Points
The Makefile runs this script as the `test` target after building `bootconfig`. It is the primary local validation of `main.c` and the shared bootconfig parser/library.

## Risks
The script assumes it is run from the `tools/bootconfig` directory because sample paths are relative. Some tests use random data via `/dev/urandom` and base64, but only for size-limit behavior. The comment says "messge", but the checks still look for "failed" and "error".

## Test/Build Signals
The final signal is `All tests passed` with zero failed cases. Intermediate size checks prove footer padding and deletion logic. Diff checks against `samples/exp-good-*` verify stable pretty-print output.
