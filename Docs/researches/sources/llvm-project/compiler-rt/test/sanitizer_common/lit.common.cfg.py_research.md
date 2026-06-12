# Research: sources/llvm-project/compiler-rt/test/sanitizer_common/lit.common.cfg.py

## Purpose
supports the compiler-rt test harness by running or preparing the `lit.common.cfg` command path

## Important APIs/Data Structures
Local functions/classes: `build_invocation(compile_flags)`.

## Control Flow
Defined entry/helper units include `build_invocation(compile_flags)`. Execution is mostly linear: configure inputs, invoke the targeted API, then rely on assertions, exit status, or FileCheck patterns.

## Dependencies
LLVM lit substitutions/FileCheck drive compilation and execution.

## Integration Points
This lit configuration wires substitutions, features, suffixes, and environment for a subtree.

## Risks
behavior can change when shared compiler-rt lit defaults or sanitizer options change.

## Test/Build Signals
Source size: 105 lines, 3788 bytes. No inline lit directives were found; behavior is driven by the containing lit configuration or included as helper/build input.
