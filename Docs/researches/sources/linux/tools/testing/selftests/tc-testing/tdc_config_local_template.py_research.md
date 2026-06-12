# Research: sources/linux/tools/testing/selftests/tc-testing/tdc_config_local_template.py

## Purpose
Template showing how a local user can override TDC names and subprocess environment without editing the tracked default config.

## Important APIs/Data Structures
Exports `ENVIR`, optional library path variables, and `EXTRA_NAMES`; examples include `SOME_BIN` and Valgrind-related environment keys.

## Control Flow
When copied or renamed to `tdc_config_local.py`, it copies the current process environment, computes optional paths from environment variables, and provides dictionaries for `tdc_config.py` to import and merge.

## Dependencies
Uses Python `os` and optional host environment variables such as `OTHER_BIN`, `LD_LIBRARY_PATH`, and `OTHER_LIB`.

## Integration Points
Imported opportunistically by `tdc_config.py`. It is a customization extension point for plugin authors and local test environments.

## Risks
As a template, values are examples and may be wrong for a real host. Broadly copying `os.environ` into test subprocesses can make tests depend on ambient state.

## Test/Build Signals
No standalone test. Integration is visible when commands use locally added `$NAMES` keys or environment variables during a TDC run.
