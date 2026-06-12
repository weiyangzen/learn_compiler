# Research: sources/linux/drivers/mmc/host/meson-mx-sdhc-mmc.c

## Purpose
This file implements the Meson6/Meson8/Meson8b/Meson8m2 SDHC host driver. It handles controller reset, register setup, derived clocks, DMA mapping, command launch, threaded IRQ completion, response reading, tuning, card-busy checks, and SoC-specific PDMA/FIFO workarounds.

## Important APIs/Data Structures
- `struct meson_mx_sdhc_data` supplies SoC hooks for hardware init, PDMA setup, optional wait-before-send, and hardware-versus-software FIFO flush behavior.
- `struct meson_mx_sdhc_host` stores MMC/request/command state, sticky error, regmap, peripheral and SD clocks, bulk clocks, and selected platform hooks.
- `meson_mx_sdhc_ops` exports request, IOS, card-busy, tuning, card-detect, and write-protect operations.
- Helper paths include `meson_mx_sdhc_start_cmd()`, `meson_mx_sdhc_irq_thread()`, `meson_mx_sdhc_execute_tuning()`, and variant init/PDMA helpers for Meson8 and Meson8m2.

## Control Flow
Probe allocates the MMC host, selects platform data, maps MMIO, initializes regmap, enables `pclk`, resets and initializes hardware, registers the SDHC clock controller, configures regulators and MMC limits, parses DT, requests a threaded IRQ, and registers the host. A request maps DMA for data, stores the request, and starts the command. Command launch builds interrupt masks and the SEND register from response/data flags, programs DMA address and block length, waits for command-ready state, applies variant PDMA setup and optional pre-send waits, then writes SEND. The hard IRQ records command/data errors and wakes the thread. The thread unmaps DMA, flushes RX FIFO when needed, records bytes transferred, waits for command readiness, reads response words through the PDMA response window, resets on serious errors or clears FIFOs after data transfers, disables IRQs, and completes the request.

## Dependencies
- Linux MMC host/core, SDIO command definitions, slot GPIO, DMA mapping, regmap, regulators, clocks, common clock helper from `meson-mx-sdhc-clkc.c`, platform/OF, and I/O polling APIs.
- Register definitions and clock registration API come from `meson-mx-sdhc.h`.
- SoC selection comes from OF compatibles for `amlogic,meson8-sdhc`, `meson8b-sdhc`, and `meson8m2-sdhc`.

## Integration Points
- Uses `meson_mx_sdhc_register_clkc()` to create the internal clock tree and manages its four gates through `clk_bulk_data`.
- MMC core entry points are `mmc_host_ops`; GPIO helpers provide CD/WP.
- Regulator OCR and `mmc_of_parse()` supply power, bus-width, and capability configuration.
- Tuning integrates with `mmc_send_tuning()` by scanning RX clock phase windows in `MESON_SDHC_CLK2`.

## Risks
- `host->error` is sticky across IOS/request paths; failed clock or regulator setup blocks later requests until overwritten by successful setup.
- DMA mapping assumes a single DMA address from `cmd->data->sg` while the host limits request size but does not store returned SG count.
- FIFO clearing and manual flush sequences are based on BSP behavior and comments note they prevent otherwise unexplained data corruption.
- Meson8 and Meson8m2 differ in hardware flush behavior; using the wrong compatible can choose the wrong completion interrupt and PDMA setup.
- Tuning falls back to the original phase when no valid window is found and returns `-EIO`, so high-speed modes depend on robust phase detection.

## Test/Build Signals
- Build coverage requires the shared Meson SDHC header/helper, regmap, DMA mapping, clock framework, MMC, regulator, and OF/platform support.
- Runtime signals include command-ready polling warnings, ESTA/TXFIFO wait warnings, CMD error debug logs with ISTA values, tuning debug output, and FIFO-clear warnings.
