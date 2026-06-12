# Research: sources/llvm-project/compiler-rt/lib/gwp_asan/tests/backtrace.cpp

## Purpose
This file tests GWP-ASan backtrace capture, report inclusion, and trace retrieval truncation semantics.

## Important APIs/Data Structures
Uses `BacktraceGuardedPoolAllocatorDeathTest`, helper functions `AllocateMemory`, `DeallocateMemory`, `DeallocateMemory2`, `TouchMemory`, `AllocationMetadata`, and crash-handler trace accessors.

## Control Flow
Parameterized death/recoverable tests trigger double-free and use-after-free, then match report output for fault, deallocation, and allocation stack frames. Standalone tests record synthetic traces into metadata and retrieve them through crash-handler accessors with full or deliberately short output buffers.

## Dependencies
Depends on regex/string, `common.h`, `crash_handler.h`, and the test harness, including optional signal-handler and sanitizer-common backtrace setup.

## Integration Points
Validates the integration among allocator metadata recording, optional signal reports, compressed trace storage, and crash-handler trace accessors.

## Risks
Regex report checks depend on function names surviving optimization; helper functions in the harness are marked `optnone`. Armv7 Linux skips one incomplete-backtrace case.

## Test/Build Signals
Passing tests show reports contain allocation/deallocation provenance and trace APIs return stored frame counts even when caller buffers truncate output.
