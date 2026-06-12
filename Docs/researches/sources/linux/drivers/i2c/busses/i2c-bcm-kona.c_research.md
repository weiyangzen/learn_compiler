# Research: sources/linux/drivers/i2c/busses/i2c-bcm-kona.c

## Purpose
This file implements an I2C master adapter for Broadcom Kona BSC controllers, with FIFO-based reads/writes, explicit START/RESTART/STOP commands, 7-bit/10-bit addressing, and optional high-speed mode handshaking.

## Important APIs/Data Structures
- `struct bcm_kona_i2c_dev` stores MMIO base, IRQ, external clock, adapter, completion, and selected timing tables.
- `bcm_kona_i2c_send_cmd_to_ctrl()` emits controller commands.
- `bcm_kona_i2c_read_fifo()` and `bcm_kona_i2c_write_fifo()` chunk transfers through 64-byte FIFOs.
- `bcm_kona_i2c_do_addr()` sends 7-bit or 10-bit address phases.
- Timing tables `std_cfg_table` and `hs_cfg_table` encode supported bus speeds.

## Control Flow
Probe maps registers, obtains the external clock, sets it to the standard frequency, parses exact `clock-frequency`, configures timing/autosense/FIFO/interrupt state, requests a shared IRQ, idles the controller, disables pad and clocks, and registers the adapter. A transfer enables the clock and pads, sends START, optionally performs high-speed controller-code handshake and clock switch, iterates messages with restarts and address phases unless `I2C_M_NOSTART`, performs FIFO data transfer, sends STOP, returns to standard timing if needed, and disables hardware resources.

## Dependencies
Depends on OF platform binding `brcm,kona-i2c`, Linux clocks, IRQ/completion support, MMIO, and I2C core helpers for address formatting.

## Integration Points
Supports `I2C_FUNC_I2C`, SMBus emulation, 10-bit addressing, and `I2C_FUNC_NOSTART`. The external clock is rate-switched between 13 MHz and 104 MHz for high-speed mode. IRQ completion drives command and FIFO waits.

## Risks
Only exact supported bus rates are accepted: 100 kHz, 400 kHz, 1 MHz, and 3.4 MHz. FIFO write temporarily disables the IRQ while loading data. Error mapping often collapses to `-EREMOTEIO`, making diagnosis dependent on logs. High-speed mode requires correct ACK/NAK expectation for the controller code and clean rollback to standard timing.

## Test/Build Signals
Runtime validation should cover all configured bus speeds, 7-bit and 10-bit addressing, repeated starts, `I2C_M_NOSTART`, FIFO chunk boundaries, NAK handling, high-speed handshake, and probe/remove clock state.
