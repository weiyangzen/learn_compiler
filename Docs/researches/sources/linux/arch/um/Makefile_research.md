# Research: sources/linux/arch/um/Makefile

## Purpose
Architecture build glue for UML. It selects the default defconfig, chooses the host header architecture, composes host-vs-kernel compiler flags, exports linker-script parameters, and defines the `linux` compatibility target.

## Important APIs/data structures
Important variables are `HEADER_ARCH`, `USER_CFLAGS`, `KERNEL_DEFINES`, `CFLAGS_vmlinux`, `LINK-$(CONFIG_LD_SCRIPT_*)`, and `LDFLAGS_EXECSTACK`. Included helper makefiles such as `Makefile-skas`, `Makefile.um`, and `Makefile-os-Linux` provide the host-specific details.

## Control flow
GNU make derives `KBUILD_DEFCONFIG`, normalizes `SUBARCH`, pulls in host make fragments, augments kernel and userspace flag sets, then exports values consumed by the top-level link scripts. The `archprepare`, `archheaders`, `linux`, `archclean`, and `archhelp` targets are the main control nodes.

## Dependencies
Depends on generic kbuild, host-specific `arch/$(HEADER_ARCH)` makefiles, and UML OS wrapper rules. The defines here deliberately separate libc-facing host code from kernel objects used in the UML drivers.

## Integration points
This file is the build boundary between UML architecture code and the rest of the kernel build. Drivers such as `chan_user.c`, `mconsole_user.c`, `ubd_user.c`, and `rtc_user.c` rely on the split between `KBUILD_CFLAGS` and `USER_CFLAGS`.

## Risks
Flag skew between host-side and kernel-side objects is the main risk. The symbol remaps for `errno`, `strrchr`, `setjmp`, and `longjmp` are subtle but necessary; removing them can produce duplicate symbol or libc collision failures.

## Test/build signals
Signals are clean assembly of `vmlinux` and the `linux` hard link, correct include paths for generated headers, and absence of linker warnings about executable stacks or rwx segments.
