# Research: sources/linux/drivers/tty/Makefile

## Purpose
This Makefile maps TTY-related Kconfig symbols to object files and subdirectories. It builds the core TTY implementation, PTY support, line disciplines, virtual terminal and serial subtrees, hypervisor console subtree, serdev support, and selected non-standard TTY drivers.

## Important APIs and Data Structures
This file does not define runtime APIs. Its important build interfaces are `obj-$(CONFIG_...)` and `obj-y` assignments. Key mappings include `CONFIG_TTY` to core objects such as `tty_io.o`, `n_tty.o`, `tty_ioctl.o`, `tty_ldisc.o`, `tty_buffer.o`, and `tty_port.o`; `CONFIG_LEGACY_PTYS` and `CONFIG_UNIX98_PTYS` to `pty.o`; `CONFIG_HVC_DRIVER` to the `hvc/` directory; and driver symbols such as `CONFIG_AMIGA_BUILTIN_SERIAL`, `CONFIG_PPC_EPAPR_HV_BYTECHAN`, and `CONFIG_GOLDFISH_TTY` to their respective objects.

## Control Flow
Kbuild evaluates each assignment according to the configured symbol value. Built-in `y` entries are linked into the kernel image or built-in directory archive, `m` entries become modules where the symbol is tristate, and disabled symbols omit the object. The file always descends into `vt/`, `serial/`, and `ipwireless/`, conditionally descends into `hvc/` and `serdev/`, and conditionally includes individual TTY driver objects.

## Dependencies
Dependencies are defined indirectly by Kconfig symbols from `drivers/tty/Kconfig`, `drivers/tty/hvc/Kconfig`, serial Kconfig, and related architecture/platform Kconfig files. Kbuild requires the named C sources and subdirectory Makefiles to exist. Some objects depend on core TTY objects being present through `CONFIG_TTY`, while subdirectories may have their own internal object selection.

## Integration Points
This is the build integration point for the TTY files in this work item: `amiserial.o`, `ehv_bytechan.o`, and `goldfish.o` are selected here. It also hands HVC object selection to `drivers/tty/hvc/Makefile` when `CONFIG_HVC_DRIVER` is enabled and provides the core TTY object set used by almost every driver in the directory.

## Risks
Object files can be linked from multiple symbols, as `pty.o` is selected by both legacy and Unix98 PTY support; this relies on Kbuild deduplication behavior. Always descending into subdirectories can still trigger build errors if a subdirectory Makefile assumes missing configuration context. Incorrect symbol-to-object mapping causes configured drivers to disappear or disabled code to build unexpectedly.

## Test/Build Signals
Build signals are visible in generated build commands: enabling `CONFIG_AMIGA_BUILTIN_SERIAL`, `CONFIG_PPC_EPAPR_HV_BYTECHAN`, or `CONFIG_GOLDFISH_TTY` should compile `amiserial.o`, `ehv_bytechan.o`, or `goldfish.o`. Enabling HVC backend symbols should cause Kbuild to enter `drivers/tty/hvc/`. A clean `make drivers/tty/` or full kernel build validates object names and Kconfig-to-Kbuild consistency.
