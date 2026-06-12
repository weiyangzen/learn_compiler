# Research: sources/llvm-project/libcxx/include/__atomic/memory_order.h

## Purpose
Defines `std::memory_order` and the named memory order constants used by all atomic operations.

## Important APIs/Data Structures
Provides `__legacy_memory_order`, `__memory_order_underlying_t`, C++20 scoped `enum class memory_order` with values `relaxed`, `consume`, `acquire`, `release`, `acq_rel`, `seq_cst`, inline constants such as `memory_order_seq_cst`, and pre-C++20 unscoped enum compatibility.

## Control Flow
The header fixes the underlying type by mirroring the legacy enum, then conditionally exposes either scoped enum plus inline constants or the old unscoped enum based on standard mode. A static_assert ensures the scoped enum uses the expected underlying type.

## Dependencies
Depends on config, `is_same`, and `underlying_type` traits.

## Integration Points
Every atomic header includes this for operation ordering. The underlying type compatibility supports ABI continuity between older and newer standard modes.

## Risks
Changing enumerator values or underlying type would break ABI and compiler builtin mappings. Standard-mode conditional exposure must preserve source compatibility for old code and C++20 naming.

## Test/Build Signals
Compile tests should assert enumerator values, underlying type stability, scoped/unscoped availability by standard mode, and compatibility with atomic operation overloads.
