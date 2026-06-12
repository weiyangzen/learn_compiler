# Research: sources/linux/tools/testing/nvdimm/Makefile

## Purpose
This Makefile is a thin entry point for building and installing the nvdimm test modules against a kernel tree.

## Important APIs/data structures
- `KDIR ?= ../../../` defaults the kernel build directory to the repository root relative to this tool directory.
- `default` runs `$(MAKE) -C $(KDIR) M=$$PWD`.
- `install` builds first, then runs `modules_install` for the same external module directory.

## Control flow
Invoking `make` enters the kernel build system with this directory as `M=...`, which causes `Kbuild` in the same directory to define the actual module objects. `make install` repeats the external-module invocation with `modules_install`.

## Dependencies
It depends on GNU make and a kernel build tree at `KDIR`. It relies on the adjacent `Kbuild` file for all module definitions.

## Integration points
Developers and test automation use this Makefile as the user-facing build hook for the nvdimm test harness.

## Risks
The default relative `KDIR` only works from the expected source layout. Shell escaping uses `$$PWD`, so invocation from unusual shells or through make wrappers must preserve the current directory.

## Test/build signals
Successful `make` produces the test modules. Failures usually surface from kernel Kbuild, configuration mismatch, or missing wrapped symbol definitions.
