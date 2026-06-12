# Research: sources/gcc/libstdc++-v3/testsuite/util/hash_fn/dna_str_limit.hpp

## Purpose
This helper computes how many characters of a DNA-like alphabet need to be examined to cover a hash table of a given size when each character contributes two bits of information.

## Important APIs/Data Structures
- Function `dna_str_limit(size_t size)`.
- Local variables `ret` and `calc_size` implement the repeated multiplication-by-four logic.

## Control Flow
- Starts with `ret = 1` and `calc_size = 4`.
- While `calc_size < size`, increments `ret` and left-shifts `calc_size` by two.
- Returns the number of characters needed.

## Dependencies
- Includes `<string>`, though the function itself only needs `size_t`.

## Integration Points
- Used by ranged string hash/probe functors to cap the number of consumed characters after a table resize.

## Risks
- The algorithm assumes a four-symbol alphabet; if reused for other alphabets the bound is wrong.
- `size == 0` still returns `1`, which is acceptable for its current callers but worth noting.

## Test/Build Signals
- No standalone tests.
- Downstream hash-function behavior after resize is the practical validation path.
