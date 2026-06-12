# Research: sources/linux/drivers/mtd/devices/st_spi_fsm.c

## Purpose
This platform driver controls ST's Fast Sequence Mode SPI flash controller and exposes supported SPI NOR devices as MTD NOR flash. It builds controller micro-sequences for read, write, erase, status access, 32-bit addressing, quad-enable handling, and vendor-specific flash setup.

## Important APIs/Data Structures
- Register and instruction macros define the FSM hardware programming model.
- `struct stfsm_seq` is the packed hardware sequence image loaded into the controller.
- `struct stfsm` stores device/MMIO/clock state, MTD, flash info, lock, platform reset flags, FIFO delay, and prepared sequences.
- `struct seq_rw_config` describes candidate read/write commands, bus widths, mode cycles, and dummy cycles.
- `struct flash_info` and `flash_types[]` define supported JEDEC IDs, geometry, flags, max frequency, and optional vendor config hooks.
- MTD callbacks: `stfsm_mtd_read()`, `stfsm_mtd_write()`, and `stfsm_mtd_erase()`.

## Control Flow
Probe maps registers, enables the EMI clock, initializes the FSM, reads platform boot/reset settings, probes JEDEC ID, marks large chips as 32-bit-address devices, runs the vendor-specific or default sequence configurator, fills MTD geometry, and registers the device. Low-level operations load `stfsm_seq` structures into hardware, move data through the FIFO, wait for sequence idle, and poll flash status. Reads and writes split by 256-byte pages and handle FIFO alignment padding. Erase chooses chip erase for full-device requests or loops sector erase commands.

## Dependencies
- Platform device and OF compatible `"st,spi-fsm"`.
- Clock, regmap/syscon, MMIO, SPI NOR opcode definitions, and local `serial_flash_cmds.h`.
- MTD core and partition registration.
- Vendor-specific NOR behavior for Micron/Numonyx N25Q, Macronix MX25, Spansion S25FL, and Winbond W25Q families.

## Integration Points
- Uses device-tree properties `st,syscfg`, `st,boot-device-reg`, `st,boot-device-spi`, `st,reset-signal`, and `st,reset-por` to reduce boot-from-SPI reset hazards.
- Registers one MTD device named after the detected flash.
- Integrates with system suspend/resume by disabling and enabling the controller clock.

## Risks
- `stfsm_write()` clears S25FL error flags but still returns success even when `stfsm_wait_busy()` reports an error.
- 32-bit addressing policy is sensitive on boot-from-SPI systems; a warm reset during a non-default flash mode can prevent reboot.
- FIFO clearing relies on dummy JEDEC reads and assumes incomplete FIFO contents are byte-granular.
- Device support is table-driven and older than the generic SPI NOR core, so newer chips or SFDP-only features are absent.
- Some vendor sequences modify nonvolatile or sticky status/configuration bits such as quad enable and dummy cycle settings.

## Test/Build Signals
- Probe logs unrecognized JEDEC IDs, controller init failures, and detected flash geometry.
- Sequence wait timeouts and busy-wait timeouts emit device errors.
- Build requires MTD SPI NOR definitions and the local serial flash command header.
