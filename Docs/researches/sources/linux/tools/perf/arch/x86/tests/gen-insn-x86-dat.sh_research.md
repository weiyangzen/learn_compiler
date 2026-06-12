# Research: sources/linux/tools/perf/arch/x86/tests/gen-insn-x86-dat.sh

## Purpose
- Regenerates 32-bit and 64-bit x86 instruction decoder data tables from source by compiling and disassembling test instructions.

## Important APIs/Data Structures
- The script is an executable shell workflow rather than a C API.
- It invokes `gcc`, `objdump -dSw`, and `awk -f gen-insn-x86-dat.awk`.
- Outputs are `insn-x86-dat-64.c` and `insn-x86-dat-32.c` in the same directory.

## Control Flow
- The script exits unless `uname -m` reports `x86_64`.
- It compiles `insn-x86-dat-src.c` once normally and once with `-m32`, pipes each objdump through the awk converter, deletes the temporary object, and reports completion.
- A trap warns about binutils age if the script exits before clearing the trap.

## Dependencies
- Depends on x86_64 host execution, gcc with 32-bit support, objdump, awk, and the local instruction data source file.
- Uses `set -e`, so any failed command aborts regeneration.

## Integration Points
- Maintenance helper for the optional x86 instruction decoder perf tests.
- Generated files are compiled by the test suite rather than this script at runtime.

## Risks
- Missing multilib support makes the `-m32` compilation fail.
- Different binutils versions can change disassembly text and generated data.

## Test/Build Signals
- Successful run prints both compile steps and `Done (use git diff to see the changes)`.
- Build signal is regenerated data compiling with the instruction decoder tests.
