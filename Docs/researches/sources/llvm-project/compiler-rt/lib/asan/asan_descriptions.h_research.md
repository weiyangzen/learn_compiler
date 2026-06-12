# Research: sources/llvm-project/compiler-rt/lib/asan/asan_descriptions.h

## Purpose

`asan_descriptions.h` declares ASan's address-description model used to explain shadow, heap, stack, global, and wild addresses in reports and debugger APIs.

## Important APIs/Data Structures

Important types include `AsanThreadIdAndName`, `Decorator`, `ShadowKind`, `ShadowAddressDescription`, `AccessType`, `ChunkAccess`, `HeapAddressDescription`, `StackAddressDescription`, `WildAddressDescription`, `GlobalAddressDescription`, `AddressKind`, and `AddressDescription`. Functions include `DescribeThread()`, `Get*AddressInformation()`, `DescribeAddressIf*()`, and `PrintAddressDescription()`.

## Control Flow

Report code creates an `AddressDescription` for an address and access size. The object tries to classify the address and stores the matching description union. Callers can query the kind through `AsShadow()`, `AsHeap()`, `AsStack()`, `AsGlobal()`, or `AsWild()`, then print a detailed message.

## Dependencies

The header depends on ASan allocator and thread types plus sanitizer common reporting/decorator support.

## Integration Points

`asan_descriptions.cpp`, `asan_errors.cpp`, `asan_debugging.cpp`, and report paths use this header to share one address-classification contract.

## Risks

The union-based `AddressDescription` requires kind-aware accessors. Thread-registry locking is configurable through the constructor, so callers must know whether they already hold the lock. Global descriptions store only up to four nearby globals.

## Test/Build Signals

Build signals include compiling report and debugger code against the declarations. Runtime signals include accurate classification order, correct printed thread/global/stack/heap details, and safe use with and without thread-registry locking.
