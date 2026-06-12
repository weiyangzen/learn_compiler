# Research: sources/linux/arch/riscv/tools/relocs_check.sh

## Purpose
This shell wrapper filters the generic relocation checker’s output for RISC-V and warns only about relocations that are suspicious for a final `vmlinux`.

## Important APIs/Data Structures
There are no data structures beyond shell variables. The key variables are `bad_relocs` and `num_bad`. The script delegates to `${srctree}/scripts/relocs_check.sh`.

## Control Flow
The script first enforces that `objdump`, `nm`, and `vmlinux` paths were supplied. It runs the generic relocation checker, filters out `R_RISCV_RELATIVE` and `R_RISCV_NONE` as acceptable cases, and if any entries remain it prints a warning and the offending relocation list.

## Dependencies
It depends on the generic `scripts/relocs_check.sh`, the shell environment, and the caller supplying the right tool paths and target binary.

## Integration Points
This is part of the architecture-specific validation layer around RISC-V kernel linking and relocation hygiene.

## Risks
Because it is only a filter around the generic script, its correctness depends on the allowlist being complete. If RISC-V gains more benign relocation types, this script would start producing noisy warnings until updated.

## Test/Build Signals
A clean run exits with status 0 and no output. Warnings about “bad relocations” are the main build-time signal.
