# Research: sources/llvm-project/compiler-rt/lib/asan/asan_errors.h

## Purpose
This private ASan header defines the in-memory error payloads used by reporting code. Each struct captures the data needed to print a specific bug class without owning referenced stack traces.

## Important APIs/Data Structures
Key types include `ErrorBase`, many `Error*` structs, `ErrorKind`, and `ErrorDescription`. `ErrorDescription` is a tagged union built from `ASAN_FOR_EACH_ERROR_KIND`, keeping the payload trivially copyable while dispatching `Print()` by kind. Payloads store `BufferedStackTrace` pointers, `AddressDescription` or `HeapAddressDescription`, scariness scores, and bug-specific fields.

## Control Flow
Constructors collect address metadata and initialize scariness reasons. `ErrorDescription::Print()` switches over the generated enum and calls the corresponding payload printer. Fatal signal construction classifies stack overflow, null dereference, wild jump, and read/write faults.

## Dependencies
The file depends on `asan_descriptions.h`, `asan_scariness_score.h`, sanitizer common definitions, shadow page size helpers, and global metadata `__asan_global`.

## Integration Points
Reporting paths construct these records before calling printer implementations elsewhere. Allocator, string interceptor, global, and generic access checks all map into one of these payloads.

## Risks
The union requires every member to remain trivially copyable. Stack trace pointers are borrowed, so lifetime must outlive report printing. Adding an error kind requires updating the macro list and corresponding `Print()` implementation.

## Test/Build Signals
Build failures should catch missing enum/union cases. Runtime tests for each ASan report class validate constructor metadata, scariness labels, and printed diagnostics.
