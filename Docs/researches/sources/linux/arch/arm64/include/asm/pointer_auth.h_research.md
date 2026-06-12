# Research: sources/linux/arch/arm64/include/asm/pointer_auth.h

## Purpose
This header defines arm64 pointer-authentication key storage and the inline routines/macros that initialize, install, switch, and enable pointer-auth keys for user and optionally kernel execution contexts.

## Important APIs/data structures
The main types are `struct ptrauth_key`, `struct ptrauth_keys_user`, and conditionally `struct ptrauth_keys_kernel`. Important helpers include `ptrauth_user_pac_mask()`, `ptrauth_kernel_pac_mask()`, `ptrauth_keys_init_user()`, `ptrauth_keys_install_user()`, `ptrauth_keys_init_kernel()`, `ptrauth_keys_switch_kernel()`, `ptrauth_enable()`, and thread lifecycle macros such as `ptrauth_thread_init_user()`, `ptrauth_thread_switch_user(tsk)`, `ptrauth_thread_init_kernel(tsk)`, and `ptrauth_suspend_exit()`. The low-level register writer is the `__ptrauth_key_install_nosync()` macro.

## Control flow
The code is heavily feature-gated. When `CONFIG_ARM64_PTR_AUTH` is disabled, all operations collapse to stubs returning `-EINVAL` or no-ops. When enabled, user-key initialization generates random key material with `get_random_bytes()`, installs supported key classes based on `system_supports_address_auth()` and `system_supports_generic_auth()`, and optionally marks all address-auth keys enabled via prctl state. Kernel-key switching writes APIA registers and executes `isb()` when kernel pointer authentication is enabled. `ptrauth_enable()` sets the SCTLR enable bits only when hardware supports address authentication.

## Dependencies
It depends on CPU feature queries from `asm/cpufeature.h`, system-register accessors and SCTLR bit definitions from `asm/sysreg.h`, address-space constants from `asm/memory.h`, random key generation from `linux/random.h`, and prctl bit definitions from `linux/prctl.h`.

## Integration points
`asm/processor.h` embeds the key structs in `thread_struct` and exposes prctl macros that resolve to the extern functions declared here. `asm/stackprotector.h` invokes kernel-key initialization during early boot. Context switch, exec, fork, resume, and prctl handling in core arm64 kernel code all depend on these definitions.

## Risks
Misprogramming keys or enable bits can cause hard-to-debug control-flow failures. The distinction between address-auth and generic-auth support matters because only certain key registers are valid on a given CPU. This header also assumes key install order and barriers are sufficient before the authenticated code paths execute. Stub behavior under disabled configs must remain ABI-compatible with generic prctl callers.

## Test/build signals
Build coverage depends on `CONFIG_ARM64_PTR_AUTH` and `CONFIG_ARM64_PTR_AUTH_KERNEL`. Runtime signals come from prctl key reset/enable paths, context-switch stability, suspend/resume, and early boot when stack protector code enables kernel pointer auth. Bugs generally surface as authentication faults or broken prctl behavior, not as isolated test failures in this header.
