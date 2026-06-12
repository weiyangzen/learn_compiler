# Research: sources/linux/arch/riscv/Makefile.postlink

## Purpose
This post-link Makefile adds a RISC-V-specific validation pass after `vmlinux` is linked, specifically checking relocations for relocatable kernels.

## Important APIs/data structures
The key command is `cmd_relocs_check`, which runs `arch/riscv/tools/relocs_check.sh` with `$(OBJDUMP)`, `$(NM)`, and the target image. The file also defines the synthetic `__archpost` phony target and overrides `vmlinux vmlinux.unstripped: FORCE`.

## Control flow
The rule body does nothing by default (`@true`) and conditionally runs `if_changed,relocs_check` only when `CONFIG_RELOCATABLE` is enabled. `clean` is similarly a no-op.

## Dependencies
It depends on `include/config/auto.conf`, `scripts/Kbuild.include`, the shell, and the RISC-V relocation-check script under `arch/riscv/tools/`.

## Integration points
The top-level kernel build invokes this file during the post-link stage. It serves as a guardrail for the flag and relocation policy established earlier in `arch/riscv/Makefile`.

## Risks
If the check is too strict it can block valid kernels; if too weak it lets broken relocations ship into boot images. Because it only runs for relocatable builds, non-relocatable testing will not exercise this validation path.

## Test/build signals
The relevant signal is whether relocatable `vmlinux` passes `relocs_check.sh`. Failures here are valuable because they catch link-time issues before runtime boot failures.
