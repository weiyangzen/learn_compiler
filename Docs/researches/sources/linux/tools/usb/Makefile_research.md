# Research: sources/linux/tools/usb/Makefile

## Purpose
This Makefile builds and installs the top-level Linux USB tools `testusb` and `ffs-test`.

## Important APIs/Data Structures
It defines `ALL_TARGETS`, `ALL_PROGRAMS`, `TESTUSB_IN`, and `FFS_TEST_IN`. It exports `srctree`, `OUTPUT`, `CC`, `LD`, and `CFLAGS` for the tools build system.

## Control Flow
The file includes `../scripts/Makefile.include`, infers `srctree` when absent, disables built-in make rules, augments CFLAGS/LDFLAGS, includes `tools/build/Makefile.include`, builds generated `*-in.o` objects through `$(build)=testusb` or `$(build)=ffs-test`, links final programs, and provides `clean` and `install` targets.

## Dependencies
It depends on the Linux tools build framework, pthreads, compiler/linker variables, and source build descriptions for `testusb` and `ffs-test`.

## Integration Points
This is the build entry for `tools/usb` from the kernel tools tree. The install target places programs under `$(DESTDIR)$(bindir)`.

## Risks
`override CFLAGS` and `override LDFLAGS` force local flags, which can surprise external build wrappers. `clean` searches under `$(OUTPUT)` or the current directory and deletes object/dependency command files. Install iterates over output paths, not bare target names.

## Test/Build Signals
`make -C tools/usb` should produce `testusb` and `ffs-test`. `make clean` removes programs and generated objects. Runtime validation depends on USB gadget/test environments.
