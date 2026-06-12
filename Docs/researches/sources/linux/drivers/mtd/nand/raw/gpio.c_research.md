# Research: sources/linux/drivers/mtd/nand/raw/gpio.c

## Purpose
This driver supports GPIO-assisted NAND devices where data is memory-mapped but CLE, ALE, chip-enable, write-protect, and ready/busy are driven through GPIOs. It provides a simple raw NAND `exec_op` controller with soft Hamming ECC defaults.

## Important APIs/Data Structures
- `struct gpiomtd`: controller state containing mapped data I/O, optional sync register, `nand_chip`, platform data, and GPIO descriptors for `nce`, `cle`, `ale`, `rdy`, and `nwp`.
- `gpio_nand_exec_instr()` and `gpio_nand_exec_op()`: implement NAND command/address/data/wait instructions through GPIO toggles and memory-mapped I/O.
- `gpio_nand_dosync()`: ARM-specific ordering helper that reads an optional sync register to serialize GPIO and NAND bus writes.
- `gpio_nand_get_config_of()` and `gpio_nand_get_config()`: merge DT or platform-data configuration.
- `gpio_nand_attach_chip()`: selects soft Hamming when the soft ECC algorithm is otherwise unspecified.

## Control Flow
Probe requires either OF or platform data, allocates state, maps the NAND data resource and optional sync resource, reads `bank-width` and `chip-delay`, acquires GPIOs, initializes the NAND controller, sets flash node and parent device, disables write protection, sets soft ECC as the driver default, runs `nand_scan()`, optionally lets platform data adjust partitions, and registers the MTD device. Runtime operations assert chip-enable, execute each NAND instruction by toggling CLE/ALE or transferring data with 8/16-bit I/O helpers, wait on GPIO ready or soft wait, and then deassert chip-enable. Remove unregisters MTD, cleans NAND, re-enables write protection, and disables the chip.

## Dependencies
- Raw NAND/MTD APIs, GPIO consumer API, platform resources, OF helpers, and low-level I/O accessors.
- Optional platform data from `<linux/mtd/nand-gpio.h>` for non-DT boards.

## Integration Points
- OF compatible string is `gpio-control-nand`.
- Supports legacy platform data partition arrays and `adjust_parts()` callback.
- Uses named GPIO consumers matching the control-signal roles.
- Optional `gpio-control-nand,io-sync-reg` provides ordering support on ARM/PXA-style systems.

## Risks
- Missing ready GPIO falls back to soft waiting, which may be less accurate on slow or unusual NAND parts.
- 16-bit transfers divide data length by two when `force_8bit` is false, so odd lengths depend on caller behavior.
- The driver handles one NAND target in `nand_scan(chip, 1)`.
- GPIO polarity and initial values must be correct in firmware descriptions or probe/error cleanup may leave the chip enabled or write-protected incorrectly.

## Test/Build Signals
- Build depends on raw NAND, GPIO consumer, and optional OF support.
- Runtime tests should cover DT and platform-data configuration, command/address toggling, 8-bit and 16-bit data paths, ready GPIO and soft-wait paths, write-protect cleanup, optional sync register behavior, and partition registration.
