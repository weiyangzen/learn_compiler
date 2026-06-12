# Research: sources/linux/include/linux/via-core.h

## Purpose
Declares shared VIA framebuffer core structures, register constants, interrupt bits, DMA helpers, port configuration, and low-level VGA register accessors. It supports VIA display hardware drivers.

## Important APIs/Data Structures
Important types include `via_port_type`, `via_port_mode`, `viafb_i2c_adap`, `via_port_cfg`, `viafb_pm_hooks`, and `viafb_dev`. APIs register PM hooks, enable/disable interrupts, request/release DMA, perform DMA copy, and read/write indexed VGA registers and miscellaneous register masks.

## Control Flow
The VIA framebuffer driver initializes device state, configures ports and I2C adapters, registers PM hooks, manipulates register fields through helpers, enables interrupts, and optionally uses DMA for framebuffer transfers. Interrupt and DMA constants define how the driver programs hardware blocks.

## Dependencies
Includes types, I/O, spinlock, and PCI headers. It depends on VIA framebuffer implementation, PCI device access, MMIO, scatterlists for DMA copy, and I2C definitions from companion headers.

## Integration Points
Used by VIA framebuffer display, I2C/DDC, power management, interrupt, and DMA code. `via_i2c.h` and `via.h` complement it with I2C and chipset-specific constants.

## Risks
Register constants directly program hardware; wrong masks can corrupt display state or DMA. Indexed VGA register access must preserve unrelated bits. DMA operations need resource ownership and correct scatterlist bounds. Legacy hardware paths may lack modern runtime coverage.

## Test/Build Signals
Build signals are VIA framebuffer driver builds. Runtime validation includes display mode setup, port routing, DDC/I2C, interrupt handling, suspend/resume hooks, DMA copy, and register mask read-modify-write behavior.
