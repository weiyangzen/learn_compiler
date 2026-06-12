# Research: sources/gcc/libsanitizer/asan/asan_errors.cpp

## Purpose
This file implements printing logic for ASan's typed error records. It converts precomputed metadata into the final user-visible diagnostics, summaries, shadow-byte dumps, scariness scores, hints, and special-case report formatting.

## Important APIs/Data Structures
Each error type declared in `asan_errors.h` has a corresponding `Print()` implementation here, including `ErrorDoubleFree`, `ErrorNewDeleteTypeMismatch`, `ErrorODRViolation`, and `ErrorGeneric`. Supporting helpers include `OnStackUnwind`, `AdjacentShadowValuesAreFullyPoisoned`, `PrintLegend`, `PrintShadowMemoryForAddress`, `CheckPoisonRecords`, and the `ErrorGeneric` constructor that infers `bug_descr` from shadow bytes.

## Control Flow
Typed `Print()` methods generally emit a headline, print scariness and stack traces, then delegate address context rendering to `AddressDescription` or global-location helpers before emitting the summary. `ErrorGeneric` is more dynamic: its constructor examines shadow bytes around the fault to classify the bug type, and `Print()` then reports access type, address context, optional container-overflow hints, shadow-byte dumps, and experimental poison-history details.

## Dependencies
The implementation depends on address-description logic, shadow-memory mapping constants, poisoning history lookups, stack unwinding/reporting utilities, and stack depot retrieval. It also uses common flags to decide unwind policy and whether to print legends or poison-history hints.

## Integration Points
This file is downstream from nearly every detection path in ASan. Allocator, global registration, stack instrumentation, and manual poisoning all feed metadata into the error objects defined in `asan_errors.h`, and this file is where that metadata becomes the final runtime diagnostic users see.

## Risks
Because `ErrorGeneric` derives bug categories from shadow bytes, any mismatch between poisoning conventions and these decoding rules can mislabel reports. Formatting logic also has platform-specific behavior, such as signal unwinding on FreeBSD/NetBSD and alignment wording differences on POSIX versus non-POSIX targets.

## Test/Build Signals
The many explicit report strings and bug-type branches make this a natural target for golden-output tests. It is built into `libasan.la` and has no isolated tests here, so the primary signal is whether runtime failures produce the expected category, summary, and shadow-memory context.
