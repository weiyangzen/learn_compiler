# Research: sources/llvm-project/libc/startup/baremetal/arm/start.cpp

## Purpose
Provides startup runtime implementation for `sources/llvm-project/libc/startup/baremetal/arm/start.cpp`, participating in process or image entry before user `main` runs.

## Important APIs/Data Structures
Primary callable(s): `void _start()`, `void _platform_init()`, `void NMI_Handler()`, `void HardFault_Handler()`, `void MemManage_Handler()`, `void BusFault_Handler()`, `void UsageFault_Handler()`, `void SVC_Handler()`, `void DebugMon_Handler()`, `void PendSV_Handler()`.

## Control Flow
The architecture or environment entrypoint captures the initial machine/application state, stores it in the shared startup app configuration, performs minimal required setup, and transfers to the common startup path or directly to `main` depending on platform.

## Dependencies
Includes: `hdr/stdint_proxy.h`, `src/__support/macros/config.h`, `src/stdlib/atexit.h`, `src/stdlib/exit.h`, `src/string/memcpy.h`, `src/string/memset.h`, `startup/baremetal/fini.h`, `startup/baremetal/init.h`, `arm_acle.h`.

## Integration Points
Linked as the first startup object by the adjacent CMake file; it is the bridge between loader/firmware entry ABI and libc initialization.

## Risks
Register conventions, stack layout, symbol visibility, and noreturn behavior must match the platform ABI exactly.

## Test/Build Signals
Signals are successful boot/link of a minimal executable for the target plus validation that argc/argv/envp and exit status propagate correctly.
