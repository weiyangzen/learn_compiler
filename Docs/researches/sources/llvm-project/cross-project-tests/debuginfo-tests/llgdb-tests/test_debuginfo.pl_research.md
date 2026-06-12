# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/llgdb-tests/test_debuginfo.pl

## Purpose
LLDB/GDB debug-info regression harness used by the LLVM cross-project debuginfo suite. The Perl script reads a source fixture and compiled executable, extracts `DEBUGGER:` comments into a temporary debugger command script, runs GDB or an LLDB compatibility wrapper, and validates the resulting debugger output with FileCheck.

## Important APIs/Data Structures
- Command-line inputs are `$ARGV[0]` for the decorated source file and `$ARGV[1]` for the executable produced by the compiler.
- Derived file paths include `$debugger_script_file` for extracted debugger commands and `$output_file` for captured debugger output.
- Environment integration uses `DEBUGGER`, `PYTHON_EXEC_PATH`, and `LLDB_PYTHON_PATH` to select either an explicit debugger, Darwin LLDB wrapper invocation, or default `gdb`.
- Perl modules used are `File::Basename`, `Config`, and `Cwd` for path splitting, host detection, and absolute path construction.

## Control Flow
- The script derives output paths from the input source and executable, then scans each input line for `DEBUGGER:` and writes the trailing command text into a generated debugger script.
- It appends `quit`, chooses a debugger command based on environment variables and the Darwin host check, then runs the debugger in quiet batch mode with `-q -batch -n -x`.
- After debugger execution, it runs `FileCheck -input-file <output> <source>` and prints the captured debugger output before exiting with failure if either command fails.

## Dependencies
- Depends on a compiled executable matching the decorated source fixture.
- Depends on `gdb` by default, or on `/usr/bin/xcrun`, Python, `llgdb.py`, and LLDB Python settings on Darwin.
- Depends on `FileCheck` being available in the test environment.
- Depends on source comments using the `DEBUGGER:` marker format.

## Integration Points
- Integrated through llgdb lit tests that compile a fixture, pass the source and executable paths to this script, and use source-embedded FileCheck expectations for validation.
- Bridges old GDB-style debugger command tests to LLDB on Darwin through the adjacent `llgdb.py` wrapper.

## Risks
- Debugger command syntax and pretty-printed output may differ across LLDB/GDB revisions.
- Shell-string construction for the debugger command is sensitive to spaces, quoting, and environment variable contents.
- If a fixture omits `DEBUGGER:` comments or FileCheck expectations, the script may still run but validate little useful behavior.

## Test/Build Signals
- Success requires the debugger command to exit zero and the subsequent FileCheck invocation to match the captured output.
- Diagnostic signal on failure is the printed debugger output file, which helps distinguish debugger launch failures from expectation mismatches.
