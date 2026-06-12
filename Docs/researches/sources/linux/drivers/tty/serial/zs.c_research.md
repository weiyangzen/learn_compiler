# Research: sources/linux/drivers/tty/serial/zs.c

## Purpose
Implements the DECstation IOASIC Zilog Z85C30 SCC serial driver. It exposes up to four `ttyS` serial-core ports from two SCC chips, handles the DECstation-specific modem-signal wiring between channel A and B, supports console output, and programs the Z85C30 register set defined in `zs.h`.

## Important APIs/Data Structures
The driver uses global `zs_sccs[ZS_NUM_SCCS]`, where each `struct zs_scc` owns two `struct zs_port` channels, a chip lock, IRQ guard, and initialization flag. `struct zs_port` stores cached Z85C30 write registers, break state, TX stopped state, clock mode, modem state, and the embedded `uart_port`. Core helpers include `read_zsreg()`, `write_zsreg()`, `read_zsdata()`, `write_zsdata()`, `load_zsregs()`, `zs_receive_chars()`, `zs_raw_transmit_chars()`, `zs_status_handle()`, `zs_interrupt()`, `zs_set_termios()`, `zs_probe_sccs()`, and console helpers.

## Control Flow
Initialization probes DECstation interrupt/resource tables for SCC0/SCC1, initializes per-chip locks and per-channel `uart_port` fields, registers `zs_reg`, then adds each discovered port. `zs_config_port()` requests and maps each channel region, sets type `PORT_ZS`, and resets/loads registers. Startup uses an atomic guard so the shared SCC IRQ is requested once per chip, drains receive data, resets error/TX/ext status, enables RX/TX/ext interrupts, records modem and break state, and marks TX stopped.

The interrupt handler reads RR3 from channel A, loops while pending bits remain, prioritizes RX for B then A, external status for B then A, and TX for B then A. RX reads up to 16 characters, accounts parity/frame/overrun/break/SysRq status, resets error indications, and inserts tty characters. TX sends `x_char` or kfifo data through the one-byte transmit buffer and stops TX when empty. Status handling maps the unusual DECstation wiring into CTS/CAR/RNG/DSR deltas and wakes serial-core modem waiters.

## Dependencies
Depends on Linux serial core, tty flip buffers, console/sysrq support, MMIO resource management, IRQ handling, DECstation platform headers (`asm/dec/interrupts.h`, `ioasic_addrs.h`, `system.h`), and local register/state definitions from `zs.h`.

## Integration Points
Registers as `serial_zs` using standard `ttyS` major/minor base `TTY_MAJOR`/64 and optional `CONFIG_SERIAL_ZS_CONSOLE`. Console setup maps and resets the port early, then uses `uart_set_options()`. Probe integrates with DECstation globals `dec_interrupt[]` and `dec_kn_slot_base` to find SCC resources rather than using platform devices or OF.

## Risks
Hardware access requires strict recovery delays and register-pointer sequencing; missing locks or delays can corrupt SCC programming. Channel A and B are coupled for modem signals, so changes to B-side modem handling modify A-side registers. The shared IRQ guard must stay balanced across channel startup/shutdown. `zs_pm()` writes hardware without taking `zlock`, unlike most register writes in the driver. Fixed `ZS_NUM_SCCS` limits scalability and assumes DECstation IOASIC layout.

## Test/Build Signals
Build is MIPS DECstation/platform dependent and requires `zs.h`. Runtime signals include probe finding SCC interrupts, `ttyS` ports added for each channel, console output if configured, correct RX/TX interrupts, break/SysRq behavior, modem delta handling on channel B, termios baud/format changes through BRG registers, and clean module exit removing ports in reverse order.
