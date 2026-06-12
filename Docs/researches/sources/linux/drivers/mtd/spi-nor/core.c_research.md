# Research: sources/linux/drivers/mtd/spi-nor/core.c

## Purpose

`core.c` is the central SPI NOR framework implementation. It binds the `spi_mem_driver`, discovers flashes by name, JEDEC ID, or generic SFDP signature, initializes `struct spi_nor_flash_parameter`, selects read/program/erase protocols, wires the MTD callbacks, and implements common register, read, write, erase, lock/prep, suspend/resume, and restore behavior. It supports both the newer `spi-mem` transport and legacy `controller_ops`, with most exported helpers shared by manufacturer fixups, SFDP parsing, OTP, and locking code.

## Important APIs/Data Structures

- Public/exported entry: `spi_nor_scan()` validates a `struct spi_nor`, allocates the bounce buffer, resets hardware, detects `flash_info`, initializes params, selects operations, initializes the device, and fills `mtd_info`.
- Driver entry points: `spi_nor_probe()`, `spi_nor_remove()`, `spi_nor_shutdown()`, `spi_nor_module_init()`, and `spi_nor_module_exit()`.
- MTD callbacks: `spi_nor_read()`, `spi_nor_write()`, `spi_nor_erase()`, `spi_nor_suspend()`, `spi_nor_resume()`, `spi_nor_get_device()`, and `spi_nor_put_device()`.
- Register helpers: `spi_nor_write_enable()`, `spi_nor_write_disable()`, `spi_nor_read_id()`, `spi_nor_read_sr()`, `spi_nor_read_cr()`, `spi_nor_write_sr()`, `spi_nor_write_sr_and_check()`, `spi_nor_write_16bit_cr_and_check()`, and 4-byte address-mode helpers.
- Data helpers: `spi_nor_read_data()` and `spi_nor_write_data()` choose `spi-mem` or legacy controller operations. The `spi-mem` path uses `spi_nor_spimem_setup_op()`, bounce buffers, and optional dirmap descriptors.
- Parameter/selection helpers: `spi_nor_init_params()`, `spi_nor_setup()`, `spi_nor_select_read()`, `spi_nor_select_pp()`, `spi_nor_select_erase()`, and `spi_nor_set_addr_nbytes()`.
- Erase model: `struct spi_nor_erase_map`, `struct spi_nor_erase_region`, `struct spi_nor_erase_type`, and run-length encoded `struct spi_nor_erase_command` lists for non-uniform erases.
- Global manufacturer dispatch uses the local `manufacturers[]` array of `struct spi_nor_manufacturer` objects declared in `core.h`.

## Control Flow

Probe starts in `spi_nor_probe()`: enable `vcc`, allocate `struct spi_nor`, attach the OF node and device data, derive a flash name, then call `spi_nor_scan()`. `spi_nor_scan()` resets protocols to 1-1-1, allocates a temporary PAGE_SIZE bounce buffer, performs optional GPIO reset, resolves `flash_info` through name/JEDEC/SFDP fallback, initializes `nor->params`, sets up RWW waitqueue state if needed, intersects flash and controller hardware capabilities, sends initialization commands, and then fills the MTD object.

Parameter initialization is layered. Defaults come from `flash_info`; SFDP is used when `spi_nor_needs_sfdp()` is true; legacy/no-SFDP tables populate read and erase capabilities when SFDP is skipped or unavailable; manufacturer and part fixups can run at default, post-BFPT, post-SFDP, and late stages. After parameters exist, `spi_nor_setup()` selects the highest supported read and page-program capability, selects uniform or non-uniform erase behavior, and chooses address byte count and 4-byte opcodes/mode.

MTD read/write/erase paths all prepare the controller, acquire either the simple mutex or RWW-aware waitqueue locks, perform page or sector loops, wait for readiness, and then unlock/unprepare. Octal DTR reads and writes have alignment shims because 8D-8D-8D mode cannot transfer odd starts or lengths directly. Non-uniform erases build an erase command list before execution; chip/die erases scale timeout by flash size.

Shutdown/remove restores state through `spi_nor_restore()`, which exits 4-byte mode when needed and performs SFDP-discovered software reset when supported. Module init/exit register and unregister the `spi_mem_driver`; exit also shuts down the debugfs root.

## Dependencies

This file depends heavily on Linux MTD, SPI, SPI memory, GPIO, regulator, OF, mutex/waitqueue, memory allocation, and module infrastructure. It includes `core.h`, which supplies SPI NOR private structs, operation macros, manufacturer declarations, SFDP interfaces, OTP/locking/debugfs hooks, and capability definitions. It calls into `sfdp.c` via `spi_nor_check_sfdp_signature()` and `spi_nor_parse_sfdp()`, into OTP and locking modules through `spi_nor_set_mtd_otp_ops()` and `spi_nor_set_mtd_locking_ops()`, and into manufacturer files through the `manufacturers[]` array and fixup hooks.

## Integration Points

- Exports `spi_nor_scan()` for controller drivers that provide their own `struct spi_nor`.
- Registers a `spi_mem_driver` named `spi-nor` with OF compatible `jedec,spi-nor` and legacy SPI modaliases.
- Creates MTD device operations and optional partition registration in `spi_nor_probe()`.
- Provides internal helper APIs used by SFDP, OTP, manufacturer fixups, and locking code.
- Calls `spi_nor_debugfs_register()` after scan so debugfs can expose selected parameters and capabilities.
- Honors device-tree properties such as `broken-flash-reset`, `no-wp`, `m25p,fast-read`, and optional reset GPIO.

## Risks

- Incorrect SFDP or fixup data can select unsupported opcodes, wrong dummy cycles, wrong address width, or unsafe erase geometry.
- 4-byte address mode is stateful; broken reset wiring can leave a flash in a mode that boot firmware does not expect.
- Octal DTR mode requires exact command extension, address alignment, dummy-cycle, and register-protocol handling; mistakes can make the flash inaccessible until reset.
- Non-uniform erase planning relies on sorted erase masks and region boundaries; bad maps can produce invalid erases or reject valid requests.
- RWW parallel locking has more concurrency states than the simple mutex path and must avoid conflicts among reads, status reads, and program/erase operations.
- Bounce-buffer handling is required for DMA-safe `spi-mem` transfers; bypassing it for stack or invalid virtual buffers can break controllers.

## Test/Build Signals

- Build coverage comes from compiling the SPI NOR core with `CONFIG_MTD_SPI_NOR`, `CONFIG_SPI_MEM`, and optional `CONFIG_DEBUG_FS`/locking/OTP users.
- Runtime probe logs reveal detection, SFDP parse, selected manufacturer/device ID, optional warnings for name mismatch, unsupported protocols, or failed initialization.
- MTD read/write/erase tests should exercise page-boundary writes, full-chip/die erase, uniform and non-uniform sector erase, octal DTR odd-alignment reads/writes, and suspend/resume.
- Debugfs `params` and `capabilities` files are useful signals that selected opcodes, protocols, erase maps, flags, and hardware capabilities match expectations.
