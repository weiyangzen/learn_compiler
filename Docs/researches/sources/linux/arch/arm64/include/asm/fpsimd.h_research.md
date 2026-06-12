# Research: sources/linux/arch/arm64/include/asm/fpsimd.h

## Purpose
Defines the arm64 FP/SIMD, SVE, and SME state-management interface: state save/restore entry points, per-CPU tracking, vector-length policy, and helper predicates for thread state.

## Important APIs/Data Structures
- Structs: `task_struct`, `cpu_fp_state`, `user_fpsimd_state`, `arm64_cpu_capabilities`, `vl_info`.
- Enums: `fp_type`, `vec_type`.
- Functions and entry points: `cpacr_save_enable_kernel_sve`, `cpacr_save_enable_kernel_sme`, `cpacr_restore`, `thread_sm_enabled`, `thread_za_enabled`, `sve_ffr_offset`, `__vq_to_bit`, `__bit_to_vq`, ....
- Important macros/constants: `__ASM_FP_H`, `VFP_FPSCR_STAT_MASK`, `VFP_FPSCR_CTRL_MASK`, `VFP_STATE_SIZE`, `ARCH_SVE_VQ_MAX`, `SME_VQ_MAX`, `VL_ARCH_MAX`, `sve_cond_update_zcr_vq`.

## Control Flow
The header captures several state machines. It provides helpers to temporarily enable FP/SVE/SME at EL1, describes per-CPU ownership through `struct cpu_fp_state`, exposes thread-state accessors, and gates many features behind configuration or runtime capability checks.

## Dependencies
- Direct header dependencies: `<asm/errno.h>`, `<asm/percpu.h>`, `<asm/ptrace.h>`, `<asm/processor.h>`, `<asm/sigcontext.h>`, `<asm/sysreg.h>`, `<linux/bitmap.h>`, `<linux/build_bug.h>`, ....
- Configuration gates visible in this file: `CONFIG_ARM64_SME`, `CONFIG_ARM64_SVE`.
- Supports assembly-specific inclusion paths, so callers must include it from the correct language context.

## Integration Points
Touched by context switching, signal frame management, syscall interfaces that set vector length, EFI runtime handling, and cpufeature enable paths for FP/SVE/SME-related features.

## Risks
State-size calculations and ownership tracking are delicate. Errors corrupt userspace vector state or leak one task's FP/SVE/SME registers into another.

## Test/Build Signals
This is a header-only contract, so the main build signal is successful inclusion and use by arm64 translation units rather than a standalone test target. Configuration gating is visible through `CONFIG_ARM64_SME`, `CONFIG_ARM64_SVE`, so meaningful coverage depends on building the relevant arm64 configurations. It has split C/assembly inclusion paths, so one common failure mode is using it from the wrong compilation context.
