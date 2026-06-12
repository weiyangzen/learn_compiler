# Research: sources/linux/arch/mips/kernel/elf.c

## Purpose
Implements MIPS ELF loader policy around floating-point ABI compatibility, NaN encoding personality, and `READ_IMPLIES_EXEC` behavior.

## Important APIs/Data Structures
Important functions are `arch_elf_pt_proc`, `arch_check_elf`, `mips_set_personality_fp`, `mips_set_personality_nan`, and `mips_elf_read_implies_exec`; key data structures are the internal `mode_req` table and `struct arch_elf_state` fields it fills.

## Control Flow
During ELF load, `arch_elf_pt_proc` scans `PT_MIPS_ABIFLAGS` and records FP ABI requirements for the program and interpreter. `arch_check_elf` then checks NaN policy, validates interpreter compatibility, chooses a viable overall FP mode, and rejects impossible mixes. Later personality setters update thread flags and FPU control state before execution begins.

## Dependencies
Depends on binfmt/ELF loader infrastructure, CPU feature and FPU state helpers, and thread flag/FCSR management in the MIPS process model.

## Integration Points
This file sits directly on the `execve` path for MIPS ELF binaries, mediating between userspace ABI metadata and the kernel's per-thread FPU/NaN execution mode.

## Risks
Loader policy bugs here do not necessarily crash immediately; they can permit binaries to run with the wrong FP register mode or NaN semantics, leading to subtle data corruption or interpreter mismatches.

## Test/Build Signals
Build signal is integration with the ELF loader. Runtime evidence comes from successfully executing mixed-ABI MIPS binaries and rejecting invalid program/interpreter combinations with the correct error codes.
