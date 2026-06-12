# Research: sources/llvm-project/lldb/source/Interpreter/InterpreterProperties.td

## Purpose
This TableGen file declares interpreter settings exposed through LLDB's property system. It is the source for generated property metadata consumed by `CommandInterpreter.cpp`.

## Important APIs/Data Structures
The file defines `Property` records under `PropertiesBase`, including `ExpandRegexAliases`, `PromptOnQuit`, `StopCmdSourceOnError`, `SpaceReplPrompts`, `RepeatPreviousCommand`, `RequireCommandOverwrite`, `SaveTranscript`, `SaveSessionOnQuit`, `OpenTranscriptInEditor`, `SaveSessionDirectory`, `EchoCommands`, and `EchoCommentCommands`.

## Control Flow
TableGen turns the property records into `InterpreterProperties.inc` and `InterpreterPropertiesEnum.inc`. `CommandInterpreter` includes those generated files to initialize property definitions and access settings by enum index.

## Dependencies
The file depends on `PropertiesBase.td` and LLDB's property TableGen backend. Property defaults and descriptions must match runtime expectations in `CommandInterpreter`.

## Integration Points
These settings drive command behavior such as alias expansion, command-source error handling, history repeat, transcript saving, and command echoing. They integrate with `settings set interpreter.*` commands and with `OptionValueProperties`.

## Risks
Changing property names breaks user-visible settings and scripted configuration. Changing defaults changes debugger behavior globally. Adding properties requires corresponding generated enum usage or runtime accessors if command code needs them.

## Test/Build Signals
Build signals include TableGen generation and compilation of `CommandInterpreter.cpp` includes. Behavioral tests should exercise `settings show/set interpreter.*` and features that depend on these defaults.
