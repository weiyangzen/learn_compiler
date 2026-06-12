# Research: sources/linux/arch/riscv/Kbuild

## Purpose
This top-level Kbuild fragment declares which RISC-V architecture subdirectories participate in the kernel build and which of them are conditional.

## Important APIs/data structures
The file sets `obj-y += kernel/ mm/ net/`, adds `crypto/` when `CONFIG_CRYPTO` is enabled, always includes `errata/`, conditionally includes `kvm/` and `purgatory/`, and marks `boot` as a cleanable subdirectory via `subdir- += boot`.

## Control flow
The control flow is build-time only: Kbuild evaluates the `obj-*` selectors against Kconfig symbols and recursively descends into matching directories.

## Dependencies
It depends on standard kernel Kbuild semantics and on configuration symbols such as `CONFIG_CRYPTO`, `CONFIG_KVM`, and `CONFIG_ARCH_SUPPORTS_KEXEC_PURGATORY`.

## Integration points
This file is the bridge between RISC-V Kconfig choices and the actual build graph. The listed directories contain most of the architecture code that later contributes to `vmlinux`.

## Risks
An omitted directory silently drops code from the architecture build, while an unconditional include can force unsupported code paths into minimal configurations. Because `errata/` is unconditional here, subdirectory Makefiles must internally gate their own objects correctly.

## Test/build signals
Signals are mostly build-oriented: expected objects appear in `vmlinux`, disabled subsystems stay absent, and `make clean` also sweeps the `boot` subtree.
