# Research: sources/linux/arch/x86/kernel/fpu/bugs.c

## Purpose
This file performs boot-time FPU bug detection, specifically the historical Pentium FDIV bug check, and marks the boot CPU accordingly.

## Important APIs/data structures
- `fpu__init_check_bugs()`: exported boot-time check routine.
- Static operands `x` and `y`: known values used for the FDIV test sequence.

## Control flow
- The routine exits immediately if the boot CPU lacks an FPU, because `kernel_fpu_begin/end()` rely on patched alternatives.
- It enters kernel FPU mode, executes a known x87 arithmetic sequence that exposes the FDIV flaw, stores the integerized difference, and exits kernel FPU mode.
- A non-zero result sets `X86_BUG_FDIV` on `boot_cpu_data` and logs a warning.

## Dependencies
- FPU kernel-mode API from `asm/fpu/api.h`.
- CPU feature and bug bookkeeping from `asm/cpufeature.h`.

## Integration points
- Runs during x86 FPU initialization and feeds the global CPU bug table used by later mitigation/reporting logic.

## Risks
- This is specialized historical logic but still executes real FPU instructions during early boot, so it depends on the basic FPU init path being correct first.
- Relevance on modern hardware is near zero, which makes regressions likely to go unnoticed without dedicated tests.

## Test/build signals
- Runtime signal is the `Hmm, FPU with FDIV bug` warning on affected hardware.
- Meaningful testing requires emulation or antique processors that reproduce the defect.
