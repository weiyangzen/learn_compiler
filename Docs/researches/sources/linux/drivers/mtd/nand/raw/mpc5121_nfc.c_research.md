# Research: sources/linux/drivers/mtd/nand/raw/mpc5121_nfc.c

## Purpose

`mpc5121_nfc.c` is a raw NAND controller driver for the Freescale MPC5121/MPC5123 NAND Flash Controller. It uses the legacy NAND command-function interface rather than a modern `exec_op` parser, manages the controller SRAM main/spare buffers, derives NAND geometry from the SoC Reset Config Word, supports board-specific ADS5121 external chip-select logic, and registers one MTD NAND device with software ECC by default.

## Important APIs and Data Structures

- `struct mpc5121_nfc_prv` stores the NAND controller, embedded `nand_chip`, IRQ number, MMIO base, clock, wait queue, current column, spare-only flag, optional ADS5121 CPLD CS register, and device pointer.
- Register helpers `nfc_read()`, `nfc_write()`, `nfc_set()`, and `nfc_clear()` access big-endian 16-bit NFC registers.
- Primitive operation helpers include `mpc5121_nfc_send_cmd()`, `mpc5121_nfc_send_addr()`, `mpc5121_nfc_send_prog_page()`, `mpc5121_nfc_send_read_page()`, `mpc5121_nfc_send_read_id()`, and `mpc5121_nfc_send_read_status()`.
- Legacy NAND hooks installed on `chip->legacy` are `cmdfunc`, `read_byte`, `read_buf`, `write_buf`, `select_chip`, `dev_ready`, and unsupported get/set-features callbacks.
- `mpc5121_nfc_attach_chip()` sets software ECC to Hamming when the NAND core has not chosen a soft ECC algorithm.

## Control Flow

Probe begins with a SoC revision check using `mfspr(SPRN_SVR)` and only accepts revision 2 or 3. It allocates private state, initializes `nand_controller`, links the embedded chip, reads page size, spare size, and bus width from the Reset Config Word via `mpc5121_nfc_read_hw_config()`, parses the IRQ and memory resource from the device tree, validates the required `chips` property, maps registers, and installs legacy NAND callbacks.

If the machine is `fsl,mpc5121ads`, `ads5121_chipselect_init()` maps the ADS board CPLD and replaces normal chip selection with `ads5121_select_chip()`. Probe then enables the `ipg` clock, resets the NFC, unlocks the internal RAM and NAND block range, configures big-endian full-page interrupts, writes spare size to `NFC_SPAS`, requests the IRQ, defaults to software ECC, calls `nand_scan()` for the configured number of chips, programs pages-per-block bits, stores driver data, and registers the MTD.

Commands enter through `mpc5121_nfc_command()`. It normalizes unsupported subpage operations into full-page operations, records column/spare-only state, emits command and address cycles, and triggers page read, ID read, status read, or page program transfers as needed. The controller handles ready/busy internally, so `mpc5121_nfc_dev_ready()` always reports ready.

Buffer accesses go through `mpc5121_nfc_buf_copy()`. It copies from or to main SRAM while the current column is inside the main area, crosses into spare handling when needed, and uses `mpc5121_nfc_copy_spare()` to map logical OOB bytes across the controller's per-512-byte spare buffer windows.

Interrupt completion is simple: `mpc5121_nfc_irq()` masks interrupts and wakes the wait queue; `mpc5121_nfc_done()` waits for `NFC_CONFIG2:NFC_INT`, warns on timeout, and clears the completion bit.

## Dependencies

The driver depends on raw NAND/MTD legacy interfaces, MTD partition registration, OF address/IRQ helpers, platform devices, clock support, big-endian MMIO accessors, wait queues, and the MPC5121 reset-module definition from `asm/mpc5121.h`. It also depends on the Reset Config Word being authoritative for page/spare size and bus width.

## Integration Points

- OF compatible is `fsl,mpc5121-nfc`.
- The device-tree node must provide a memory resource, IRQ, and a `chips` property containing the number of NAND chips.
- The reset module node compatible `fsl,mpc5121-reset` is required so the driver can read geometry from `rcwhr`.
- ADS5121 board support optionally uses a `fsl,mpc5121ads-cpld` node and CPLD register 9 to drive external CE lines.
- NAND core integration uses `nand_scan()`, legacy NAND callbacks, `mtd_device_register()`, and `NAND_BBT_USE_FLASH`.

## Risks

- Geometry is not probed from NAND first; it is forced from reset configuration. A board description or reset strap mismatch can make all transfers use the wrong page/OOB/bus-width assumptions.
- The driver emulates subpage access with full-page transfers because the controller does not support subpage read/write directly.
- OOB copying depends on even-sized per-spare-buffer chunk calculations and special handling for the last chunk.
- Interrupt waits only warn on timeout in `mpc5121_nfc_done()` and continue clearing the bit, so hardware stalls can become later data failures.
- Only specific SoC revisions are accepted, and unsupported erase pages-per-block values cause probe failure after NAND scan.
- ADS5121 external chip-select handling mutates a mapped CPLD register and assumes the documented board wiring.

## Test and Build Signals

- Build coverage needs PowerPC/MPC512x support, raw NAND/MTD, OF address/IRQ helpers, clocks, and MTD partitions.
- Probe logs should show the configured bus width, page size, and spare size from the Reset Config Word, then successful clock enable, reset, IRQ request, `nand_scan()`, erase-block configuration, and MTD registration.
- Runtime signals include no interrupt wait timeouts, correct ID/status reads for 8-bit and 16-bit modes, page read/write through main and spare SRAM windows, OOB-only reads/writes, and flash BBT creation/use.
- Board validation on ADS5121 should include multi-chip CE switching through the CPLD path.
