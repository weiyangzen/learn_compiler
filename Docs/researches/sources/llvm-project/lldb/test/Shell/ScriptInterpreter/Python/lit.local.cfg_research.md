# Research: sources/llvm-project/lldb/test/Shell/ScriptInterpreter/Python/lit.local.cfg

## Purpose
This lit configuration marks the Python script-interpreter shell tests unsupported unless LLDB was built with Python support.

## Important APIs/Data Structures
It uses `config.available_features` and `config.unsupported` from lit's test configuration API.

## Control Flow
During test discovery, the file checks whether `python` is present in `available_features`. If absent, lit marks the directory's tests unsupported.

## Dependencies
It depends on the parent LLDB test configuration accurately advertising the `python` feature.

## Integration Points
All tests in `ScriptInterpreter/Python` inherit this guard, including command import, Python bytecode, SB API, and formatter tests.

## Risks
If the feature is misreported, tests may run against an LLDB lacking Python bindings or be skipped despite support being present.

## Test and Build Signals
Correct signals are lit skip/unsupported status without Python and normal test scheduling when Python support exists.
