# Research: sources/linux/tools/perf/perf-iostat.sh

## Purpose

`perf-iostat.sh` is a thin wrapper implementing `perf iostat` by forwarding to `perf stat --iostat`.

## Important APIs/Data Structures

- The script computes one variable, `DELIMITER`, choosing either `=` or a space between `--iostat` and the forwarded arguments.
- It recognizes `list` and PCI-like device selector syntax matching `hex:hex[,optional]`.

## Control Flow

If the first argument is `list` or matches the device selector regex, the wrapper sets `DELIMITER="="`; otherwise it sets `DELIMITER=" "`. It then executes `perf stat --iostat$DELIMITER$*`, forwarding all original arguments.

## Dependencies

- Requires bash and the `perf` executable.
- Relies on `perf stat` supporting the `--iostat` option and both `--iostat=<value>` and `--iostat <args>` forms.

## Integration Points

- Provides a command alias layer for users invoking `perf iostat`.
- Delegates all real event selection, measurement, and output to `perf stat`.

## Risks

- `$*` is unquoted, so arguments with spaces are split.
- The regex only inspects `$1`; more complex argument forms depend on `perf stat` handling after forwarding.
- As a wrapper, any `perf stat --iostat` CLI change can break it.

## Test/Build Signals

- `perf iostat list` should run as `perf stat --iostat=list`.
- `perf iostat <device>` with a matching hex selector should use `--iostat=<device>`.
- Other arguments should be passed after `--iostat` separated by a space.
