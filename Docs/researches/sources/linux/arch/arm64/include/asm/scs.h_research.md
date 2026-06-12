# Research: sources/linux/arch/arm64/include/asm/scs.h

## Purpose
This header defines arm64 shadow call stack support for both assembly and C code, including optional dynamic enablement when unwind metadata can be patched to route PAC state into SCS.

## Important APIs/data structures
On the assembly side it defines macros such as `scs_load_current_base`, `scs_load_current`, and `scs_save`, plus the `x18` alias `scs_sp` under `CONFIG_SHADOW_CALL_STACK`. On the C side it provides `dynamic_scs_init()`, a small error-code enum for patching failures, and the prototype `int __pi_scs_patch(const u8 eh_frame[], int size, bool skip_dry_run);`.

## Control flow
Assembly macros either expand to real loads/stores of `thread_info` SCS pointers or to empty macros if SCS is disabled. In C, `dynamic_scs_init()` checks an external boolean `__pi_dynamic_scs_is_enabled`, logs a message, and enables the `dynamic_scs_enabled` static branch when patching support is active. Without `CONFIG_UNWIND_PATCH_PAC_INTO_SCS`, it becomes an empty inline.

## Dependencies
Assembly-side code depends on `asm/asm-offsets.h` and `asm/sysreg.h`. C-side code uses `linux/scs.h` and `asm/cpufeature.h` for the static-branch integration.

## Integration points
Thread initialization in `asm/thread_info.h`, assembly entry/exit code, unwinder patching logic, and any dynamic PAC-to-SCS conversion paths all depend on this header. The patch error codes are meant for the code that scans `.eh_frame` metadata.

## Risks
The split between assembly and C contracts makes layout drift dangerous. Using `x18` as the shadow call stack pointer must remain coordinated with compiler/runtime conventions. Dynamic patching adds another risk layer: bad unwind metadata or partial enabling could destabilize return-address protection.

## Test/build signals
Build coverage needs `CONFIG_SHADOW_CALL_STACK` and optionally `CONFIG_UNWIND_PATCH_PAC_INTO_SCS`. Runtime signals include correct preservation/restoration of SCS pointers across context switches and successful activation of the dynamic static branch. The explicit error-code enum suggests the patcher has detailed failure reporting elsewhere.
