# Research: sources/linux/virt/Makefile

## Purpose
Top-level kbuild entry for virtualization support objects.

## Important APIs/data structures
Adds the KVM subdirectory when KVM configuration selects it.

Observed top-level signals: no additional top-level symbols beyond the file role.

## Control flow
Kbuild descends into virtualization subdirectories according to enabled config symbols.

## Dependencies
Depends on kernel kbuild and virtualization Kconfig selections.

## Integration points
Connects common virtualization code to the wider kernel build.

## Risks
Minimal file; correctness depends on subdirectory Makefiles and config symbols.

## Test/build signals
Kernel build with KVM enabled should descend into `virt/kvm`.
