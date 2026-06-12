# Research: sources/linux/arch/powerpc/platforms/embedded6xx/Makefile

## Purpose
Maps each embedded6xx board or helper feature symbol to its corresponding object files. It is the build-time routing table for this platform family.

## Important APIs/Data Structures
The file conditionally includes `linkstation.o`, `ls_uart.o`, `storcenter.o`, `holly.o`, `usbgecko_udbg.o`, `flipper-pic.o`, `gamecube.o`, `wii.o`, `hlwd-pic.o`, and `mvme5100.o`. The object layout reflects how common infrastructure is shared, for example `flipper-pic.o` under `GAMECUBE_COMMON`.

## Control Flow
After Kconfig resolves platform symbols, kbuild expands the `obj-$(CONFIG_...)` lines and includes the relevant board files in the architecture image. Shared helpers are pulled in when their common symbol is enabled, even if multiple boards depend on them.

## Dependencies
Depends on the board and helper symbols defined in the local `Kconfig`. It also depends on kbuild correctly evaluating shared-feature symbols like `GAMECUBE_COMMON` and `USBGECKO_UDBG`.

## Integration Points
This file ties together the board machine descriptors, interrupt controllers, and debug helpers implemented in the directory. The grouping also documents intended reuse, such as Wii depending on both `wii.o` and `hlwd-pic.o`.

## Risks
If an object is omitted or placed behind the wrong symbol, a board can compile but fail to register required machine hooks or IRQ support. The file is also the only obvious place documenting shared ownership of helper objects, so mistakes can silently duplicate or drop functionality.

## Test/Build Signals
The main signal is the set of object files emitted for each configuration. Matrix builds across the embedded6xx board options confirm that common pieces like `flipper-pic.o` and `usbgecko_udbg.o` appear only when their enabling symbols demand them.
