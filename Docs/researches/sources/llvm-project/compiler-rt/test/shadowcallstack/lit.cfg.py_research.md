# Research: sources/llvm-project/compiler-rt/test/shadowcallstack/lit.cfg.py

## Purpose
supports the compiler-rt test harness by running or preparing the `lit.cfg` command path

## Important APIs/Data Structures
Primary headers/imports shape the API surface: `os`.

## Control Flow
The file is primarily declarative or script/config driven, with no C/C++-style function definitions extracted. Execution is mostly linear: configure inputs, invoke the targeted API, then rely on assertions, exit status, or FileCheck patterns.

## Dependencies
direct includes/imports: `os`; LLVM lit substitutions/FileCheck drive compilation and execution; ShadowCallStack compiler/runtime support.

## Integration Points
This lit configuration wires substitutions, features, suffixes, and environment for a subtree.

## Risks
behavior can change when shared compiler-rt lit defaults or sanitizer options change.

## Test/Build Signals
Source size: 36 lines, 836 bytes. No inline lit directives were found; behavior is driven by the containing lit configuration or included as helper/build input.
