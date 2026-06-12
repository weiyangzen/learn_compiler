# Research: sources/linux/arch/s390/kernel/head.S

## Purpose
Contains the earliest post-decompression startup code that establishes lowcore task/stack state and transfers control into s390-specific early init and then the generic kernel boot path.

## Important APIs/Data Structures
- `startup_continue`: the sole entry symbol in this file.
- Lowcore slots `__LC_CURRENT` and `__LC_KERNEL_STACK` are initialized to `init_task` and `init_thread_union + STACK_INIT_OFFSET`.
- Calls `sclp_early_adjust_va`, `startup_init`, and `start_kernel`.
- `dw_psw`: a disabled-wait PSW used if control ever returns from `start_kernel`.

## Control Flow
- The code fetches lowcore, records the boot task and kernel stack, adjusts virtual addressing for early SCLP printk, performs s390 early initialization, then calls the generic `start_kernel`.
- If `start_kernel` unexpectedly returns, the code loads `dw_psw` and halts in disabled wait.

## Dependencies
- Depends on lowcore definitions, `asm-offsets`, `thread_info`, `page`, and `ptrace` layout headers.
- Calls into `startup_init` declared in `entry.h` and into generic `start_kernel`.

## Integration Points
- This is the handoff point from architecture bootstrap code into the common Linux initialization sequence.
- Early console output depends on the `sclp_early_adjust_va` call happening before `startup_init`.

## Risks
- The file is tiny but absolute-order sensitive: lowcore and stack setup must happen before any C code executes.
- Any mismatch in the boot stack address or lowcore fields would cause failures very early, often before useful diagnostics exist.

## Test/Build Signals
- Build validation is mostly link/boot validation.
- The practical signal is simple: successful early boot and transition into `start_kernel`.
- A regression here is typically a hard early boot hang or panic before standard subsystems initialize.
