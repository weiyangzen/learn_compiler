# Research: sources/llvm-project/lldb/source/Interpreter/OptionGroupMemoryTag.cpp

## Purpose
This file implements a memory-tag display option group, exposed as `--show-tags`.

## Important APIs/Data Structures
`OptionGroupMemoryTag` owns one `OptionDefinition` and an option value `m_show_tags`. The constructor can add a note that tags do not apply to binary output. `GetDefinitions`, `SetOptionValue`, and `OptionParsingStarting` implement the option-group interface.

## Control Flow
Construction sets a synthetic four-character short option code and no-argument option metadata. Parsing asserts the sole option index, sets `m_show_tags` true, and marks the option as set. Parsing reset clears the value.

## Dependencies
The implementation depends on `OptionGroupMemoryTag.h`, `OptionParser`, `OptionDefinition`, and LLDB option value support.

## Integration Points
Memory commands can include this group when target architectures support memory tagging. Commands decide later whether to request tag data and how to combine it with textual or binary output.

## Risks
The group does not validate target support for memory tagging; command execution must handle unsupported processes. The no-argument option only enables tags and cannot express an explicit false value.

## Test/Build Signals
Tests should verify parse/reset state and command behavior with text and binary memory output. Build signals are simple compile checks plus any command tests that include this option group.
