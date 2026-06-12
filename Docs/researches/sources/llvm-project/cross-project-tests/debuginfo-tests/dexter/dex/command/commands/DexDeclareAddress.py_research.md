# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter/dex/command/commands/DexDeclareAddress.py

## Purpose
This command declares a named address whose value is resolved from a debugger expression at a specific source line. Later watch expectations can compare against `address(name, offset)` expressions.

## Important APIs/Data Structures
`DexDeclareAddress` stores `addr_name`, `expression`, required `on_line`, optional `hit_count`, and an externally assigned `address_resolutions` dictionary. `get_watches()` emits a `StepExpectInfo` for the expression at `on_line`. `get_address_name()` returns the declaration name.

## Control Flow
During parsing, `ParseCommand.add_address` records unique address names. During evaluation, the command scans collected steps for the matching file and line, skips hits according to `hit_count`, reads the expression watch from frame zero, parses its value as hexadecimal, and writes the resolved integer or `None` into `address_resolutions`.

## Dependencies
It imports `PurePath`, `CommandBase`, and `StepExpectInfo`. `os` is imported but not used by this file's active logic.

## Integration Points
The parser exposes declared address names to `address(...)` subexpressions in watch commands. `DexExpectWatchBase.AddressExpression` later formats resolved values for comparison.

## Risks
Resolution assumes the watched value is a hex string and exists in frame zero. If debug info cannot retrieve the expression, the address remains unresolved and address-based expectations can fail or remain missing.

## Test/Build Signals
Signals are successful watch collection for the declaration expression and downstream `DexExpectWatchValue` comparisons that resolve the declared address to a formatted address string.
