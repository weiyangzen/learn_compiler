# Research: sources/llvm-project/lld/test/ELF/copy-relocation-zero-addr.s

## Purpose
Checks copy relocation behavior for DSO object symbols located at address zero versus absolute symbols with value zero.

## Important APIs/Data Structures
Split-file sources create executable `a`, DSO `b` with `-Ttext=0` placing `foo` at zero, and DSO `c` defining absolute `foo` at zero.

## Control Flow
Linking against `b.so` succeeds and `llvm-readelf -r -s` confirms an `R_X86_64_COPY` relocation. Linking against `c.so` fails after verifying `foo` is `ABS` at zero.

## Dependencies
Requires x86, `split-file`, `llvm-mc`, `ld.lld`, `llvm-readelf`, and `FileCheck`.

## Integration Points
Covers copy relocation eligibility, zero-valued defined symbols, and absolute symbol rejection.

## Risks
Confusing section-relative zero with absolute zero can either reject valid DSOs or copy relocate an absolute symbol incorrectly.

## Test/Build Signals
The valid case shows `R_X86_64_COPY` for `foo` and a `.bss` object symbol; the absolute case reports `cannot create a copy relocation for symbol foo`.
