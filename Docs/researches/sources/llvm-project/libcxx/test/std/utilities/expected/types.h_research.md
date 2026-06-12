# Research: sources/llvm-project/libcxx/test/std/utilities/expected/types.h

## Purpose
This header supplies reusable test-only types for libc++ `std::expected` conformance tests. The types model copy/move tracing, ADL swap, throwing operations, move-only errors, tail-padding clobbering, and invalid-write detection.

## Important APIs/Data Structures
`TracedBase` records copy/move construction, assignment, conversion from `int`, and destruction through a shared `state`. `ADLSwap` exposes a friend `swap` that records ADL use. Throwing helper types include `ThrowOnCopyConstruct`, `ThrowOnMoveConstruct`, `ThrowOnConvert`, and `ThrowOnMove`. `TailClobberer` and `TailClobbererNonTrivialMove` intentionally overwrite object bytes to probe discriminator placement. `CheckForInvalidWrites` derives from selected `std::expected` instantiations and protects a trailing boolean array from accidental overwrites.

## Control Flow
The header has no executable `main`; it provides constructors, assignments, destructors, and friend functions that mutate observable state when used by individual tests. Static assertions pin important type traits such as triviality and nothrow move construction for tail-clobberer variants.

## Dependencies
It includes `<cstring>`, `<utility>`, `<type_traits>`, and `test_macros.h`, and it uses `<expected>` transitively through the including tests. Exception-throwing types are conditionally defined when exceptions are available.

## Integration Points
Many `expected` tests include this header to avoid duplicating behavioral probes. It is especially integrated with swap, assignment, emplace, and layout tests that need to observe object lifetime and padding behavior.

## Risks
The helpers intentionally depend on low-level object layout effects, so changes to triviality, alignment, or constructor behavior can change what bugs they expose. Because several helpers use `std::memset` outside constant evaluation, constexpr and runtime paths can differ by design.

## Test/Build Signals
The header's direct signals are its static assertions. Indirect signals appear when consumer tests observe recorded flags, thrown `Except`, preserved `please_dont_overwrite_me` arrays, or tail-padding clobbering behavior.
