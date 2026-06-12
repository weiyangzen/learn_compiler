# Research: sources/linux/arch/arm64/kernel/efi-rt-wrapper.S

## Purpose
This file provides the assembly wrapper around EFI runtime service calls. It switches to a dedicated EFI runtime stack, preserves required register state, detects firmware corruption of `x18`, and provides an exception recovery landing pad.

## Important APIs and Data Structures
- `__efi_rt_asm_wrapper`: main assembly entry used to invoke a runtime service function pointer with arguments reordered into the AArch64 calling convention.
- `__efi_rt_asm_recover`: recovery entry that restores preserved state after `efi_runtime_fixup_exception()` redirects execution here.
- `efi_rt_stack_top`: exported by `efi.c` and used as the top of the dedicated runtime stack plus a storage slot for the interrupted task SP and shadow-call-stack metadata.
- `efi_handle_corrupted_x18()`: tail-called when firmware returns with a clobbered platform register.

## Control Flow
`__efi_rt_asm_wrapper` saves frame state and callee-saved registers on the current kernel stack, then switches `sp` to the EFI runtime stack. It records `x18` and the task stack pointer at the base of that stack so the exception fixup path can recover. It then loads the target function pointer from `x0`, shifts up to five EFI arguments from `x2`-`x6` into `x0`-`x4`, and invokes the firmware with `blr`.

On normal return, the wrapper restores the original stack, clears the recorded task-SP slot on the EFI stack, checks whether firmware preserved `x18`, and returns if so. If `x18` changed, it optionally restores the shadow call stack pointer from the EFI stack and tail-calls `efi_handle_corrupted_x18()` to log the firmware bug and return the status code.

`__efi_rt_asm_recover` is not entered directly by normal callers. `efi.c` rewrites exception state to jump here after a synchronous exception in firmware. The routine resets the recorded task-SP slot and restores the saved callee-saved/frame state so execution can unwind back to the C caller.

## Dependencies
- Depends on `efi.c` for `efi_rt_stack_top`, exception redirection, and the corruption handler.
- Uses generic assembler helpers from `asm/assembler.h`.
- Behavior changes under `CONFIG_SHADOW_CALL_STACK`.

## Integration Points
- Called from arm64 EFI runtime call infrastructure after `arch_efi_call_virt_setup()` has installed the right MM and register context.
- Exception recovery path is completed by `efi_runtime_fixup_exception()` in `efi.c`.
- Preserves ABI assumptions around `x18` as the platform register, which matters for both firmware correctness and kernel shadow call stack support.

## Risks
- Stack switching is manually encoded; any offset mismatch corrupts either the kernel task stack or the EFI runtime stack.
- The wrapper assumes no EFI runtime service takes more than five arguments. That matches current services but is a baked-in ABI assumption.
- Recovery depends on the EFI stack slots remaining intact through the fault path.
- `x18` corruption handling is defensive, but if firmware trashes more state than checked here the call may still return with latent corruption.

## Test/Build Signals
- Pure assembly with no initcalls; exercised indirectly by EFI runtime service use after boot.
- `CONFIG_SHADOW_CALL_STACK` adds a restoration path for `x18`.
- Runtime signals include `FW_BUG` logging from `efi_handle_corrupted_x18()` and successful recovery from synchronous EFI exceptions via the recovery trampoline.
