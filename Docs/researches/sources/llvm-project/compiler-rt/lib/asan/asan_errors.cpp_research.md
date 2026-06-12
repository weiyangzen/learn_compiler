# Research: sources/llvm-project/compiler-rt/lib/asan/asan_errors.cpp

## Purpose

`asan_errors.cpp` implements printing and classification logic for ASan error objects, including allocator misuse, string overlap, ODR violations, pointer-pair errors, deadly signals, and generic memory access violations.

## Important APIs/Data Structures

The file implements `Print()` methods for error classes such as `ErrorDeadlySignal`, `ErrorDoubleFree`, `ErrorNewDeleteTypeMismatch`, `ErrorFreeSizeMismatch`, `ErrorFreeNotMalloced`, `ErrorAllocTypeMismatch`, allocator-size/alignment/OOM errors, container annotation errors, `ErrorODRViolation`, `ErrorInvalidPointerPair`, and `ErrorGeneric`. Important helpers include `OnStackUnwind()`, `AdjacentShadowValuesAreFullyPoisoned()`, shadow legend printing, shadow memory printing, container-overflow hint printing, and poison-record lookup.

## Control Flow

Specific error printers emit the ASan headline, scariness score, relevant stack trace, address descriptions, hints, and summary. `ErrorGeneric` classifies a bad memory access by reading the shadow byte for the accessed address, maps magic values to bug types such as heap-buffer-overflow, heap-use-after-free, stack-buffer-overflow, global-buffer-overflow, container-overflow, and use-after-poison, adjusts scariness, then prints stack, address details, surrounding shadow bytes, optional legend, and poison history.

## Dependencies

The file depends on ASan descriptions, mapping, poisoning, report helpers, stack helpers, sanitizer_common stack depot, signal contexts, flags, and shadow magic constants.

## Integration Points

ASan report creation code constructs these error objects and calls `Print()` to produce diagnostics. The printers rely on `asan_descriptions` for address context and on report-summary helpers for testable summary lines.

## Risks

Bug classification depends on current shadow byte values and may report `unknown-crash` if metadata is stale or the address is outside ASan memory. Signal unwinding differs on FreeBSD/NetBSD. Hints must track runtime flags such as `detect_container_overflow`, `new_delete_type_mismatch`, and `alloc_dealloc_mismatch`. Shadow-memory printing must avoid reading outside valid shadow ranges.

## Test/Build Signals

Runtime tests should check diagnostic text and summaries for each error class, correct stack/heap/global address descriptions, shadow byte legends, container overflow hints, poison-history messages, ODR violation summaries, pointer-pair reports, and platform-specific signal unwinding behavior.
