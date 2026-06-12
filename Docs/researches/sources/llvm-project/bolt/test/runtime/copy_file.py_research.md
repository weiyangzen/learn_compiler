# Research: sources/llvm-project/bolt/test/runtime/copy_file.py

## Purpose
This helper selects a per-process BOLT instrumentation profile by matching an output line prefix to a process id, then copies that process's `.fdata` file to a stable name.

## Important APIs/data structures
It uses `sys.argv`, text lines from `<base>.output`, `line.startswith`, process-id extraction from the second whitespace field, and `shutil.copy`.

## Control flow
The script opens `argv[1] + ".output"`, scans for a line beginning with `argv[2]`, copies `<base>.<pid>.fdata` to `<base>.<argv[3]>.fdata`, and exits zero. If no match is found it exits one.

## Dependencies
It depends only on Python standard library modules `sys` and `shutil`, plus the naming convention produced by instrumentation tests.

## Integration points
It is used by runtime instrumentation tests to separate child and parent profile files when `--instrumentation-file-append-pid` is enabled.

## Risks
The parser assumes output lines include the pid as the second space-separated token. A changed print format or missing profile file will make the script fail.

## Test/build signals
Success is a zero exit and creation of the renamed `.fdata`; failure is exit code one.
