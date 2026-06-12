# Research: sources/linux/drivers/net/ethernet/mellanox/mlxbf_gige/Makefile

## Purpose
This Makefile maps `CONFIG_MLXBF_GIGE` to the BlueField Gigabit Ethernet composite object and enumerates the source files that form the driver.

## Important APIs And Data Structures
- `obj-$(CONFIG_MLXBF_GIGE) += mlxbf_gige.o` controls whether the driver is built.
- `mlxbf_gige-y` lists object components: ethtool, main, MDIO, RX, TX, and interrupt support.
- The file relies on standard kbuild composite-object semantics.

## Control Flow
When kbuild sees `CONFIG_MLXBF_GIGE=y` or `m`, it compiles each listed `.o` file and links them into `mlxbf_gige.o`. If the symbol is disabled, no objects in this directory are built.

## Dependencies
- The Kconfig symbol from the same directory.
- C source files in the BlueField GigE directory and shared kernel networking/PHY/platform headers.
- Parent kbuild traversal into the Mellanox Ethernet subtree.

## Integration Points
- Provides the build linkage between `Kconfig` selection and the platform driver registered in `mlxbf_gige_main.c`.
- Ensures internal symbols declared in `mlxbf_gige.h` are resolved across the composite object.
- Module packaging names the resulting driver according to the composite target.

## Risks
- Omitting a component object will cause unresolved symbols or missing runtime functionality such as IRQ handling or ethtool ops.
- Adding source files without updating this Makefile would leave code unbuilt.
- Conditional objects must match Kconfig feature splits if optional functionality is introduced later.

## Test/Build Signals
- `CONFIG_MLXBF_GIGE=m` should compile all listed objects and link a module.
- `CONFIG_MLXBF_GIGE=y` should link the composite object into the kernel image.
- Build failures usually indicate missing source entries, stale symbols in `mlxbf_gige.h`, or dependency issues in `Kconfig`.
