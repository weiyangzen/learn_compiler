# Research: sources/llvm-project/libcxx/include/__cxx03/__random/ranlux.h

## Purpose
Defines the standard ranlux engine aliases for libc++ C++03 by composing subtract-with-carry engines with discard-block adaptors.

## Important APIs/Data Structures
Exports `typedef subtract_with_carry_engine<uint_fast32_t, 24, 10, 24> ranlux24_base`, `typedef subtract_with_carry_engine<uint_fast64_t, 48, 5, 12> ranlux48_base`, `typedef discard_block_engine<ranlux24_base, 223, 23> ranlux24`, and `typedef discard_block_engine<ranlux48_base, 389, 11> ranlux48`.

## Control Flow
There is no runtime logic in this alias header. Including it instantiates the named engine types from `subtract_with_carry_engine` and `discard_block_engine`; generation behavior is delegated to those components.

## Dependencies
Includes `discard_block_engine.h` and `subtract_with_carry_engine.h` plus config macros.

## Integration Points
Provides standard named engines used by `<random>`. The base aliases can be used directly, and the luxury aliases skip blocks to improve statistical quality according to the standard definitions.

## Risks
Alias parameters are the whole contract. Any typo in word size, short/long lag, block size, or used count changes standard sequences and ABI-visible type identity.

## Test/Build Signals
Compile type-identity assertions and known-answer sequence tests for each alias. Stream round trips and `discard` behavior are inherited from the underlying engine/adaptor implementations.
