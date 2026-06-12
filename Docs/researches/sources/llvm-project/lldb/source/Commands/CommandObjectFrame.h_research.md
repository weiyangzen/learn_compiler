# Research: sources/llvm-project/lldb/source/Commands/CommandObjectFrame.h

## Purpose
This header declares `CommandObjectMultiwordFrame`, the top-level `frame` command object used to select and inspect stack frames.

## Important APIs/Data Structures
`CommandObjectMultiwordFrame` derives from `CommandObjectMultiword`. It exposes a constructor taking `CommandInterpreter &` and an overridden destructor. All concrete frame subcommands are hidden in the implementation file.

## Control Flow
The header declares only the registration object. The `.cpp` constructor loads subcommands for diagnosis, info, selection, variable printing, and Python-enabled recognizers.

## Dependencies
The direct dependency is `lldb/Interpreter/CommandObjectMultiword.h`. The header avoids including frame, thread, variable, and recognizer internals.

## Integration Points
LLDB command setup code uses this declaration to instantiate the `frame` command family. Keeping subcommands out of the header limits compile-time dependencies for the rest of the command registry.

## Risks
Changes to the class name, constructor, or base type would affect command registration. Adding additional public state would make this currently small interface more tightly coupled to implementation details.

## Test/Build Signals
Build verifies that the declaration matches definitions in `CommandObjectFrame.cpp`. Runtime signal is that `help frame` shows the expected subcommands after registration.
