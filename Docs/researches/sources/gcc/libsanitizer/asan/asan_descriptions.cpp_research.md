# Research: sources/gcc/libsanitizer/asan/asan_descriptions.cpp

## Purpose
This file turns raw addresses into human-readable ASan diagnostics. It classifies addresses as shadow, heap, stack, global, or wild, extracts the relevant metadata, and prints detailed contextual descriptions used by reports and debugger helpers.

## Important APIs/Data Structures
Important entry points are `DescribeThread`, `GetShadowAddressInformation`, `GetHeapAddressInformation`, `GetStackAddressInformation`, `GetGlobalAddressInformation`, `DescribeAddressIf*` helpers, `PrintAddressDescription`, and `AddressDescription` construction. Data structures include `ShadowAddressDescription`, `HeapAddressDescription`, `StackAddressDescription`, `GlobalAddressDescription`, `WildAddressDescription`, and `ChunkAccess`.

## Control Flow
Address classification proceeds by querying shadow-space predicates, then heap metadata, stack ownership, and global registration data. Heap description computes whether an access is before, inside, or after the chunk; stack description resolves the owning thread and parses compiler frame descriptors to identify nearby locals; global description gathers nearby registered globals and can print registration stacks for init-order reports. Printing paths then combine these descriptions with thread ancestry and stack depot data.

## Dependencies
The file depends on allocator chunk lookup, thread registry access, global registration queries, stack frame parsing, and stack-depot retrieval. It also relies on mapping helpers to distinguish application memory from shadow regions and on `asan_report.h` utilities for output formatting.

## Integration Points
`asan_errors.cpp` uses these descriptions to enrich every error category. `asan_debugging.cpp` reuses `AddressDescription` to provide debugger-friendly APIs. The code also consumes metadata from `asan_globals.cpp`, `asan_allocator.cpp`, and thread state maintained elsewhere in the runtime.

## Risks
This file sits on several fragile metadata contracts: stack frame descriptor format, thread-registry locking discipline, and global-registration bookkeeping. Misclassification here can produce misleading reports even when the low-level bug detection is correct.

## Test/Build Signals
The implementation is built directly into `libasan.la` and contains explicit output paths for init-order, heap, stack, and global cases, which are clear regression targets for report-format tests. It has no built-in assertions beyond sanity checks, so correctness is mostly observable through report content.
