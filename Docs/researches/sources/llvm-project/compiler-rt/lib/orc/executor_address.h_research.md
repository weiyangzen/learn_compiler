# Research: sources/llvm-project/compiler-rt/lib/orc/executor_address.h

## Purpose

`executor_address.h` defines address value types for the executing process. It wraps raw executor addresses as integer values, supports pointer conversion/tagging, describes half-open address ranges, and supplies SPS serialization traits.

## Important APIs and Data Structures

Important APIs are `ExecutorAddr`, `ExecutorAddrDiff`, `ExecutorAddr::fromPtr`, `ExecutorAddr::toPtr`, `ExecutorAddr::Tag`, `ExecutorAddr::Untag`, comparison/arithmetic operators, `ExecutorAddrRange`, `ExecutorAddrRange::contains`, `overlaps`, `toSpan`, `SPSExecutorAddr`, `SPSExecutorAddrRange`, and `SPSExecutorAddrRangeSequence`.

## Control Flow

Runtime code converts pointers to `ExecutorAddr` before serialization or map storage, performs arithmetic and comparisons on the integer address, and converts back to typed pointers when executing or dereferencing. Ranges store `[Start, End)` and can be converted to spans when their size is a multiple of the element size.

## Dependencies

The header depends on `adt.h` for `span`/`identity`, `simple_packed_serialization.h` for SPS traits, assertions, type traits, and standard hashing support.

## Integration Points

Executor addresses are the common currency for platform-section registration, symbol lookup results, TLS ranges, EH frame ranges, object symbol tables, and wrapper-function payloads across COFF, ELF, and MachO runtime code.

## Risks

`toPtr` asserts that the stored 64-bit value fits in `uintptr_t`, so cross-width misuse would fail. Address arithmetic is unsigned and can wrap if callers provide invalid ranges. `ExecutorAddr::operator--(int)` appears to construct from `Addr++`, so users should be cautious around post-decrement semantics.

## Test and Build Signals

Build signals include serialization trait instantiation and `std::hash<ExecutorAddr>` use in maps. Runtime/test signals include accurate pointer round-trips, correct range containment/overlap checks, and platform registrations receiving valid spans from address ranges.
