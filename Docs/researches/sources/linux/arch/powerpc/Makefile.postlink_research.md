# Research: sources/linux/arch/powerpc/Makefile.postlink

## Purpose
This Makefile fragment runs PowerPC-specific validation after `vmlinux` has been linked. It checks head placement, relocation sanity, unresolved-branch conditions, and ftrace correctness.

## Important APIs / Data Structures
The important interfaces are the custom commands `cmd_head_check`, `cmd_relocs_check`, and `cmd_ftrace_check`, which invoke shell scripts under `arch/powerpc/tools/`. The `vmlinux: FORCE` rule is the trigger point for these validations.

## Control Flow
After linking, Kbuild re-enters this file. On PPC64 it runs `head_check`. On relocatable kernels it runs relocation checks, adding `unrel_branch_check.sh` for Book3S 64 builds. If function tracing is enabled and ABI v1 is not used, it also runs `ftrace_check`.

## Dependencies
It depends on `include/config/auto.conf`, `scripts/Kbuild.include`, architecture tool scripts, and tool variables like `NM`, `OBJDUMP`, and `BASH`.

## Integration Points
The file enforces architectural invariants that the earlier build stages cannot express directly. It complements `arch/powerpc/Makefile` by validating the final linked image rather than only controlling compiler flags.

## Risks
If the postlink checks are stale relative to linker output or new relocation forms, valid kernels may fail the build. Conversely, disabling or bypassing these checks can allow subtle boot-time or tracing failures into produced images.

## Test / Build Signals
The obvious signals are pass/fail status of `CHKHEAD`, `CHKREL`, and `CHKFTRC` during a `vmlinux` build. The existence of `.tmp_symbols.txt` cleanup also signals that this stage runs as intended.
