# Research: sources/linux/arch/s390/lib/test_kprobes.h

## Purpose
This header exposes the assembly-generated offset symbols used by the s390 kprobe sanity tests.

## Important APIs/Data Structures
It declares four extern symbols: `kprobes_target_odd_offs`, `kprobes_target_in_insn4_offs`, `kprobes_target_in_insn6_lo_offs`, and `kprobes_target_in_insn6_hi_offs`.

## Control Flow
There is no runtime control flow in the header. It serves purely as the contract between `test_kprobes.c` and `test_kprobes_asm.S`.

## Dependencies
It depends on the assembly test fixture exporting those symbols with matching names and types.

## Integration Points
`test_kprobes.c` includes this header to fetch the intentionally bad offsets it passes to `register_kprobe()`.

## Risks
The main risk is drift between declared names here and symbol definitions in the assembly file. Since the symbols are simple offsets, type or size mismatches would surface only at compile or link time.

## Test/Build Signals
Successful compilation and linking of the kprobe sanity test module is the direct signal that this interface remains intact.
