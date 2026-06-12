# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter/dex/test_script/Nodes.py

## Purpose
Dexter test-script parsing/execution support. Module documentation begins: This file defines all of the Nodes used to create Dexter scripts. All Nodes must be registered with the yaml.

## Important APIs/Data Structures
- class DexterNodeError extends Error at line 29; key methods: __init__, __str__.
- class Where at line 47; key methods: __init__, __repr__, get_attrs, constructor, representer, register_yaml, get_lines.
- class Expect at line 124; key methods: get_variable_result, get_watched_expr.
- class Value extends Expect at line 141; key methods: __init__, get_variable_result, get_watched_expr, __repr__, constructor, representer, register_yaml.
- class DexRange at line 179; key methods: __repr__, to_range, constructor, representer, register_yaml.
- function setup_yaml_parser(loader) at line 19.

## Control Flow
- Import-time class definitions establish the object model; runtime behavior enters through instantiated methods rather than top-level execution.
- Top-level helper functions provide reusable operations called by tools, adapters, or tests.
- Notable call sites include: dataclass, register_yaml, __init__, pop, Where, represent_mapping, add_constructor, add_representer, isinstance, to_range.

## Dependencies
- imports abc
- imports dataclasses (dataclass)
- imports typing (Any, Dict, Optional, Union)
- imports yaml
- imports dex.dextIR.ValueIR (ValueIR)
- imports dex.utils.Exceptions (Error)

## Integration Points
- Connects to Dexter package modules: dex.dextIR.ValueIR, dex.utils.Exceptions.

## Risks
- Main risk is API drift with neighboring Dexter modules because this file is small but imported by package-level code.

## Test/Build Signals
- Exercised indirectly by Dexter feature tests and lit-driven debugger runs in this subset.
