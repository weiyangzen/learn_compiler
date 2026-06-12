# Research: sources/linux/arch/x86/Kconfig

## Purpose
This is the top-level x86 architecture Kconfig file. It defines the main 32-bit versus 64-bit split, establishes the umbrella `X86` architecture symbol, and exposes most architecture-facing feature toggles for CPU topology, virtualization, memory layout, mitigations, EFI, KASLR, power management, PCI/ISA, and compatibility modes.

## Important APIs/Data Structures
- Kconfig symbols are the file’s primary interface. The foundational ones are `64BIT`, `X86_32`, `X86_64`, and `X86`.
- The `X86` symbol carries a very large `select` set that advertises x86 capabilities to generic kernel code, such as MM, IRQ, tracing, security, and tooling support.
- Menu roots such as `Processor type and features`, `Power management and ACPI options`, `Bus options (PCI etc.)`, and `Binary Emulations` organize most downstream x86 behavior.
- `source "arch/x86/Kconfig.cpu"`, `source "arch/x86/Kconfig.cpufeatures"`, and `source "arch/x86/Kconfig.assembler"` delegate specialized symbol groups to sibling files.

## Control Flow
- The file begins by deciding whether the kernel build is 32-bit or 64-bit.
- It then defines the `X86` architecture capability surface through `select` relationships that pull in generic subsystems and helper infrastructure.
- After the global architecture traits, it enters the main processor/features menu and layers options for SMP/APIC, NUMA, MCE, legacy x86 facilities, microcode, memory model, PAT/CET/PKU/SGX, EFI, crash dumping, relocatable kernels, KASLR, mitigations, and command-line policy.
- Late sections open architecture-specific power-management, bus, and ABI-emulation menus before sourcing the cpufeature and assembler capability fragments at the end.

## Dependencies
- Many symbols are guarded by `X86_32`, `X86_64`, `MMU`, `ACPI`, `EFI`, `SMP`, `PARAVIRT`, or mitigation-related symbols.
- This file depends on other Kconfig trees via `source`, including xen, perf/events, KVM, generic kernel HZ/livepatch, ACPI, cpufreq/cpuidle, and cpufeature/assembler fragments.
- Several symbols are pure capability selectors rather than user choices; they exist to drive other build files and generic code paths.

## Integration Points
- `arch/x86/Makefile` and sub-Makefiles consume many of these symbols to choose flags, objects, and generated headers.
- Boot and compressed-boot sources in this work item are gated by symbols here, especially `EFI`, `RANDOMIZE_BASE`, `EARLY_PRINTK`, `AMD_MEM_ENCRYPT`, `INTEL_TDX_GUEST`, `UNACCEPTED_MEMORY`, and `X86_APM_BOOT`.
- `Kconfig.cpufeatures` and the generated cpufeature mask header are anchored from this file’s symbol space.

## Risks
- The file has a very high fan-out: small changes to `select` or `depends on` clauses can silently affect large parts of the architecture build.
- 32-bit and 64-bit behavior are interleaved, so incorrect gating can create invalid combinations that only fail on less common configs.
- Security mitigations are expressed as interdependent symbols; changing defaults can alter both generated code and runtime feature masking.

## Test/Build Signals
- Successful `oldconfig`/`menuconfig` traversal is the first signal that dependency graphs remain coherent.
- Architecture build outcomes such as `bzImage`, EFI stub inclusion, relocation support, and mitigation-related compiler flags all depend on symbols defined here.
- The presence of build-time self-test options like `X86_DECODER_SELFTEST` also shows that this file controls some x86-specific validation hooks.
