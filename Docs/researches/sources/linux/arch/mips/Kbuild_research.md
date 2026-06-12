# Research: sources/linux/arch/mips/Kbuild

## Purpose
This file is the root `arch/mips` Kbuild entry. Its job is to pull in platform-specific object directories, add the always-built architecture subtrees, and make `make clean` traverse the same platform directories even before `.config` has been included.

## Important APIs/Data Structures
`platform-y` is imported from `arch/mips/Kbuild.platforms` and becomes the main build selector.
`obj-y` collects enabled platform directories plus the common MIPS subtrees: `generic/`, `kernel/`, `mm/`, `net/`, and `vdso/`.
`obj-` mirrors `platform-y` specifically so clean traversals still see platform directories.
`subdir- += boot` ensures the boot subtree is included for cleanup.

## Control Flow
The file first includes `Kbuild.platforms`, then assigns `obj-y := $(platform-y)` so the selected machine directories participate in the architecture build. It appends the common subdirectories unconditionally and adds `kvm/` only when `CONFIG_KVM` is enabled. There is no logic beyond build graph construction.

## Dependencies
It depends directly on `arch/mips/Kbuild.platforms` and indirectly on the Kconfig symbols that populate `platform-y`.

## Integration Points
This file is consumed by the top-level kernel build when descending into `arch/mips`. The selected platform directories later contribute board code, platform `Platform` fragments, and architecture libraries.

## Risks
If `Kbuild.platforms` omits a platform directory or binds a symbol incorrectly, the platform vanishes from the build even if Kconfig allows it. The split between `obj-y` and `obj-` is also easy to break if someone removes the clean-time duplication.

## Test/Build Signals
Successful MIPS builds should show the selected platform directory under `arch/mips/` being descended into. `CONFIG_KVM=y` is the only conditional here that materially changes the subtree list.
