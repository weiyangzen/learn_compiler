# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter/dex/dextIR/DextIR.py

## Purpose
Dexter intermediate representation model. The file has 150 lines and exposes code through imports, declarations, or package initialization.

## Important APIs/Data Structures
- class DextIR at line 31; key methods: __init__, __str__, num_steps, _get_prev_step_in_this_frame, _get_new_step_kind, new_step, clear_steps.
- function _step_kind_func(context, step) at line 16.

## Control Flow
- Import-time class definitions establish the object model; runtime behavior enters through instantiated methods rather than top-level execution.
- Top-level helper functions provide reusable operations called by tools, adapters, or tests.
- Notable call sites include: any, format, len, next, isinstance, type, _get_new_step_kind, append, clear, exists.

## Dependencies
- imports collections (OrderedDict)
- imports os
- imports typing (List, Union)
- imports dex.dextIR.DebuggerIR (DebuggerIR)
- imports dex.dextIR.StepIR (StepIR, StepKind)
- imports dex.test_script.Script (DexterScript)

## Integration Points
- Connects to Dexter package modules: dex.dextIR.DebuggerIR, dex.dextIR.StepIR, dex.test_script.Script.
- Integrates with debugger controller abstractions that produce DextIR program state.

## Risks
- Main risk is API drift with neighboring Dexter modules because this file is small but imported by package-level code.

## Test/Build Signals
- Exercised indirectly by Dexter feature tests and lit-driven debugger runs in this subset.
