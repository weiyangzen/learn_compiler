# Research: sources/linux/drivers/firmware/efi/libstub/Makefile

## Purpose
This Makefile builds EFI stub objects that run before the kernel proper. It sets restrictive compiler flags, selects architecture-specific stub objects, assembles optional zboot and unaccepted-memory support, and post-processes objects to avoid invalid absolute relocations.

## Important APIs/Data Structures
Important build variables include `KBUILD_CFLAGS`, `KBUILD_AFLAGS`, `lib-y`, `zboot-obj-y`, `STUBCOPY_FLAGS-*`, and `STUBCOPY_RELOC-*`. Object lists select generic helpers, architecture stubs, compression support, libfdt dependencies, and bitmap/find helpers for unaccepted memory.

## Control Flow
Kbuild compiles stub sources with freestanding, no stack protector, no profiling, no LTO/CFI/SCS, and architecture-specific PIC/PIE flags. Objects are transformed into `.stub.o` by `stubcopy`, which strips debug info, checks disallowed relocations, then applies objcopy section/symbol transformations.

## Dependencies
The Makefile depends on architecture config symbols, compiler feature tests, libfdt source files, compression libraries, objcopy/objdump/strip tools, and EFI stub Kconfig symbols.

## Integration Points
Architecture boot Makefiles link this archive into EFI boot images or the kernel proper. It also feeds `Makefile.zboot` through zboot objects and links generic EFI stub entry points used by ARM, ARM64, RISC-V, LoongArch, and x86-specific paths.

## Risks
Stub code executes in firmware context before normal kernel services, so instrumentation and absolute relocations can break boot. Section renaming/prefixing is architecture-sensitive. Adding new objects without proper flags can introduce forbidden runtime assumptions.

## Test/Build Signals
Build signals include successful EFI stub archive creation, no `absolute symbol references not allowed in the EFI stub` errors, and bootable EFI images for each architecture. zboot builds should produce expected compressed payload objects when enabled.
