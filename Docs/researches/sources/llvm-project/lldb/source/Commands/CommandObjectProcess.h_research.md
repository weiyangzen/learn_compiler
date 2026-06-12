# Research: sources/llvm-project/lldb/source/Commands/CommandObjectProcess.h

## Purpose
Declares the public command object for LLDB's `process` command family. The header exposes only the multiword command shell; all subcommand implementation details live in the `.cpp` file.

## Important APIs/Data Structures
- `CommandObjectMultiwordProcess` derives from `CommandObjectMultiword`.
- The constructor accepts a `CommandInterpreter &` and registers the process command with that interpreter.
- The virtual destructor is declared for safe polymorphic cleanup through `CommandObjectSP`.

## Control Flow
Consumers include this header, instantiate `CommandObjectMultiwordProcess`, and rely on the constructor implementation to load subcommands. No inline execution logic or data members are present in the header.

## Dependencies
The header depends only on `lldb/Interpreter/CommandObjectMultiword.h` and the `lldb_private` namespace. This keeps the interface insulated from the many process, breakpoint, platform, and trace dependencies required by the implementation file.

## Integration Points
Command registration code can include this header without pulling in process-specific implementation dependencies. The class is the stable command-object entry point used by LLDB's top-level command interpreter setup.

## Risks
The header is intentionally narrow. Any new public API or data member added here would expand rebuild impact and expose implementation details. The class name must stay aligned with the `.cpp` constructor and destructor definitions.

## Test/Build Signals
Build success verifies that the declaration matches the implementation. Command availability tests should confirm the top-level `process` command and its subcommands are registered after the command object is installed.
