# Research: sources/linux/arch/powerpc/Kbuild

## Purpose
This file is the top-level Kbuild manifest for `arch/powerpc`. It selects architecture subdirectories, applies warning-policy flags, and marks non-object subdirectories for cleanup.

## Important APIs / Data Structures
The important build declarations are `subdir-ccflags-$(CONFIG_PPC_WERROR)`, `subdir-asflags-$(CONFIG_PPC_WERROR)`, and the `obj-y` / `obj-$(CONFIG_...)` lists for `kernel/`, `mm/`, `lib/`, `platforms/`, `xmon/`, `kvm/`, `perf/`, `kexec/`, and `purgatory/`.

## Control Flow
Kbuild reads this file while descending into the PowerPC architecture tree. Enabled config symbols determine which subdirectories are compiled, while `subdir- += boot tools` makes those trees visible for cleaning even though they are not linked like normal built-in object directories.

## Dependencies
It depends on the PowerPC debug Kconfig symbols, KVM/perf/kexec symbols, and generic Kbuild evaluation rules.

## Integration Points
This file is the handoff from global kernel build logic into PowerPC-specific subtrees. It also links `CONFIG_PPC_WERROR` from `Kconfig.debug` to actual compiler and assembler flags.

## Risks
Incorrect directory gating here can exclude major subsystems from the PowerPC build without changing source code elsewhere. Because it is high in the build tree, a mistake propagates widely.

## Test / Build Signals
Signals include whether the expected subdirectories build under relevant configs and whether warning-as-error behavior is applied under `CONFIG_PPC_WERROR`.
