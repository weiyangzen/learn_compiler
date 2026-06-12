# Research: sources/linux/tools/testing/selftests/kvm/include/s390/processor.h

## Purpose
Defines small s390x processor constants and helpers for KVM selftests.

## Important APIs/data structures
Region/segment table entry bits, page table entry bits, `PAGE_SHIFT`, `PAGE_SIZE`, `PAGE_MASK`, `cpu_relax()`, and `insn_length()`.

## Control flow
Guest or support code uses constants when building translation tables and uses `insn_length()` to advance PSW/instruction addresses based on opcode encoding.

## Dependencies
Includes `linux/compiler.h` for `barrier()` and bit macros.

## Integration points
Complements s390 SIE, ucall, and facility headers; provides arch definitions expected by common test code.

## Risks
Instruction-length decoding is compact and architecture-specific. Page-table bits must match s390 hardware definitions.

## Test/build signals
Compile on s390x validates constants; exception/PSW tests expose instruction-length mistakes.
