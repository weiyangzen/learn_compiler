# Research: sources/llvm-project/libcxx/include/__cxx03/__memory/uses_allocator.h

## Purpose
Implements the `uses_allocator` trait that identifies types participating in allocator-aware construction.

## Important APIs/Data Structures
`uses_allocator<T, Alloc>` is the main trait; supporting detection checks whether `T::allocator_type` exists and whether `Alloc` is convertible to it.

## Control Flow
SFINAE probes for a nested `allocator_type`. If present, the trait derives from a boolean constant reflecting convertibility from the supplied allocator; otherwise it is false.

## Dependencies
Depends on libc++ configuration, boolean/type traits, `void_t`-style detection, and convertibility checks.

## Integration Points
Used by allocator construction helpers, tuple/pair construction, containers, and `allocator_arg_t` dispatch to select leading or trailing allocator constructors.

## Risks
A type with an incompatible nested `allocator_type` should not be treated as allocator-aware. False positives choose different constructors and can change observable initialization.

## Test/Build Signals
Build signals are trait instantiation for complete and incomplete-looking types. Test signals include no nested allocator type, convertible allocator type, non-convertible allocator type, cv-qualified objects, and allocator-aware pair/tuple construction.
