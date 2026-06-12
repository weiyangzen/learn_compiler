# Research: sources/linux/arch/s390/net/Makefile

## Purpose
Build manifest for s390 architecture-specific networking support objects.

## Important APIs/Data Structures
- `obj-$(CONFIG_BPF_JIT) += bpf_jit_comp.o bpf_timed_may_goto.o`
- `obj-$(CONFIG_HAVE_PNETID) += pnet.o`

## Control Flow
Kbuild evaluates the relevant configuration symbols and conditionally includes the BPF JIT compiler plus timed-may-goto assembly shim, and the physical-network-ID helper module.

## Dependencies
- Kbuild infrastructure.
- Config symbols `CONFIG_BPF_JIT` and `CONFIG_HAVE_PNETID`.

## Integration Points
- Connects the s390 network architecture code into the kernel build.
- Couples the C JIT backend with its assembly helper so they are built together.

## Risks
- Misconfigured object lists would silently drop required architecture support from the build.
- The BPF JIT object pairing is important; omitting the assembly helper would break timed-may-goto support even if the main compiler built.

## Test/Build Signals
- The file itself is purely a build signal: presence or absence of the resulting objects is configuration-driven.
- A successful `CONFIG_BPF_JIT` build implicitly validates that both the large C backend and the assembly helper assemble/link on s390.
