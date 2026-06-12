# Research: sources/gperf/src/hash-table.h

## Purpose
`hash-table.h` declares the internal hash table used to detect duplicate keyword entries in gperf’s processing pipeline.

## Important APIs/Data Structures
The main type is `class Hash_Table`.
Its public API consists of the constructor `Hash_Table(unsigned int size, bool ignore_length)`, destructor, `KeywordExt *insert(KeywordExt *item)`, and `dump() const`.
Private state tracks the raw table pointer, its size and log2 size, whether string length should participate in equality, and a collision counter.

## Control Flow
The header itself has no runtime logic. It defines the comparison model in comments: equality means matching `_selchars`, and optionally matching `_allchars_length` unless length is being ignored.

## Dependencies
The file includes `keyword.h` so it can reference `KeywordExt` directly. It assumes the `KeywordExt` layout exposes selected-character arrays and original keyword-length metadata.

## Integration Points
`hash-table.cc` provides the implementation.
Any higher-level search or input logic that wants to detect duplicate signatures uses this class as the ownership-neutral insertion/check structure.

## Risks
The interface exposes raw pointers and leaves ownership external, so caller lifetime discipline matters.
The equality rule is subtle because it depends on `_ignore_length`; callers need to know which duplicate notion they are asking for.

## Test/Build Signals
The design is narrow and purpose-built, so the most meaningful signal is whether duplicate detection in end-to-end keyword processing matches the selected configuration.
Successful compilation against `KeywordExt` also confirms that the keyword representation still exports the fields this table expects.
