# Research: sources/linux/tools/testing/selftests/tc-testing/tdc_config.py

## Purpose
Provides default command-substitution names and environment defaults for the TDC driver.

## Important APIs/Data Structures
`NAMES` maps template keys such as `TC`, `IP`, `DEV0`, `DEV1`, `DUMMY`, `ETH`, `BATCH_FILE`, `TIMEOUT`, `NS`, and `EBPFDIR`. `ENVIR` is the subprocess environment passed to command execution.

## Control Flow
Module import defines defaults, optionally imports `tdc_config_local`, and merges `EXTRA_NAMES` when present. `tdc.py` later mutates selected values from CLI options.

## Dependencies
Depends only on Python import semantics and an optional sibling `tdc_config_local.py` supplied by a developer or test host.

## Integration Points
Used by `replace_keywords` and `exec_cmd` in `tdc.py`; every JSON command containing `$TC`, `$DUMMY`, `$ETH`, and similar tokens depends on these values.

## Risks
Hard-coded tool paths may not match all distributions. `ENVIR` defaults to an empty dictionary unless local config overrides it, so subprocess environment inheritance is not automatic by default.

## Test/Build Signals
No test target by itself. A valid configuration is indirectly confirmed when `tdc.py` passes `check_default_settings` and can execute selected JSON tests.
