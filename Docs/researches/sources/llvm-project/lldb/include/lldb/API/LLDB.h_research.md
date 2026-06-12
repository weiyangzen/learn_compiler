# Research: sources/llvm-project/lldb/include/lldb/API/LLDB.h

## Purpose
This umbrella header exposes LLDB's public SB API by including the individual API headers. Client code can include it to get the full scripting/debugger C++ interface in one place.

## Important APIs and Data Structures
The file does not define classes itself; it aggregates headers for debugger, target, process, thread, frame, value, type, breakpoint, command, platform, event, trace, and utility APIs. It also includes base LLDB definition, enumeration, forward, type, and versioning headers.

## Control Flow
There is no runtime control flow. Preprocessor include guards prevent multiple inclusion, then the header list determines public API exposure and compile dependencies.

## Dependencies
It depends on all included `lldb/API/SB*.h` headers plus core `lldb/lldb-*.h` headers. Consumers inherit the transitive dependency surface of the entire SB API.

## Integration Points
This is the main integration header for external C++ clients embedding or automating LLDB. It must stay synchronized with the set of public SB headers.

## Risks
Adding heavyweight includes here increases compile times for all umbrella users. Omitting a new SB header can make the umbrella incomplete. Include-order issues can expose hidden dependencies in individual headers.

## Test/Build Signals
A C++ translation unit that includes only `lldb/API/LLDB.h` should compile. API packaging tests should ensure every public SB header intended for clients is reachable through the umbrella.
