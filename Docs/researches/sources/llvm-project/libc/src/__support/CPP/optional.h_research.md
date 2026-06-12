# Research: sources/llvm-project/libc/src/__support/CPP/optional.h

## Purpose
Implements a small `optional<T>` for libc internals.

## Important APIs/Data Structures
Defines `nullopt_t`, `nullopt`, and `optional<T>` with union storage, trivial/non-trivial destructor paths, constructors, assignment, `reset`, `value`, bool/has_value, pointer, dereference, and rvalue accessors.

## Control Flow
Constructors placement-initialize the union member and set `in_use`. `reset` destroys only when needed for non-trivial types; accessors assume a value is present.

## Dependencies
Depends on aggregate `type_traits.h`, `utility.h`, and libc macros.

## Integration Points
Used by support code needing optional port/results or lightweight nullable values.

## Risks
Assignment operators assign storage directly and the implementation assumes limited trivial/movable behavior; unchecked access can read inactive union storage.

## Test/Build Signals
CMake target `optional`; tests should cover trivial and non-trivial contained types plus reset/move paths.
