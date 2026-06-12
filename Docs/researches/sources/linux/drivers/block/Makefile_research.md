# Research: sources/linux/drivers/block/Makefile

## Purpose
This Makefile assembles block-device driver objects for the kernel build. For the requested subset, it is the build-layer link between Kconfig symbols and the `amiflop.c` implementation, while also showing the broader structure of the block-driver directory.

## Important APIs/Data Structures
- `ccflags-y += -I$(src)`: adds the directory include path for block-driver builds.
- `obj-$(CONFIG_AMIGA_FLOPPY) += amiflop.o`: compiles the Amiga floppy driver when enabled.
- The file also contains many other `obj-*` mappings for unrelated block drivers.
- No runtime data structures; this is purely build-system metadata.

## Control Flow
- Kbuild evaluates each `obj-$(CONFIG_...)` assignment after configuration.
- If `CONFIG_AMIGA_FLOPPY=y/m`, `amiflop.o` is included in the built-in objects or module list.
- AoE is not wired directly here as objects; instead its directory is included elsewhere through its own Makefile once selected.

## Dependencies
- Kbuild semantics and config symbols produced by `drivers/block/Kconfig`.
- Source files in `drivers/block`, especially `amiflop.c`.

## Integration Points
- `Kconfig` selects the symbols this Makefile consumes.
- The build system uses this file to decide whether to compile and link `amiflop.c`.
- Shared include-path handling here can affect trace-event or local-header resolution across block drivers.

## Risks
- Build integration is flat and centralized, so accidental edits can affect multiple drivers at once.
- Incorrect `obj-*` wiring would manifest as missing driver objects even when config symbols are enabled.

## Test/Build Signals
- With `CONFIG_AMIGA_FLOPPY` enabled, `amiflop.o` should appear in the relevant build artifacts.
- The file itself is low-risk to compile; its correctness is verified by Kbuild object inclusion rather than runtime behavior.
