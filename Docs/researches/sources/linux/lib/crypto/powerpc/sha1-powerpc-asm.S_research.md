# Research: sources/linux/lib/crypto/powerpc/sha1-powerpc-asm.S

## Purpose

`sha1-powerpc-asm.S` implements the SHA-1 compression function for general PowerPC targets without SPE. It unrolls the 80 SHA-1 rounds using integer instructions.

## Important APIs and Data Structures

- Exported symbol: `powerpc_sha_transform(struct sha1_block_state *state, const u8 data[SHA1_BLOCK_SIZE])`.
- Register macros `RA` through `RE` rotate the five SHA-1 working words through six physical registers.
- `W(t)` maps the 16-word rolling message schedule into registers 16 through 31.
- Macros `STEPD0_*`, `STEPD1*`, and `STEPD2_UPDATE` implement the SHA-1 round functions and schedule updates.

## Control Flow

The function saves GPRs, loads the five state words, loads the first message words with endian conversion, and executes rounds 0-79 in four constant phases. The message schedule is expanded in-place in the 16-register ring. At the end it adds the working state back into the state array, restores registers, and returns.

## Dependencies

The file depends on PowerPC assembler macros, endian configuration, and the generic SHA-1 state layout. Little-endian builds use byte-reversed loads to obtain SHA-1 big-endian words.

## Integration Points

`sha1.h` declares this function in the non-`CONFIG_SPE` path and calls it once per complete block from `sha1_blocks()`. Generic SHA-1 code handles buffering and padding.

## Risks

The register-rotation macros are compact but fragile: a wrong index changes round semantics. Endian conversion must produce big-endian message words on all kernels. This transform processes exactly one block per call; wrapper loops must advance data correctly.

## Test and Build Signals

Build signals include successful PowerPC assembly on endian variants. Runtime signals include SHA-1 known-answer tests, multi-block digest tests, and comparison with the generic SHA-1 compressor.
