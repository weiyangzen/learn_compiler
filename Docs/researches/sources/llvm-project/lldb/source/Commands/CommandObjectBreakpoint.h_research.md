# Research: sources/llvm-project/lldb/source/Commands/CommandObjectBreakpoint.h

## Purpose

`CommandObjectBreakpoint.h` declares LLDB's `CommandObjectMultiwordBreakpoint`, the top-level command object for `breakpoint`. It exposes the constructor/destructor used by command registration and the static breakpoint ID verification helpers shared by breakpoint subcommands and the nested breakpoint-command action manager.

The header is intentionally small: it defines the public command surface and keeps implementation details in `CommandObjectBreakpoint.cpp`.

## Important APIs/Data Structures

- `CommandObjectMultiwordBreakpoint` derives from `CommandObjectMultiword`, so it participates in LLDB's multiword command hierarchy.
- `CommandObjectMultiwordBreakpoint(CommandInterpreter &interpreter)` constructs and registers the concrete `breakpoint` subcommands in the `.cpp` file.
- `~CommandObjectMultiwordBreakpoint() override` provides virtual cleanup.
- `VerifyBreakpointOrLocationIDs()` validates argument lists that may include whole breakpoint IDs, breakpoint-location IDs, ID ranges, and breakpoint names.
- `VerifyBreakpointIDs()` validates argument lists that must resolve to whole breakpoints, not locations.
- Private `VerifyIDs()` performs the common implementation and accepts the `allow_locations` switch plus a `BreakpointName::Permissions::PermissionKinds` value describing the intended operation.

## Control Flow

Callers pass parsed `Args`, the current `ExecutionContext`, a mutable `CommandReturnObject`, an output `BreakpointIDList`, and the permission kind for the operation. The public helpers differ only in whether location IDs are permitted. Both forward to private `VerifyIDs()`, implemented in `CommandObjectBreakpoint.cpp`.

`VerifyIDs()` resolves empty arguments to the target's last-created breakpoint, expands ranges and names, converts canonical references to `BreakpointID` objects, validates existence in the target breakpoint list, and records success or error state on the command result. This lets command implementations focus on operation-specific effects after receiving a known-valid ID list.

## Dependencies

- `lldb/Interpreter/CommandObjectMultiword.h` provides the base command abstraction and command interpreter integration.
- `lldb/Breakpoint/BreakpointName.h` provides name permission types used to authorize or filter name-expanded operations.
- The declaration references `Args`, `ExecutionContext`, `CommandReturnObject`, and `BreakpointIDList`, which are available through LLDB headers included directly or transitively by the command framework.

## Integration Points

- The class is instantiated by LLDB command registration code outside this file set to expose the `breakpoint` command family.
- `CommandObjectBreakpoint.cpp` implements the constructor and ID verifier, then registers creation, mutation, listing, persistence, name, override, and command-action subcommands.
- `CommandObjectBreakpointCommand.cpp` includes this header to reuse `VerifyBreakpointOrLocationIDs()` for `breakpoint command add/delete/list`, ensuring action commands accept the same ID, range, and name syntax as other breakpoint commands.
- The permission-kind argument connects command parsing with `BreakpointName` access control, allowing protected breakpoint groups to hide from bulk list/delete/disable operations.

## Risks

- The public validators mutate `CommandReturnObject`; callers must check `result.Succeeded()` before using the output `BreakpointIDList`.
- Choosing `VerifyBreakpointOrLocationIDs()` when only whole breakpoints make sense can allow location-specific input that the caller may mishandle.
- Choosing the wrong `PermissionKinds` can create inconsistent behavior for breakpoint names with restricted list/delete/disable permissions.
- The header has a minor formatting anomaly in `BreakpointName::Permissions ::PermissionKinds`; it compiles as whitespace, but future edits should avoid spreading that style.

## Test/Build Signals

- Build coverage comes from compiling both `CommandObjectBreakpoint.cpp` and `CommandObjectBreakpointCommand.cpp`, which include this declaration.
- Functional tests should verify that all command families using the validators accept numeric IDs, canonical location IDs, ranges, names, and empty-argument last-created fallback where intended.
- Negative tests should verify invalid breakpoint IDs, invalid location IDs, disallowed location IDs, missing last-created breakpoint, and permission-restricted names report failures through `CommandReturnObject`.
