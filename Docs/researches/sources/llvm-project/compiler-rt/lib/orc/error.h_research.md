# Research: sources/llvm-project/compiler-rt/lib/orc/error.h

## Purpose

`error.h` implements LLVM-style checked error handling for the ORC runtime without depending on LLVM Support. It defines owning `Error`, value-or-error `Expected<T>`, typed error payloads, string errors, conversion helpers, and checked-destruction enforcement.

## Important APIs and Data Structures

Core types and helpers include `ErrorInfoBase`, `Error`, `make_error`, `repackage_error`, `error_cast`, `ErrorAsOutParameter`, `Expected<T>`, `cantFail`, `StringError`, `toString`, and `consumeError`.

## Control Flow

A failure `Error` owns an `ErrorInfoBase` payload and uses the low pointer bit as the checked flag. Converting an `Error` or `Expected` to bool marks success as checked and leaves failure requiring handling. `Expected<T>` stores either a value or owned error payload and aborts on destruction if unchecked. Callers can inspect typed errors, repackage them, stringify them, consume them, or unwrap success with `cantFail`.

## Dependencies

The header depends on `compiler.h` for `ORC_RT_NODISCARD`/branch hints, `rtti.h` for lightweight type IDs, `stl_extras.h` for `identity`, and standard memory, string, assert, and type-trait facilities.

## Integration Points

All platform runtimes and wrapper utilities use this error model for fallible registration, serialization, dispatch, and controller callbacks. `simple_packed_serialization.h` also defines SPS encodings for `Error` and `Expected` values using these types.

## Risks

The checked-error contract is strict: destroying an unchecked or unconsumed failure aborts. Pointer-bit tagging assumes error payload alignment. Moving errors resets checked state, so subtle ownership mistakes can trigger assertions. `cantFail` is appropriate only when failure is impossible or fatal.

## Test and Build Signals

Build signals are successful template instantiation across value and reference `Expected` use cases. Runtime/test signals include aborts for unchecked failures in debug/test builds, correct stringification of `StringError`, and platform functions consistently consuming or propagating errors.
