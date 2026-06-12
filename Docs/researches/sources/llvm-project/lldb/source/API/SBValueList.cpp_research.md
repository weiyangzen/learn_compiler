# Research: sources/llvm-project/lldb/source/API/SBValueList.cpp

## Purpose

`SBValueList.cpp` implements the public `SBValueList` container used by LLDB API clients to hold ordered `SBValue` objects plus an optional status. It provides lazy allocation, copy semantics, indexed lookup, UID lookup, name lookup, and error transport.

## Important APIs and Data Structures

- `ValueListImpl` owns `std::vector<SBValue> m_values` and `Status m_error`.
- `SBValueList` owns `std::unique_ptr<ValueListImpl> m_opaque_up`.
- Public APIs include `Append()`, `Clear()`, `GetValueAtIndex()`, `GetSize()`, `FindValueObjectByUID()`, `GetFirstValueByName()`, `GetError()`, and `SetError()`.
- Internal helpers include `CreateIfNeeded()`, `ref()`, `operator->`, `operator*`, and `opaque_ptr()`.

## Control Flow

Default construction leaves the implementation pointer empty. Mutating APIs call `CreateIfNeeded()` before appending or setting errors. Copy construction and assignment deep-copy the implementation when the source is valid, including cloning the `Status`. Lookup APIs return empty `SBValue` objects when the list is invalid, the index is out of range, or no match is found.

## Dependencies

The file depends on `SBValue`, `SBError`, `Status`, `ValueObjectSP`, instrumentation support, and standard vector storage.

## Integration Points

`SBValueList` is used by frame, expression, and variable APIs to return multiple values through the public SB layer. It bridges internal `ValueObjectSP` instances into `SBValue` wrappers and lets producers attach a `Status` that API clients can retrieve as `SBError`.

## Risks

Because `SBValueList` can be invalid until first mutation, callers must tolerate empty results from every query. `GetFirstValueByName()` calls `SBValue::GetName()` while iterating; stale values may be skipped if invalid. Copying preserves `SBValue` wrappers by value, so underlying object lifetime and dynamic/synthetic preferences remain those of each element.

## Test/Build Signals

Build signals include successful API compilation against `SBValue`, `SBError`, and `Status`. Runtime signals include list copy/assignment tests, append-from-value and append-from-list behavior, out-of-range lookup returning invalid values, UID/name lookup, and `SetError()`/`GetError()` preserving status text.
