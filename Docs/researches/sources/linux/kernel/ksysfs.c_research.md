# Research: sources/linux/kernel/ksysfs.c

## Purpose
`ksysfs.c` creates the root `/sys/kernel` kobject and core attributes that are not owned by a more specific subsystem. It exposes general kernel state such as uevent sequence number, CPU byte order, address width, file capabilities, profiling, vmcoreinfo, RCU mode toggles, and raw kernel notes.

## Important APIs and Data Structures
- Public global: `struct kobject *kernel_kobj`, exported GPL.
- Init function: `ksysfs_init()`.
- Attribute helpers: `KERNEL_ATTR_RO()` and `KERNEL_ATTR_RW()`.
- Attributes include `uevent_seqnum`, `cpu_byteorder`, `address_bits`, `fscaps`, optional `uevent_helper`, `profiling`, `vmcoreinfo`, `rcu_expedited`, and `rcu_normal`.
- Binary notes attribute exposes the linker note section from `__start_notes` to `__stop_notes`.

## Control Flow
`ksysfs_init()` creates `/sys/kernel`, registers the attribute group, optionally creates the binary `notes` file, and unwinds on failure. Individual show/store callbacks use `sysfs_emit()`, parse input with `kstrtoint()` or subsystem-specific helpers, and update the relevant global state.

## Dependencies
The file depends on sysfs/kobject core, byteorder definitions, uevent state, profiling infrastructure, vmcoreinfo, capability state, RCU globals, and linker-provided notes section symbols.

## Integration Points
- Provides `kernel_kobj`, the anchor used by other files in this work item such as `kheaders.c` and `kexec_core.c`.
- `/sys/kernel/notes` is consumed by tooling that reads ELF note metadata.
- Profiling writes call `profile_setup()`, `profile_init()`, and `create_proc_profile()`.
- RCU attributes modify global expedited/normal RCU behavior when not using tiny RCU.

## Risks
- `kernel_kobj` initialization order matters for subsystems adding files under `/sys/kernel`.
- Store callbacks mutate global kernel behavior and must validate input carefully.
- Profiling setup is one-shot guarded by a static mutex and returns `-EEXIST` once active.

## Test/Build Signals
- Build with optional configs: `CONFIG_UEVENT_HELPER`, `CONFIG_PROFILING`, `CONFIG_VMCORE_INFO`, and non-`CONFIG_TINY_RCU`.
- Runtime signals include `/sys/kernel` creation, expected attributes, readable notes when note size is positive, and correct failure unwinding if sysfs creation fails.
