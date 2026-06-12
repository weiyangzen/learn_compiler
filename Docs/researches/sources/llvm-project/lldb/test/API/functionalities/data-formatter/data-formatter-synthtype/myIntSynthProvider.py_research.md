# Research: sources/llvm-project/lldb/test/API/functionalities/data-formatter/data-formatter-synthtype/myIntSynthProvider.py

## Purpose
This Python helper supplies formatter/provider logic used by the listed LLDB data-formatter tests in `data-formatter/data-formatter-synthtype`. It is loaded from the test command stream rather than acting as a standalone test.
It has 42 lines and sits beside these listed files: `Makefile, TestDataFormatterSynthType.py, main.cpp, myIntSynthProvider.py`.

## Important APIs and Data Structures
- Class `myIntSynthProvider` derives from `object` and defines `__init__, num_children, get_child_at_index, get_child_index, update, has_children, get_type_name`.
- Class `myArraySynthProvider` derives from `object` and defines `__init__, num_children, get_child_at_index, get_child_index, has_children`.
- Functions/methods observed: `num_children(self)`, `get_child_at_index(self, index)`, `get_child_index(self, name)`, `update(self)`, `has_children(self)`, `get_type_name(self)`, `num_children(self, max_count)`, `get_child_at_index(self, index)`, `get_child_index(self, name)`, `has_children(self)`

## Control Flow
- Synthetic provider flow follows LLDB formatter callbacks: construct provider, update cached values, answer child count, return children by index/name, and optionally expose summary or value behavior.

## Dependencies
- No direct entries were detected in this file.

## Integration Points
- Loaded by LLDB as a Python formatter/helper module from a companion test in the same listed directory.
- Implements LLDB synthetic-child provider callback names consumed by the data formatter runtime.

## Risks
- Formatter/provider callbacks are invoked by LLDB with `SBValue` objects; stale cached children, wrong index handling, or exceptions will surface as formatter failures rather than normal Python test errors.

## Test and Build Signals
- Build signal is indirect: success is observed when the companion test imports this module and LLDB callback methods return valid values.
