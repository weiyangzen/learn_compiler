# Research: sources/linux/drivers/spi/spi-intel.c

## Purpose
Shared Intel PCH/PCU SPI flash controller core. It exposes a `spi-mem` controller for SPI NOR, handles hardware/software sequencer operations, reads flash descriptor layout, creates MTD partition data, and reports protection/lock state through sysfs.

## Important APIs/Data Structures
- `struct intel_spi` stores device, boardinfo, register bases, protected-region/register counts, chip0 size, lock/protection flags, sequencer mode flags, opcode table, and supported memory ops.
- `struct intel_spi_mem_op` pairs a `spi_mem_op` template with a hardware replacement cycle and an execution function.
- `generic_mem_ops[]` and `erase_64k_mem_ops[]` describe supported SPI NOR operations.
- `intel_spi_mem_ops` implements `adjust_op_size`, `supports_op`, `exec_op`, dirmap create/read/write, and controller name.
- Exported `intel_spi_probe()` is the entry point used by PCI and platform frontends.

## Control Flow
- `intel_spi_probe()` allocates a host, attaches `intel_spi_mem_ops`, initializes hardware state with `intel_spi_init()`, registers the controller, stores driver data, and calls `intel_spi_populate_chip()`.
- `intel_spi_init()` selects register offsets by controller type, optionally clears BIOS write protection, disables sequencer SMI generation, determines hardware versus software erase/register sequencing, reads locked opcode menus, selects operation table, and dumps debug registers.
- Memory ops are matched by opcode and bus shape in `intel_spi_match_mem_op()`, then executed by register read/write, bulk read/write, or erase helpers.
- Hardware cycles program `HSFSTS_CTL`; software cycles program opcode menu/preop state and `SSFSTS_CTL`, including atomic WREN handling.
- `intel_spi_read_desc()` reads the Intel flash descriptor to find flash component count and chip0 size. `intel_spi_populate_chip()` creates one or two `spi-nor` devices and BIOS partitions.
- Sysfs attributes report `intel_spi_protected`, `intel_spi_locked`, and `intel_spi_bios_locked`.

## Dependencies
- Depends on SPI core, `spi-mem`, SPI NOR opcodes, MTD partition data, MMIO polling helpers, and boardinfo from frontend drivers.
- Frontends must provide MMIO base and controller type (`BYT`, `LPT`, `BXT`, or `CNL`) plus optional writeability callback.

## Integration Points
- Exports `intel_spi_probe()` and `intel_spi_groups` for frontend modules.
- Creates child `spi-nor` devices using `spi_new_device()` and partition data named `BIOS` and optionally `BIOS1`.
- Honors module parameters `writeable` and `ignore_protection_status` to control MTD write masking and BIOS write-protect handling.
- Provides direct mapping read/write hooks for SPI memory users.

## Risks
- Write-enabling firmware flash is intentionally guarded by module parameters but still high risk; protection detection conservatively masks MTD writes unless overridden.
- Software sequencer support depends on locked BIOS opcode menus; unsupported opcodes are rejected.
- Hardware read/write operations split on 64-byte FIFO and 4 KiB boundaries; boundary logic is critical for correctness.
- Descriptor parsing assumes a valid Intel flash descriptor and known component density encodings.
- If software sequencer is required on a controller without `sregs`, initialization fails.

## Test/Build Signals
- Build requires SPI_MEM, SPI NOR, MTD partitions, and one of the frontends.
- Probe tests should cover each controller type, locked/unlocked opcode menus, writeable parameter behavior, descriptor read failures, one-chip/two-chip flash, and sysfs attribute presence.
- Runtime tests should cover register ops, reads/writes crossing FIFO and 4 KiB boundaries, erase op selection including 64 KiB erase, dirmap read/write, protected regions, and denied access/error status paths.
