# Research: sources/linux/scripts/leaking_addresses.pl

## Purpose
`leaking_addresses.pl` scans dmesg, `/proc`, and `/sys` for potential leaked kernel addresses.

## Important APIs/Data Structures
Important globals include scan directories `@DIRS`, skip lists `@skip_abs` and `@skip_any`, architecture options, raw input/output controls, and `@kallsyms` for binary address scans. Key routines include `may_leak_address()`, `get_address_re()`, `parse_dmesg()`, `walk()`, `timed_parse_file()`, `parse_file()`, `parse_binary()`, `format_output()`, and summary cache helpers.

## Control Flow
The script parses options, optionally formats a previous raw file, validates architecture support, optionally loads kallsyms, scans dmesg, then breadth-walks `/proc` and `/sys` while skipping dangerous/noisy paths. Text files are scanned line by line; selected binary files can be searched for packed symbol addresses. Raw results can later be grouped by path or filename.

## Dependencies
It depends on Perl modules `POSIX`, `File::Basename`, `File::Spec`, `File::Temp`, `Cwd`, `Term::ANSIColor`, `Getopt::Long`, `Config`, `bigint`, and host commands such as `uname`, `dmesg`, and `gunzip`.

## Integration Points
It is a developer/security diagnostic script outside normal kernel build output. It can consume kernel config files and kallsyms to tune address detection.

## Risks
It reads live kernel virtual files and uses per-file alarms to avoid hangs. Address regexes are architecture-specific and can produce false positives or miss unsupported address layouts. Scanning `/proc` is intentionally incomplete for process directories.

## Test/Build Signals
Operational signals are raw scan output, summary reports from `--input-raw`, architecture rejection code 129, and timeout messages for slow files.
