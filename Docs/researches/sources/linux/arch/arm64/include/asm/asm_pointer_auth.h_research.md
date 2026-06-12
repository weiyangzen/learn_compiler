# Research: sources/linux/arch/arm64/include/asm/asm_pointer_auth.h

## Purpose
This header defines assembly macros for installing and enabling pointer authentication keys on arm64. It covers both kernel and user key installation paths and uses the alternative framework to compile in no-op sequences on systems without address authentication.

## Important APIs/Data Structures
- Kernel key helpers include `__ptrauth_keys_install_kernel_nosync`, `ptrauth_keys_install_kernel_nosync`, and `ptrauth_keys_install_kernel`.
- User and CPU-init helpers include `__ptrauth_keys_install_user`, `__ptrauth_keys_init_cpu`, `ptrauth_keys_init_cpu`, and `ptrauth_keys_install_user`.
- Offsets such as `THREAD_KEYS_KERNEL`, `THREAD_KEYS_USER`, and `PTRAUTH_*` come from generated asm offsets.

## Control Flow
- When kernel pointer authentication is configured, the install macros compute the appropriate task-structure key base, load the key halves, and write them to `APIAKEY` system registers.
- `ptrauth_keys_init_cpu` first probes architectural ID registers for address authentication support, enables the relevant `SCTLR_EL1` bits, installs kernel keys, and performs an `isb`.
- The public macros are wrapped in `alternative_if` or `alternative_if_not` so unsupported hardware patches to no-ops or bypass branches.
- When the relevant Kconfig options are disabled, the macros collapse to empty definitions.

## Dependencies
- Includes `asm/alternative.h`, `asm/asm-offsets.h`, `asm/cpufeature.h`, and `asm/sysreg.h`.
- Relies on runtime capability patching and generated task-structure offsets.

## Integration Points
- Consumed by low-level context-switch, task-setup, or CPU-bringup assembly code that needs to provision pointer authentication state.
- Bridges per-task key storage in C structures to the hardware key registers.

## Risks
- Pointer authentication is security-sensitive; wrong offsets or missing synchronization would undermine key isolation or enablement.
- The macros touch `SCTLR_EL1` and key registers directly, so they must run in precisely controlled contexts.
- Alternative patching must accurately reflect hardware support or systems may either execute unsupported instructions or skip needed protection.

## Test/Build Signals
- Build-time validation comes from successful expansion in low-level assembly users and availability of generated offsets.
- Runtime validation depends on pointer-auth-enabled boots correctly installing keys and surviving context switches on supported hardware.
