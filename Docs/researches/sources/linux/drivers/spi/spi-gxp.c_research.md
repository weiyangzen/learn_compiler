# Research: sources/linux/drivers/spi/spi-gxp.c

## Purpose
HPE GXP SPI flash interface driver using the `spi-mem` API. It targets the `hpe,gxp-spifi` controller and supports register-style operations plus direct-memory reads and manual writes to flash.

## Important APIs/Data Structures
- `struct gxp_spi` stores controller match data, three MMIO windows (`reg_base`, `dat_base`, `dir_base`), device pointer, and per-chip state for up to two chip selects.
- `struct gxp_spi_chip` binds a chip select to the parent controller.
- `struct gxp_spi_data` describes max chip selects and mode bits.
- `gxp_spi_mem_ops` supplies only `.exec_op`, so all `spi-mem` operations flow through `gxp_exec_mem_op()`.

## Control Flow
- `gxp_spifi_probe()` allocates the SPI host, maps register/data/direct windows, sets `mem_ops`, setup callback, bus number, and chip-select count, then registers the controller.
- `gxp_spi_setup()` records per-chip state and switches hardware to manual mode through the controller command unlock sequence.
- `gxp_exec_mem_op()` delegates to `do_gxp_exec_mem_op()` and logs failed operations.
- Operations without an address use `gxp_spi_read_reg()` or `gxp_spi_write_reg()`, which program command/count registers and poll `SPIMCTRL_BUSY`.
- Addressed reads use direct memory mapping in `gxp_spi_read()`, with CS0 offset by `0x4000000`; addressed writes use the command path in chunks capped at `SPILDAT_LEN`.

## Dependencies
- Depends on SPI core, `spi-mem`, OF matching, platform MMIO resources, and `readb_poll_timeout()`.
- Requires three platform resources in a fixed order: controller registers, data buffer, and direct-read aperture.

## Integration Points
- Registers platform driver `gxp-spifi` for `hpe,gxp-spifi`.
- Presents a memory-operation-only SPI host to flash consumers such as SPI NOR.
- Chip-select handling is encoded in controller configuration registers rather than SPI core `set_cs`.

## Risks
- `gxp_spi_write_reg()` and `gxp_spi_write()` copy from `op->data.buf.in` even though output operations conventionally use `buf.out`; this is a sensitive API-contract point.
- Direct reads trust address and length against the mapped aperture; bounds are not checked in this file.
- Writes larger than 256 bytes are truncated by `gxp_spi_write()` returning success for only the capped write length behavior, so callers must rely on `spi-mem` sizing expectations.
- No `.supports_op` or `.adjust_op_size` limits are advertised, making unsupported op shapes dependent on hardware behavior.

## Test/Build Signals
- Build requires `CONFIG_SPI_MEM` and platform OF support.
- Probe validation should confirm all three MMIO resources map and that the controller registers accept manual mode.
- Runtime tests should cover no-address register reads/writes, addressed direct reads on both chip selects, page-program writes at and above 256 bytes, timeout handling, and SPI NOR integration.
