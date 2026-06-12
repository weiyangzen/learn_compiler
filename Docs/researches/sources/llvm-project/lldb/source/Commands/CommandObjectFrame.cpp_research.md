# Research: sources/llvm-project/lldb/source/Commands/CommandObjectFrame.cpp

## Purpose
This file implements LLDB's `frame` multiword command family. It provides stack-frame diagnosis, frame information display, frame selection, variable printing, and, when Python is enabled, frame recognizer management.

## Important APIs/Data Structures
Primary command classes are `CommandObjectFrameDiagnose`, `CommandObjectFrameInfo`, `CommandObjectFrameSelect`, `CommandObjectFrameVariable`, the frame recognizer commands, and `CommandObjectMultiwordFrame`. Option classes use generated tables for frame diagnosis, frame selection, and frame recognizer addition. Variable printing combines `OptionGroupVariable`, `OptionGroupFormat`, `OptionGroupValueObjectDisplay`, `DumpValueObjectOptions`, `ValueObject`, `VariableList`, and `TypeSummaryImplSP`.

Frame recognizers use `StackFrameRecognizer`, `ScriptedStackFrameRecognizer`, `StackFrameRecognizerManager`, `RegularExpression`, `ConstString`, and `Mangled::NamePreference`.

## Control Flow
`CommandObjectMultiwordFrame` registers `diagnose`, `info`, `select`, `variable`, and conditionally `recognizer`. `frame diagnose` chooses an address, register plus offset, or crashing dereference from stop info, then prints a guessed value object. `frame info` dumps the selected frame using settings formatting.

`frame select` accepts an absolute frame index or a relative offset. Relative movement by one can skip hidden frames, and out-of-range movement clamps to stack ends unless already at the end. It updates the thread's selected frame and the command execution context.

`frame variable` retrieves the frame variable list, handles top-level functions by showing globals, builds optional summaries, then either prints requested names/paths, regex matches, or all in-scope variables. It tracks result value objects, handles declaration/scope prefixes, respects synthetic/global/local/argument filters, supports repeat behavior by increasing `--depth`, optionally prints recognized frame arguments, emits warnings, and updates target statistics.

Frame recognizer subcommands add scripted recognizers by module and symbol or regex, clear all recognizers, list recognizers, report recognizer info for a frame, and enable/disable/delete recognizers by id.

## Dependencies
This file depends on thread/frame/process state, stop information, variable debug info, value-object formatting, data visualization, target statistics, Python scripting when recognizers are enabled, and generated option definitions.

## Integration Points
The command family is a core user interface for stack inspection. `frame variable` shares value-object output conventions with expression and print commands. Recognizers integrate script-provided argument extraction into frame variable output through `frame->GetRecognizedFrame()`. `frame select` updates both `Thread` and `ExecutionContext`, affecting subsequent commands.

## Risks
Value summaries can execute code and may invalidate stack-frame lists, so the implementation holds frame pointers carefully. Variable expression paths deliberately use debug-info access rather than expression evaluation, so behavior differs from overloaded operators in source languages. Hidden-frame skipping has bounded search depth and only applies to single-step relative movement. Recognizer support is conditional on `LLDB_ENABLE_PYTHON`; builds without Python omit the subcommand tree.

## Test/Build Signals
Tests should cover frame selection by index and relative offset, hidden frame skipping, frame info output, diagnosis by address/register/stop info, variable printing with scope/declaration/regex/synthetic/global filters, repeat depth incrementing, recognized arguments, target variable statistics success/failure, recognizer add/list/info/enable/disable/delete/clear, and Python-disabled builds. Build requires generated frame option tables and Python guards to match available types.
