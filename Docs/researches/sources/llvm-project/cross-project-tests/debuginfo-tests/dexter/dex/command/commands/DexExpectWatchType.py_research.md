# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter/dex/command/commands/DexExpectWatchType.py

## Purpose
This command expects a watched expression to have one or more debugger-reported type names over a source range.

## Important APIs/Data Structures
`DexExpectWatchType` inherits all argument parsing and evaluation state from `DexExpectWatchBase`. Its only specialization is `_get_expected_field(self, watch)`, which returns `watch.type_name`.

## Control Flow
The base class collects active watches and calls `_get_expected_field` for each observed `ValueIR`. The returned type string is compared against the expected type list and categorized by the base evaluator.

## Dependencies
It depends on `DexExpectWatchBase`.

## Integration Points
The parser registers this as a top-level command. Debugger adapters must populate the `type_name` field of `ValueIR`; otherwise type expectations may be marked unexpected or missing.

## Risks
Type spelling differs between debuggers, languages, and debug-info formats. This command compares strings, so aliases, qualifiers, and formatting differences can cause failures even when the underlying value is correct.

## Test/Build Signals
Signals include `DexExpectWatchType` commands producing `StepExpectInfo` watches and evaluation lists showing expected type encounters.
