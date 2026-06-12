# Research: sources/llvm-project/lldb/include/lldb/Expression/ExpressionSourceCode.h

## Purpose
Stores expression source fragments and whether they need wrapping into a full parser-visible unit.

## Important APIs/Data Structures
`ExpressionSourceCode` has protected `Wrapping` enum, public `NeedsWrapping` and `GetName`, and protected fields `m_name`, `m_prefix`, `m_body`, and `m_wrap`.

## Control Flow
Language-specific subclasses construct source-code objects with a name, prefix, body, and wrapping policy. Parsers inspect whether wrapping is needed before generating full source text.

## Dependencies
Uses LLVM `StringRef`, `ArrayRef`, LLDB language enums, and strings.

## Integration Points
Used by expression source builders that transform user input into compiler-ready code while preserving a logical expression name.

## Risks
Wrapping policy affects completion offsets and diagnostic mapping. Prefix/body ownership is local strings, so subclasses must expose them consistently.

## Test/Build Signals
Tests should cover wrapped versus unwrapped source, name retrieval, and diagnostic/completion location mapping in subclasses.
