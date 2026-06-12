# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_bitfield_write.c

## Purpose
This test validates CO-RE bitfield writes and readback behavior. It ensures relocated bitfield layouts can be updated correctly for single, multiple, adjacent, and multibyte bitfields.

## Important APIs and Data Structures
Programs are TC entry points annotated with `__btf_path("btf__core_reloc_bitfields.bpf.o")`, `__success`, and expected return values. They operate on CO-RE-relocated bitfield structures supplied by the external BTF object.

## Control Flow
Each program writes selected bitfields, reads the resulting values, and returns a packed or scalar result. The verifier and CO-RE relocation machinery must agree on field location and width.

## Dependencies
The file depends on the referenced BTF object, CO-RE relocation support, TC program verification, and `bpf_misc.h`.

## Integration Points
The verifier runner loads the program with the specified BTF path and checks the annotated return value.

## Risks
Bitfield layout is compiler- and BTF-sensitive. Changes to the referenced BTF object or compiler bitfield lowering can change expected results.

## Test/Build Signals
All four TC programs should load successfully and return the annotated values.
