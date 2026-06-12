# Research: sources/llvm-project/flang/lib/Parser/user-state.cpp

## Purpose
`user-state.cpp` implements parser helper actions that update or query parser user state while parsing constructs whose interpretation depends on surrounding context. It handles subprogram boundaries, labeled DO tracking, nonlabel DO nesting, and old DEC STRUCTURE component recognition.

## Important APIs/data structures
The file defines `Parse(ParseState &)` methods for small parser action types: `StartNewSubprogram`, `CapturedLabelDoStmt`, `EndDoStmtForCapturedLabelDoStmt`, `EnterNonlabelDoConstruct`, `LeaveDoConstruct`, `OldStructureComponentName`, `StructureComponents`, and `NestedStructureStmt`.

The important external data structure is `ParseState::userState()`. The user state exposes methods used here: `NewSubprogram`, `NewDoLabel`, `IsDoLabel`, `EnterNonlabelDoConstruct`, `LeaveDoConstruct`, `IsOldStructureComponent`, and `NoteOldStructureComponent`.

## Control flow
Each parser action attempts a local parse and conditionally mutates user state. `StartNewSubprogram` resets subprogram state. `CapturedLabelDoStmt` parses a `LabelDoStmt` and records its terminal label. `EndDoStmtForCapturedLabelDoStmt` only accepts an `END DO` with a label known as an active DO label. DO construct enter/leave actions update nesting counts.

For DEC STRUCTURE support, `OldStructureComponentName` parses a name only if user state already recognizes it as an old structure component. `StructureComponents` and `NestedStructureStmt` parse component declarations and record component or nested structure names for later dotted component reference recognition.

## Dependencies
The file depends on parser internals (`stmt-parser.h`, `type-parsers.h`, `parse-state.h`) and public user state declarations in `flang/Parser/user-state.h`. It uses standard `std::optional` and parse-tree node tuple accessors.

## Integration points
These parser action classes are used by grammar definitions to make parsing context-sensitive without embedding this state logic directly in grammar rules. The labeled DO state feeds later canonicalization in `canonicalize-do.cpp`, while old STRUCTURE component state supports legacy extension parsing.

## Risks
The logic assumes `ParseState::userState()` may be absent and silently proceeds in that case. If grammar usage changes and these actions are skipped, labeled DO termination and old STRUCTURE component recognition can diverge. The `EndDoStmtForCapturedLabelDoStmt` parser only accepts labeled `END DO` statements when the label is active, so user-state stack correctness is critical.

## Test/build signals
Build signal is compilation with parser internals. Tests should cover labeled DO parsing, labeled `END DO` capture, nested and nonlabel DO interaction, subprogram reset behavior, and DEC STRUCTURE component references including nested structure names.
