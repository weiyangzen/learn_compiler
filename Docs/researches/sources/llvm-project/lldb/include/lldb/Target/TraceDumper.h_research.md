# Research: sources/llvm-project/lldb/include/lldb/Target/TraceDumper.h

## Purpose

`TraceDumper.h` declares helper types and a dumper that turns a `TraceCursor` stream into textual, JSON, raw, event-only, or hierarchical function-call output.

## Important APIs and Data Structures

- `TraceDumperOptions` controls direction, raw/JSON output, timestamps, events, control-flow kinds, starting id, and skip count.
- `TraceItem` aggregates id, load address, timestamps, HW clock, sync metadata, error/event, symbol info, previous symbol info, and CPU id.
- `SymbolInfo` stores symbol context, address, disassembler, instruction, and execution context.
- `FunctionCall` models traced segments, untraced prefix segments, nested calls, parent links, and error-call placeholders.
- `OutputWriter` abstracts output format.
- `TraceDumper` exposes `DumpInstructions()` and `DumpFunctionCalls()`.

## Control Flow

The dumper starts from the cursor's current state, applies options such as direction/id/skip, constructs trace items, and sends them to an output writer. For call trees, it walks instructions chronologically and groups contiguous instructions into traced segments, creating nested calls and untraced prefixes when trace starts mid-call or control flow is incomplete.

## Dependencies

The header depends on `TraceCursor`, `SymbolContext`, `Address`, `Disassembler`, `Instruction`, `ExecutionContext`, LLVM string refs, optional values, deques, stacks, and unique pointers.

## Integration Points

It consumes cursor instances from trace plug-ins and feeds command output or JSON output. The function-call model is intended for reverse-debugging and performance-analysis consumers.

## Risks

Call-tree reconstruction must not overstate certainty when traces contain errors, missing prefixes, stack-manipulating functions, or unusual returns. JSON/raw output modes must preserve enough metadata for downstream tooling. Cursor movement is stateful, so repeated dumps continue from the previous cursor position.

## Test/Build Signals

Signals include correct instruction counts and last-id return values, JSON and text output consistency, event-only output, call forest construction for nested calls and incomplete traces, and no crashes on error items.
