# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter/dex/test_script/Script.py

## Purpose
Dexter test-script parsing/execution support. Module documentation begins: This file defines the DexterScript class. Using Nodes as building blocks, the DexterScript defines a complete Dexter.

## Important APIs/Data Structures
- class DexterScriptError extends Error at line 27; key methods: no methods.
- class Scope at line 31; key methods: __init__, add_where.
- class DexterScript at line 70; key methods: __init__, _visit_script, visit_script, root_wheres, dump.
- function try_load_yaml(yaml_doc, loader, line_offset=0) at line 136.
- function get_script(context, file, loader) at line 163.
- function get_dexter_script(context, test_file, source_root_dir) at line 221.

## Control Flow
- Import-time class definitions establish the object model; runtime behavior enters through instantiated methods rather than top-level execution.
- Top-level helper functions provide reusable operations called by tools, adapters, or tests.
- Notable call sites include: Scope, next, join, Error, setup_yaml_parser, visit_script, items, _visit_script, set, dump.

## Dependencies
- imports pathlib (PurePath)
- imports os
- imports typing (Any, Callable, Optional, Set)
- imports yaml
- imports dex.test_script.Nodes (Expect, Where, setup_yaml_parser)
- imports dex.utils.Exceptions (Error)
- imports dex.utils.Timer (Timer)

## Integration Points
- Connects to Dexter package modules: dex.test_script.Nodes, dex.utils.Exceptions, dex.utils.Timer.

## Risks
- Main risk is API drift with neighboring Dexter modules because this file is small but imported by package-level code.

## Test/Build Signals
- Exercised indirectly by Dexter feature tests and lit-driven debugger runs in this subset.
