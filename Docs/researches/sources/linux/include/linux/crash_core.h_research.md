# Research: sources/linux/include/linux/crash_core.h

## Purpose
This header defines core crash-kexec and vmcoreinfo interfaces used to capture a crash kernel dump after a panic or fatal event.

## Important APIs/data structures
`struct crash_mem` describes an array of physical memory ranges. APIs include `crash_shrink_memory()`, crash resource protection hooks, crash hotplug support, ELF core header preparation, crash memory range exclusion, `crash_kexec()`, `kexec_should_crash()`, `kexec_crash_loaded()`, `crash_save_cpu()`, `kimage_crash_copy_vmcoreinfo()`, and optional dm-crypt key loading.

## Control flow
When kexec crash support is enabled, fatal paths can call `crash_kexec()` to transfer to a preloaded crash kernel and save CPU register state. Memory and CPU hotplug events use defined hotplug action constants to adjust crash metadata. ELF header helpers prepare vmcore metadata from memory ranges.

## Dependencies
It includes crash reservation support and forward-declares `struct kimage`, `struct kexec_segment`, `struct pt_regs`, and `struct task_struct`.

## Integration points
The header integrates kexec, panic/oops paths, CPU register capture, memory hotplug, CPU hotplug, ELF vmcore generation, reserved crash memory protection, and dm-crypt key preservation for crash dumps.

## Risks
Disabled `CONFIG_KEXEC_CORE` builds provide no-op stubs, so crash-dump callers must tolerate unavailable crash execution. Memory range exclusion and ELF header sizing must be exact or vmcore consumers will misread dump memory. Hotplug metadata must stay synchronized with crash kernel reservations.

## Test/build signals
Build coverage should include kexec core, crash hotplug, architecture ELF header support, and dm-crypt crash key options. Runtime signals include successful crash kernel loading, vmcore availability after panic, and correct hotplug updates before crashing.
