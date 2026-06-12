# Research: sources/llvm-project/lldb/test/API/tools/lldb-dap/variables/children/formatter.py

## Purpose
Provides an LLDB Python synthetic provider used by variables/children tests to expose indexed and non-indexed synthetic children.

## Important APIs/Data Structures
Classes: `TestSyntheticProvider` with methods `__init__, num_children, get_child_at_index, get_child_index`.
Module helpers: `__lldb_init_module`.
Key harness calls: `get_child_at_index`, `get_child_index`.

## Control Flow
The module defines helper behavior consumed by the LLDB test harness rather than standalone execution.

## Dependencies
- `lldb`
- `re` regular expression matching

## Integration Points
Integrates with `lldb-dap` through `DAPTestCaseBase`, which launches the adapter, sends DAP requests, receives events, and maps local build artifacts/source paths into protocol assertions.

## Risks
Behavior depends on LLDB test harness helpers and protocol response shape remaining stable.

## Test and Build Signals
- Loaded by the LLDB API test runner as a Python test module.
