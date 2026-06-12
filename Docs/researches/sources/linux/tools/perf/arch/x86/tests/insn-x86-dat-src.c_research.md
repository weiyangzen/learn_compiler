# Research: sources/linux/tools/perf/arch/x86/tests/insn-x86-dat-src.c

## Purpose

`insn-x86-dat-src.c` is the authoritative source program for the perf x86 instruction-decoder regression corpus. It is not used as an ordinary runtime test binary; its inline assembly between the `rdtsc` "Start here" and "Stop here" markers is consumed by the `gen-insn-x86-dat.sh` and `gen-insn-x86-dat.awk` pipeline to produce the generated `insn-x86-dat-32.c` and `insn-x86-dat-64.c` include files used by `insn-x86.c`.

The file focuses on decoder coverage for new or tricky x86 encodings: AVX, AVX-512, opmask instructions, MPX branch forms, indirect control-flow forms, AMX and newer extension samples, SGX/system instructions, prefetch variants, and Intel PT control-flow classification cases.

## Important APIs and Data Structures

The only C API is `int main(void)`, which exists to give the assembler a function body containing ordered `asm volatile(...)` statements. Important conventions are embedded in comments rather than exported symbols:

- `asm volatile("rdtsc"); /* Start here */` and `/* Stop here */` delimit the instruction range used by the generator.
- `/* Expecting: <op> <branch> <rel> */` comments attach semantic expectations to selected branch-like instructions.
- `#ifdef __x86_64__` selects the 64-bit corpus; the `#else` section carries 32-bit-mode variants.
- Local labels such as `label1` are represented through assembler references inside the inline assembly and drive relative branch expectations.

The generated record schema is defined by the consumer in `insn-x86.c`, not by this file.

## Control Flow

Runtime control flow is irrelevant except that `main()` returns `0`. The meaningful flow is the generator flow:

1. Compile or assemble this file for a target x86 mode.
2. Locate the instruction stream between the two `rdtsc` marker comments.
3. Disassemble the selected bytes.
4. Convert each instruction into a C initializer record.
5. Preserve any nearby `Expecting:` metadata as expected Intel PT operation, branch type, and relative offset fields.

The source itself is organized as a long ordered list of opcode-family blocks. The 64-bit block appears first and includes 64-bit register/addressing cases, then the 32-bit block covers corresponding 32-bit encodings, and common tail instructions appear after the conditional region before the final stop marker.

## Dependencies

Direct dependencies are minimal: a compiler/assembler accepting GNU C inline assembly and the x86 instruction mnemonics present in the file. Functional dependencies are the generator scripts named in the header and the `insn-x86.c` test harness that consumes their output.

The file also depends on assembler support for newly added mnemonics. If the build toolchain is older than the instruction set samples, generation can fail before perf's decoder is tested.

## Integration Points

The primary integration point is the generated include data consumed by `insn-x86.c`. This file indirectly feeds both the generic x86 instruction decoder check and the Intel PT instruction classifier check because the generated records carry byte sequences, expected lengths, operation classes, branch types, relative targets, and assembly text.

The `Expecting:` comments integrate source-level intent with generated numeric metadata. They are especially important for MPX `bnd` control transfers, `notrack` indirect calls/jumps, `erets`/`eretu`, and mode-specific relative branch offsets.

## Risks

The biggest risk is changing a marker or expectation format: the awk script is comment-sensitive, so a harmless-looking wording or spacing change can break generation or silently drop metadata. The corpus is also toolchain-sensitive because assembler support and disassembly formatting must stay aligned with the expected generated files.

Mode split mistakes are another risk. Some instructions intentionally appear in both 64-bit and 32-bit forms with different registers, encodings, or relative offsets. Moving code across the `__x86_64__` boundary can produce incorrect generated data for one mode.

## Test/Build Signals

Useful signals are successful regeneration of the generated `insn-x86-dat-32.c` and `insn-x86-dat-64.c` files, successful perf test build, and a passing `test__insn_x86` run. Failures can show up as assembler errors for unsupported mnemonics, generated-data diffs, instruction length mismatches, branch metadata mismatches, or exact disassembly string mismatches in verbose test output.
