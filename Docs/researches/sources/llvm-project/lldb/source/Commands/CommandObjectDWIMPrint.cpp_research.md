# Research: sources/llvm-project/lldb/source/Commands/CommandObjectDWIMPrint.cpp

## Purpose
This file implements `dwim-print`, a user-facing print command that chooses between efficient frame-variable lookup, persistent-variable lookup, and full expression evaluation. It is intended to behave like a convenient print command without requiring users to pick `frame variable`, `expression`, `p`, or `po` manually.

## Important APIs/Data Structures
The command derives from `CommandObjectRaw` and uses `OptionGroupOptions` with `OptionGroupFormat`, `OptionGroupValueObjectDisplay`, and `CommandObjectExpression::CommandOptions`. Evaluation is performed with `EvaluateExpressionOptions`; output is controlled with `DumpValueObjectOptions`. Important data objects are `Target`, `StackFrame`, `ValueObject`, `ExpressionVariable`, and persistent expression state.

## Control Flow
`DoExecute` resets option parsing, separates options from the raw expression with `OptionsWithRaw`, and errors if no expression was provided. It defaults persistent-result suppression on, computes dump/evaluation options, and chooses a language from explicit options or the selected frame.

It first attempts a limited variable expression path through `StackFrame::GetValueForVariableExpressionPath`; this path is only used when the expression contains none of `*`, `&`, `-`, `>`, `[`, or `]`, avoiding ambiguous overloadable expression syntax. If that succeeds, the command dumps the value and optionally prints a note saying it ran `frame variable`. If the expression starts with `$`, it next checks the target's persistent expression state. Finally it evaluates the input as a source expression through `Target::EvaluateExpression`, handles Fix-It reporting, appends the value object to the result list, dumps non-void results, and removes the persistent variable when suppression is requested.

## Dependencies
The file depends on value formatting, expression evaluation, command option parsing, the selected execution context, and debugger settings such as DWIM print verbosity and the `po` hint toggle. It also uses `<regex>` to recognize default Swift/Objective-C object-description output.

## Integration Points
`dwim-print` shares option semantics with `expression` by reusing `CommandObjectExpression::CommandOptions`, but explicitly excludes some expression options in its constructor. It integrates with `frame variable` semantics for fast paths, with persistent expression state for `$` variables, and with debugger output/warning mechanisms through `PrintWarningsIfNecessary`.

## Risks
The variable fast path is intentionally conservative; expanding it could change semantics for C++ operators or pointer syntax. Persistent-result suppression is manually coordinated by disabling suppression in evaluation options and then removing the persistent variable later; changing either side can leak or prematurely remove `$` results. The `po` hint uses a static `note_shown`, so behavior is per-process debug session rather than per-target.

## Test/Build Signals
Tests should cover simple locals, dotted member paths, expressions requiring evaluation, persistent `$` variables, `po` output and hint behavior for Objective-C/Swift-like object descriptions, formatting options, Fix-It notifications, and suppression of persistent variables. Build requires the shared expression option class and value-object option groups to remain compatible.
