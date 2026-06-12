# Research: sources/linux/arch/x86/kernel/cpu/microcode/internal.h

## Purpose
This header defines the internal contract between the generic x86 microcode framework and the Intel/AMD vendor backends. It centralizes shared enums, callback signatures, global state declarations, early CPUID helpers, and configuration-dependent stub declarations.

## Important APIs/Data Structures
- `enum ucode_state`: shared result vocabulary (`UCODE_NEW`, `UCODE_UPDATED`, `UCODE_ERROR`, `UCODE_TIMEOUT`, etc.).
- `struct microcode_ops`: backend vtable with firmware request, apply, staging, collect, finalize, and capability flags (`nmi_safe`, `use_nmi`, `use_staging`).
- `struct early_load_data`: old/new revision pair for BSP early boot.
- `x86_cpuid_vendor()` and `x86_cpuid_family()`: direct CPUID helpers used before `boot_cpu_data` is fully reliable.
- Conditional declarations/stubs for `load_ucode_amd_*`, `load_ucode_intel_*`, `init_*_microcode()`, and teardown helpers.

## Control Flow
The header itself has no runtime flow, but it defines the call graph shape. `core.c` expects one backend to fill `struct microcode_ops`, then drives that interface consistently for early load, CPU online/offline bookkeeping, and late load. The inline CPUID helpers let those code paths work during very early boot and in AP contexts where higher-level CPU structs may not yet be safe.

## Dependencies
- Includes `linux/earlycpio.h`, `linux/initrd.h`, `asm/cpu.h`, and `asm/microcode.h`.
- Depends on vendor and family constants, `struct ucode_cpu_info`, and `struct cpu_signature` from the wider x86 microcode headers.

## Integration Points
- Included by `amd.c`, `intel.c`, and `core.c`.
- Provides the compile-time feature split between `CONFIG_CPU_SUP_AMD` and `CONFIG_CPU_SUP_INTEL` by turning absent vendors into no-op inline stubs.
- Exposes globals like `early_data`, `ucode_cpu_info`, `microcode_rev[]`, and `hypervisor_present` across the backend/core boundary.

## Risks
- This is the ABI surface for the in-kernel microcode subsystem; changing callback semantics here can break both vendors simultaneously.
- The early CPUID helpers bypass `boot_cpu_data`, so any mistake here corrupts detection very early in boot.
- Flag meanings in `struct microcode_ops` are subtle and directly affect late-load safety behavior in `core.c`.

## Test/Build Signals
- Build signal: missing backend implementations are caught by the required function declarations unless the relevant config option is disabled.
- Configuration signal: stubbed-out inline definitions ensure unsupported vendors compile away cleanly.
- Runtime signal: `ucode_dbg()` is the shared debug-print gate for `CONFIG_MICROCODE_DBG`.
