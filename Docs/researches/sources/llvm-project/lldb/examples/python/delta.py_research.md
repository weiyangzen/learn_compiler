# Research: sources/llvm-project/lldb/examples/python/delta.py

## Purpose
This script provides a small LLDB command and CLI utility for converting timestamped log output into elapsed times relative to the first timestamp and deltas between consecutive timestamped lines. It is aimed at LLDB/GDB-remote performance investigation logs.

## Important APIs/Data Structures
`parse_time_log_args` defines an `optparse.OptionParser` for `parse_time_log [options] [<LOGFILEPATH>]`. `parse_log_file` is the substantive parser and uses a timestamp regex matching lines with a leading epoch-like floating timestamp. `__lldb_init_module` registers the LLDB command `parse_time_log`.

`start_gdb_log` appears copied from the larger GDB remote helper but is not registered in this module and references undefined local variables (`args`, `usage`) in the current file.

## Control Flow
As an LLDB command, `parse_time_log` shell-splits the command string and delegates to `parse_time_log_args`. As a standalone script, the `__main__` block passes `sys.argv[1:]` to the same parser. For each input file, `parse_log_file` reads all lines, detects timestamped lines, establishes `base_time` on the first timestamp, computes a delta from the previous timestamp, and prints a rewritten line with relative time and signed delta.

## Dependencies
The file uses only standard modules for its working path: `optparse`, `shlex`, `re`, and file I/O. It does not import `lldb`, although the registered command relies on LLDB's `debugger.HandleCommand` callback environment.

## Integration Points
Inside LLDB, the file is imported via `command script import`, after which `parse_time_log` is added with `command script add -o -f delta.parse_time_log parse_time_log`. Outside LLDB, it can be run directly against timestamped log files. It is conceptually related to `gdbremote.py` but only performs generic timestamp normalization.

## Risks
`start_gdb_log` is broken as written and should not be considered a working API in this file. The parser reads entire files into memory and does not close the opened file explicitly. Timestamp detection is format-specific and ignores timestamps starting with `0.` or lines without the expected non-digit separator after the timestamp. Option parsing errors are swallowed.

## Test/Build Signals
There are no tests. A basic smoke test is running `python3 delta.py <timestamped-log>` and verifying relative/delta columns. LLDB registration can be checked by importing the script and running `help parse_time_log`.
