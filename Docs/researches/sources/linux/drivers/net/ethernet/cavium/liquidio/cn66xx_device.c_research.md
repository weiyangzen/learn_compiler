# Research: sources/linux/drivers/net/ethernet/cavium/liquidio/cn66xx_device.c

## Purpose
This file implements common CN6XXX LiquidIO hardware operations plus CN66XX-specific setup. It handles soft reset, PCIe error/MPS/MRRS programming, coprocessor clock and interrupt tick conversion, global IQ/OQ configuration, per-queue register setup, IO queue enable/disable, BAR1 windows, interrupt processing, register pointer setup, and CN66XX config validation.

## Important APIs/Data Structures
- `struct octeon_cn6xxx` is used through `oct->chip` for interrupt register pointers, interrupt mask, configuration, and a lock protecting DROQ interrupt enable registers.
- Exported/setup functions include `lio_setup_cn66xx_octeon_device()` and shared CN6XXX helpers declared in `cn66xx_device.h`.
- Queue setup works with `struct octeon_instr_queue` and `struct octeon_droq` to program ring base addresses, sizes, doorbells, instruction counters, packet-sent, and packet-credit registers.
- Interrupt handling uses `oct->int_status`, `oct->droq_intr`, CN6XXX interrupt masks, and DROQ polling state.

## Control Flow
- `lio_setup_cn66xx_octeon_device()` maps BAR0/BAR1, initializes the DROQ interrupt lock, installs operation callbacks in `oct->fn_list`, sets register addresses, loads the `LIO_210SV` config, and records coprocessor clock rate.
- `lio_cn6xxx_soft_reset()` enables BIST, writes scratch state, triggers soft reset, delays, and validates reset by checking scratch clearing.
- `lio_cn6xxx_setup_device_regs()` programs PCIe MPS/MRRS, enables error reporting, configures global input/output packet registers, applies CN66XX packet-control settings, and sets an SLI window timeout.
- Queue enable/disable updates IQ/OQ enable and instruction-size masks, polls reset indication registers, clears doorbells/credits, and clears packet count/time interrupts.
- `lio_cn6xxx_process_interrupt_regs()` reads the interrupt summary, filters spurious/all-ones reads, reports errors, processes DROQ packet interrupts, records DMA-force bits, and clears handled interrupt sources.

## Dependencies
- LiquidIO common, IQ/DROQ, response manager, Octeon device, main, CN66XX register, and CN66XX device headers.
- PCI config-space access, MMIO CSR helpers, BAR mapping helpers, spinlocks, scheduling timeouts, and netdevice logging.
- Configuration macros such as `CFG_GET_IQ_MAX_Q`, `CFG_GET_OQ_MAX_Q`, `CFG_GET_OQ_INTR_TIME`, and `CHIP_CONF`.

## Integration Points
- CN66XX setup populates `oct->fn_list`, making this file the chip-adaptation layer between LiquidIO core logic and CN66XX hardware registers.
- CN68XX code reuses many exported CN6XXX helpers for queue setup, interrupts, BAR1 windows, and global input/output programming.
- DROQ interrupt processing integrates with core receive scheduling by setting `oct->droq_intr` and `OCT_DEV_INTR_PKT_DATA`.

## Risks
- The CN6XXX instruction count register can roll over; `lio_cn6xxx_update_read_index()` relies on `reset_instr_cnt` captured during IQ setup.
- Queue disable uses XOR to clear enabled bits; incorrect `io_qmask` state could toggle bits unexpectedly.
- Per-DROQ interrupt disabling is protected by `lock_for_droq_int_enb_reg`; bypassing the lock risks corrupting shared interrupt enable registers.
- PCIe MPS/MRRS settings are mirrored into device-side registers and must remain consistent.

## Test/Build Signals
- Build signals require LiquidIO core compilation and exported CN6XXX symbols resolving for CN66XX and CN68XX users.
- Runtime signals include successful BAR mapping, reset completion, config selection, queue setup, interrupt summary processing, DROQ packet detection, BAR1 window access, and config validation failures for invalid queue or interrupt parameters.
