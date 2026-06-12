# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_stackdepotbase.h

## Purpose
Provides a reusable lock-per-bucket hash table mapping arbitrary node arguments to unique 32-bit IDs.

## Important APIs/Data Structures
- Template parameters are node type, reserved ID bits, and table-size log.
- `tab` is an atomic bucket table where high bits encode a lock and low bits store node ID.
- `nodes` is a two-level map storing node objects by ID.
- Public methods include `Put`, `Get`, `GetStats`, fork locking, printing, and test-only unmap.

## Control Flow
`Put` validates args, hashes them, checks the bucket lock-free, locks only on miss, retries after locking, allocates a new ID, stores the node, links it into the bucket, and unlocks. `Get` validates ID and loads from the node. Fork handling locks node storage but only forcibly unlocks bucket locks in the child.

## Dependencies
Depends on sanitizer atomics, `TwoLevelMap`, internal definitions, mutex helpers, and node-provided `hash`, `eq`, `store`, `load`, `allocated`, and type aliases.

## Integration Points
`sanitizer_stackdepot.cpp` instantiates it for stack traces, but the template can back other sanitizer depots with similar ID requirements.

## Risks
Bucket locking encodes state in ID bits, so reserved-bit math must be correct. The fork strategy can lose consistency for a few parent-inserted items in the child by design. Node equality quality determines deduplication correctness.

## Test/Build Signals
These files are gated by `sanitizer_platform.h` feature macros and are normally exercised by compiler-rt sanitizer runtime builds plus platform-specific sanitizer tests rather than by a standalone target. Useful signals are successful compiler-rt builds for the relevant OS/architecture, sanitizer lit tests that print stack traces or module maps, and any tests that force symbolization, leak checking, or fork handling. Template-level tests should stress collisions, concurrent insertions, reserved-bit boundaries, invalid IDs, and fork child unlock behavior.
