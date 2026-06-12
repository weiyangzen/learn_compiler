# Research: sources/linux/arch/mips/cavium-octeon/executive/cvmx-spi.c

## Purpose
Provides the lower-level SPI4 bring-up state machine used by helper code: reset/BIST, calendar programming, clock detection, training, calendar synchronization, and final interface-up handling.

## Important APIs/Data Structures
- Callback infrastructure: `cvmx_spi_callbacks_t cvmx_spi_callbacks`, `cvmx_spi_get_callbacks()`, and `cvmx_spi_set_callbacks()`.
- Sequence drivers: `cvmx_spi_start_interface()` and `cvmx_spi_restart_interface()`.
- Default callback implementations: `cvmx_spi_reset_cb()`, `cvmx_spi_calendar_setup_cb()`, `cvmx_spi_clock_detect_cb()`, `cvmx_spi_training_cb()`, `cvmx_spi_calendar_sync_cb()`, and `cvmx_spi_interface_up_cb()`.
- `INVOKE_CB` macro short-circuits startup on any callback failure.

## Control Flow
Start and restart first reject non-CN38XX/CN58XX chips, then execute the callback pipeline in order. Reset disables interrupt masks, runs SPI BIST, clears calendar-table parity state, restores masks, positions the clock delay, resets the receive DLL, and enables deskew/training support. Calendar setup programs separate SRX and STX calendar tables and associated STAT/DAT control registers based on duplex mode and port count. Clock detection waits for a long run of TsClk and RsClk transitions within the caller-supplied timeout. Training enables training clocks and status handling, clears the boot bit, then waits for enough receive training events. Calendar sync enables the RX interface to send calendar data and waits for TX-side calendar synchronization. Interface-up finally enables the SRX/STX interfaces and programs very large GMX frame limits suitable for SPI traffic.

## Dependencies
Depends on sysinfo clock rate, SPI/SPX/STX/SRX/GMX CSR definitions, and model checks. Higher-level code may replace the default callbacks with board-specific ones.

## Integration Points
`cvmx-helper-spi.c` uses `cvmx_spi_start_interface()` during interface enable. Boards can override parts of the sequence through the callback API without rewriting the entire SPI core.

## Risks
The sequence is timing-sensitive and assumes the remote end is behaving according to SPI4 conventions. Several waits use long busy loops and fixed event counts. Returning success from the sequence still depends on external clock presence and remote calendar/training behavior.

## Test/Build Signals
This file provides the richest runtime logging in the SPI path, with `cvmx_dprintf()` messages for restart, clock waits, training waits, BIST failures, timeout conditions, and interface-up notifications. Those messages are the primary diagnostic signal when SPI bring-up fails.
