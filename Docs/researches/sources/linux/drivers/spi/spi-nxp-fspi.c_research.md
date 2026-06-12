# Research: sources/linux/drivers/spi/spi-nxp-fspi.c

## Purpose

This file implements the NXP FlexSPI controller driver for SPI-MEM devices. It supports multiple NXP SoC variants, dynamic LUT generation per operation, IP-command and AHB-mapped reads, DTR/octal handling where supported, runtime PM, and SoC errata/quirk handling.

## Important APIs/Data Structures

`struct nxp_fspi_devtype_data` captures FIFO sizes, AHB buffer size, quirks, LUT count, and controller register endianness for each compatible. `struct nxp_fspi` stores register base, memory-map resource address/size and active ioremap window, clocks, completion, devtype data, operation mutex, selected chip, mode flags, previous operation rate, and maximum device output rate.

The SPI-MEM hooks are `nxp_fspi_mem_ops`: `adjust_op_size`, `supports_op`, `exec_op`, and `get_name`. Capabilities are split between DTR-capable and DTR-disabled variants. Core helpers include endian-aware `fspi_readl()`/`fspi_writel()`, `nxp_fspi_prepare_lut()`, `nxp_fspi_select_mem()`, `nxp_fspi_read_ahb()`, `nxp_fspi_fill_txfifo()`, `nxp_fspi_read_rxfifo()`, `nxp_fspi_do_op()`, `nxp_fspi_default_setup()`, and clock/DLL setup helpers.

## Control Flow

Probe allocates a SPI host, maps the controller register resource and memory-mapped flash resource, obtains OF clocks when applicable, enables runtime PM, powers the controller, clears pending interrupts, runs default hardware setup, releases the runtime PM reference, requests IRQ, initializes the mutex, configures chip-select count and SPI-MEM hooks/caps, registers cleanup action, and registers the controller.

`supports_op` validates bus widths 1/2/4/8, address length up to four bytes, address range inside assigned memory map, dummy cycles up to 64, and data lengths against FIFO/AHB constraints. `adjust_op_size` caps writes to TX FIFO and reads to AHB buffer or aligned RX FIFO sizes, with stricter RX FIFO caps for IP-only variants.

`exec_op` serializes with a mutex, powers the controller, waits for arbitration idle, selects/reconfigures the target memory and clock if CS/DTR/rate changed, prepares the final LUT entry for the exact SPI-MEM operation, then uses AHB mapped reads for large reads unless IP-only quirk applies. Other operations fill TX FIFO when needed and trigger an IP command sequence, waiting for the IPCMDDONE interrupt and reading RX FIFO for data-in operations. Every operation invalidates the AHB buffer afterward and releases runtime PM.

Default setup sets a safe 20 MHz root clock, applies LS1028A erratum checks under the LX2160A compatible, resets/disables/enables the module, configures DLL override, disables same-device mode, sets AHB prefetch/buffer registers, initializes chip-select timing and LUT sequence IDs, marks no selected target, and enables command-done interrupts.

## Dependencies

The driver depends on SPI-MEM, platform OF and optional ACPI probing, clocks, runtime/system PM, pinctrl PM, completions/IRQs, mutex guards, syscon/regmap and SoC matching for errata, IO remapping, and endian-aware MMIO accessors.

## Integration Points

OF compatibles include `nxp,lx2160a-fspi`, `nxp,imx8mm-fspi`, `nxp,imx8mp-fspi`, `nxp,imx8qxp-fspi`, `nxp,imx8dxl-fspi`, and `nxp,imx8ulp-fspi`; ACPI ID `NXP0009` maps to LX2160A data. The controller advertises four chip selects, dual/quad/octal RX/TX mode bits, SPI-MEM per-operation frequency, and DTR unless the devtype quirk disables it. `get_name` derives flash names from the controller device and chip select.

## Risks

LUT programming is regenerated for every operation and uses the last LUT slot, so any mismatch between op template and data length can break commands. DTR mode is limited to fully DTR command/address/dummy/data and changes RX sample clock source plus clock rate scaling. Large reads use transient ioremap windows and must be invalidated after writes/erases; IP-only errata paths avoid AHB reads. Runtime PM and clock reconfiguration occur inside every operation. Endianness is devtype-specific, so adding new SoCs requires correct `little_endian` data. Address range checks reject operations beyond the assigned controller memory map.

## Test/Build Signals

Build requires SPI-MEM, platform OF or ACPI, clocks, PM, IRQ, regmap/syscon, and SoC device support for errata builds. Runtime signals include successful default setup, IPCMDDONE interrupts, no `DLL lock failed` warnings under high-speed use, correct AHB reads for large aligned transfers, IP fallback on quirked SoCs, DTR enable/disable behavior by compatible, and suspend/resume reinitializing the controller when `FSPI_NEED_INIT` is set.
