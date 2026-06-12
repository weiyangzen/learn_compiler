# Research: sources/linux/tools/testing/selftests/tc-testing/tdc_multibatch.py

## Purpose
Wrapper that generates multiple tc batch files by repeatedly invoking `tdc_batch.py`.

## Important APIs/Data Structures
CLI arguments specify device, destination directory, filters per file, file count, operation, optional file prefix, duplicate handle behavior, starting handle, and MAC prefix.

## Control Flow
The script parses options, builds names like `<prefix><operation>_<index>`, calls `./tdc_batch.py` with the selected count/handle/operation/MAC prefix, and advances the handle range unless duplicate handles are requested.

## Dependencies
Uses Python `argparse` and `os.system`, assumes `tdc_batch.py` is executable in the current directory, and assumes the output directory exists.

## Integration Points
Supports TDC tests that need multiple batch files for add/delete/replace stress patterns. It composes with the batch file locations and device names used by tc-testing JSON cases.

## Risks
`os.system` return values are not checked, so partial generation may go unnoticed. Paths are string-concatenated and the script does not create the destination directory.

## Test/Build Signals
No compile phase. Success should be verified by expected batch files appearing and by later `tc` batch execution in the consuming tests.
