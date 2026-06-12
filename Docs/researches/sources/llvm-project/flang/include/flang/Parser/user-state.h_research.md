# Research: sources/llvm-project/flang/include/flang/Parser/user-state.h

## Purpose

This header declares parser user state used during parse-tree construction. It keeps semantic-like context that must not be stored in global parser state, including feature controls, debug/log hooks, DO-label tracking, and legacy structure-component tracking.

## Important APIs/data structures

- `UserState` stores `AllCookedSources`, `LanguageFeatureControl`, optional debug stream, optional `ParsingLog`, and an instrumented-parse flag.
- `NewSubprogram` clears context that should not cross subprogram boundaries.
- Label DO support uses `doLabels_` and `nonlabelDoConstructNestingDepth_` with `IsDoLabel`, `NewDoLabel`, `EnterNonlabelDoConstruct`, and `LeaveDoConstruct`.
- Old structure support records component names with `NoteOldStructureComponent` and queries them with `IsOldStructureComponent`.
- Parser action structs such as `StartNewSubprogram`, `CapturedLabelDoStmt`, `EndDoStmtForCapturedLabelDoStmt`, `EnterNonlabelDoConstruct`, `LeaveDoConstruct`, `OldStructureComponentName`, `StructureComponents`, and `NestedStructureStmt` expose `Parse(ParseState &)` hooks.

## Control flow

Parser rules consult and mutate `UserState` through action parsers. Entering a new subprogram resets label and old-structure context. Label DO statements register target labels and later END/terminal statements check whether a label closes a captured loop. Nonlabel DO nesting depth prevents a label from incorrectly closing loops across nested nonlabel constructs.

## Dependencies

The header depends on `flang/Common/idioms.h`, `char-block.h`, `parse-tree.h`, `Fortran-features.h`, LLVM `raw_ostream`, and parser forward declarations for `AllCookedSources`, `ParsingLog`, and `ParseState`.

## Integration points

- `ParseState` embeds `UserState`.
- Instrumented parser logging and debug output connect through the stored stream and log pointer.
- Parser productions for DO constructs and old DEC structure syntax depend on these action parsers.
- Language feature control steers acceptance or diagnostics for nonstandard syntax.

## Risks

- Context must be reset at correct subprogram boundaries or labels/components can leak.
- Label DO behavior is historically complex, especially multiple loops ending on one label.
- `oldStructureComponents_` stores `CharBlock`s, so backing cooked source lifetime must remain valid.
- Raw pointers for debug output and logging are non-owning and require external lifetime discipline.

## Test/build signals

Tests should cover new subprogram resets, nested labeled and nonlabeled DO constructs, shared terminal labels, old structure component parsing, feature-gated syntax, and instrumented parse logging paths.
