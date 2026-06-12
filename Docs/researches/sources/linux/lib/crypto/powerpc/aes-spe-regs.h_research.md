# Research: sources/linux/lib/crypto/powerpc/aes-spe-regs.h

## Purpose
`aes-spe-regs.h` defines symbolic register names shared by the PowerPC SPE AES assembly files.

## Important APIs/Data Structures
- `rDP`, `rSP`, `rKP`, `rRR`, `rLN`, `rIP`, and `rKT` map ABI argument registers to destination, source, key, rounds, length, IV, and tweak key.
- `rD0` through `rD3` hold AES state words.
- `rW0` through `rW7` are working registers.
- `rI0` through `rI3` hold IV/counter/tweak state.
- `rG0` through `rG3` hold endian-swapped XTS tweak state.

## Control Flow
This header has no runtime flow. It creates a shared naming contract for key, core, and mode assembly.

## Dependencies
- Included by `aes-spe-core.S` and `aes-spe-modes.S`.
- Assumes PowerPC register names and the ABI used by the surrounding assembly.

## Integration Points
The register aliases make the implicit calling convention readable and consistent across the SPE AES files.

## Risks
Some aliases intentionally overlap, such as `rKT` and `rD0` both using `r9`, so lifetimes must not conflict. A typo in comments or mapping can mislead future assembly changes.

## Test/Build Signals
Build failures will catch invalid register names, but only AES mode known-answer tests catch lifetime or aliasing mistakes.
