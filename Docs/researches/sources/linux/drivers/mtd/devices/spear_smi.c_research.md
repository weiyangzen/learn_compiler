# Research: sources/linux/drivers/mtd/devices/spear_smi.c

## Purpose
This platform driver supports Serial NOR flash attached to the SPEAr Serial Memory Interface controller. It probes supported flash JEDEC IDs through the SMI controller, maps each bank, and registers one MTD NOR device per flash bank.

## Important APIs/Data Structures
- `struct flash_device` and `flash_devices[]` define supported chip names, erase commands, JEDEC IDs, page sizes, sector sizes, and capacities.
- `struct spear_smi` stores controller state, clock, register base, interrupt wait queue, lock, and bank pointers.
- `struct spear_snor_flash` stores per-bank geometry, MTD state, base address, erase command, and fast-mode flag.
- Controller helpers: `spear_smi_read_sr()`, `spear_smi_wait_till_ready()`, `spear_smi_write_enable()`, `spear_smi_erase_sector()`, and `spear_smi_probe_flash()`.
- MTD callbacks: `spear_mtd_erase()`, `spear_mtd_read()`, and `spear_mtd_write()`.

## Control Flow
Probe obtains platform data or parses OF children, maps controller registers, enables the clock, requests the IRQ, initializes controller timing, then iterates configured banks. Each bank is probed with RDID in software mode, memory-mapped with `devm_ioremap()`, assigned geometry from the device table, and registered as an MTD. Reads wait for flash readiness, switch the controller to hardware read mode, and copy from I/O memory. Writes split around page boundaries, enable write, switch to write-burst mode, and copy to I/O memory. Erase loops over sector erase commands in software mode.

## Dependencies
- SPEAr SMI platform data definitions from `linux/mtd/spear_smi.h`.
- Platform/OF resource APIs, clocks, IRQs, wait queues, and MMIO accessors.
- MTD partition support for non-OF platform data.

## Integration Points
- OF compatible `"st,spear600-smi"` plus child nodes describing bank memory windows and optional `st,smi-fast-mode`.
- One controller can expose up to `MAX_NUM_FLASH_CHIP` banks.
- Uses the interrupt handler to wake command-completion waits for status, write-enable, erase, and RDID commands.

## Risks
- The OF parser allocates only one `board_flash_info` object but indexes it by bank, which is risky if multiple child nodes are present.
- Erase does not explicitly validate that requested length/address are sector-aligned before decrementing by `mtd->erasesize`.
- Wait paths use interruptible timeouts, so signal handling and controller status races can affect operations.
- The supported flash table is static and predates the generic SPI NOR framework.

## Test/Build Signals
- Probe logs missing platform data, IRQ, bank setup failure, and detected MTD geometry.
- Runtime controller timeouts return `-EBUSY`, `-ETIMEDOUT`, or `-EIO`.
- Suspend disables the clock; resume reenables it and reinitializes controller registers.
