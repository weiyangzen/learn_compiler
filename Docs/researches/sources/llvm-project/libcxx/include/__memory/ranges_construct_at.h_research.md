# Research: sources/llvm-project/libcxx/include/__memory/ranges_construct_at.h

## Purpose
Defines C++20 ranges customization point objects for construction and single-object destruction.

## Important APIs/Data Structures
Inside `std::ranges`, provides CPO objects `construct_at` and `destroy_at` backed by `__construct_at` and `__destroy_at` function objects.

## Control Flow
The construction CPO forwards to `std::construct_at`. The destroy CPO requires `destructible` and forwards to `std::destroy_at`.

## Dependencies
Uses destructible concepts, memory concepts, construct_at helpers, range/iterator support, forwarding, and move utilities.

## Integration Points
Used by ranges uninitialized algorithms and exposed through `<memory>` ranges APIs.

## Risks
CPO constraints must match standard wording. Forwarding to public functions means bugs in `construct_at`/`destroy_at` propagate here.

## Test/Build Signals
Signals include C++20 gating, CPO invocation syntax, constrained rejection for non-destructible types, and constexpr construction/destruction tests.
