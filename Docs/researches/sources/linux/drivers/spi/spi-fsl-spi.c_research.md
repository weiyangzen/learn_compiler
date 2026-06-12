# Research: sources/linux/drivers/spi/spi-fsl-spi.c

## Purpose
`spi-fsl-spi.c` is the main legacy Freescale MPC8xxx SPI controller driver, with support for CPU-driven transfers, CPM/QE buffer-descriptor transfers through `spi-fsl-cpm.c`, GRLIB-compatible variants, OF probing, and one legacy platform-driver path.

## Important APIs/Data Structures
The main private state is `struct mpc8xxx_spi` from `spi-fsl-lib.h`. Per-device state is `struct spi_mpc8xxx_cs`, which caches RX/TX helpers, shifts, and the hardware mode register. `struct fsl_spi_reg` from `spi-fsl-spi.h` defines the register block. Local match data distinguishes native Freescale and GRLIB variants.

## Control Flow
OF probe first creates platform data through `of_mpc8xxx_spi_probe()`, handles optional boot chip-select register mapping, counts GPIO chip selects, maps resources, gets IRQ, and calls the common probe. Common probe allocates a host, initializes shared fields, installs setup/cleanup/prepare/transfer/unprepare callbacks, initializes CPM if selected, maps registers, applies GRLIB capability detection, configures bits-per-word support, requests IRQ, resets hardware registers, enables the SPI controller, and registers the host.

Setup allocates CS state, folds SPI mode bits into SPMODE, computes speed and word length in `fsl_spi_setup_transfer()`, applies CPU-mode buffer helper/shift quirks, and changes hardware mode with interrupts locally disabled. Message preparation rejects mid-message speed changes, optimizes large CPU-mode byte transfers to 16/32-bit words, and normalizes CPM word handling. Transfers run either CPM BD mode or CPU mode. CPU mode writes one word, waits for RX interrupts, reads before writing the next word, and completes when count reaches zero.

## Dependencies
The driver depends on OF resources, GPIO descriptors, IRQs, SPI core and bitbang headers, Freescale platform data, optional `CONFIG_FSL_SOC`, `spi-fsl-lib`, `spi-fsl-cpm`, and register definitions in `spi-fsl-spi.h`.

## Integration Points
OF compatibles are `fsl,spi` and `aeroflexgaisler,spictrl`. The driver calls the CPM helper layer when mode flags require it, and exports no symbols itself. Chip select may be GPIO-backed, GRLIB native via `slvsel`, a boot-select register, or effectively hardwired.

## Risks
The code mutates `t->bits_per_word` during prepare for optimization and CPM compatibility, which can surprise assumptions outside this driver. CPU-mode waits indefinitely on completion, so missing interrupts hang transfer progress. CPM mode rejects LSB-first transfers with word sizes above 8. GRLIB capability parsing changes native chip-select count and max word length. Boot chip-select mapping has manual ioremap lifetime concerns on probe failures.

## Test/Build Signals
Build should cover OF-only and `CONFIG_MPC832x_RDB` legacy paths, plus GRLIB and CPM modes. Runtime signs include `"at MMIO ... CPU/QE/CPM mode"` logs, no IRQ stalls, and correct mode restoration after messages. Tests should cover speed-change rejection, large-transfer word-size optimization, CPOL/CPHA/LSB/loop modes, GPIO/native/boot chip selects, GRLIB capability limits, CPM mode, and remove cleanup.
