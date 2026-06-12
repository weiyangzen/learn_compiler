# Research: sources/linux/drivers/i2c/busses/i2c-cpm.c

## Purpose
This file implements an I2C adapter driver for Freescale CPM1/CPM2 communication processors. It exposes CPM I2C hardware through the Linux `i2c_adapter` interface and uses CPM parameter RAM, buffer descriptors, DMA-coherent TX/RX buffers, and CPM commands to execute master-mode I2C transfers.

## Important APIs/Data Structures
The central state is `struct cpm_i2c`, which holds the platform device, adapter, CPM version, IRQ, CPM command code, mapped `struct i2c_reg`, parameter RAM `struct i2c_ram`, buffer descriptor rings, DMA buffers, and a wait queue. `struct i2c_ram` mirrors CPM I2C parameter RAM, while `struct i2c_reg` maps controller registers. The adapter uses `cpm_i2c_algo` with `.xfer = cpm_i2c_xfer` and `cpm_i2c_quirks` limiting transfers to four messages and 513-byte reads/writes.

## Control Flow
`cpm_i2c_probe()` allocates `struct cpm_i2c`, clones static `cpm_ops`, attaches OF metadata, calls `cpm_i2c_setup()`, and registers a numbered adapter. Setup maps parameter RAM and registers, parses `fsl,cpm-command`, optional class/index/frequency properties, allocates DPRAM buffer descriptors and coherent buffers, initializes parameter RAM, programs the baud generator, and disables interrupts. `cpm_i2c_xfer()` rewinds descriptor pointers, prepares all messages with `cpm_i2c_parse_message()`, enables interrupts, starts transfer, waits per message on `i2c_wait`, and validates descriptors with `cpm_i2c_check_message()`. Errors force-close the CPM receiver and clear interrupts. Removal unregisters the adapter and frees IRQ, DMA buffers, DPRAM, and mappings.

## Dependencies
The driver depends on Linux I2C core, OF platform matching, IRQ APIs, DMA coherent allocation, Freescale CPM/MURAM helpers (`cpm_muram_alloc`, `cpm_muram_addr`, `cpm_command`), and `get_brgfreq()` from Freescale SoC support. It binds `fsl,cpm1-i2c` and `fsl,cpm2-i2c`.

## Integration Points
Integration happens through `module_platform_driver(cpm_i2c_driver)`, OF properties, `i2c_add_numbered_adapter()`, and the standard I2C transfer API. CPM1 may use existing parameter RAM or a microcode relocation pointer; CPM2 allocates parameter RAM in MURAM.

## Risks
Risk is concentrated around descriptor state, DMA buffer alignment, CPM version-specific parameter RAM handling, and timeout/error recovery. The code uses a fixed four-buffer-descriptor limit, silently couples write size to `CPM_MAX_READ`, and relies on device tree properties being exactly present. Timeout recovery closes RX descriptors but may leave hardware state sensitive to old CPU errata if `I2C_CHIP_ERRATA` is enabled.

## Test/Build Signals
Build coverage comes from compiling the driver with CPM/Freescale platform support and I2C enabled. Runtime signals include successful OF probe, IRQ delivery from `cpm_i2c_interrupt()`, adapter registration, transfers returning `num`, and error paths reporting NAK, underrun, collision, overrun, or timeout diagnostics.
