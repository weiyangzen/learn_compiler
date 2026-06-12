# Research: sources/linux/arch/x86/boot/cpuflags.c

## Purpose
Collects the low-level CPU identification data used by setup-time validation. It probes FPU presence, EFLAGS mutability, CPUID leaves, vendor ID, family, model, and feature words into a compact `cpu_features` structure.

## Important APIs/Data Structures
- Globals `cpu` and `cpu_vendor` are the shared results consumed by CPU validation code.
- `has_fpu` temporarily adjusts CR0 and uses `fninit`/`fnst*` to confirm an x87 is usable.
- `has_eflag` checks whether specific EFLAGS bits can be toggled on 32-bit setup builds.
- `cpuid_count` is the raw CPUID helper used across setup code.
- `get_cpuflags` fills the feature words once and caches the result through `loaded_flags`.

## Control Flow
On first call, `get_cpuflags` probes for an FPU, tests whether CPUID is available, reads the vendor leaf, then loads standard, structured, and extended feature words if their corresponding CPUID leaves exist. It also derives `cpu.level`, `cpu.family`, and `cpu.model` from the returned `tfms` value. Later calls are cheap because `loaded_flags` suppresses repeated probing.

## Dependencies
Depends on boot-local bitops, CPUID/MSR constants, and CR0/EFLAGS manipulation. Higher-level policy sits in `cpucheck.c`.

## Integration Points
Provides the raw capability state that `cpucheck.c`, `main.c`, and TDX detection rely on. `cpuid_count` is also reused by other early boot code that needs CPUID without pulling in a full CPU abstraction layer.

## Risks
This code runs before many normal kernel protections and assumes direct register access is safe. A bad CPUID interpretation or stale cached `loaded_flags` state would poison all later CPU decisions.

## Test/Build Signals
Build signal is successful setup-object compilation on both 32-bit and 64-bit x86. Runtime signal is sensible detected family/model/feature state and correct branching in later CPU gating.
