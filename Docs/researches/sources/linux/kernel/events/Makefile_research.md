# Research: sources/linux/kernel/events/Makefile

## Purpose
This Makefile selects the core perf events objects for the kernel events subsystem and conditionally adds hardware breakpoint and uprobes support.

## Important APIs/Data Structures
- `obj-y := core.o ring_buffer.o callchain.o` always builds the core perf event implementation, perf ring buffer, and callchain support.
- `obj-$(CONFIG_HAVE_HW_BREAKPOINT) += hw_breakpoint.o` adds hardware breakpoint support when the architecture provides it.
- `obj-$(CONFIG_HW_BREAKPOINT_KUNIT_TEST) += hw_breakpoint_test.o` adds KUnit tests for hardware breakpoint code.
- `obj-$(CONFIG_UPROBES) += uprobes.o` adds user-space probe support.

## Control Flow
Kbuild includes the unconditional perf event objects for this directory, then appends optional objects based on configuration symbols. The resulting object list controls which perf features are linked into the kernel.

## Dependencies
- Kbuild object-selection syntax.
- Perf events core configuration from the surrounding kernel build.
- Architecture-provided hardware breakpoint support and optional KUnit/uprobe configuration.

## Integration Points
- Ensures `callchain.o` is linked with the perf event core.
- Adds hardware breakpoint functionality only for architectures advertising support.
- Adds `uprobes.o`, which interacts with callchain fixup logic when `CONFIG_UPROBES` is enabled.
- Allows hardware breakpoint KUnit tests to be built as part of kernel test configurations.

## Risks
- Missing optional object gates can produce unresolved symbols or expose unsupported perf features.
- Building tests unintentionally can change build products and dependencies.
- Uprobe and hardware breakpoint features must match architecture capability declarations.

## Test/Build Signals
- Kernel builds should include `core.o`, `ring_buffer.o`, and `callchain.o` unconditionally for this directory.
- Config matrix checks should cover `CONFIG_HAVE_HW_BREAKPOINT`, `CONFIG_HW_BREAKPOINT_KUNIT_TEST`, and `CONFIG_UPROBES`.
- KUnit output is available when the hardware breakpoint test object is enabled.
