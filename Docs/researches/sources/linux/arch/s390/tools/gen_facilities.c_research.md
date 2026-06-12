# Research: sources/linux/arch/s390/tools/gen_facilities.c

## Purpose
Generates C preprocessor macros that encode selected s390 facility-bit sets into the architecture’s
generated header form.

## Important APIs/Data Structures
Important data structures are `struct facility_def` and the `facility_defs[]` table, which currently
defines `FACILITIES_ALS`, `FACILITIES_KVM`, and `FACILITIES_KVM_CPUMODEL`. Core helpers are
`print_facility_list()`, `print_facility_lists()`, and `main()`.

## Control Flow
The generator walks each integer bit list, expands a dynamic array of 64-bit words as needed, sets
the corresponding most-significant-bit-first positions, and prints one `_AC(0x...,UL)` macro
sequence per facility set. `main()` wraps the output in include guards and includes
`<linux/const.h>` so the generated file can be consumed directly by kernel code.

## Dependencies
Depends on libc host headers, optional compile-time feature macros such as
`CONFIG_HAVE_MARCH_Z196_FEATURES`, and the s390 bit-numbering convention documented in the comments.
It is a host tool, not target runtime code.

## Integration Points
Integration is build-time only: `arch/s390/tools/Makefile` runs this program to produce `facility-
defs.h`, which then feeds facility checks and CPU-model code elsewhere in the architecture. The
hardcoded lists therefore become part of the compiled kernel ABI between build-time assumptions and
runtime facility tests.

## Risks
The main risks are incorrect bit ordering and configuration drift when new machine levels add
required facilities. Because the generator reallocates and zero-fills its backing array manually,
logic errors there would silently corrupt the emitted masks rather than fail loudly.

## Test/Build Signals
Build signals are clear: this file builds as a host program and emits deterministic text consumed by
`filechk`. There are no dedicated tests, so the generated header contents are the practical
validation artifact.
