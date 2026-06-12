# Research: sources/llvm-project/libcxx/include/__iterator/ostreambuf_iterator.h

## Purpose
Implements unformatted character output `std::ostreambuf_iterator`.

## Important APIs/Data Structures
Defines `ostreambuf_iterator<CharT, Traits>`, constructors from ostream or streambuf, assignment writing one character, no-op dereference/increment, and `failed()`.

## Control Flow
Assignment writes through the stored streambuf using `sputc`; EOF return marks the iterator failed. Once failed, `failed()` reports the sticky state.

## Dependencies
Uses ostream/streambuf forward declarations, char_traits, iterator base/traits, and iosfwd. Observed includes in this header: `__algorithm/in_out_result.h`, `__algorithm/specialized_algorithms.h`, `__config`, `__cstddef/ptrdiff_t.h`, `__fwd/ios.h`, `__fwd/ostream.h`, `__fwd/streambuf.h`, `__iterator/iterator.h`, `__iterator/iterator_traits.h`, `__type_traits/is_same.h`, `iosfwd`. Feature/availability gates observed: C++20.

## Integration Points
Used by stream and string algorithms for low-level character output.

## Risks
Failure state must be sticky and not throw by itself. Null streambuf handling must mark writes as failed.

## Test/Build Signals
Cover successful writes, failing/null buffers, `failed()` state, wide-character traits, and use with algorithms copying character ranges.
