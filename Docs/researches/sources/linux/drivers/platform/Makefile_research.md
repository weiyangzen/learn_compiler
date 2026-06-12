# Research: sources/linux/drivers/platform/Makefile

## Purpose
This Makefile routes platform-driver build targets into architecture or vendor subdirectories based on Kconfig symbols. It is the build counterpart to `drivers/platform/Kconfig`.

## Important APIs/Data Structures
The key data is the set of `obj-$(CONFIG_...) += directory/` assignments. It maps `CONFIG_CHROME_PLATFORMS` to `chrome/`, `CONFIG_ARM64_PLATFORM_DEVICES` to `arm64/`, and other symbols to x86, loongarch, mellanox, mips, olpc, goldfish, cznic, surface, raspberrypi, and wmi directories.

## Control Flow
During kbuild, enabled symbols append subdirectories to the object traversal list. Each selected subdirectory Makefile then decides which object files to compile.

## Dependencies
This file depends on Kconfig symbols defined by the corresponding platform Kconfig files and on the existence of the listed subdirectories. It also depends on architecture symbols such as `CONFIG_X86`, `CONFIG_LOONGARCH`, and `CONFIG_MIPS`.

## Integration Points
The `chrome/` and `arm64/` directories researched in this work item are entered only when their menuconfig symbols are enabled. This file is the first build gate for the ChromeOS and ARM64 EC drivers in the subset.

## Risks
If a directory is gated by an overly broad or narrow symbol, code may be omitted from expected builds or built on unsupported architectures. Since this file delegates rather than compiling individual objects, most behavioral risk lives in child Makefiles.

## Test/Build Signals
`make drivers/platform/` or full kernel builds with `CONFIG_CHROME_PLATFORMS=y` and `CONFIG_ARM64_PLATFORM_DEVICES=y` validate this routing. Kbuild diagnostics would show missing child Makefiles or directories if paths drift.
