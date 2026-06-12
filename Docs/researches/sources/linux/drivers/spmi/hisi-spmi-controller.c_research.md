# Research: sources/linux/drivers/spmi/hisi-spmi-controller.c

## Purpose
This file implements the Hisilicon/Kirin 970 SPMI controller driver. It registers an SPMI controller with read and write command callbacks backed by memory-mapped APB SPMI registers.

## Important APIs/data structures
`struct spmi_controller_dev` stores the framework `struct spmi_controller *`, parent `struct device *`, MMIO base, transaction spinlock, and selected hardware channel. `enum spmi_controller_cmd_op_code` maps Linux SPMI opcodes to the controller command-type field. Important helpers are `spmi_controller_wait_for_done()`, `spmi_read_cmd()`, `spmi_write_cmd()`, and `spmi_controller_probe()`.

Key register definitions include command, write-data, status, and read-data base offsets, per-channel and per-slave offsets, command enable/type/length/slave/address field shifts, done/fail status bits, and maximum transfer sizes. The driver exposes a platform driver named `hisi_spmi_controller` with OF compatible `"hisilicon,kirin970-spmi-controller"`.

## Control flow
Probe allocates a devm-managed SPMI controller with private state, obtains the memory resource, ioremaps it, reads the `"hisilicon,spmi-channel"` device-tree property, stores driver data on both the platform device and controller device, initializes the spinlock, assigns `read_cmd` and `write_cmd`, and registers the controller with `devm_spmi_controller_add()`.

Read requests validate byte count against the 16-byte maximum, translate `SPMI_CMD_READ`, `SPMI_CMD_EXT_READ`, or `SPMI_CMD_EXT_READL` into hardware opcodes, build a command word, take the spinlock, issue the command, poll the status register for done/fail, then read up to four 32-bit read-data registers. The hardware data path is converted with `be32_to_cpu()` before copying bytes into the caller buffer.

Write requests perform similar validation and opcode translation for write variants, pack the caller buffer into up to four big-endian 32-bit write-data registers, issue the command, wait for completion, and release the lock. Both read and write report timeout/failure diagnostics and return standard negative errno values.

## Dependencies
The driver depends on the SPMI framework and devres helpers, platform devices, OF properties, memory resources, MMIO accessors, endian conversion helpers, spinlocks with IRQ save/restore, `udelay()` polling, and module/initcall infrastructure.

## Integration points
The SPMI core calls this driver's `read_cmd` and `write_cmd` callbacks for child SPMI devices. Device tree supplies the compatible string, MMIO resource, and `"hisilicon,spmi-channel"`. Because the driver uses `postcore_initcall()`, it registers early relative to many ordinary module/platform drivers, which helps PMIC access be available during early subsystem initialization.

## Risks
The polling loop is a fixed one-microsecond delay loop up to 1000 iterations; slow hardware or clock issues surface as `-ETIMEDOUT`. The byte-count check only rejects `bc > 16`; callers must rely on the SPMI core to avoid zero-length or otherwise invalid command shapes. The read/write packing code branches on remaining bytes using integer division/modulo, so off-by-one byte-count assumptions would corrupt data ordering. Probe uses `devm_ioremap()` rather than the resource-checking `devm_ioremap_resource()`, so resource exclusivity and some diagnostics are weaker than newer patterns.

## Test/build signals
Build coverage requires `CONFIG_SPMI_HISI3670`, `ARM64 || COMPILE_TEST`, `HAS_IOMEM`, and the SPMI devres helpers. Runtime signals include successful binding to `"hisilicon,kirin970-spmi-controller"`, valid channel property parsing, controller registration, successful 1-to-16-byte read/write commands, correct big-endian register packing, timeout handling when done never appears, `-EIO` on hardware fail status, and clean devm teardown.
