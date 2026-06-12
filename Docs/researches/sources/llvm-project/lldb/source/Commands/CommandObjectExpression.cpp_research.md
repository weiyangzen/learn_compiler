# Research: sources/llvm-project/lldb/source/Commands/CommandObjectExpression.cpp

## Purpose
This file implements LLDB's `expression` command. It parses expression-evaluation options, supports single-line and multiline expression input, can enter a language REPL, evaluates expressions in the current execution context or dummy target, formats results, and manages persistent-result suppression.

## Important APIs/Data Structures
`CommandObjectExpression::CommandOptions` stores language, timeout, unwind behavior, breakpoint behavior, all-thread retry, JIT allowance, top-level mode, debug mode, description verbosity, Fix-It policy, persistent-result suppression, and C++ context qualifier behavior. It produces `EvaluateExpressionOptions`.

The command uses `OptionGroupOptions`, `OptionGroupFormat`, `OptionGroupValueObjectDisplay`, and an `OptionGroupBoolean` for `--repl`. Runtime data structures include `Target`, `StackFrame`, `Process`, `ValueObject`, `UserExpression`, `REPL`, `IOHandlerEditline`, and `CommandHistory`.

## Control Flow
Option parsing sets defaults from the current process where possible. `GetEvaluateExpressionOptions` converts command options into evaluator settings, including execution policy, Fix-It retries, debug info generation, and optional timeout.

`DoExecute` clears the fixed-expression buffer, starts multiline input when no command text exists, parses options with `OptionsWithRaw`, optionally starts or reuses a REPL, or evaluates the raw expression. Before evaluation it sets diagnostic indentation to the expression location in the original command. `EvaluateExpression` obtains a fresh execution context, rejects incompatible top-level/no-JIT settings, calls `Target::EvaluateExpression`, prints Fix-It notifications, appends result value objects, applies format and element-count checks, dumps the value, handles void/no-result cases, and removes persistent variables when suppression is requested.

Completion builds a non-executing `UserExpression` for the current language and calls its `Complete` method when the cursor is inside the raw expression portion. Multiline input uses `IOHandlerDelegate`; an empty line terminates input and asynchronous output streams receive results.

## Dependencies
The implementation depends on the expression subsystem, REPL creation, target/process settings, value-object formatting, command history, IO handlers, generated expression option definitions, and diagnostic rendering conventions.

## Integration Points
`CommandObjectDWIMPrint` reuses `CommandObjectExpression::CommandOptions`. The expression command integrates with target persistent variables, debugger Fix-It notification settings, REPL IO handlers, command history for fixed expressions, and value-object result lists used by higher-level APIs.

## Risks
Expression evaluation can run code in the target unless JIT/execution options prevent it, so option defaults and process settings are significant. Multiline and REPL paths are asynchronous and must preserve enough state without relying on stale command execution context. Persistent-result suppression is manual: evaluation keeps the result, then the command removes it after printing. Element-count printing is only valid for non-void pointers, and misuse is explicitly rejected.

## Test/Build Signals
Tests should cover expression success, parse/setup errors, void results, formatting, element-count pointer validation, language selection errors, timeouts, breakpoint/unwind options, top-level expressions, no-JIT rejection for top-level mode, Fix-It notification/history insertion, multiline input, REPL launch/reuse, completion, and persistent-result suppression. Build requires `LLDB_OPTIONS_expression` to match all switch cases.
