# Research: sources/linux/drivers/edac/Makefile

## Purpose

This Makefile defines how the EDAC subsystem and its hardware drivers are assembled. It builds the shared EDAC core, conditionally adds optional subsystem pieces, and binds Kconfig symbols to driver object files such as `al_mc_edac.o`, `amd64_edac.o`, `amd76x_edac.o`, `altera_edac.o`, and `a72_edac.o`.

## Important APIs/Data Structures

- Kbuild variables are the core API here:
- `obj-$(CONFIG_EDAC) := edac_core.o` creates the shared EDAC core.
- `edac_core-y` lists the core object set: `edac_mc.o`, `edac_device.o`, sysfs helpers, module glue, and `wq.o`.
- Feature-specific additions:
- `edac_core-$(CONFIG_EDAC_DEBUG) += debugfs.o`
- `edac_core-$(CONFIG_EDAC_SCRUB) += scrub.o`
- `edac_core-$(CONFIG_EDAC_ECS) += ecs.o`
- `edac_core-$(CONFIG_EDAC_MEM_REPAIR) += mem_repair.o`
- Driver bindings relevant to this subset:
- `obj-$(CONFIG_EDAC_AL_MC) += al_mc_edac.o`
- `obj-$(CONFIG_EDAC_AMD76X) += amd76x_edac.o`
- `obj-$(CONFIG_EDAC_AMD64) += amd64_edac.o`
- `obj-$(CONFIG_EDAC_ALTERA) += altera_edac.o`
- `obj-$(CONFIG_EDAC_CORTEX_A72) += a72_edac.o`

## Control Flow

Build control is straightforward:

- If `CONFIG_EDAC` is enabled, the shared EDAC core is always built.
- Optional subsystem features append additional objects into `edac_core.o`.
- If `CONFIG_PCI` is set, PCI support objects are added to the core.
- Per-driver objects are included only when their corresponding Kconfig symbol is enabled.
- Some drivers are composite modules elsewhere in the file, but the files in this work item are all single-object outputs except that `amd64_edac.o` depends on the shared core and AMD/x86 support outside this Makefile.

## Dependencies

- Depends on Kconfig symbol resolution from `drivers/edac/Kconfig`.
- Depends on Kbuild’s composite-object behavior for `edac_core.o`.
- Indirectly depends on wider kernel config:
- `CONFIG_PCI` changes core composition.
- Architecture-specific config determines whether the per-driver symbols can be reached at all.

## Integration Points

- This file is the bridge between the declarative Kconfig layer and the compiled driver code.
- It ties the shared EDAC framework to the driver implementations in this subset.
- The optional feature objects it pulls into `edac_core.o` are consumed at runtime by drivers that expose scrub, debugfs, or other EDAC-core capabilities.

## Risks

- The build graph is simple, but the runtime feature surface is not. A driver can compile successfully while expected functionality is absent because a core feature object was omitted by config.
- `altera_edac.o` is a single large translation unit covering many config-gated behaviors, so enabling `CONFIG_EDAC_ALTERA` can pull in more platform-specific code than expected.
- Composite objects such as `edac_core.o` can hide link-time coupling; changes to core feature files affect many drivers at once.

## Test/Build Signals

- This file is itself a build signal: if a symbol is enabled, its object should appear in the Kbuild graph.
- The `ifdef CONFIG_PCI` stanza is a concrete indicator that EDAC PCI reporting is only present when PCI is enabled.
- There are no tests here; practical validation is whether the expected objects compile and link for a chosen config.
