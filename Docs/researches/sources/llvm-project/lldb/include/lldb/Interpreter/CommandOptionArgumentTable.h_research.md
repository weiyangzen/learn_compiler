# Research: sources/llvm-project/lldb/include/lldb/Interpreter/CommandOptionArgumentTable.h

## Purpose
Defines the global metadata table for LLDB command argument types.

## Important APIs and Data Structures
`g_argument_table` maps `CommandArgumentType` values to argument names, completion types, enum values, help callbacks, and help text. Helper callbacks supply dynamic text for breakpoint IDs, breakpoint ranges, and names. A `static_assert` checks table coverage against the enum.

## Control Flow
Command help, syntax formatting, option parsing, and completion look up entries by argument type. The table is initialized at compile time and consumed read-only by command objects.

## Dependencies
Depends on `CommandObject::ArgumentTableEntry`, LLDB command argument enums, completion type enums, and option enum values.

## Integration Points
Provides shared argument descriptions for every command and option group that advertises typed arguments.

## Risks
The table must stay synchronized with `CommandArgumentType`. Wrong completion metadata or help callbacks degrade many commands at once.

## Test/Build Signals
Signals include compile-time static assertion coverage, command help tests, completion tests, and option parsing tests.
