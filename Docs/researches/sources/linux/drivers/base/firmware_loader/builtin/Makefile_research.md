# Research: sources/linux/drivers/base/firmware_loader/builtin/Makefile

## Purpose
This `Makefile` generates build artifacts for firmware blobs compiled directly into the kernel image and the support object that enumerates them.

## Important APIs/Data Structures
The build script defines `fwdir`, the generated `$(CONFIG_EXTRA_FIRMWARE)` object list, and a `filechk_fwbin` recipe that emits assembly stubs containing firmware bytes, names, and `struct builtin_fw` table entries in the `.builtin_fw` section.

## Control Flow
`obj-y += main.o` always includes the built-in lookup code. If `CONFIG_EXTRA_FIRMWARE` is non-empty, each firmware name gets a `.gen.S` source and corresponding `.gen.o` object. The generated assembly uses `.incbin` to embed the external firmware file, emits a string name, and appends a record consumed by `builtin/main.c`. Dependencies point the `.gen.o` objects at the source firmware binaries rather than just the generated assembly.

## Dependencies
The logic depends on `CONFIG_EXTRA_FIRMWARE`, `CONFIG_EXTRA_FIRMWARE_DIR`, architecture width for `.quad` versus `.long`, and the presence of the named firmware files under the resolved firmware directory.

## Integration Points
The resulting `__start_builtin_fw` / `__end_builtin_fw` table is walked by `builtin/main.c`. `firmware_loader/main.c` consults that code before touching the filesystem, making this build path the highest-priority firmware source when blobs are embedded.

## Risks
Missing firmware binaries or mis-specified `EXTRA_FIRMWARE_DIR` break the build rather than runtime. The table naming scheme normalizes punctuation, so unusual firmware names still need to map consistently through the generated symbols. The comments explicitly note that compressed files are not supported in this path.

## Test/Build Signals
The best signals are successful generation of `.gen.S/.gen.o` files and correct resolution of firmware file dependencies. Runtime confirmation comes from firmware requests being satisfied as built-in data without filesystem access.
