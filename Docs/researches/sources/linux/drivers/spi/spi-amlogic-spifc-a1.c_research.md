# Research: sources/linux/drivers/spi/spi-amlogic-spifc-a1.c

## Purpose
This driver implements the Amlogic A1 SPI flash controller as a `spi-mem` host. It programs the controller's user command/address/dummy/data registers and moves data through a 512-byte data buffer.

## Important APIs/Data Structures
- `struct amlogic_spifc_a1` stores the SPI controller, clock, device, MMIO base, and cached speed.
- Register macros describe AHB control, user control registers, data-buffer control/data, and timing fields.
- `amlogic_spifc_a1_mem_ops` provides `.exec_op` and `.adjust_op_size`.
- `amlogic_spifc_a1_mem_caps` advertises per-operation frequency support.

## Control Flow
Probe allocates a host, maps MMIO, enables the clock, initializes hardware timing and disables AHB request paths, enables runtime PM, fills `spi_controller` limits and memory hooks, and registers the controller. `exec_op` sets the requested clock, clears user registers, programs opcode, optional address, optional dummy cycles, then either reads, writes, or sends a command-only request. Reads and writes use the data buffer with auto-increment addressing and poll for request completion.

## Dependencies
The driver depends on platform/OF probing, `spi-mem`, clock APIs, runtime PM, MMIO accessors, and `readl_poll_timeout()`. Kconfig depends on `ARCH_MESON || COMPILE_TEST`.

## Integration Points
The OF compatible is `amlogic,a1-spifc`. The controller is memory-only from the SPI framework perspective and advertises dual/quad RX/TX mode bits for SPI memory devices.

## Risks
`adjust_op_size()` clamps data to the 512-byte hardware buffer. Bus-width encoding uses `ilog2()`, so unsupported widths must be filtered by the SPI memory core and controller mode bits. Runtime PM suspend/resume reinitializes hardware, so cached speed and register state need to remain coherent after clock cycling.

## Test/Build Signals
The listed source currently has a duplicated `int ret;` declaration in `amlogic_spifc_a1_exec_op()`, which is a compile-time error in C and should be fixed before building this driver. After that, validation should include command-only ops, reads/writes shorter and equal to 512 bytes, runtime suspend/resume, and clock-rate changes.
