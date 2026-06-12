# Research: sources/llvm-project/lldb/test/API/commands/command/source/subdir/subcmds.txt

## Purpose
Command-source fixture for `subdir`, containing LLDB commands used to validate command sourcing and relative path behavior.

## Important APIs/Data Structures
- Text fixture consumed verbatim by LLDB command tests.
- Commands or YAML keys are the data contract; there are no callable APIs.

## Control Flow
The adjacent Python test loads or references this fixture, then checks LLDB behavior against the resulting commands or object-file metadata.

## Dependencies
- Depends on adjacent test code and LLDB command/object parsers.
- Path placement is part of relative-path behavior for command-source tests.

## Integration Points
- Integrated by the adjacent `Test*.py` file, not by standalone execution.
- Used to exercise LLDB command parsing, command sourcing, or object loading.

## Risks
- Whitespace, relative paths, and command spelling are semantically significant.
- Fixture changes can alter expected diagnostics without compile-time failures.

## Test and Build Signals
- Run the adjacent Python API test through dotest/check-lldb-api.
- Passing signal is successful fixture load plus expected command output or diagnostics.
