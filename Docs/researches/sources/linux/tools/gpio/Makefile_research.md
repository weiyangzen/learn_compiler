# Research: sources/linux/tools/gpio/Makefile

## Purpose

`Makefile` builds and installs the GPIO character-device example tools: `lsgpio`, `gpio-hammer`, `gpio-event-mon`, and `gpio-watch`.

## Important APIs and Data Structures

- `ALL_TARGETS` lists the four programs.
- `$(OUTPUT)include/linux/gpio.h` symlinks the kernel UAPI GPIO header for out-of-tree tools builds.
- Object rules invoke `$(MAKE) $(build)=...` to use the tools build framework for each source.
- `GPIO_UTILS_IN` is the shared utility object used by most GPIO tools.

## Control Flow

The build resolves `srctree`, disables built-in make rules, imports tools build support, prepares the generated include symlink, builds per-tool intermediate objects, links each final executable, and supports install/clean targets.

## Dependencies

The file depends on `../scripts/Makefile.include`, `$(srctree)/tools/build/Makefile.include`, the UAPI header `include/uapi/linux/gpio.h`, and a C compiler.

## Integration Points

It connects userspace GPIO examples to the kernel GPIO v2 chardev UAPI and the kernel tools installation convention under `$(bindir)`.

## Risks

Incorrect `OUTPUT` or `srctree` can leave generated includes missing. `gpio-watch` does not depend on `gpio-utils`, while the others do; changing source dependencies requires keeping the Makefile and Build files aligned.

## Test and Build Signals

A successful build produces all four executables and the generated `include/linux/gpio.h` symlink. Runtime tests require `/dev/gpiochip*` devices with GPIO v2 chardev support.
