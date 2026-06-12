# Research: sources/linux/tools/testing/selftests/turbostat/defcolumns.py

## Purpose
This Python selftest checks that turbostat's default output columns match `turbostat --list`, both in normal mode and debug mode.

## Important APIs and Data Structures
It uses `shutil.which()` to find `turbostat` and `timeout`, `subprocess.run()` to capture outputs, and byte-string transformations to derive normal columns by removing debug-only `usec`, `Time_Of_Day_Seconds`, `APIC`, and `X2APIC` from `--list` output.

## Control Flow
The script runs `turbostat --list`, computes expected normal/debug headers, runs turbostat for one second with `-i 0.250` and SIGINT timeout, compares the first output line, then repeats with `--debug`.

## Dependencies
It depends on the installed turbostat binary, GNU/coreutils `timeout`, Python subprocess support, and stable tab/comma-separated turbostat header formats.

## Integration Points
It validates turbostat CLI output consistency for the selftests suite and catches changes where `--list` diverges from actual default output.

## Risks
Exact byte comparison is brittle across formatting changes, localization, or additional default columns. Missing tools are hard failures rather than kselftest skips.

## Test/Build Signals
Success prints two `OK` lines. Missing binaries, turbostat nonzero exit, or column mismatch prints diagnostics and exits 1.
