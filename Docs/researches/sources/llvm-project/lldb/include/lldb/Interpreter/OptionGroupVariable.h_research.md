# Research: sources/llvm-project/lldb/include/lldb/Interpreter/OptionGroupVariable.h

## Purpose
Declares the reusable variable-command option group for selecting variable display behavior and optional frame-related output.

## Important APIs/Data Structures
`OptionGroupVariable` derives from `OptionGroup`. It exposes `GetDefinitions`, `SetOptionValue`, and `OptionParsingStarting`; stores booleans for arguments, locals, statics, globals, declaration display, regular-expression mode, scope display, and runtime support; stores a summary string in `OptionValueString`; and records whether frame options should be shown.

## Control Flow
A command constructs the group with `show_frame_options`, appends its definitions, and invokes parsing through `OptionGroupOptions`. Parse start restores defaults, parsed options update the public flags or summary value, and command execution reads those fields to decide which variables to collect and how to label them.

## Dependencies
Depends on `Options.h` and `OptionValueString.h`; the latter gives the summary option standard parsing, reset, validation, and string storage behavior.

## Integration Points
Used by variable-inspection commands as a compact contract for filters such as arguments versus locals and for output modifiers such as declarations or scope. It bridges interpreter option parsing with symbol/block variable lookup.

## Risks
Because fields are public, downstream commands may rely on exact reset values. Adding or renaming options must preserve option-set compatibility and maintain the no-copy invariant. Regex and runtime-support flags are particularly visible because they alter lookup breadth and performance.

## Test/Build Signals
Build coverage comes from LLDB command and settings compilation: virtual overrides must match `OptionValue` or `OptionGroup`, type tags must stay in sync with `OptionValue::Type`, and parser errors surface through `Status`/`llvm::Error`. Runtime signals are command option parsing, tab completion, settings dump/JSON output, and reset-to-default behavior.
