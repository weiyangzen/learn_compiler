# Research: sources/linux/arch/arm64/include/asm/stackprotector.h

## Purpose
This header initializes the arm64 stack canary during boot and folds pointer-auth initialization into that same early setup path.

## Important APIs/data structures
The key export is `boot_init_stack_canary()`, along with the extern `__stack_chk_guard`. The helper uses `get_random_canary()`, updates `current->stack_canary`, optionally stores the global canary when per-task stack protector is disabled, and then runs kernel pointer-auth setup through `ptrauth_thread_init_kernel()`, `ptrauth_thread_switch_kernel()`, and `ptrauth_enable()`.

## Control flow
Inside `boot_init_stack_canary()`, stack-protector initialization is conditional on `CONFIG_STACKPROTECTOR`. Pointer-auth initialization happens unconditionally afterward so the early boot task gets PAC keys and enablement whenever that feature is configured. The comments stress that the function must only be called from a non-returning path and must always inline.

## Dependencies
It depends on `asm/pointer_auth.h` and on the generic current-task / random-canary infrastructure.

## Integration points
Early boot/setup code calls this when establishing the first task state. It bridges stack-protector and PAC initialization, which makes it a critical early security setup point.

## Risks
Because this runs extremely early, failures can be catastrophic and hard to inspect. The function assumes the current task exists and that pointer-auth register programming is safe at that stage. The historical comment also highlights the difference between global and per-task canary modes.

## Test/build signals
Coverage depends on `CONFIG_STACKPROTECTOR`, `CONFIG_STACKPROTECTOR_PER_TASK`, and kernel PAC configuration. Validation comes from stable boot, correct canary checks later in execution, and correct PAC behavior in kernel code paths.
