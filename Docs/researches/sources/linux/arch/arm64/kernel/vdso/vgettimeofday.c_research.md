# Research: sources/linux/arch/arm64/kernel/vdso/vgettimeofday.c

## Purpose
- Exposes the 64-bit arm64 vDSO time-related entry points by forwarding to common vDSO helpers.

## Important APIs/Data Structures
- `__kernel_clock_gettime`, `__kernel_gettimeofday`, and `__kernel_clock_getres` are the exported interfaces.
- Each forwards to `__cvdso_clock_gettime`, `__cvdso_gettimeofday`, or `__cvdso_clock_getres`.

## Control Flow
- Each function is a thin wrapper with no arm64-specific branching beyond symbol naming.

## Dependencies
- Depends on the common vDSO time implementation and the vvar/datapage infrastructure populated by the kernel.

## Integration Points
- Exported by the vDSO linker script as the stable userspace ABI.
- Mapped into every arm64 process through `vdso.c`.

## Risks
- The file itself is simple; the main risk is ABI naming and signature stability.
- Because it is a wrapper layer, failures typically indicate mismatches with the common vDSO headers or linker export list.

## Test/Build Signals
- The simplicity is intentional: most timekeeping logic lives in shared vDSO code, while this file provides arm64 symbol wiring.
