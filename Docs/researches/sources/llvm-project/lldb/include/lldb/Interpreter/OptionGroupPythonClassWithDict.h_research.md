# Research: sources/llvm-project/lldb/include/lldb/Interpreter/OptionGroupPythonClassWithDict.h

## Purpose
Declares a reusable option group for selecting a Python class and key/value dictionary data.

## Important APIs and Data Structures
`OptionGroupPythonClassWithDict` uses `OptionKind` flags, stores option definitions, parsed class/function/key/value data, exposes structured dictionary data, name accessors, parse reset, and parse-finished validation.

## Control Flow
Commands that instantiate scripted plugins parse class and dictionary options; parse-finished assembles structured data for the script interface.

## Dependencies
Depends on option group classes, `StructuredData`, status handling, and execution context.

## Integration Points
Integrates with `Options`/`OptionGroupOptions` so command implementations can share common option definitions and parsed values without duplicating parser code.

## Risks
String key/value parsing must preserve user intent and report malformed dictionaries. Missing class names should fail before script instantiation.

## Test/Build Signals
Build signals come from compiling LLDB's Interpreter library and commands. Runtime coverage is usually through command interpreter tests, API tests that issue commands, completion/help tests, and scripted-interface tests where the declarations are implemented by a ScriptInterpreter backend.
