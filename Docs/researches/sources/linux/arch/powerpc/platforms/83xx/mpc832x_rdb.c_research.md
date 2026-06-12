# Research: sources/linux/arch/powerpc/platforms/83xx/mpc832x_rdb.c

## Purpose
This board file supports the MPC832x RDB board. Beyond generic 83xx setup, it optionally configures QE `par_io` resources and bootstraps an SPI/MMC slot path when device tree data still uses legacy conventions.

## Important APIs/Data Structures
Important helpers are `of_fsl_spi_probe()`, `fsl_spi_init()`, `mpc83xx_spi_cs_control()`, `mpc832x_spi_init()`, and `mpc832x_rdb_setup_arch()`. `mpc832x_spi_boardinfo` describes the legacy `mmc_spi` device.

## Control Flow
Under `CONFIG_QUICC_ENGINE`, a machine initcall runs `mpc832x_spi_init()`, which configures `par_io` pins, checks whether DT already provides an `mmc-spi-slot`, and otherwise instantiates an `mpc83xx_spi` platform device and registers board info for an MMC-over-SPI device. Board setup runs generic 83xx setup and initializes/configures `par_io` UCC nodes if present.

## Dependencies
Depends on QUICC Engine/par_io support, SPI core, MMC-over-SPI support, OF address/IRQ lookup, and common 83xx platform services.

## Integration Points
Integrates with legacy DTs lacking explicit `mmc-spi-slot` children by creating the needed SPI controller/platform devices from board code. Normal machine hooks reuse generic 83xx PCI/IPIC/restart/time paths.

## Risks
Legacy board-data synthesis increases complexity and depends on hardcoded bus numbers and pin choices. The SPI probe helper walks DT nodes manually and can partially succeed across multiple controllers.

## Test/Build Signals
Build signals are conditional QUICC Engine/SPI/MMC linkage and machine registration. Runtime signals include successful `par_io` setup and SPI/MMC device registration on legacy device trees.
