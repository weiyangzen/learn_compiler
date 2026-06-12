# Research: sources/linux/arch/um/kernel/um_arch.h

## Purpose
- Declares small architecture-init interfaces shared by UML setup code such as file loading, DTB init, and initrd probing.

## Important APIs/Data Structures
- Relevant macros or build constants: `__UML_ARCH_H__`.

## Control Flow
- There is no runtime flow; this header selects the real or stub `uml_dtb_init()` depending on `CONFIG_OF` and publishes the init-time helper prototypes.

## Dependencies
- This file sits on the kernel-facing side of UML and depends on Linux core subsystems plus the host adapter APIs exposed through `os.h`/SKAS helpers.

## Integration Points
- Integration is by inclusion: consumers compile against these declarations and pick up any inline fallback behavior.

## Risks
- The code is infrastructure-heavy and sits on subsystem boundaries, so failures often surface as indirect boot, build, or teardown problems.

## Test/Build Signals
- Primary validation is successful compilation and linkage of UML-related targets that consume this file.
