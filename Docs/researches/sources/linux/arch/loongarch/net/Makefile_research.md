# Research: sources/linux/arch/loongarch/net/Makefile

## Purpose
This Makefile declares the LoongArch networking-side architecture object built when the BPF JIT backend is enabled.

## Important APIs/data structures
- `obj-$(CONFIG_BPF_JIT) += bpf_jit.o`: conditional object inclusion rule.

## Control flow
- During Kbuild evaluation, `bpf_jit.o` is compiled and linked into the architecture net subtree only when `CONFIG_BPF_JIT` is set.

## Dependencies
- Linux Kbuild variable expansion.
- The implementation file `bpf_jit.c`.

## Integration points
- Connects the LoongArch BPF JIT backend into the architecture build when requested by kernel configuration.

## Risks
- Minimal file; the main risk is configuration mismatch causing the backend not to be built.

## Test/build signals
- Build signal: `bpf_jit.o` should appear in the architecture net objects when `CONFIG_BPF_JIT=y`.
