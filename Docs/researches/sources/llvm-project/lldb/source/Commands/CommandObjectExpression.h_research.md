# Research: sources/llvm-project/lldb/source/Commands/CommandObjectExpression.h

## Purpose
This header declares `CommandObjectExpression`, the raw command object for LLDB expression evaluation, and its reusable nested `CommandOptions`.

## Important APIs/Data Structures
`CommandObjectExpression` derives from both `CommandObjectRaw` and `IOHandlerDelegate`. `CommandOptions` derives from `OptionGroup` and exposes option parsing plus `GetEvaluateExpressionOptions` and `ShouldSuppressResult`. The command owns an option group, format options, value-object display options, a REPL boolean option, command options, multiline input buffers, and `m_fixed_expression`.

## Control Flow
The declared flow starts in raw `DoExecute`, may branch into `GetMultilineExpression`, and ultimately calls `EvaluateExpression`. IO handler callbacks `IOHandlerInputComplete` and `IOHandlerIsInputComplete` support multiline expression entry. `HandleCompletion` supplies expression completions.

## Dependencies
The header includes IO handler support, command object infrastructure, option group types, target/evaluation types, and private LLDB enumerations. Because `CommandOptions` is reused by `dwim-print`, this header is also part of that command's compile-time dependency chain.

## Integration Points
This class is the interpreter-facing bridge into LLDB expression evaluation. Its nested option class is an integration point for other commands that need expression-like evaluation behavior without duplicating parsing and option conversion.

## Risks
Changing `CommandOptions` fields or semantics can affect both `expression` and `dwim-print`. The class stores mutable command state, so asynchronous IO handler use must not assume the original synchronous `DoExecute` frame is still active.

## Test/Build Signals
Build verifies that command option overrides match `OptionGroup` and that IO handler methods match `IOHandlerDelegate`. Runtime signals include `expression` accepting raw input, entering multiline mode on empty input, and exposing completions.
