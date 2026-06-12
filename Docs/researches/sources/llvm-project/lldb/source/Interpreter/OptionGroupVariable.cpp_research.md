# Research: sources/llvm-project/lldb/source/Interpreter/OptionGroupVariable.cpp

## Purpose
This file implements variable-listing option groups for frame variable style commands. It controls which variables are shown and how summaries are applied.

## Important APIs/Data Structures
The static `g_variable_options` table defines options for omitting args/recognized args/locals, showing globals, disabling synthetic values, showing declarations/scope, regex matching, named summaries, and summary strings. The class stores booleans for display behavior plus validated option values `summary` and `summary_string`.

## Control Flow
Construction decides whether frame-specific options are included. `GetDefinitions` returns the full table or drops the first four frame options. `SetOptionValue` toggles the corresponding state or validates/stores summary options. `OptionParsingStarting` restores defaults: show args, recognized args, locals, and synthetic values; hide globals, declarations, scope; clear summary values.

## Dependencies
The implementation depends on `DataVisualization` for named summary validation, `OptionParser`, `CommandInterpreter`, `Target`, and `Status`.

## Integration Points
Frame variable and related commands use this group to shape variable discovery and display before handing values to formatter/display layers. Summary options integrate with named data formatters and inline summary strings.

## Risks
The no-frame mode relies on dropping a fixed number of leading options; adding table entries requires updating `g_num_frame_options`. Named summary validation depends on global formatter state and can fail if summaries are registered later than parsing. Defaults are intentionally permissive and must match command help.

## Test/Build Signals
Tests should cover full vs no-frame definition sets, every boolean toggle, regex mode, valid/invalid named summaries, summary string validation, and reset behavior.
