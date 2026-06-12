# Research: sources/llvm-project/lldb/include/lldb/Target/ThreadSpec.h

## Purpose

`ThreadSpec.h` declares a serializable matcher for selecting threads by fixed criteria: thread index, TID, name, and queue name.

## Important APIs and Data Structures

- `ThreadSpec` stores `m_index`, `m_tid`, `m_name`, and `m_queue_name`.
- Constructors create an empty spec or capture values from a `Thread`.
- Serialization APIs are `CreateFromStructuredData()`, `SerializeToStructuredData()`, and `GetSerializationKey()`.
- Match helpers include `TIDMatches()`, `IndexMatches()`, `NameMatches()`, `QueueNameMatches()`, `ThreadPassesBasicTests()`, and `HasSpecification()`.

## Control Flow

Unset fields act as wildcards: invalid TID, `UINT32_MAX` index, and empty strings match any value. A caller builds or deserializes a spec, applies each basic matcher to a `Thread`, and can emit a description for UI or diagnostics.

## Dependencies

The header depends on `StructuredData`, LLDB thread/address types, `Status`, `Stream`, `Thread`, `llvm::StringRef`, and standard strings.

## Integration Points

Thread specs are used by APIs and commands that need persistent thread selection. The comment explicitly leaves richer key/value interpretation to `Thread::MatchesSpec`, where native thread plugins can extend behavior.

## Risks

Wildcard semantics can accidentally match too many threads if unset values are confused with explicit values. Serialization keys must stay stable for saved structured data. Name and queue comparisons are exact string matches.

## Test/Build Signals

Signals include round-trip structured-data serialization, expected wildcard matching, correct thread capture from `Thread`, and readable descriptions for all specified fields.
