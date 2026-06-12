# Research: sources/linux/arch/mips/kernel/fpu-probe.h

## Purpose
This header exposes the FPU probing interface to the rest of MIPS kernel bring-up code and provides no-op stubs when floating-point support is compiled out. It is the boundary that lets generic CPU setup code call FPU detection without scattering `#ifdef CONFIG_MIPS_FP_SUPPORT`.

## Important APIs/Data Structures
- Declares `__cpu_has_fpu()`, `cpu_set_fpu_opts()`, and `cpu_set_nofpu_opts()`.
- Exposes `mips_fpu_disabled` when `CONFIG_MIPS_FP_SUPPORT` is enabled.
- In the disabled-support branch it defines inline fallbacks returning `FPIR_IMP_NONE`, `0`, or no-op behavior.

## Control Flow
- Under `CONFIG_MIPS_FP_SUPPORT`, callers bind to the real implementations in `fpu-probe.c`.
- Without FPU support, the header short-circuits all probing and option setup at compile time by inlining trivial stubs.
- The macro definition `#define mips_fpu_disabled 1` ensures later code can treat no-FPU builds as permanently disabled without extra conditionals.

## Dependencies
- Includes `<asm/cpu.h>` and `<asm/cpu-info.h>` for `struct cpuinfo_mips`.
- Depends on `FPIR_IMP_NONE` and related FP capability constants from the MIPS CPU/FPU headers included transitively.

## Integration Points
- Used by MIPS CPU initialization code that needs to populate `cpuinfo_mips`.
- Couples directly to `fpu-probe.c` for the enabled path and to the wider build system through `CONFIG_MIPS_FP_SUPPORT`.

## Risks
- This file is small but contract-heavy; a mismatched prototype or stub semantic change would break early CPU feature initialization in subtle ways.
- The stub branch intentionally lies in a controlled way about FPU presence; changing that could expose unsupported FP paths at runtime.

## Test/Build Signals
- Primary signal is whether the tree builds cleanly in both `CONFIG_MIPS_FP_SUPPORT=y` and disabled configurations.
- Link success validates that the real declarations match `fpu-probe.c`, while no-FPU builds validate that all callers tolerate the inline stubs.
