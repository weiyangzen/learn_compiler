# Research: sources/linux/arch/arm64/Kbuild

## Purpose
This file is the top-level kbuild aggregation point for the arm64 architecture subtree. It decides which major arm64 subdirectories participate in the build and applies one architecture-wide compile flag related to branch profiling safety.

## Important APIs/data structures
- `subdir-ccflags-$(CONFIG_TRACE_BRANCH_PROFILING) += -DDISABLE_BRANCH_PROFILING`
- Object-directory selections:
  - `obj-y += kernel/ mm/ net/`
  - `obj-$(CONFIG_KVM) += kvm/`
  - `obj-$(CONFIG_XEN) += xen/`
  - `obj-$(subst m,y,$(CONFIG_HYPERV)) += hyperv/`
  - `obj-$(CONFIG_CRYPTO) += crypto/`
- `subdir- += boot` for cleaning.

## Control flow
Build-time only. Kbuild always descends into `kernel/`, `mm/`, and `net/`, conditionally into virtualization and crypto directories, and applies `-DDISABLE_BRANCH_PROFILING` when branch profiling is enabled so `noinstr`-sensitive code is not instrumented unsafely.

## Dependencies
- Kbuild and arm64 configuration symbols `CONFIG_TRACE_BRANCH_PROFILING`, `CONFIG_KVM`, `CONFIG_XEN`, `CONFIG_HYPERV`, and `CONFIG_CRYPTO`.

## Integration points
- The root arm64 `Makefile`/top-level kbuild uses this file to assemble the architecture-specific object graph.

## Risks
- The branch-profiling override is subtle but important; removing it could break noinstr-sensitive code generation.
- Directory selection here determines whether major subsystems are visible to the arm64 build at all.

## Test/build signals
- Successful arm64 builds with the expected subtrees included or excluded per config.
- A useful indirect signal is absence of branch-profiling instrumentation regressions in sensitive arm64 code paths.
