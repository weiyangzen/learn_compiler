# Research: sources/linux/tools/testing/selftests/bpf/usdt_2.c

## Purpose
`usdt_2.c` defines an x86_64-only USDT target function using the default NOP sequence from `usdt.h`. It complements `usdt_1.c` for optimized attach tests.

## Important APIs/data structures
The file includes `usdt.h` without overriding `USDT_NOP`. `usdt_2()` is 16-byte aligned and triggers `USDT(optimized_attach, usdt_2)`.

## Control flow
Calling `usdt_2()` executes the generated USDT probe site with the default x86_64 NOP plus NOP5 instruction sequence and associated `.note.stapsdt` metadata. Non-x86_64 builds omit the function.

## Dependencies
It depends on `usdt.h`, x86_64 default NOP definitions, and compiler alignment attributes.

## Integration points
USDT optimized attach tests use this function to validate attach behavior for a larger default NOP sequence and compare it with the single-byte case in `usdt_1.c`.

## Risks
Architecture gating means symbol availability is conditional. Any change in default `USDT_NOP` affects instruction size and optimized attach expectations.

## Test/build signals
Build on x86_64 should produce an aligned `usdt_2` symbol and an SDT note named `optimized_attach:usdt_2`. Runtime success is successful attach and probe hit.
