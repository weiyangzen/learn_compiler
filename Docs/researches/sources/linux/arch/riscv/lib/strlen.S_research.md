# Research: sources/linux/arch/riscv/lib/strlen.S

## Purpose
Provides `strlen` with a scalar byte loop and an optional ZBB word-scanning implementation.

## Important APIs/data structures
- `strlen` with alias `__pi_strlen`.
- `strlen_zbb` using `orc.b` and `ctz/clz`.

## Control flow
- Scalar path increments one byte at a time until NUL.
- ZBB path aligns the pointer, shifts away irrelevant prefix bytes, converts zero bytes into set bits, finds the first NUL in the first word, then loops word-by-word until a word containing NUL appears.

## Dependencies
- Alternative patching and ZBB ISA/toolchain availability.

## Integration points
- Exported architecture `strlen`.

## Risks
- Endianness-specific macro choice (`ctz` vs `clz`, `srl` vs `sll`) must match actual kernel endianness.

## Test/build signals
- Build/runtime variation is ZBB-dependent.
- Functional signal is correct length for aligned and misaligned strings, especially around word boundaries.
