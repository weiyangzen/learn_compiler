# Research: sources/linux/drivers/of/Kconfig

## Purpose
Defines the Kconfig selection surface for Linux Device Tree/Open Firmware infrastructure.

## Important APIs/data structures
Key symbols include `OF`, `OF_UNITTEST`, `OF_KUNIT_TEST`, `OF_ALL_DTBS`, `OF_FLATTREE`, `OF_EARLY_FLATTREE`, `OF_DYNAMIC`, `OF_ADDRESS`, `OF_IRQ`, `OF_RESERVED_MEM`, `OF_RESOLVE`, `OF_OVERLAY`, and `OF_NUMA`.

## Control flow
The menu enables dependent features only inside `if OF`. Some symbols are user-visible test or overlay options; others are default-selected infrastructure gates. `OF_ADDRESS` defaults on for non-SPARC systems with I/O memory or UML.

## Dependencies
Depends on generic kernel Kconfig symbols such as `KUNIT`, `COMPILE_TEST`, `DTC`, `LIBFDT`, `CRC32`, `IRQ_DOMAIN`, architecture exclusions, and DMA/IOMEM availability.

## Integration points
Controls compilation of files in `drivers/of/Makefile`, including `address.o` through `CONFIG_OF_ADDRESS` and test data through unit/KUnit options.

## Risks
Enabling runtime unit tests is explicitly unsafe for normal kernels and taints the kernel. Overlay and dynamic DT support expand mutation surface. Architecture default conditions determine whether OF address translation is available.

## Test/build signals
Build signals are object inclusion/exclusion via Makefile conditionals and Kconfig dependency resolution; test options produce boot-time OF unittest output or KUnit suites.
