# Research: sources/llvm-project/lldb/test/API/functionalities/data-formatter/synthetic_subscript/thing_formatter.py

## Purpose
This Python helper supplies formatter/provider logic used by the listed LLDB data-formatter tests in `data-formatter/synthetic_subscript`. It is loaded from the test command stream rather than acting as a standalone test.
It has 15 lines and sits beside these listed files: `Makefile, TestSyntheticSubscript.py, main.c, thing_formatter.py`.

## Important APIs and Data Structures
- Class `ThingSynthetic` derives from `object/no explicit base` and defines `__init__, num_children, get_child_at_index`.
- Functions/methods observed: `num_children(self)`, `get_child_at_index(self, idx)`

## Control Flow
- Synthetic provider flow follows LLDB formatter callbacks: construct provider, update cached values, answer child count, return children by index/name, and optionally expose summary or value behavior.

## Dependencies
- Runtime behavior depends on the LLDB Python API and LLDB test-suite helpers being available in the test environment.

## Integration Points
- Loaded by LLDB as a Python formatter/helper module from a companion test in the same listed directory.
- Implements LLDB synthetic-child provider callback names consumed by the data formatter runtime.
- Defines `__lldb_init_module`, so LLDB can register commands or formatters at import time.

## Risks
- Formatter/provider callbacks are invoked by LLDB with `SBValue` objects; stale cached children, wrong index handling, or exceptions will surface as formatter failures rather than normal Python test errors.

## Test and Build Signals
- Build signal is indirect: success is observed when the companion test imports this module and LLDB callback methods return valid values.
