# Research: sources/llvm-project/lldb/include/lldb/Breakpoint/StopCondition.h

## Purpose
Defines the text and language metadata for a breakpoint or watchpoint stop condition. It is a lightweight value object used before condition compilation/evaluation.

## Important APIs/Data Structures
`StopCondition` stores condition text, a cached hash, and `lldb::LanguageType`. APIs include default/text constructors, bool conversion, `GetText`, `SetText`, `GetHash`, `GetLanguage`, and `SetLanguage`.

## Control Flow
Option objects receive condition text as a `StopCondition`. Locations compare the stored hash with their compiled expression state to decide whether a condition must be recompiled before evaluation.

## Dependencies
Depends on LLDB private declarations, `lldb::LanguageType`, `llvm::StringRef`, and standard string hashing.

## Integration Points
Embedded in `BreakpointOptions`, used by `Breakpoint`, `BreakpointLocation`, and condition evaluation code. Language metadata guides expression parsing.

## Risks
The hash is an optimization rather than a security identity. Language changes do not recompute the text hash, so consumers must consider both language and hash when relevant.

## Test/Build Signals
Conditional breakpoint tests should cover setting, clearing, language-specific conditions, and recompilation after condition text changes.
