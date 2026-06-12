# Research: sources/linux/tools/arch/x86/include/asm/msr-index.h

## Purpose
`msr-index.h` is the tools copy of x86 model-specific register numbers and bit definitions. It covers architectural MSRs, vendor MSRs, security mitigation controls, performance counters, virtualization controls, power/thermal registers, and feature-specific bit masks.

## Important APIs/Data Structures
- `MSR_*` macros define register indices for `rdmsr/wrmsr` users.
- Bit macros such as `EFER_*`, `SPEC_CTRL_*`, `ARCH_CAP_*`, and many vendor-specific masks define field layouts.
- Uses `BIT()` and `BIT_ULL()` style helpers from `linux/bits.h` for exact-width masks.
- Includes constants for Intel, AMD, VMWare, performance, MTRR/PAT, SGX, TDX, CET, and mitigation-related state.

## Control Flow
There is no runtime control flow. The header provides compile-time constants used by code that reads, writes, filters, displays, or emulates MSRs.

## Dependencies
- Includes `linux/bits.h`.
- Must track the kernel's authoritative x86 MSR namespace.
- Semantically depends on hardware manuals and virtualization ABI expectations.

## Integration Points
- KVM, perf, cpuid, tracing, and low-level tools can share the same names as kernel code.
- Used with KVM MSR lists and filters, CPU feature enumeration, and mitigation reporting.
- Assembly and C code can use the same register numbers for host and guest state handling.

## Risks
- Incorrect register numbers or bit positions can cause unsafe MSR access or misleading diagnostics.
- Hardware definitions evolve; tool copies can silently become stale.
- Some bits are synthesized or virtualization-facing, so consumers must not assume every constant is directly writable on all CPUs.

## Test/Build Signals
- Build signal is successful inclusion by x86 tools using `MSR_*` and bit masks.
- Functional tests should compare selected constants against known kernel headers or hardware documentation.
- Runtime MSR access tests need privilege and hardware gating to avoid faults.
