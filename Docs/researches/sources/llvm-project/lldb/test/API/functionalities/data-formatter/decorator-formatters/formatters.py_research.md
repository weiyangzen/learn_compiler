# Research: sources/llvm-project/lldb/test/API/functionalities/data-formatter/decorator-formatters/formatters.py

## Purpose
This Python helper supplies formatter/provider logic used by the listed LLDB data-formatter tests in `data-formatter/decorator-formatters`. It is loaded from the test command stream rather than acting as a standalone test.
It has 50 lines and sits beside these listed files: `Makefile, TestDecoratorFormatters.py, broken_formatter.py, formatters.py, main.cpp`.

## Important APIs and Data Structures
- Imports: `lldb`
- Class `_ContainerSyntheticBase` derives from `object/no explicit base` and defines `__init__, update, num_children, get_child_at_index`.
- Class `IntContainerSynthetic` derives from `_ContainerSyntheticBase` and defines `no methods`.
- Class `ContainerSynthetic` derives from `_ContainerSyntheticBase` and defines `no methods`.
- Functions/methods observed: `_summary(valobj)`, `IntContainerSummary(valobj, _)`, `ContainerSummary(valobj, _)`, `update(self)`, `num_children(self)`, `get_child_at_index(self, index)`
- Decorators encode test gating or formatter registration details: `lldb.summary('IntContainer', expand=True)`, `lldb.summary('^Container<.+>$', regex=True, expand=True)`, `lldb.synthetic('IntContainer')`, `lldb.synthetic('^Container<.+>$', regex=True)`
- LLDB/test APIs used include `lldb.summary`, `lldb.synthetic`

## Control Flow
- Synthetic provider flow follows LLDB formatter callbacks: construct provider, update cached values, answer child count, return children by index/name, and optionally expose summary or value behavior.

## Dependencies
- Python imports establish dependencies on `lldb`.
- Runtime behavior depends on the LLDB Python API and LLDB test-suite helpers being available in the test environment.

## Integration Points
- Loaded by LLDB as a Python formatter/helper module from a companion test in the same listed directory.
- Implements LLDB synthetic-child provider callback names consumed by the data formatter runtime.

## Risks
- Formatter/provider callbacks are invoked by LLDB with `SBValue` objects; stale cached children, wrong index handling, or exceptions will surface as formatter failures rather than normal Python test errors.

## Test and Build Signals
- Harness decorators/signals: `lldb.summary('IntContainer', expand=True)`, `lldb.summary('^Container<.+>$', regex=True, expand=True)`, `lldb.synthetic('IntContainer')`, `lldb.synthetic('^Container<.+>$', regex=True)`.
- Build signal is indirect: success is observed when the companion test imports this module and LLDB callback methods return valid values.
