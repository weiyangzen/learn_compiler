# Research: sources/linux/include/linux/kexec.h

## Purpose
`kexec.h` defines the core kernel interfaces for loading and executing a replacement kernel, including crash kernels, file-based kexec, purgatory relocation, ELF loading, segment management, and architecture hooks.

## Important APIs and Data Structures
Important constants include indirection entry bits, legal syscall flags, and architecture memory limits. Core structures include `struct kexec_segment`, optional `struct compat_kexec_segment`, `struct purgatory_info`, `struct kexec_file_ops`, `struct kexec_buf`, `struct kexec_elf_info`, and `struct kimage`. APIs include image probing/loading/cleanup, purgatory symbol access and relocation hooks, buffer placement, ELF parsing/loading, `machine_kexec*()`, `kernel_kexec()`, control page allocation, crash helpers, boot-physical conversion helpers, and segment mapping.

## Control Flow
Kexec load paths ingest user or kernel buffers as segments, validate architecture limits, locate memory holes, optionally load and relocate purgatory, and prepare a `kimage`. The execute path calls machine-specific preparation and `machine_kexec()`. Crash kexec uses reserved crash memory and crash-specific limits. Disabled `CONFIG_KEXEC_CORE` builds expose stubs for crash and segment mapping helpers.

## Dependencies
The header depends on vmcore/crash reservation information, architecture IO and kexec definitions, ranges, UAPI kexec flags, verification support, list/compat/ioport/module/highmem/crash-core infrastructure, and optional randomization for crash dumps.

## Integration Points
System calls `kexec_load` and `kexec_file_load`, architecture machine-kexec code, crash dump capture, IMA measurement handoff, signature verification, purgatory code, and boot memory conversion all integrate here.

## Risks
Architecture macros are mandatory and enforced with build errors. Segment structure layout must match UAPI. Memory placement must avoid excluded ranges and respect alignment/limits. Unsupported relocation types return `-ENOEXEC`. Signature enforcement and crash-hotplug updates are security and reliability sensitive.

## Test/Build Signals
Build signals include `CONFIG_KEXEC_CORE`, `CONFIG_KEXEC_FILE`, `CONFIG_KEXEC_ELF`, `CONFIG_KEXEC_SIG`, crash dump/hotplug, compat, and architecture hook coverage. Runtime signals include kexec load/execute, crash kernel boot, purgatory verification, ELF segment loading, signature checks, and crash memory reservation tests.
