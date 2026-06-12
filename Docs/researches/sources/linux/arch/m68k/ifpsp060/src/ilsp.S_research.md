# Research: sources/linux/arch/m68k/ifpsp060/src/ilsp.S

## Purpose
`ilsp.S` is the library-style integer support package for M68060 instructions that are unavailable or emulated in software outside the trap-driven ISP path. It provides callable entry points for 64-bit divide (`idivs64`, `idivu64`), 64-bit multiply (`imuls64`, `imulu64`), and `cmp2` variants over address/data registers and byte/word/long sizes.

## Important APIs/data structures
- Branch table at the top of the file: publishes `_060LSP__idivs64_`, `_060LSP__idivu64_`, `_060LSP__imuls64_`, `_060LSP__imulu64_`, and six `_060LSP__cmp2_*` entry points.
- Divide locals: `POSNEG`, `NDIVISOR`, `NDIVIDEND`, `DDSECOND`, `DDNORMAL`, `DDQUOTIENT`, and `DIV64_CC` occupy the frame of divide routines and track sign metadata, normalization count, quotient assembly, and saved condition codes.
- Multiply local: `MUL64_CC` stores incoming condition codes so only the architecturally relevant bits are replaced.
- Compare local: `CMP2_CC` preserves condition codes across `cmp2` emulation and supports recomposition of `X/N/V` with newly computed `Z/N`.
- Shared helpers: `ldclassical`/`lddknuth` implement 64/32 division using Knuth Algorithm D, while `ldmm2` performs 32x32->64 unsigned multiplication in support of quotient estimation.

## Control flow
The divide entries differ only in signedness setup. `_060LSP__idivs64_` sets `POSNEG`, `_060LSP__idivu64_` clears it, and both continue into `ldiv64_cont`. That routine:
1. Loads divisor and 64-bit dividend from stack arguments.
2. Handles divisor-zero early via `ldiv64eq0`, storing the unchanged dividend and forcing a real divide-by-zero with `divu.w &0x0,%d0` after epilogue.
3. For signed mode, records operand signs and converts divisor/dividend to unsigned magnitude.
4. Dispatches special cases: zero dividend, reducible 32/32 divide, or overflow when high dividend word is too large.
5. Falls into `ldclassical`, which uses either a simple word-divisor path or `lddknuth`, a normalized two-word Knuth Algorithm D implementation.
6. Reapplies signed quotient/remainder rules, recomputes overflow if the signed quotient does not fit, restores condition codes, and writes remainder/quotient to the caller’s result buffer.

The multiply entries similarly share structure. Unsigned and signed variants preserve old `X`, compute the product from four 16x16 partial products, then optionally two’s-complement the 64-bit result for signed mode. Zero operands take a dedicated path that writes zero and sets `Z`. Results are stored through the caller-supplied pointer.

The `cmp2` entry points normalize operands to longword form first. Byte and word bounds are sign-extended; data-register operands are also sign-extended for byte/word cases, while address-register variants use the full register value. All variants branch to `l_cmp2_cmp`, which reconstructs condition codes by combining:
- `Z` from `Rn - lower_bound`
- `Z/N` from the upper-bound comparison
- preserved `X/N/V` bits from the incoming CCR snapshot

## Dependencies
- No internal cross-file calls are required; the file is intentionally self-contained.
- It depends on a 68k assembler supporting `tdivu.l`, `mulu.w`, `divu.w`, `movm.l`, and Motorola syntax such as memory-indirect result stores `([0x14,%a6])`.
- Callers must provide properly laid out stack arguments and writable result buffers matching the comments in each API block.

## Integration points
- This file is the callable counterpart to the exception-driven ISP code in `isp.S`: the algorithms for divide, multiply, and `cmp2` mirror the trap handler implementations, but are packaged for direct subroutine use.
- The top branch table suggests it can be linked into ROM/firmware or a support library where external code branches to fixed offsets rather than resolving symbol names dynamically.
- Divide-by-zero deliberately escalates through a real hardware/software exception after unwinding local state, which lets an OS observe the event even though the exact PC may not match native instruction behavior.

## Risks
- Signed divide overflow handling is delicate: quotient fit checks around `0x80000000` depend on exact flag and branch behavior, so toolchain or emulator mismatches can corrupt results silently.
- The divide-by-zero path intentionally performs a synthetic `divu.w` by zero after cleanup. That is useful for OS bookkeeping but means the library routine is not purely functional and can trap asynchronously.
- Condition-code preservation is selective rather than full; callers that assume untouched `CCR` bits outside the documented behavior may be surprised.
- The APIs are stack-layout specific and use raw pointers for outputs, so ABI mismatches will produce memory corruption rather than recoverable errors.

## Test/build signals
- Extensive prologue/epilogue comments and algorithm blocks indicate this file was designed for standalone assembly into the 060LSP package, not as inline kernel code.
- There are no local test routines, but the detailed interface comments and the matching test harness in `ftest.S` strongly suggest these routines are expected to be validated by external package tests rather than unit tests embedded here.
- The presence of special-case fast paths, explicit condition-code reconstruction, and separate signed/unsigned entries are strong signals that behavioral compatibility with 680x0 integer instructions is the primary build target.
