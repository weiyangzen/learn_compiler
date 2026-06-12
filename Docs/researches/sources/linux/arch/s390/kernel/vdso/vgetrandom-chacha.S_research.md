# Research: sources/linux/arch/s390/kernel/vdso/vgetrandom-chacha.S

## Purpose
- Provides the s390 vectorized ChaCha20 block function used by the vDSO `getrandom` fast path without spilling to the stack.

## Important APIs and Data Structures
- `__arch_chacha20_blocks_nostack(uint8_t *dst, const uint8_t *key, uint32_t *counter, size_t nblocks)`: assembly implementation of ChaCha20 block generation.
- `chacha20_constants`: embedded constants and byte-permutation data.
- Uses vector registers for state, copies, temporary storage, and endianness conversion.

## Control Flow
- Loads constants, key, and counter/nonce state; then for each block executes ten ChaCha20 double rounds using vector add/xor/rotate/shuffle instructions.
- After rounds, adds the original state back, stores little-endian output using the best available facility-specific sequence, increments the counter, and loops for remaining blocks.
- Before returning, zeroes sensitive vector registers and may early-return depending on which temporary registers were used by the selected alternative sequence.

## Dependencies
- s390 vector/facility instructions, `ALTERNATIVE` patching for facility 148 endianness-store choices, and the generic vDSO getrandom framework expecting this symbol.

## Integration Points
- Consumed by the generic vDSO getrandom implementation referenced from `vgetrandom.c`.
- Included in the vDSO ELF and patched through the standard alternative-instruction machinery.

## Risks
- Crypto and endianness code in assembly is brittle; any state-order or counter bug breaks random output generation.
- The routine intentionally avoids stack usage, so register allocation/zeroing discipline is security-relevant.

## Test/Build Signals
- Build success requires assembler support for the vector instructions and alternatives.
- Runtime validation comes from correct vDSO `getrandom` output and fallback behavior on machines with/without the optimized facility.
