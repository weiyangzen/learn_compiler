# Research: sources/linux/arch/x86/boot/main.c

## Purpose
Implements the top-level 16-bit/real-mode setup routine. It copies the boot header into `boot_params`, initializes basic facilities, validates CPU and firmware data, gathers optional platform information, chooses video mode, and finally jumps to protected mode.

## Important APIs/Data Structures
- Globals `boot_params`, `pio_ops`, `HEAP`, and `heap_end` are the shared setup-state anchors.
- `copy_boot_params` clones the protocol header and translates the old command-line format into `cmd_line_ptr` when needed.
- `keyboard_init`, `query_ist`, `set_bios_mode`, and `init_heap` perform focused setup tasks before the protected-mode jump.
- `main` is the entry point invoked from setup assembly.

## Control Flow
The routine installs default port-I/O operations, copies the boot header, initializes the console, and sizes the heap based on loader flags and current stack position. It then validates the CPU, tells BIOS whether a 64-bit kernel is coming, probes memory, keyboard state, Intel SpeedStep info, optional APM and EDD data, and video mode. After all real-mode-only data collection is done, it calls `go_to_protected_mode()`.

## Dependencies
Depends on nearly every neighboring setup helper: console, command-line parsing, CPU validation, memory detection, video handling, EDD/APM queries, and the protected-mode transition code.

## Integration Points
This is the orchestration point for the real-mode setup phase described by the Linux x86 boot protocol. Every later stage depends on the correctness of the `boot_params` block assembled here.

## Risks
Because all firmware queries happen before protected mode, failures or hangs in buggy BIOS calls block boot completely. The heap calculation also assumes the bootloader set `CAN_USE_HEAP` correctly; ancient loaders degrade functionality.

## Test/Build Signals
Build signal is a complete setup binary with `main` wired from the setup assembly entry path. Runtime signals include early console output, populated `boot_params`, and successful progression into protected mode.
