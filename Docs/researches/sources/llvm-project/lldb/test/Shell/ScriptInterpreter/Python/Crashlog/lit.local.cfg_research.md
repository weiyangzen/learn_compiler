# Research: sources/llvm-project/lldb/test/Shell/ScriptInterpreter/Python/Crashlog/lit.local.cfg

## Purpose
This lit configuration constrains crashlog shell tests to Darwin systems and sets environment variables that make LLDB's crashlog behavior deterministic in the test runner.

## Important APIs/Data Structures
It uses lit's `config.available_features`, `config.unsupported`, and `config.environment` objects. The important environment keys are `LLDB_APPLE_DSYMFORUUID_EXECUTABLE` and `NO_PARALLEL_IMG_LOADING`.

## Control Flow
At configuration time, the file checks for `system-darwin`. If missing, all tests in this directory are marked unsupported. Otherwise, it clears dSYM-for-UUID lookup and disables parallel image loading through environment variables.

## Dependencies
The file depends on lit's Python configuration API and the feature naming convention used by LLDB's test suite.

## Integration Points
It applies to all crashlog tests beneath the directory. It integrates with LLDB crashlog code that reads these environment variables to avoid host dSYM lookup and a temporary parallel image loading deadlock path.

## Risks
Changing feature names or environment semantics could unexpectedly skip tests or re-enable nondeterministic host-specific behavior. The empty values are intentional and should not be replaced with arbitrary paths.

## Test and Build Signals
Correct behavior is visible through lit: non-Darwin runs report the tests unsupported, while Darwin runs inherit the configured environment.
