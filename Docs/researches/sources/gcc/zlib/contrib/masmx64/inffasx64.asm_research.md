# Research: sources/gcc/zlib/contrib/masmx64/inffasx64.asm

## Purpose
- This file is the MASM64 implementation of the fast inflate decode loop used by `inffas8664.c` on AMD64 Windows builds.
- It replaces zlib's C `inflate_fast()` inner loop with a decoder specialized for table-driven Huffman lookups, short copy paths, and direct window/output copying.

## Important APIs/Data Structures
- The single entry point is `inffas8664fnc`, which takes a pointer to the `inffast_ar` bridge structure prepared by the C wrapper.
- The routine reads and writes `inffast_ar` fields in place, especially `in`, `out`, `last`, `end`, `hold`, `bits`, `lcode`, `dcode`, `len`, `dist`, and `status`.
- Status codes are written back as small integers: `1` for end-of-block, `2` for invalid literal/length code, `3` for invalid distance code, and `4` for distance-too-far conditions.

## Control Flow
- The prologue snapshots non-volatile registers, makes `rsp` point at the argument record, and pulls the stream state into registers for the decode loop.
- The loop repeatedly loads bits into `hold`, indexes the length and distance tables, handles literal outputs directly, and expands match copies either from the already-produced output or from the sliding window when the distance reaches back past `beg`.
- Exit paths set `status`, store the updated stream state back through the `inffast_ar` record, restore the original stack/register state, and return to the C wrapper.

## Dependencies
- It depends on the exact `inffast_ar` layout documented in `inffas8664.c` and on Microsoft x64 register preservation rules.
- The code assumes zlib-style decode tables where each entry packs op bits, bit counts, and values into a 32-bit word compatible with `inftrees.c` output.

## Integration Points
- This object is linked only through `inffas8664.c`; the C wrapper owns zlib-level error strings and stream bookkeeping while the assembly owns the hot decode path.
- It integrates with the sliding window logic by switching between direct back-references from `out` and wrapped copies from `window`/`write` when the match distance extends beyond already emitted bytes.

## Risks
- The code is difficult to audit because decode-table semantics, bit-buffer arithmetic, and copy behavior are all encoded in register-level operations with many label-based exits.
- Any mismatch between the assembly's status codes and the wrapper's interpretation would surface as wrong error messages or incorrect `inflate_state->mode` transitions.

## Test/Build Signals
- The header comments include the intended build command `ml64.exe /Flinffasx64 /c /Zi inffasx64.asm` and explicitly say the file is called by `inffas8664.c`.
- Behavioral confidence comes from matching the C `inflate_fast()` semantics under zlib's decompression tests and real archive inputs; the file itself contains no self-test scaffolding.
