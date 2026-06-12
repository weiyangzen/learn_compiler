# Research: sources/linux/drivers/video/logo/Makefile

## Purpose
This Makefile builds the Linux boot logo objects and the host-side `pnmtologo` converter. It converts configured PNM image files into generated C source used by the logo runtime.

## Important APIs/Data Structures
The object rules map `CONFIG_LOGO`, `CONFIG_LOGO_LINUX_MONO`, `CONFIG_LOGO_LINUX_VGA16`, `CONFIG_LOGO_LINUX_CLUT224`, and `CONFIG_SPU_BASE` to object files. `hostprogs := pnmtologo` declares the host utility. `quiet_cmd_logo`/`cmd_logo` define the conversion command with type, generated symbol name, output path, and input file.

## Control Flow
When a logo object is needed, the generated `.c` file depends on the configured PNM file, the host `pnmtologo` binary, and `FORCE`. The build invokes `if_changed` with the proper logo type argument. A pattern rule handles additional `*_clut224.ppm` logos. Generated C targets are listed in `targets`.

## Dependencies
The Makefile depends on kbuild host program support, Kconfig-provided file paths, source PNM assets, and the local `pnmtologo.c` tool.

## Integration Points
Generated C files define `struct linux_logo` instances consumed by `logo.c`. The object list integrates those generated sources into the kernel build according to selected config symbols.

## Risks
The conversion is build-time and path-sensitive; a missing configured logo file or unsupported PNM format fails the kernel build. Generated target globs are broad enough to include multiple architecture-specific CLUT224 logos.

## Test/Build Signals
Build signals are successful host compilation of `pnmtologo`, execution of each `LOGO` rule, and object generation for enabled logo configs. Incremental build correctness is indicated by `if_changed` regenerating when input path, command, or source image changes.
