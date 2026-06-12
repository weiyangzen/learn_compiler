# Research: sources/llvm-project/lldb/tools/lldb-dap/Handler/SetInstructionBreakpointsRequestHandler.cpp

## Purpose
This handler implements the DAP `setInstructionBreakpoints` request. It replaces the adapter's complete instruction-breakpoint set with the breakpoints provided by the client, returning protocol `Breakpoint` records for the currently requested instruction addresses.

## Important APIs/Data Structures
- `SetInstructionBreakpointsRequestHandler::Run` accepts `protocol::SetInstructionBreakpointsArguments` and returns `SetInstructionBreakpointsResponseBody`.
- `dap.instruction_breakpoints` is the persistent address-keyed store of `InstructionBreakpoint` objects.
- `InstructionBreakpoint` parses `protocol::InstructionBreakpoint` arguments and owns the LLDB breakpoint state inherited from `Breakpoint`.
- `llvm::DenseSet<lldb::addr_t>` tracks previously registered addresses that were not present in the new request.

## Control Flow
The handler snapshots all existing instruction breakpoint addresses into `seen`. For every requested protocol breakpoint it builds an `InstructionBreakpoint`, inserts it into `dap.instruction_breakpoints`, creates the LLDB breakpoint on first insertion, or updates the existing object when already present. Each resulting breakpoint is converted to a protocol response object. After processing the request, any address left in `seen` is deleted from `dap.target` and erased from the adapter map.

## Dependencies
The file depends on `DAP.h` for adapter state and target access, `RequestHandler.h` for the handler declaration, and `EventHelper.h` transitively for breakpoint-related support. It relies on LLVM range helpers and LLDB target breakpoint deletion through members exposed by `DAP`.

## Integration Points
This is the only replacement path for instruction breakpoints in the adapter: clients clear them by sending an empty list or a smaller list. The resulting protocol breakpoints feed the DAP response and the persisted map is later consulted when LLDB reports breakpoint hits.

## Risks
Breakpoint identity is keyed only by the computed instruction address reference, so multiple requests that differ only in metadata update the same stored object. Invalid or unparsable instruction references are handled by `InstructionBreakpoint`, so error handling depends on that class's behavior. Deleting while iterating the separate `seen` set is safe, but any stale IDs in the map would cause target deletion to target the wrong breakpoint.

## Test/Build Signals
Useful signals include lldb-dap tests that set, update, and clear instruction breakpoints, especially with duplicate addresses and offsets. Build coverage should compile this handler with `InstructionBreakpoint.{h,cpp}`, `Breakpoint`, and protocol request/response serialization.
