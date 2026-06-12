# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/tests/combined_test.cpp

## Purpose
This file is the broad integration test for Scudo's `Allocator<Config>` facade. It exercises allocation, deallocation, reallocation, chunk ownership, memory tagging behavior, cache draining, quarantine interaction, usable-size policy, mismatch diagnostics, TSD initialization races, stack depot/ring buffer options, and configuration reporting across `DefaultConfig`, `AndroidConfig`, a condition-variable config, and a no-cache config.

## Important APIs/Data Structures
Key helpers are `TestAllocator<Config>`, `ScudoCombinedTest<TypeParam>`, `ScopedScudoOptions`, `isPrimaryAllocation`, and `checkMemoryTaggingMaybe`. The tests call allocator APIs such as `allocate`, `deallocate`, `deallocateSized`, `deallocateAligned`, `deallocateSizedAligned`, `reallocate`, `getUsableSize`, `isOwned`, `iterateOverChunks`, `releaseToOS`, `setFillContents`, `disable`, `enable`, `printStats`, and test-only accessors for memory tagging, ring buffers, and stack depot behavior. Local configs include `TestConditionVariableConfig`, `TestNoCacheConfig`, quarantine and zero-on-deallocation configs, exact/full usable-size configs, TSD stress configs, mismatch-check configs, and stats-printing configs.

## Control Flow
The file defines custom typed-test macros so each logical test runs against selected allocator configurations. Basic tests sweep size powers and alignment powers with small deltas, then validate ownership, alignment, usable size, contents, memory-tag guard behavior, and sized deallocation. Later tests specialize into fill semantics, block reuse, reallocation growth/shrink/in-place behavior, chunk iteration while disabled, deliberate death paths for use-after-free and double-free, cache draining, concurrent allocations, release-to-OS, quarantine, stack depot/ring buffer initialization, usable-size variants, TSD initialization races, mismatch errors, and config reporting.

## Dependencies
It directly includes Scudo allocator internals: `allocator_config.h`, `chunk.h`, `combined.h`, `condition_variable.h`, `mem_map.h`, `memtag.h`, `size_class_map.h`, and `stack_depot.h`, plus the shared unit test shim. It uses the C++ standard library for vectors, sets, unordered maps, atomics, threads, mutexes, condition variables, and memory utilities. Platform paths are gated by `SCUDO_ANDROID`, `SCUDO_FUCHSIA`, `SCUDO_CAN_USE_PRIMARY64`, `SCUDO_RISCV64`, and memory-tagging capability checks.

## Integration Points
This test file sits at the junction of the primary allocator, secondary allocator, TSD registry, quarantine, chunk header validation, options parsing via `SCUDO_OPTIONS`, fill policies, MTE support, and diagnostics. It verifies that externally visible allocation behavior remains coherent while different config traits select different allocator internals.

## Risks
Many tests are timing-, platform-, and address-layout-sensitive: memory tagging death checks depend on hardware/system support, pointer reuse depends on allocator state and quarantine sizing, and full-region or TSD stress tests depend on concurrency scheduling. The custom typed-test macros make compile-time config coverage easy to accidentally narrow. Several death tests rely on exact report substrings, so diagnostic wording changes can cause failures even when allocator behavior is correct.

## Test/Build Signals
The file is itself a gtest/zxtest unit test source. Important signals include successful typed-test compilation for all selected configs, death-test availability, memory-tagging skip behavior, thread-safety-analysis suppression only where annotated, and failure diagnostics from `printStats`/fragmentation output when allocator invariants break.
