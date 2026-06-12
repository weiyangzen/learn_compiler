# Research: sources/llvm-project/lldb/source/Interpreter/CommandObject.cpp

## Purpose
This file implements the base command object behavior for LLDB interpreter commands. It covers command metadata, syntax/help generation, option parsing, execution-context requirements, completion, argument descriptions, and parsed/raw command execution wrappers.

## Important APIs/Data Structures
Core APIs include `CommandObject::ParseOptions`, `CheckRequirements`, `Cleanup`, `HandleCompletion`, `HandleArgumentCompletion`, `GenerateHelpText`, `GetFormattedCommandArguments`, `LookupArgumentName`, `GetTarget`, and `GetDefaultThread`. `CommandObjectParsed::Execute` and `CommandObjectRaw::Execute` are the concrete execution wrappers for parsed argument commands and raw string commands. The local `DoExecuteStatusCheck` RAII helper asserts that `DoExecute` sets a final `CommandReturnObject` status.

## Control Flow
Command execution starts in either the parsed or raw wrapper. Parsed commands tokenize arguments, run override callbacks if present, preprocess backtick-quoted parsed tokens, check required target/process/thread/frame/register/process-state flags, parse options, reject unexpected arguments for commands with no argument metadata, increment command usage, and call command-specific `DoExecute`. Raw commands preserve the raw argument string after requirements checking. Both paths call `Cleanup` to clear frozen execution context and release any target API lock.

## Dependencies
The implementation depends on `CommandInterpreter`, `CommandReturnObject`, `Options`, `CommandOptionArgumentTable`, `CommandCompletions`, `Args`, `ExecutionContext`, target/process/thread classes, `ArchSpec`, data formatter format metadata, and LLDB stream utilities. It also uses LLVM helpers such as `scope_exit`.

## Integration Points
Every built-in, alias, regex, user, and plugin command ultimately relies on this base class contract. The interpreter calls `Execute`, completion calls `HandleCompletion`, help commands call `GenerateHelpText`, option parsing calls the command's `Options`, and command-specific implementations use `GetTarget`/`GetDefaultThread` after `CheckRequirements` freezes the execution context.

## Risks
Command flags are security and correctness boundaries: missing a `Requires*` or process-state flag can let a command operate with a null or running process. Commands must set a `CommandReturnObject` status or debug builds assert. `Cleanup` is mandatory because retained execution contexts can keep targets, processes, threads, and frames alive. Argument formatting assumes the global argument table stays aligned with `CommandArgumentType`.

## Test/Build Signals
Tests should exercise parsed/raw execution, requirement failures for missing target/process/thread/frame, process running/paused checks, option parse failures, help text formatting, command completion, and repeat/status behavior. Build signals include compile errors when command flag, argument table, or options interfaces change.
