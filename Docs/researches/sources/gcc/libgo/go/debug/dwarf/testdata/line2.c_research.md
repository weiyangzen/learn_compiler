# Research: sources/gcc/libgo/go/debug/dwarf/testdata/line2.c

## Purpose
This companion source provides an out-of-line function definition used by line-table tests. It pairs with `line1.c` so debug readers can resolve calls into a second file with distinct line provenance.

## Important APIs/Data Structures
The only public interface is `void f2()`, which calls `printf("hello\n")`. There are no important data structures; the fixture's value is the existence of a real symbol in a separate source file.

## Control Flow
`f2` executes one `printf` call and returns. That minimal body keeps the emitted debug information easy to reason about while still producing an address range tied to `line2.c`.

## Dependencies
The file depends on the C standard I/O header `<stdio.h>` and the libc `printf` symbol at link time. It also depends on being linked with `line1.c` or another caller to participate in integrated line tests.

## Integration Points
`line1.c` forward-declares and invokes `f2`, making this file part of a multi-file DWARF scenario. Tests can inspect whether addresses in `f2` resolve to `line2.c` and whether call-site transitions across files are represented correctly.

## Risks
Link-time or compile-time optimization could inline or discard trivial code in some build modes, weakening line coverage. The dependency on libc means this fixture is less freestanding than some other DWARF test inputs.

## Test/Build Signals
The standalone function plus a single `printf` is a classic fixture shape for debug-line validation. Its role only becomes meaningful when combined with `line1.c`, which is a useful signal for how tests assemble the artifact.
