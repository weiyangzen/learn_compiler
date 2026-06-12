# Research: sources/llvm-project/flang/include/flang/Parser/char-buffer.h

## Purpose
`char-buffer.h` declares `Fortran::parser::CharBuffer`, an expandable byte buffer for efficiently accumulating input streams.

## Important APIs/data structures
`CharBuffer` stores a list of fixed-size `Block` objects with capacity `1 << 20`, a total byte count, and `lastBlockEmpty_`. Public APIs include move construction/assignment, `empty`, `bytes`, `clear`, `FreeSpace`, `Claim`, `Put` overloads, and `Marshal`.

## Control flow
Clients obtain writable space with `FreeSpace`, report written bytes with `Claim`, or append through `Put`. `Marshal` copies accumulated blocks into a single `std::string`. Move operations transfer blocks and reset the source buffer.

## Dependencies
It depends on standard containers, strings, and size utilities.

## Integration points
The parser and preprocessing input path can use this buffer to accumulate source bytes without repeated reallocations of one large contiguous string.

## Risks
`FreeSpace`/`Claim` requires callers to claim no more than the offered space; misuse can corrupt accounting. Large 1 MiB blocks trade fewer allocations for potentially retained memory.

## Test/build signals
Tests should cover appending single characters, strings, and raw buffers; crossing block boundaries; move construction/assignment; clearing; and marshaling exact byte contents.
