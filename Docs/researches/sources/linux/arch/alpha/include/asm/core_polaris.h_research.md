# Research: sources/linux/arch/alpha/include/asm/core_polaris.h

## Purpose
This header covers the Polaris controller used with 21164PC systems. It defines Polaris memory windows, a small machine-check payload, and BWX-style linear access helpers.

## Important APIs/data structures
- Region bases for sparse/dense memory, sparse/dense I/O/config, and `POLARIS_IACK_SC`.
- Config-space register aliases for the Polaris command/status block (`POLARIS_W_VENID`, `POLARIS_W_CMD`, etc.).
- `struct el_POLARIS_sysdata_mcheck`: system-specific machine-check data.
- Mapping/classification helpers: `polaris_ioportmap`, `polaris_ioremap`, `polaris_is_ioaddr`, `polaris_is_mmio`.
- `io_trivial.h` instantiation enabling trivial BWX reads/writes for all widths.

## Control flow
There is essentially no runtime logic beyond simple address biasing and range classification. Because Polaris supports dense BWX access for all widths, the generated trivial I/O helpers can directly use linear memory operations.

## Dependencies
- `linux/types.h`, `asm/compiler.h`, and `asm/io_trivial.h`.

## Integration points
- Included from `asm/io.h` for `CONFIG_ALPHA_POLARIS`.
- Provides machine-check and config-space constants to Polaris platform code.

## Risks
- The file intentionally supports only the BWX form even though the chipset can expose sparse mappings too; callers must align with that design choice.
- `polaris_is_mmio()` relies on simple range checks, so incorrect mapping bases would misclassify accesses.

## Test/build signals
- Validation is by successful build and by dense-space PCI/device I/O working on Polaris-based machines.
