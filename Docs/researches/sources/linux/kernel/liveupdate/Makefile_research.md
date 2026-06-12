# Research: sources/linux/kernel/liveupdate/Makefile

## Purpose
This Makefile wires the liveupdate directory into the kernel build. It groups LUO object files and conditionally builds Kexec Handover and debug support based on Kconfig symbols.

## Important APIs and Data Structures
The `luo-y` composite object is made from `luo_core.o`, `luo_file.o`, `luo_flb.o`, and `luo_session.o`. Conditional objects are `kexec_handover.o`, `kexec_handover_debug.o`, `kexec_handover_debugfs.o`, and the composite `luo.o`.

## Control Flow
There is no runtime flow. The build flow adds `kexec_handover.o` for `CONFIG_KEXEC_HANDOVER`, optional debug helpers for `CONFIG_KEXEC_HANDOVER_DEBUG`, optional debugfs interfaces for `CONFIG_KEXEC_HANDOVER_DEBUGFS`, and `luo.o` for `CONFIG_LIVEUPDATE`.

## Dependencies
It depends directly on the Kconfig symbols defined in `Kconfig`. The composite `luo.o` depends on all four LUO source files being kept link-compatible with one another.

## Integration Points
The file is the build bridge between KHO and LUO source files. Other kernel build files must descend into this directory for the objects to be linked into the kernel image.

## Risks
Missing a source file from `luo-y` would leave public liveupdate APIs unresolved or silently remove a lifecycle phase. Building debugfs without KHO would be invalid, but Kconfig prevents that through dependencies.

## Test/Build Signals
`allyesconfig`, `allmodconfig`-style built-in coverage, and targeted configs for `CONFIG_KEXEC_HANDOVER`, `CONFIG_KEXEC_HANDOVER_DEBUG`, `CONFIG_KEXEC_HANDOVER_DEBUGFS`, and `CONFIG_LIVEUPDATE` should confirm object selection and linkage.
