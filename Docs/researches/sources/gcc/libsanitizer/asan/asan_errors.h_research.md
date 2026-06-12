# Research: sources/gcc/libsanitizer/asan/asan_errors.h

## Purpose
This header defines ASan's typed error-record model. It packages the data needed for later printing so detection sites can construct compact, trivially copyable descriptions without directly formatting the final report.

## Important APIs/Data Structures
`ErrorBase` carries `ScarinessScoreBase` and thread id. The file then declares specific record types for signal, heap, allocator-parameter, container-annotation, ODR, pointer-pair, and generic memory-access failures. `ASAN_FOR_EACH_ERROR_KIND` enumerates all supported variants, and `ErrorDescription` is a tagged union wrapper that can store any one of them and later dispatch to `Print()`.

## Control Flow
There is no detection logic here beyond constructors that populate embedded `AddressDescription` or `HeapAddressDescription` state and assign an initial scariness reason. At runtime, callers build a concrete error record, wrap it in `ErrorDescription`, and later invoke `Print()` on the tagged union.

## Dependencies
The header depends on address-description types, scariness scoring, and common sanitizer definitions. Some constructors also depend semantically on allocator types and stack traces, though those behaviors are implemented in the corresponding `.cpp`.

## Integration Points
`asan_errors.cpp` provides the actual rendering. Detection sites in allocator, poisoning, and runtime report code depend on these constructors to capture enough context before any further corruption occurs. The tagged union format also suggests use in shared reporting queues or interfaces that require trivially copyable payloads.

## Risks
The union-based design keeps copying simple but makes layout and constructor discipline important. Adding a new error kind requires updating the macro list, enum, union members, constructors, and print dispatch in lockstep.

## Test/Build Signals
This header is a compile-time integration hub for ASan reporting. Build breaks are likely if a new error type is incompletely wired, while runtime validation comes from constructing and printing each variant through the paths exercised in `asan_errors.cpp`.
