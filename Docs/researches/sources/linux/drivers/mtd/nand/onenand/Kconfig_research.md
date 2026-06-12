# Research: sources/linux/drivers/mtd/nand/onenand/Kconfig

## Purpose

This Kconfig file defines OneNAND device support and board/controller-specific OneNAND options under the NAND subsystem.

## Important APIs/Data Structures

- `menuconfig MTD_ONENAND` is the top-level tristate for OneNAND support and depends on `HAS_IOMEM`.
- `MTD_ONENAND_VERIFY_WRITE` enables post-write verification.
- `MTD_ONENAND_GENERIC` selects the generic platform-device glue driver.
- `MTD_ONENAND_OMAP2` selects OMAP2/OMAP3 GPMC-based support and depends on OF and OMAP GPMC.
- `MTD_ONENAND_SAMSUNG` selects Samsung SoC support.
- `MTD_ONENAND_OTP` enables one-time-programmable area operations.
- `MTD_ONENAND_2X_PROGRAM` enables two-plane 2X programming support for supported chips.

## Control Flow

- When `MTD_ONENAND` is disabled, all nested OneNAND options are hidden.
- Enabling `MTD_ONENAND_GENERIC`, `OMAP2`, or `SAMSUNG` selects board/controller-specific object files through the OneNAND Makefile.
- Optional verification, OTP, and 2X program symbols alter capabilities in the core OneNAND implementation outside this listed file.

## Dependencies

- Depends on MMIO capability via `HAS_IOMEM`.
- OMAP support depends on `ARCH_OMAP2 || ARCH_OMAP3 || (COMPILE_TEST && ARM)`, OF, and `OMAP_GPMC`.
- Samsung support depends on `ARCH_S3C64XX || ARCH_S5PV210 || COMPILE_TEST`.
- The Makefile consumes these symbols to build core and glue objects.

## Integration Points

- The generic platform driver is implemented by `generic.c` in this same directory.
- Platform data or controller-specific drivers provide partitions and hardware access details.
- OTP and 2X-program configuration must match chip capabilities and filesystem expectations.

## Risks

- OneNAND support requires MMIO resources; enabling symbols without platform data or device-tree/controller support will not create usable devices.
- Verify-write adds safety at the cost of extra reads and latency.
- 2X program changes effective page and block assumptions and must be used only with supported chips.

## Test/Build Signals

- Build signal: `CONFIG_MTD_ONENAND=m/y` should build `onenand.o`; enabling generic, OMAP, or Samsung options should build their glue objects.
- Configuration signal: OMAP and Samsung options should be available under native architectures or `COMPILE_TEST`.
- Runtime signal: OTP and 2X program support require hardware-specific tests beyond configuration coverage.
