# Research: sources/linux/kernel/trace/rv/Makefile

## Purpose
`rv/Makefile` maps Runtime Verification configuration symbols to the object files that implement the RV core, monitors, and reactors. It is the build-system counterpart to `rv/Kconfig`.

## Important APIs/Data Structures
- `ccflags-y += -I $(src)` adds the RV source directory to include paths, primarily for local trace event headers.
- `obj-$(CONFIG_RV) += rv.o` builds the RV core.
- `obj-$(CONFIG_RV_MON_...) += monitors/.../*.o` wires each monitor config to its implementation object.
- Reactor objects are selected by `CONFIG_RV_REACTORS`, `CONFIG_RV_REACT_PRINTK`, and `CONFIG_RV_REACT_PANIC`.

## Control Flow
Kbuild evaluates each `obj-$(CONFIG_...)` assignment. For every enabled config symbol, the listed object is added to the build for `kernel/trace/rv/`. Disabled or unset symbols contribute no object. The include path flag applies to compilation units in this directory.

## Dependencies
- Kbuild object selection semantics.
- Config symbols defined by `rv/Kconfig` and monitor-specific Kconfig files.
- Source files under `kernel/trace/rv/` and `kernel/trace/rv/monitors/`.

## Integration Points
- Keeps the set of buildable monitors synchronized with Kconfig `source` entries.
- Provides a clear extension point through the `# Add new monitors here` comment.
- Builds `monitors/deadline/deadline.o` when `CONFIG_RV_MON_DEADLINE` is enabled.
- Adds reactor implementation objects when reactor configs are selected.

## Risks
- A Kconfig option without a matching Makefile entry will be selectable but not built.
- A Makefile entry without a corresponding Kconfig symbol will never normally build.
- Missing `-I $(src)` could break local trace-event includes used by RV sources.
- Object ordering can matter if future code introduces init dependencies, so additions should follow existing grouping.

## Test/Build Signals
- Enabling `CONFIG_RV` should compile `rv.o`.
- Enabling each `CONFIG_RV_MON_*` symbol should compile the matching monitor object path.
- Enabling `CONFIG_RV_MON_DEADLINE` should include `monitors/deadline/deadline.o`.
- A kernel build with all RV monitors enabled is the broadest signal that Kconfig and Makefile entries remain synchronized.
