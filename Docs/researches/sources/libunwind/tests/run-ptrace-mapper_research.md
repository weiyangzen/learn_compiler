# Research: sources/libunwind/tests/run-ptrace-mapper

## Purpose
Wrapper that runs the ptrace unwinder with caching and no symbol-name lookups against the large-mapping `mapper` workload.

## Important APIs/Data Structures
- shell entrypoints/commands: ./test-ptrace

## Control Flow
Execution is linear shell control flow: parse positional parameters, set up helper variables, run the required commands, and propagate the final tool exit status unless the script explicitly intercepts failures.

## Dependencies
- system/library features touched directly: ptrace

## Integration Points
- Delegates entirely to `test-ptrace` and the `mapper` workload binary.

## Risks
- Tracing logic depends on kernel ptrace semantics and child stop states; regressions often manifest as hangs or misleading unwind failures rather than clean assertions.
- The shell wrappers assume external utilities, executable permissions, and predictable path layout in the test directory.

## Test/Build Signals
- Acts as a harness entrypoint rather than a compile unit; the build/test signal is whether the delegated command completes successfully.
