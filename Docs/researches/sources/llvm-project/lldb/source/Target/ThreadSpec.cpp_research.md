# Research: sources/llvm-project/lldb/source/Target/ThreadSpec.cpp

## Purpose
`ThreadSpec.cpp` implements a small matching and serialization object for identifying threads by index, thread ID, name, and queue name.

## Important APIs and data structures
- `ThreadSpec::g_option_names` maps enum option names to structured-data keys: `Index`, `ID`, `Name`, and `QueueName`.
- Constructors initialize an empty spec or capture fields from a `Thread`.
- `CreateFromStructuredData()` builds a `ThreadSpec` from a `StructuredData::Dictionary`.
- `SerializeToStructuredData()` emits only fields that are explicitly set.
- Matching helpers include `TIDMatches`, `IndexMatches`, `NameMatches`, `QueueNameMatches`, and `ThreadPassesBasicTests`.

## Control flow
An empty spec matches any thread. Construction from a thread copies index ID, thread ID, name, and queue name. Deserialization probes each expected key and sets the corresponding member when present. Serialization builds a dictionary containing only non-default values. `ThreadPassesBasicTests()` short-circuits on the first specified field that fails to match.

## Dependencies
The file depends on `Thread`, `StructuredData`, `Status`, LLDB thread ID constants, and stream formatting for descriptions.

## Integration points
`ThreadSpec` is usable by options, filters, breakpoints, or plans that need to constrain behavior to a subset of threads. Structured-data conversion supports persistence or protocol exchange of thread filters.

## Risks
`CreateFromStructuredData()` reads `queue_name` using the `ThreadName` key instead of `QueueName`, which is a source-visible risk for deserializing queue-name specifications. Matching empty names or queue names treats them as wildcards, so callers must distinguish "not specified" from "specified empty" if that matters. Numeric string parsing is not performed here; thread IDs and indices must already be integer values in structured data.

## Test/build signals
Tests should cover empty specs, each individual field match, combined-field mismatch short-circuiting, serialize/deserialize round trips, and the queue-name key behavior. Build coverage requires Target thread and Utility structured-data headers.
