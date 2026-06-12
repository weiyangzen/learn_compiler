# Research: sources/linux/drivers/net/vxlan/Makefile

## Purpose
This Makefile describes how the kernel builds the VXLAN driver objects. It ties `CONFIG_VXLAN` to the composite `vxlan.o` module/built-in object and lists the source objects that are linked into that composite driver.

## Important APIs/Data Structures
- `obj-$(CONFIG_VXLAN) += vxlan.o` includes the VXLAN driver in the build when the VXLAN Kconfig symbol is enabled.
- `vxlan-objs := vxlan_core.o vxlan_multicast.o vxlan_vnifilter.o vxlan_mdb.o` declares the object files linked into the final `vxlan.o`.

## Control Flow
There is no runtime control flow. Kbuild evaluates the `obj-*` assignment to decide whether `vxlan.o` is built as built-in code, as a module, or not at all, depending on `CONFIG_VXLAN`. It then uses the `vxlan-objs` list to link the composite object from the four implementation objects.

## Dependencies
- Linux Kbuild composite-object syntax.
- The `CONFIG_VXLAN` Kconfig symbol.
- Source files in the same directory that produce `vxlan_core.o`, `vxlan_multicast.o`, `vxlan_vnifilter.o`, and `vxlan_mdb.o`.

## Integration Points
- Integrates the VXLAN directory with the parent kernel networking build.
- Determines which VXLAN implementation units are present in the final driver image.
- Adding or removing VXLAN source files requires updating this object list so Kbuild links the intended code.

## Risks
- Missing an object from `vxlan-objs` can compile individual sources but fail at link time or silently omit functionality.
- Listing a nonexistent object causes Kbuild failures when `CONFIG_VXLAN` is enabled.
- Build mode follows `CONFIG_VXLAN`; assumptions about module versus built-in behavior must be handled in Kconfig and module code, not here.

## Test/Build Signals
- `CONFIG_VXLAN=y` should link the composite object into the kernel, while `CONFIG_VXLAN=m` should build `vxlan.ko`.
- Link errors involving VXLAN symbols often indicate this file's object list is stale relative to source dependencies.
