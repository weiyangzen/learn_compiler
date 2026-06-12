# Research: sources/linux/drivers/mtd/hyperbus/Kconfig

## Purpose
This Kconfig file defines the HyperBus MTD framework option and two controller-driver options: TI AM65x HBMC and Renesas RPC-IF HyperBus.

## Important APIs/Data Structures
- `menuconfig MTD_HYPERBUS` enables the shared HyperBus framework.
- `config HBMC_AM654` selects the TI AM65x HyperBus controller driver.
- `config RPCIF_HYPERBUS` selects the Renesas RPC-IF HyperBus driver.
- Dependency/select relationships pull in CFI, mapping, bus-width, and controller-specific prerequisites.

## Control Flow
There is no runtime control flow. Build-time configuration first exposes the parent menu when `HAS_IOMEM` is available, then conditionally exposes controller options inside `if MTD_HYPERBUS`.

## Dependencies
- `MTD_HYPERBUS` depends on `HAS_IOMEM` and selects `MTD_CFI`, `MTD_MAP_BANK_WIDTH_2`, `MTD_CFI_AMDSTD`, and `MTD_COMPLEX_MAPPINGS`.
- `HBMC_AM654` depends on `ARCH_K3 || COMPILE_TEST`, selects `MULTIPLEXER`, and implies `MUX_MMIO`.
- `RPCIF_HYPERBUS` depends on `RENESAS_RPCIF` and `MTD_CFI_BE_BYTE_SWAP`.

## Integration Points
- Controls which objects in the HyperBus Makefile are built.
- Ensures HyperFlash probing has the CFI and map infrastructure required by `hyperbus-core.c`.
- Gates SoC-specific drivers behind their architecture/controller prerequisites.

## Risks
- Missing selected CFI/map options would break HyperFlash probing, so the parent option carries several selects.
- `RPCIF_HYPERBUS` requires byte-swap support; wrong endianness configuration would affect CFI access.
- Controller options are useless unless the parent framework is enabled.

## Test/Build Signals
- Kconfig visibility and generated `.config` entries determine whether `hyperbus-core.o`, `hbmc-am654.o`, and `rpc-if.o` are built.
- `COMPILE_TEST` allows build coverage of the TI driver away from target hardware.
