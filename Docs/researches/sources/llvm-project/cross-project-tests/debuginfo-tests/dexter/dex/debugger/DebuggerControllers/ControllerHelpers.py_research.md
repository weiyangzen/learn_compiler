# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter/dex/debugger/DebuggerControllers/ControllerHelpers.py

## Purpose
This file provides small helper functions shared by debugger controllers for source-file filtering and source-location command watches.

## Important APIs/Data Structures
`in_source_file(source_files, step_info)` checks whether the current frame location is an existing file matching one of the configured source files. `have_hit_line(watch, loc)` checks explicit `on_line`, range fields, or parser line. `update_step_watches(step_info, watches, commands)` evaluates `DexUnreachable` and `DexExpectStepOrder` when their source location is hit.

## Control Flow
Controllers call `in_source_file` to decide whether to step or continue. They call `update_step_watches` after collecting a step; it iterates source-location watch commands, matches path and line, calls the command's `eval`, and updates `step_info.watches`.

## Dependencies
It imports `os` and `itertools.chain`.

## Integration Points
`DefaultController` and `ConditionalController` both use these helpers. The helpers connect parsed command metadata to runtime `StepIR` objects without requiring debugger expression evaluation.

## Risks
Path matching requires existing files and uses `os.path.samefile`, so nonexistent or virtual paths are ignored. `update_step_watches` breaks after the first matching source-location command, which may hide additional same-line commands of those types.

## Test/Build Signals
Signals include correct step/continue decisions in source files and synthetic watches for `DexUnreachable` or `DexExpectStepOrder` in collected traces.
