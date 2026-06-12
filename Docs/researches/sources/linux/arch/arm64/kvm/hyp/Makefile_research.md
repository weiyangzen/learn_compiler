# Research: sources/linux/arch/arm64/kvm/hyp/Makefile

## Purpose
This makefile is the top-level build entry for the ARM64 KVM hypervisor-side code. It wires include paths for hyp sources and selects the VHE, nVHE, and generic pgtable subcomponents when `CONFIG_KVM` is enabled.

## Important APIs/Data Structures
- Build variables are the only real interface here: `incdir`, `subdir-asflags-y`, `subdir-ccflags-y`, and `obj-$(CONFIG_KVM)`.

## Control Flow
- The file sets the local include directory to `hyp/include`.
- It injects that directory into both assembler and C compiler flags for all files under this subtree.
- It then declares the build products `vhe/`, `nvhe/`, and `pgtable.o` as the hypervisor-side objects linked for ARM64 KVM.

## Dependencies
- Depends on kbuild conventions and on subdirectory makefiles in `hyp/vhe` and `hyp/nvhe`.
- The include-path setup is required by almost every file in this subset because they include `hyp/...` or `nvhe/...` headers.

## Integration Points
- This file is the bridge between the generic ARM64 KVM build and the deeper hypervisor implementation trees.
- The nVHE sub-build described in `hyp/nvhe/Makefile` hangs from this file.

## Risks
- Any include-path drift here breaks a large fraction of hyp sources at compile time.
- Removing or renaming a subdirectory object silently drops a whole hypervisor variant from the build.

## Test/Build Signals
- Build signal is direct: successful kbuild recursion into `vhe/`, `nvhe/`, and `pgtable.o`.
- There are no runtime signals; failures surface as compiler or linker errors.
