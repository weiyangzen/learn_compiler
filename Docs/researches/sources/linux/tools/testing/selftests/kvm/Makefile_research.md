# Research: sources/linux/tools/testing/selftests/kvm/Makefile

## Purpose
This top-level KVM selftests Makefile selects whether the KVM selftest suite is buildable for the requested architecture. It normalizes `ARCH=x86_64` to `ARCH=x86` and includes `Makefile.kvm` only for supported architectures.

## Important APIs/data structures
The key variables are `top_srcdir`, `ARCH ?= $(SUBARCH)`, and the supported-architecture filter `arm64 s390 riscv x86 x86_64 loongarch`. The unsupported case defines empty `all` and `clean` targets.

## Control flow
The file includes `scripts/subarch.include`, sets `ARCH`, checks the allowlist, remaps `x86_64` to `x86`, and then includes `Makefile.kvm`. If the architecture is unsupported, it intentionally makes `all` and `clean` no-ops.

## Dependencies
It depends on the kernel tree’s `scripts/subarch.include` and, for supported architectures, the sibling `Makefile.kvm`. It assumes the caller invokes make from `tools/testing/selftests/kvm` or with paths arranged so `top_srcdir = ../../../..` resolves.

## Integration points
This is the entry point used by the broader selftests build to discover KVM targets. The work item’s C files are made visible to the build through `Makefile.kvm`, not directly through this wrapper.

## Risks
Architecture normalization is special-cased for x86 only. Unsupported architectures silently expose empty targets, which is convenient for top-level builds but can hide a misconfigured `ARCH`. Any new architecture must be added here before `Makefile.kvm` can be used.

## Test/build signals
For supported architectures, success is delegated to `Makefile.kvm`. For unsupported architectures, `make all` and `make clean` succeed without producing KVM selftest binaries.
