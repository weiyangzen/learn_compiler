# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_ld_ind.c

## Purpose
This file tests legacy `LD_ABS` and `LD_IND` packet load instructions. It checks calling convention clobbering/readability, hidden early exits in subprograms, safe subprogram paths, and rejection for void-return subprograms.

## Important APIs/Data Structures
The source uses raw `BPF_LD_IND` and `BPF_LD_ABS` instruction macros from `filter.h`. It defines int-return and void-return naked subprograms containing these load instructions.

## Control Flow
Initial tests execute `LD_IND` using different registers and validate which registers are considered readable after the special load sequence. Subprogram tests check that hidden failure exits from generated load helpers do not leave unsafe caller state unless both paths are proven safe. Final tests place legacy loads in void-return subprograms and expect rejection.

## Dependencies
It depends on classic packet load lowering, BPF calling convention rules, verifier subprogram return-type checks, and `bpf_misc.h` annotations. Socket program type is required for legacy packet load behavior.

## Integration Points
The harness matches success/failure annotations and messages like `R1 !read_ok` or "LD_ABS is only allowed in functions that return 'int'". This file integrates verifier instruction semantics with subprogram analysis.

## Risks
Legacy packet loads have special hidden control flow, making them fragile around subprogram verification and register liveness. Diagnostic wording and compiler handling of naked subprograms are also sensitive.

## Test/Build Signals
Expected signals include failures for unreadable argument registers, success for safe register/subprogram paths, and rejection of void-return subprograms containing `LD_ABS` or `LD_IND`.
