# Research: sources/linux/tools/power/acpi/Makefile.rules

## Purpose

`Makefile.rules` supplies the common compile, link, clean, install, and uninstall rules for individual ACPI tools.

## Important APIs and Data Structures

It derives `objdir` from `OUTPUT`, `tools`, and `TOOL`, then builds `toolobjs` from `TOOL_OBJS`. Targets include `$(OUTPUT)$(TOOL)`, `$(KERNEL_INCLUDE)`, pattern compilation for `$(objdir)%.o`, `all`, `clean`, `install-tools`, `uninstall-tools`, `install`, and `uninstall`.

## Control Flow

A tool build first ensures copied kernel ACPI headers exist, compiles local C sources into the output object directory, links the tool, and applies `STRIPCMD`. Clean removes generated objects, the tool binary, and copied headers.

## Dependencies

It depends on variables from `Makefile.config`, tool-local `TOOL` and `TOOL_OBJS`, the source tree's `include/acpi` directory, and standard install utilities.

## Integration Points

All ACPI subtool Makefiles reuse this file to avoid duplicating object directory, include copying, and install policy.

## Risks

The include copy is broad and removed by each tool's clean target, so parallel or interleaved subtool operations can race if `.NOTPARALLEL` is bypassed. `find | xargs rm` assumes matching files and paths behave normally.

## Test and Build Signals

Signals include object files under `$(OUTPUT)tools/$(TOOL)/`, a linked `$(OUTPUT)$(TOOL)`, copied ACPI headers, and correct install/uninstall under `$(DESTDIR)$(sbindir)`.
