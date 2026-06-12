# Research: sources/llvm-project/compiler-rt/lib/orc/record_section_tracker.h

## Purpose

`record_section_tracker.h` provides a helper for tracking fixed-size metadata record sections that need one-time or repeat processing. Platform runtimes use it for initializer/finalizer arrays and MachO ObjC/mod-init metadata.

## Important APIs and Data Structures

The main template is `RecordSectionsTracker<RecordElement>`. Its APIs are `add`, `hasNewSections`, `numNewSections`, two overloads of `processNewSections`, `reset`, and `removeIfPresent`.

## Control Flow

Newly registered sections are appended to `New`. Processing iterates over `New`, invokes either a void or `Error`-returning handler, and moves successfully processed sections to `Processed`. `reset` moves all processed sections back to `New` for reprocessing. `removeIfPresent` removes a section matching an executor address range from either list.

## Dependencies

The header depends on `error.h`, `executor_address.h`, `span`, vectors, algorithms, type traits, and address-range-to-span conversion.

## Integration Points

ELFNix uses it for init/fini arrays. MachO uses it for module initializers and ObjC registration objects. It supports `dlupdate` by distinguishing newly added sections from already processed ones.

## Risks

`removeIfPresent` matches by section data pointer derived from the address range, not by full range equality. Fallible processing leaves unprocessed sections in `New`, so caller retry semantics matter. The element type must match the fixed-size record layout of the registered section.

## Test and Build Signals

Build signals are successful template instantiation for function-pointer and byte-record sections. Runtime signals include new sections processed once, reset sections reprocessed when intended, and deregistration removing matching metadata sections.
