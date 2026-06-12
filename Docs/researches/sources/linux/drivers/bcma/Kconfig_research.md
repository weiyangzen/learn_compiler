# Research: sources/linux/drivers/bcma/Kconfig

## Purpose

This `Kconfig` file defines the configuration surface for the Broadcom specific AMBA (`BCMA`) bus subsystem. It selects which host interfaces and per-core support drivers are compiled, and it captures the dependency structure between the BCMA core and optional flash, PCI, MIPS, GMAC, and GPIO support.

## Important APIs/Data Structures

- `menuconfig BCMA` is the top-level bus driver switch.
- Host-interface symbols:
  - `BCMA_HOST_PCI`
  - `BCMA_HOST_SOC`
- Core-driver symbols:
  - `BCMA_DRIVER_PCI`
  - `BCMA_DRIVER_PCI_HOSTMODE`
  - `BCMA_DRIVER_MIPS`
  - `BCMA_DRIVER_GMAC_CMN`
  - `BCMA_DRIVER_GPIO`
- Flash-related symbols:
  - `BCMA_PFLASH`
  - `BCMA_SFLASH`
  - `BCMA_NFLASH`
- `BCMA_DEBUG` enables extra logging.

## Control Flow

- Kconfig resolution first checks `BCMA_POSSIBLE` and host architecture capabilities (`HAS_IOMEM`, `HAS_DMA`).
- Enabling `BCMA` makes the subordinate symbols visible inside the `if BCMA` block.
- Dependencies express the expected topology: for example `BCMA_PFLASH` and `BCMA_NFLASH` depend on the MIPS driver, `BCMA_SFLASH` depends on `BCMA_HOST_SOC`, and PCI hostmode depends on a built-in BCMA/PCI/MIPS environment.

## Dependencies

- Relies on core architecture/build symbols such as `PCI`, `MIPS`, `HAS_IOMEM`, `HAS_DMA`, `GPIOLIB`, and `COMPILE_TEST`.
- Feeds the sibling `Makefile`, which turns selected options into concrete object files.

## Integration Points

- Controls whether the listed BCMA source files are compiled and linked.
- Encodes the intended relationship between the generic bus core and board-specific or host-specific features.

## Risks

- The dependency tree is nontrivial; enabling one feature without its intended host/core path may silently make the symbol unavailable.
- `default y` on some helpers reflects expected common builds, so configuration changes can widen or shrink the BCMA footprint quickly.

## Test/Build Signals

- Visibility and selectability of these symbols in Kconfig is the primary build signal.
- Successful BCMA builds depend on this file matching the object list in `sources/linux/drivers/bcma/Makefile`.
