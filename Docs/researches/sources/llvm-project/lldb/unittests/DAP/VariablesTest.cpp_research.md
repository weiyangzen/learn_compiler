# Research: sources/llvm-project/lldb/unittests/DAP/VariablesTest.cpp

## Purpose
This test suite validates DAP variable-reference storage: allocation of temporary/permanent references, lookup, clearing semantics, scope insertion, and variable enumeration from a core-loaded frame. It protects the bridge from LLDB `SBValue` objects to DAP variable references and scopes.

## Important APIs/data structures
The file uses `VariableReferenceStorage`, `var_ref_t`, `ReferenceKind`, `protocol::Scope`, `VariablesArguments`, `Log`, `Configuration`, `SBValue`, `SBFrame`, `SBDebugger`, `SBTarget`, and `SBProcess`. It uses YAML test files `linux-x86_64.out.yaml` and `linux-x86_64.core.yaml`.

## Control flow
The fixture initializes LLDB, creates a debugger, materializes the YAML executable/core, and loads a stopped process. Tests insert temporary and permanent values, compare reference uniqueness and ranges, check retrieval, verify `Clear` removes only temporary entries, insert frame scopes, find `Locals`/`Globals`/`Registers`, enumerate the `rect` local, then enumerate its fields and values. A final test checks empty-name local lookup on an invalid frame.

## Dependencies
The suite depends on `Variables.h`, DAP log/type/protocol headers, LLDB SB APIs, LLVM test-file utilities, LLVM error matchers, gtest, and the registered YAML inputs.

## Integration points
Variable storage integrates LLDB frame/value inspection with DAP `variablesReference`, scopes, and `variables` responses. Permanent references are used for values that must survive temporary storage clearing, while temporary references model per-stop/session variable trees.

## Risks
The core-backed tests are architecture and debug-info sensitive. The expected local variable shape is tied to the sample C program in the YAML executable. Reference range tests assume the current `var_ref_t` encoding layout.

## Test/build signals
Passing tests signal correct variable-reference allocation, temporary/permanent lifetime behavior, scope creation, and child variable enumeration. Failures can indicate encoding changes, storage lifetime regressions, YAML/core loading problems, or debug-info lookup changes.
