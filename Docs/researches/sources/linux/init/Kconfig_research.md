# Research: sources/linux/init/Kconfig

## Purpose
`init/Kconfig` defines broad kernel configuration policy for compiler/toolchain detection, general setup, initramfs/boot options, accounting, cgroups, namespaces, scheduler features, tracing, Rust support, syscalls, and other core facilities selected before most subsystem Kconfig files are sourced.

## Important APIs/data structures
- Toolchain symbols include `CC_IS_GCC`, `GCC_VERSION`, `CC_IS_CLANG`, `CLANG_VERSION`, assembler/linker versions, Rust versions, and feature probes such as `CC_HAS_ASM_GOTO_OUTPUT`.
- Boot/setup symbols include `INIT_ENV_ARG_LIMIT`, `LOCALVERSION`, kernel compression choices, `DEFAULT_INIT`, `DEFAULT_HOSTNAME`, `BLK_DEV_INITRD`, bootconfig, and initramfs options.
- Core feature menus define IPC, audit, CPU accounting, PSI, cgroups, namespaces, sysctls, futex/epoll/eventfd/timerfd, io_uring, rseq, kallsyms, perf, profiling, and Rust.
- It sources related Kconfig files such as IRQ, time, BPF, preemption, RCU, module, block, and lock configuration.

## Control flow
Kconfig evaluates compiler/linker shell probes, sets defaults and dependencies, presents menus, and exports selected symbols to generated config headers and build scripts. Later Makefiles and C code compile conditionally based on these symbols.

## Dependencies
The file depends on Kconfig functions such as `$(success,...)`, tool variables like `$(CC)` and `$(LD)`, scripts under `scripts/`, and sourced Kconfig fragments throughout `kernel/`, `arch/`, and `block/`.

## Integration points
It is central to the kernel build: generated config affects `init/Makefile`, core scheduler/accounting code, initramfs handling, syscall availability, Rust build support, and many source-level `#ifdef`s.

## Risks
Toolchain probes can silently disable features or trigger full rebuilds. Defaults here affect boot ABI, generated versioning, and large kernel subsystems. Changing dependencies may expose invalid config combinations across architectures.

## Test/build signals
Signals include successful `oldconfig`/`syncconfig`, generated `include/config/auto.conf`, correct rebuilds after compiler changes, and compile coverage for selected symbols such as `BLK_DEV_INITRD`, `CGROUPS`, `NAMESPACES`, `PERF_EVENTS`, or `RUST`.
