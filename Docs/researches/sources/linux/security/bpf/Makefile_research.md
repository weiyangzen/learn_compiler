# Research: sources/linux/security/bpf/Makefile

## Purpose
`security/bpf/Makefile` builds the BPF LSM security module object when BPF LSM support is enabled. It is a minimal Kbuild file that connects the `hooks.c` implementation to `CONFIG_BPF_LSM`.

## Important APIs/Data Structures
- `obj-$(CONFIG_BPF_LSM) := hooks.o` is the only build rule in the file.
- The file participates in the kernel security directory Kbuild graph rather than defining runtime APIs.

## Control Flow
During kernel build, Kbuild evaluates `CONFIG_BPF_LSM`. If enabled, it compiles and links `hooks.o` from `hooks.c` into the security subsystem. If disabled, no object from this directory is built.

## Dependencies
- Kernel Kbuild infrastructure.
- `CONFIG_BPF_LSM` from security/BPF configuration.
- The local `hooks.c` source file.

## Integration Points
- Integrated by the parent security Makefile when descending into the BPF security directory.
- Controls whether the BPF LSM hook registration code is present in the kernel image.

## Risks
- Because the file is intentionally small, the main risk is configuration drift: a renamed object or config symbol would silently exclude BPF LSM hooks.
- Additional objects added later must preserve the conditional build semantics.

## Test/Build Signals
- With `CONFIG_BPF_LSM=y`, build output should include `security/bpf/hooks.o`.
- With `CONFIG_BPF_LSM` unset, this directory should contribute no object.
- Link-time availability of the BPF LSM depends on this rule.
