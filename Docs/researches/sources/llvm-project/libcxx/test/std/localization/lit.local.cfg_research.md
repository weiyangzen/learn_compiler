# Research: sources/llvm-project/libcxx/test/std/localization/lit.local.cfg

## Purpose
This lit configuration file covers localization test-suite feature configuration for `lit.local.cfg`.

## Important APIs/Data Structures
The file is small and primarily exercises the standard API named by its test path with assertions or compile-time checks.

## Control Flow
The file executes during lit discovery, mutating `config.available_features` based on locale and platform probes so descendant tests can be selected or skipped consistently.

## Dependencies
Depends on the lit `config` object and platform-provided locale feature probes.

## Integration Points
Integrates with the localization test directory by publishing availability features that locale-sensitive tests consume through `REQUIRES`, `UNSUPPORTED`, or `XFAIL` conditions.

## Risks
The test is narrow, so it can miss adjacent overload or namespace regressions outside the exercised expressions.

## Test/Build Signals
Expected as a lit configuration file in the libc++ lit suite. A successful signal is correct lit feature publication during test discovery.
