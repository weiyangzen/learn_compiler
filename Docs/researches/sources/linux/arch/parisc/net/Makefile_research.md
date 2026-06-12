# Research: sources/linux/arch/parisc/net/Makefile

## Purpose
Selects the PARISC BPF JIT implementation objects to build, choosing the 32-bit or 64-bit compiler backend based on the target kernel configuration.

## Important APIs/Data Structures
Always-conditional object: `obj-$(CONFIG_BPF_JIT) += bpf_jit_core.o`.
Architecture-width selection: `bpf_jit_comp64.o` when `CONFIG_64BIT=y`, otherwise `bpf_jit_comp32.o`.

## Control Flow
Kbuild evaluates `CONFIG_BPF_JIT` and `CONFIG_64BIT` at build time. If the JIT is enabled, it always links the shared core and then adds exactly one width-specific compiler backend.

## Dependencies
Depends on Kbuild semantics and the configuration symbols `CONFIG_BPF_JIT` and `CONFIG_64BIT`.

## Integration Points
This Makefile controls which PARISC networking-side JIT backend is present for eBPF execution. It is the narrow build-time switch between common JIT infrastructure and word-size-specific code generation.

## Risks
A bad condition or object name would either disable the JIT unexpectedly or select the wrong backend for the target ABI, leading to build failures or broken runtime code generation.

## Test/Build Signals
Build signal: with `CONFIG_BPF_JIT=y`, the expected core plus one backend object appear in the PARISC net build.
Behavioral signals: successful BPF JIT selftests on both 32-bit and 64-bit PARISC configurations.
