# Research: sources/linux/arch/arm64/net/Makefile

## Purpose
This makefile fragment declares the ARM64 networking objects built when the BPF JIT is enabled. It is the build-system entry point for ARM64-specific BPF JIT support under `arch/arm64/net`.

## Important APIs/Data Structures
- `obj-$(CONFIG_BPF_JIT) += bpf_jit_comp.o bpf_timed_may_goto.o` is the entire substantive rule.
- The file itself contains no runtime data structures; it encodes Kbuild object selection.

## Control Flow
- During Kbuild evaluation, if `CONFIG_BPF_JIT=y` or `m`, the listed objects are added to the ARM64 networking build.
- If the option is disabled, this directory contributes no compiled objects from this file.

## Dependencies
- Kbuild variable expansion and the `CONFIG_BPF_JIT` configuration symbol.
- Source files `bpf_jit_comp.c` and `bpf_timed_may_goto.c`, though they are outside this work item.

## Integration Points
- This file is the build-time glue between the kernel configuration system and the ARM64 BPF JIT implementation.
- It implicitly makes `bpf_jit.h` relevant only when the JIT object set is selected.

## Risks
- Build coverage is configuration-dependent; JIT-related regressions can be hidden when `CONFIG_BPF_JIT` is off.
- Because this file is minimal, mistakes usually appear as missing-object link failures or unexpectedly absent ARM64 JIT support.

## Test/Build Signals
- The `obj-$(CONFIG_BPF_JIT)` assignment is the primary build signal.
- Successful compilation of the listed objects under a BPF-JIT-enabled ARM64 configuration is the direct validation path.
