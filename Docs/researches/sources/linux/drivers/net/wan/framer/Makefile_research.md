# Research: sources/linux/drivers/net/wan/framer/Makefile

## Purpose
`framer/Makefile` connects the framer Kconfig symbols to built objects. It builds the generic framer core and descends into the PEF2256 provider directory when the corresponding configuration options are enabled.

## Important APIs and Data Structures
The important build declarations are `obj-$(CONFIG_GENERIC_FRAMER) += framer-core.o` and `obj-$(CONFIG_FRAMER_PEF2256) += pef2256/`. There are no C APIs or data structures in this file, but these object rules decide which runtime APIs are compiled and exported.

## Control Flow
Build flow is controlled by Kbuild. When `CONFIG_GENERIC_FRAMER` is enabled, `framer-core.c` is compiled into the kernel or module linkage context selected by its parent. When `CONFIG_FRAMER_PEF2256` is enabled, Kbuild enters the `pef2256/` subdirectory, where the provider module object is assembled.

## Dependencies
This file depends on Kbuild variable expansion and on the Kconfig symbols defined in `framer/Kconfig`. It assumes `framer-core.c` exists in the same directory and a valid subdirectory Makefile exists at `framer/pef2256/Makefile`.

## Integration Points
The rules integrate the generic framer framework with concrete provider builds. `framer-core.o` exports the framer class, provider registry, get/put helpers, power/config/status operations, and notifier APIs used by consumers and providers. The `pef2256/` rule links the Lantiq provider into the same driver subtree.

## Risks
The generic framer core is keyed to `CONFIG_GENERIC_FRAMER`, not directly to `CONFIG_FRAMER`, so provider Kconfig selections must remain correct. A provider built without the core would fail at link time due to missing exported symbols. Conversely, enabling `FRAMER` alone does not build code until a provider or another selector enables `GENERIC_FRAMER`.

## Test and Build Signals
Build signals are visible through Kbuild output: `framer-core.o` appears when `CONFIG_GENERIC_FRAMER` is set, and Kbuild descends into `pef2256/` when `CONFIG_FRAMER_PEF2256` is set. Clean builds should confirm no orphan object is produced by `FRAMER` alone unless `GENERIC_FRAMER` is selected.
