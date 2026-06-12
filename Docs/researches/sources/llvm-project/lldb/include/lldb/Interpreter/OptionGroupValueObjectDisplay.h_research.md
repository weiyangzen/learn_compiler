# Research: sources/llvm-project/lldb/include/lldb/Interpreter/OptionGroupValueObjectDisplay.h

## Purpose
Declares the reusable option group that captures value-object display choices for commands that print variables, expressions, or synthetic values.

## Important APIs/Data Structures
`OptionGroupValueObjectDisplay` derives from `OptionGroup` and exposes `GetDefinitions`, `SetOptionValue`, `OptionParsingStarting`, `AnyOptionWasSet`, and `GetAsDumpOptions`. Its state is a set of display toggles and limits including dynamic value mode, synthetic display, type/name visibility, object description, pointer depth, element limits, summary depth, raw display, and root expansion.

## Control Flow
Command setup appends this group to an `OptionGroupOptions` instance. At parse start the group resets display state; each parsed option updates one member; consumers then call `GetAsDumpOptions` to translate command-line state into `DumpValueObjectOptions` used by value-object dumping.

## Dependencies
Includes `Options.h` and `ValueObject.h`, so it is tied to LLDB command parsing and value-object formatting APIs.

## Integration Points
Integrated by LLDB commands that need consistent `ValueObject` display policy, especially variable/expression style commands. It is an adapter between short/long command options and `DumpValueObjectOptions` consumed by the value subsystem.

## Risks
The main risk is divergence between option defaults and `DumpValueObjectOptions` defaults, which can silently change command output. Boolean `was_set` tracking matters because commands distinguish user-specified options from inherited settings. New display fields must be reflected in `GetDefinitions`, parse handling, reset logic, and dump-option conversion.

## Test/Build Signals
Build coverage comes from LLDB command and settings compilation: virtual overrides must match `OptionValue` or `OptionGroup`, type tags must stay in sync with `OptionValue::Type`, and parser errors surface through `Status`/`llvm::Error`. Runtime signals are command option parsing, tab completion, settings dump/JSON output, and reset-to-default behavior.
