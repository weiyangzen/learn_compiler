# Research: sources/linux/arch/x86/net/Makefile

## Purpose
This Makefile selects the x86 BPF JIT implementation objects for the architecture-specific networking subtree.

## Important APIs/data structures
- For 32-bit builds: `obj-$(CONFIG_BPF_JIT) += bpf_jit_comp32.o`
- For non-32-bit builds: `obj-$(CONFIG_BPF_JIT) += bpf_jit_comp.o bpf_timed_may_goto.o`

## Control flow
- Kbuild checks `CONFIG_X86_32`.
- If true, only the 32-bit JIT compiler object is added.
- Otherwise, the 64-bit/default JIT compiler object and the timed-may-goto support object are added when `CONFIG_BPF_JIT` is enabled.

## Dependencies
- Depends on `CONFIG_X86_32` and `CONFIG_BPF_JIT`.
- Assumes the named objects exist elsewhere in the x86 net subtree.

## Integration points
- This file ties the architecture-specific BPF JIT backend into the kernel networking build, but contains no runtime logic itself.

## Risks
- Build selection is tiny but critical: wrong object choice would either break the build or produce the wrong JIT backend for the target ABI.
- The asymmetric addition of `bpf_timed_may_goto.o` on non-32-bit builds reflects a feature split that must stay aligned with the implementation files.

## Test/build signals
- Primary signal is successful Kbuild object selection under 32-bit vs 64-bit configurations.
- No direct tests live in the Makefile.
