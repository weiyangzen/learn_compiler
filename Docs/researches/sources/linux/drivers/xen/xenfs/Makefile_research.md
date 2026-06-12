# Research: sources/linux/drivers/xen/xenfs/Makefile

## Purpose
Defines how the Xen filesystem module is assembled.

## Important APIs/data structures
The Makefile builds `xenfs.o` when `CONFIG_XENFS` is enabled. `xenfs-y` always includes `super.o`; `xenfs-$(CONFIG_XEN_DOM0)` adds `xenstored.o`; `xenfs-$(CONFIG_XEN_SYMS)` adds `xensyms.o`.

## Control flow
Kbuild evaluates the config symbols and links only the object fragments appropriate for the target kernel. The base filesystem is always `super.o`, while dom0 xenstored mapping files and optional symbol export files are conditional.

## Dependencies
Depends on Kbuild composite object conventions and Xen config symbols `CONFIG_XENFS`, `CONFIG_XEN_DOM0`, and `CONFIG_XEN_SYMS`.

## Integration points
Integrates `super.c`, `xenstored.c`, and `xensyms.c` into the Xen driver build so the visible xenfs nodes match enabled features.

## Risks
A mismatch between exported file operations in headers and conditional object inclusion would create link failures. Enabling `CONFIG_XEN_SYMS` without the corresponding implementation would also fail at link time.

## Test/build signals
Signals are Kbuild object selection and successful module/built-in link for `xenfs.o` under the three relevant Xen configs.
