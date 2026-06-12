# Research: sources/linux/drivers/soc/samsung/exynos5422-asv.h

## Purpose
This header declares the Exynos5422 ASV subsystem identifiers and the initialization entry point used by the Exynos ASV core. It also provides a disabled-build stub so callers can compile when Exynos5422 ARM ASV support is not selected.

## Important APIs/data structures
The anonymous enum defines `EXYNOS_ASV_SUBSYS_ID_ARM`, `EXYNOS_ASV_SUBSYS_ID_KFC`, and `EXYNOS_ASV_SUBSYS_ID_MAX`, which index the `struct exynos_asv` subsystem array. `exynos5422_asv_init(struct exynos_asv *asv)` is declared when `CONFIG_EXYNOS_ASV_ARM` is enabled; otherwise an inline stub returns `-ENOTSUPP`.

## Control flow
There is no runtime control flow in the header beyond compile-time conditional selection. Consumers call `exynos5422_asv_init()`, and the compiler either links to the implementation in `exynos5422-asv.c` or inlines the unsupported error path.

## Dependencies
The header depends only on `linux/errno.h` for `-ENOTSUPP` and a forward declaration of `struct exynos_asv`. It avoids including the full ASV core header, reducing compile-time coupling.

## Integration points
The enum values must stay aligned with how `exynos5422-asv.c` populates `asv->subsys[]` and how any core ASV code sizes or iterates the subsystem array.

## Risks
Changing enum order would silently remap ARM/KFC cluster data. The stub return value is useful for optional support, but callers must handle `-ENOTSUPP` rather than assuming ASV setup always exists.

## Test/build signals
Compile both `CONFIG_EXYNOS_ASV_ARM=y` and disabled configurations. Enabled builds should resolve the exported implementation; disabled builds should compile callers against the inline stub and follow the unsupported path cleanly.
