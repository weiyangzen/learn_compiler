# Research: sources/gcc/libphobos/libdruntime/config/arm/switchcontext.S

## Purpose
This file provides ARM EABI fiber context switching, including optional VFP register preservation and special handling so initial fiber unwinding stops at the stack base.

## Important APIs/data structures
- Exported symbol: `fiber_switchContext`.
- Inputs follow the ABI contract: `r0` points to old stack storage, `r1` is the new stack pointer.
- Saved state includes `r4-r11`, `lr`, padding for alignment, and optionally `d8-d15`.

## Control flow
- Saves callee-saved GPRs, stores the old stack pointer before hiding GC-sensitive values, then pushes `lr` and optional floating-point registers.
- Computes the resumed `sp` from the saved stack format, restores registers from the new stack, zeroes `lr`, and jumps by writing the restored return address into `pc`.
- The `lr = 0` rule is only for the first jump into `fiber_entryPoint`, preventing ARM unwinding from walking past the intended fiber base.

## Dependencies
- Includes `../common/threadasm.S`.
- Compiles only under `__ARM_EABI__`, with optional branches for `__ARM_PCS_VFP`, `__ARM_PCS`, and `__SOFTFP__`.

## Integration points
- Selected by `DRUNTIME_CPU_ARM`.
- Works with druntime fiber creation code that preconstructs the target stack layout expected here.

## Risks
- Soft-float compilation on hardware with FPU can miss needed `d8-d15` preservation, which the file documents as a real ABI edge case.
- Interworking assumptions exclude ARMv4T-style mode switches.
- Stack offset math is architecture- and ABI-sensitive; any mismatch breaks resume semantics immediately.

## Test/build signals
- Uses `.fnstart`, `.cfi_sections .debug_frame`, and `.cfi_*`, indicating unwind/debugger support matters for this path.
- Gated to ARM EABI, so non-EABI ARM targets fall back to other fiber mechanisms or unsupported paths.
