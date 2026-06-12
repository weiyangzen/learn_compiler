# Research: sources/linux/arch/powerpc/net/Makefile

## Purpose
- Declares the PowerPC-specific BPF JIT build composition for the networking/ebpf architecture code.
- Ties the shared JIT logic to a width-specific backend by selecting `bpf_jit_comp.o` plus either the 32-bit or 64-bit companion object.

## Important APIs/Data Structures
- The only rule is `obj-$(CONFIG_BPF_JIT) += bpf_jit_comp.o bpf_jit_comp$(BITS).o`, which expands to `bpf_jit_comp32.o` or the 64-bit backend depending on `BITS`.

## Control Flow
- When `CONFIG_BPF_JIT` is enabled, Kbuild always compiles the shared front-end and one width-specific code generator.
- When `CONFIG_BPF_JIT` is disabled, none of these objects participate in the build.

## Dependencies
- Depends on the Kbuild `BITS` variable and on both JIT source files sharing the declarations in `bpf_jit.h`.

## Integration Points
- This manifest is the build-time glue between generic eBPF JIT plumbing and the PowerPC backend implementation.

## Risks
- If `BITS` does not match the configured architecture width or a backend file drifts out of sync with the shared front-end, the breakage will surface at compile or link time.

## Test/Build Signals
- The `obj-$(CONFIG_BPF_JIT)` line is the primary build signal; there are no runtime signals in the Makefile itself.
