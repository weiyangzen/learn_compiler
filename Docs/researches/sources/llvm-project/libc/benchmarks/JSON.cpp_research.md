# Research: sources/llvm-project/libc/benchmarks/JSON.cpp

## Purpose
This file implements JSON parsing and serialization for libc memory benchmark studies.

## Important APIs/Data Structures
The exported APIs are `parseJsonStudy(StringRef)` and `serializeToJson(const Study &, json::OStream &)`. Internal helpers include typed `fromJson()` overloads, `vectorFromJsonTemplate()`, `JsonObjectMapper`, `seconds()`, and `serialize()` overloads for benchmark data structures.

## Control Flow
Parsing converts an LLVM JSON value into `Study`, recursively mapping `Runtime`, `HostState`, `CacheInfo`, `BenchmarkOptions`, `StudyConfiguration`, vectors, durations, alignments, and benchmark log enums while rejecting unknown fields. Serialization emits the same object graph into a JSON stream and writes measurements only when present.

## Dependencies
It depends on `JSON.h`, benchmark data structures, LLVM DenseSet, SmallVector, StringSwitch, Error, JSON, MathExtras, chrono, limits, memory, optional, string, and vector.

## Integration Points
The custom memory benchmark runner uses this file to emit study files, and tests use it to verify round-trip behavior and parse diagnostics.

## Risks
The parser is strict about unknown fields and exact types, which is useful for schema drift but can reject forward-compatible inputs. `serialize(StudyConfiguration)` dereferences `AccessAlignment`, so callers must populate it before serialization.

## Test/Build Signals
Passing `json-test` demonstrates round-trip preservation and expected error strings for unknown fields, invalid object types, durations, alignments, and benchmark-log values.
