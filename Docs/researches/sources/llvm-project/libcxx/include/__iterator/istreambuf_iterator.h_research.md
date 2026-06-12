# Research: sources/llvm-project/libcxx/include/__iterator/istreambuf_iterator.h

## Purpose
Implements unformatted character input `std::istreambuf_iterator`.

## Important APIs/Data Structures
Defines `istreambuf_iterator<CharT, Traits>`, constructors from streams or stream buffers, dereference, increment, equality with another iterator or `default_sentinel_t`, and an internal proxy for post-increment.

## Control Flow
The iterator stores a streambuf pointer and reads the current character through streambuf operations. Increment consumes one character, and end detection occurs when the buffer is null or reports EOF.

## Dependencies
Uses istream/streambuf forward declarations, char_traits, iterator base/traits, default sentinel, and iosfwd. Observed includes in this header: `__config`, `__fwd/istream.h`, `__fwd/streambuf.h`, `__iterator/default_sentinel.h`, `__iterator/iterator.h`, `__iterator/iterator_traits.h`, `__string/char_traits.h`, `iosfwd`. Feature/availability gates observed: C++20.

## Integration Points
Used by stream algorithms and string/file reading paths needing low-level character iteration.

## Risks
EOF caching and streambuf null handling must avoid consuming characters during comparison. Traits-specific eof/equality behavior matters.

## Test/Build Signals
Cover construction from stream and buffer, reading through EOF, post-increment proxy value, default sentinel equality, wide-character traits, and algorithms copying streambuf data.
