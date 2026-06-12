# Research: sources/linux/tools/testing/selftests/kselftest/prefix.pl

## Purpose

`prefix.pl` prefixes every input line with `# ` while preserving unbuffered streaming, allowing test stdout/stderr to be embedded as diagnostic comments in TAP/KTAP output.

## Important APIs and Data Structures

- Perl `IO::Handle` enables autoflush on stdout.
- Binary mode is set on stdin and stdout.
- `$needed` tracks whether the next byte begins a new line that needs the prefix.
- `sysread()` reads one byte at a time and `print` emits the prefix/data.

## Control Flow

The script loops forever reading a byte from stdin. At the start of each line it prints `# `, then prints the byte. When a newline is seen it marks the next byte as needing a new prefix. EOF exits cleanly.

## Dependencies

It depends on Perl, `IO::Handle`, and byte-stream stdin/stdout.

## Integration Points

`runner.sh` uses this helper through `tap_prefix()` when Perl is available so subprocess output becomes TAP diagnostics without buffering whole lines.

## Risks

Byte-at-a-time processing is simple and low-latency but inefficient for very large output streams. If Perl is unavailable, the runner falls back to sed-based line prefixing.

## Test and Build Signals

Runtime signal is that arbitrary command output appears as immediately flushed TAP comment lines, with every line prefixed by `# ` and no changes to the command's exit status handling in the runner.
