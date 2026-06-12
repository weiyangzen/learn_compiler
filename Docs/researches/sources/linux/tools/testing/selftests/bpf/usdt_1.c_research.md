# Research: sources/linux/tools/testing/selftests/bpf/usdt_1.c

## Purpose
`usdt_1.c` defines an x86_64-only USDT target function with a single-byte NOP override. It is used to test optimized USDT attachment against a short NOP probe site.

## Important APIs/data structures
The file defines `USDT_NOP .byte 0x90` before including `usdt.h`. `usdt_1()` is 16-byte aligned and calls `USDT(optimized_attach, usdt_1)`.

## Control flow
When built on x86_64, calling `usdt_1()` executes the USDT macro expansion and reaches a single-byte NOP probe site plus SDT note metadata. On non-x86_64 architectures the file compiles to no function body.

## Dependencies
It depends on `usdt.h`, x86_64 assembly syntax for the NOP override, and compiler support for alignment attributes.

## Integration points
Optimized USDT attach tests can compare this single-NOP probe with `usdt_2.c`'s default NOP plus NOP5 sequence.

## Risks
The source is architecture-gated; tests expecting `usdt_1()` must skip or adjust on non-x86_64. A single-byte NOP gives less patch space, so attach optimization paths must account for instruction size.

## Test/build signals
Build on x86_64 should expose an aligned `usdt_1` symbol and a `optimized_attach:usdt_1` SDT note. Runtime validation is successful attachment and function invocation.
