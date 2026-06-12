# Research: sources/linux/samples/hid/Makefile.target

## Purpose

Reusable make fragment for building target userspace binaries from `tprogs-y` definitions in the HID samples.

## Important APIs and Data Structures

Defines derived variables for single-source programs, multi-object programs, object files, compile/link command templates, and dependency rules using kbuild `if_changed` helpers.

## Control Flow

It expands `tprogs-y`, separates single-source from multi-object targets, prefixes them with `$(obj)`, compiles needed `.o` files, and links final executables with `TPROGS_*` flags and libraries.

## Dependencies

Depends on kbuild command macros, `CC`, `TPROGS_CFLAGS`, `TPROGS_LDFLAGS`, `TPROGS_LDLIBS`, per-target object variables, and generated dependency files.

## Integration Points

Included by `samples/hid/Makefile` to build the HID userspace loaders on the target build path.

## Risks

Incorrect `*-objs` variables change whether a binary is treated as single or multi-object; missing generated skeleton headers can break object compilation before this fragment links.

## Test and Build Signals

Build signal is correct compile/link commands for `hid_mouse` and `hid_surface_dial`, including dependency rebuilds when source or generated headers change.
