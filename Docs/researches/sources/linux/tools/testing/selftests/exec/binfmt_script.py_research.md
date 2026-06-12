# Research: sources/linux/tools/testing/selftests/exec/binfmt_script.py

## Purpose
Tests script hashbang parsing around `BINPRM_BUF_SIZE`, interpreter path truncation, whitespace, missing newline, and argument boundary cases.

## Important APIs/Data Structures
Python `os.makedirs`, `os.chmod`, `subprocess.Popen`, `getconf NAME_MAX`, generated Perl interpreter scripts, and TAP output.

## Control Flow
The script defines a `test()` helper that constructs long interpreter paths and script hashbang lines of exact byte sizes. It creates the target interpreter, runs the generated script, classifies success by return code and output marker, deletes generated files, and emits 27 TAP results split into expected failure and expected success cases.

## Dependencies
Requires Python 3, `/usr/bin/perl` via generated shebangs, executable current directory, and filesystem name/path limits compatible with the test.

## Integration Points
Part of exec kselftests and targets kernel `binfmt_script` parsing regressions.

## Risks
Path-length construction depends on current working directory length and `NAME_MAX`. It uses `shell=True` while passing a list, which is unusual but still executes the generated script path in this context.

## Test/Build Signals
Prints TAP version, plan `1..27`, per-case ok/not ok, and totals; nonzero fail count is visible in output.
