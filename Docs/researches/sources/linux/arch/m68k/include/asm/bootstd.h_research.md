# Research: sources/linux/arch/m68k/include/asm/bootstd.h

## Purpose
This header defines the bootloader system-call ABI used by some m68k/uClinux-style environments and provides macros that generate C wrappers around `trap #2` boot services.

## Important APIs/Data Structures
The core data is the syscall number namespace `__BN_*` and `NR_BSC`. The important APIs are the wrapper-generation macros `_bsc0` through `_bsc5`, plus the shared return-path macro `__bsc_return` that converts negative bootloader return codes into `errno` and `-1`.

## Control Flow
Each `_bscN` macro emits a full function body. The wrapper loads the service number into `%d0`, loads up to five arguments into `%d1`..`%d5`, executes `trap #2`, and then routes the result through `__bsc_return`, which treats values in the `-64..-1` range as errno-style failures.

## Dependencies
The code depends on the bootloader honoring this trap-based calling convention and on an `errno` symbol being available in the consumer context.

## Integration Points
This header is used by low-level platform code or board support packages that need to invoke bootloader services such as flash operations, environment reads/writes, reset, mmap, and serial-number or MAC-address retrieval.

## Risks
The ABI is highly environment-specific and unchecked at compile time. Incorrect register conventions or mismatched syscall numbers will fail at runtime in opaque ways. The error mapping also assumes a fixed negative-return contract.

## Test/Build Signals
Build signals are successful expansion of `_bscN` wrappers. Runtime validation requires an environment with the expected bootloader trap handler and correct behavior for services like `test`, `open`, `read`, `flash_*`, and `getbenv`.
