# Research: sources/llvm-project/lldb/include/lldb/API/SBStructuredData.h

## Purpose
`SBStructuredData` exposes structured values to SB clients, including JSON-like dictionaries, arrays, numbers, booleans, strings, and generic script objects. It is a key interchange format for events, options, and scripting.

## Important APIs/Data Structures
APIs include `SetFromJSON`, `GetAsJSON`, `GetDescription`, `GetType`, `GetSize`, `GetKeys`, `GetValueForKey`, `GetItemAtIndex`, numeric/string/bool getters, `GetGenericValue`, setters for key and scalar values, and `CopyImpl`. It wraps `lldb_private::StructuredDataImpl`.

## Control Flow
Clients parse JSON into structured data, traverse by key/index based on type, extract scalar values with fallbacks, or set values programmatically for API calls.

## Dependencies
Includes `SBCommandReturnObject.h`, `SBDefines.h`, `SBModule.h`, and `SBScriptObject.h`; uses `SBStream`, `SBStringList`, `SBError`, and events.

## Integration Points
Friends span debugger, command returns, launch info, errors, target/process/thread/thread-plan, breakpoints, traces, instruction annotations, and script bridges.

## Risks
Type mismatches return fallback values, so silent defaulting can hide schema errors. JSON parsing/serialization must preserve data used by many APIs.

## Test/Build Signals
Tests should cover JSON parse errors, traversal of arrays/dictionaries, scalar fallback behavior, key setting, generic script object values, and event structured data.
