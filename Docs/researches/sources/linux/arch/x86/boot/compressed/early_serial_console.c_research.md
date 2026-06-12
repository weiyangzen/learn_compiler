# Research: sources/linux/arch/x86/boot/compressed/early_serial_console.c

## Purpose
This file reuses the shared early serial console implementation inside the compressed kernel and ensures the base I/O port variable lives in `.data`, not `.bss`, because some callers may touch it before `.bss` clearing.

## Important APIs/Data Structures
- Global variable: `int early_serial_base __section(".data");`.
- The shared implementation is included from `../early_serial_console.c`.

## Control Flow
- There is no local control flow beyond providing the correctly placed storage for `early_serial_base` and then compiling in the shared console implementation.

## Dependencies
- Depends on `misc.h` and the included shared file.
- Effective behavior is gated by `CONFIG_EARLY_PRINTK` in the compressed Makefile object list.

## Integration Points
- The decompressor can emit early serial output before normal console initialization.
- The placement of `early_serial_base` is important to any early code that runs before BSS zeroing, including very early fault/debug paths.

## Risks
- The main risk is forgetting why the variable is in `.data`; moving it to default storage would create early-boot-only failures.
- Because the actual logic is included from another file, behavior changes may come from the shared implementation rather than this wrapper.

## Test/Build Signals
- Inclusion under `CONFIG_EARLY_PRINTK` is the build signal.
- Runtime validation is visible early serial output from the decompressor on appropriately configured systems.
