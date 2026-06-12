# Research: sources/llvm-project/libcxx/test/std/language.support/support.dynamic/new.delete/types.h

## Purpose
This file provides shared helper definitions for dynamic allocation lifetime and alignment tests. The header defines lifetime tracking structs, over-aligned/max-aligned marker types, and an alignment-iteration helper used by adjacent new/delete tests.

## Important APIs/Data Structures
Important surfaced APIs and local structures include `operator new`, local `LifetimeInformation`, local `TrackLifetime`, local `alignas`, local `F`, local `aligned_alloc`, local `the`, local `test_with_interesting_alignments`.
The declared include surface is `<cstddef>`, `"test_macros.h"`.

## Control Flow
The test is organized around `test_with_interesting_alignments`. The file is compile-only or helper-only, so instantiation/diagnostics are the primary control flow.

## Dependencies
standard headers `<cstddef>`; local test support `"test_macros.h"`

## Integration Points
Integrates with libc++ dynamic memory support tests for `<new>`, replacement allocation hooks, exception types, alignment tags, and allocation failure policy.

## Risks
Replacement allocation tests are sensitive to compiler/runtime fallback behavior, sanitizer interception, and platform ABI rules.

## Test/Build Signals
header/helper file used by neighboring tests no direct assertions; success is compile/link/run completion
