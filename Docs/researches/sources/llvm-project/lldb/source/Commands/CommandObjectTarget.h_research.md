# Research: sources/llvm-project/lldb/source/Commands/CommandObjectTarget.h

## Purpose

`CommandObjectTarget.h` declares LLDB's root multiword command object for `target`, which groups commands for operating on debugger targets.

## Important APIs/Data Structures

- `CommandObjectMultiwordTarget` is the single class declared by this header.
- The class inherits from `CommandObjectMultiword`, making it a command container rather than a leaf command.
- Its public API is a constructor taking `CommandInterpreter &` and an overriding destructor.

## Control Flow

The header only provides the type declaration. Construction and subcommand registration happen in `CommandObjectTarget.cpp`, where the constructor passes the command name, help text, and syntax to `CommandObjectMultiword`, then loads all `target` subcommands.

Consumers include this header when they need to instantiate or reference the `target` command object. No command execution, option parsing, or target mutation occurs in the header itself.

## Dependencies

The header depends on `lldb/Interpreter/CommandObjectMultiword.h` for the base class and on the `lldb_private` namespace used by LLDB command objects. Its include guard prevents duplicate declarations.

## Integration Points

`CommandObjectMultiwordTarget` integrates with `CommandInterpreter` during construction and becomes the command tree root for operations implemented in the corresponding `.cpp` file. It is the public compile-time boundary for the otherwise file-local `target` command implementations.

## Risks

Because this header exposes only the root command class, its main risk is ABI/API churn: changing the class name, constructor signature, base class, or namespace would break code that registers LLDB's `target` command. Adding implementation details here would unnecessarily widen dependencies for command registration users.

## Test/Build Signals

A successful build signal is that files including this header can instantiate `CommandObjectMultiwordTarget` with a `CommandInterpreter &` and link against the constructor/destructor in `CommandObjectTarget.cpp`. Runtime coverage comes from LLDB command tests that verify the `target` command exists and exposes the registered subcommands.
