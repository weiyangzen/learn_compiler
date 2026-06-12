# Research: sources/gcc/libsanitizer/asan/asan_descriptions.h

## Purpose
This header defines the address-description types and printing interfaces used across ASan reporting and debugger helpers. It packages heap, stack, global, shadow, and wild-pointer metadata behind a common classification API.

## Important APIs/Data Structures
Major declarations include `AsanThreadIdAndName`, the report-color `Decorator`, enums `ShadowKind`, `AccessType`, and `AddressKind`, plus description structs `ShadowAddressDescription`, `ChunkAccess`, `HeapAddressDescription`, `StackAddressDescription`, `WildAddressDescription`, and `GlobalAddressDescription`. `AddressDescription` is the unifying tagged wrapper with `AsShadow`, `AsHeap`, `AsStack`, and `AsGlobal` accessors.

## Control Flow
The header does not implement the algorithms, but it defines the flow expected of callers: build an `AddressDescription`, inspect or print the active variant, or call the specialized `Get*AddressInformation` and `DescribeAddressIf*` functions. The embedded `Print` methods document that each variant owns its own rendering behavior.

## Dependencies
It depends on allocator and thread declarations, common sanitizer types, and report-decoration support. Global and stack description fields assume the existence of global-registration APIs and compiler-generated frame descriptors implemented elsewhere.

## Integration Points
`asan_errors.h` embeds these types directly inside error records, `asan_debugging.cpp` uses the unified `AddressDescription` API, and `asan_descriptions.cpp` provides the implementation. Because these types cross many runtime units, this header is a key internal ABI surface.

## Risks
The tagged-union style used by `AddressDescription` and the fixed-size arrays in global descriptions make layout stability important. Expanding fields or changing semantics here can ripple into error storage, report formatting, and debugger-facing functions.

## Test/Build Signals
Compile-time reach is broad because many report and error paths include this header. Runtime validation comes from correct variant selection and stable printed output rather than from any file-local tests.
