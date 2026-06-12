# Research: sources/linux/fs/devpts/Makefile

## Purpose
Builds the `/dev/pts` virtual filesystem implementation for Unix98 PTYs.

## Important APIs/Data Structures
Defines `obj-$(CONFIG_UNIX98_PTYS) += devpts.o` and maps the composite `devpts` object to `inode.o` when Unix98 PTYs are enabled.

## Control Flow
Kbuild includes the devpts filesystem only in configurations with `CONFIG_UNIX98_PTYS`.

## Dependencies
Depends on the Unix98 PTY configuration symbol and the single implementation file `inode.c`.

## Integration Points
Connects tty/PTY support to the devpts filesystem implementation that provides `/dev/pts/<n>` and per-instance `ptmx`.

## Risks
If `CONFIG_UNIX98_PTYS` is enabled but `inode.o` is omitted, PTY filesystem registration and exported devpts helpers would be unavailable.

## Test/Build Signals
Expected build signal is `devpts.o` produced only under `CONFIG_UNIX98_PTYS`.
