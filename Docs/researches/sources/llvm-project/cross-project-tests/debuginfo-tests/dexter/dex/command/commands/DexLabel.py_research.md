# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter/dex/command/commands/DexLabel.py

## Purpose
`DexLabel` gives a source line a symbolic name so later commands can refer to it through `ref('name')`.

## Important APIs/Data Structures
The command stores `_label` and optional `on_line`. `get_line()` returns explicit `on_line` or the parser-filled `lineno`. `get_as_pair()` returns `(label, line)`. `eval()` returns the label string.

## Control Flow
The parser constructs labels as it scans. When it sees a `DexLabel`, `add_line_label` evaluates it, checks for duplicates, and records the label-to-line mapping. Later commands can call `ref(...)` during `_build_command`.

## Dependencies
It depends on `CommandBase`.

## Integration Points
This command is a parser-level dependency for line references in most other commands. Tests use it to avoid brittle hard-coded line numbers.

## Risks
Labels must be unique within the parsed file context. Since parser metadata is assigned after construction, the constructor cannot use `self.lineno`, so explicit `on_line` handling is separate.

## Test/Build Signals
Parser output should resolve `ref(label)` to the intended line. Duplicate labels should produce a `CommandParseError`.
