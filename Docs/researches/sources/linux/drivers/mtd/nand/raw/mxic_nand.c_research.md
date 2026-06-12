# Research: sources/linux/drivers/mtd/nand/raw/mxic_nand.c

## Purpose

`mxic_nand.c` is the raw NAND controller driver for the Macronix multi-interface controller in raw NAND mode. It is a compact `exec_op`-based driver that configures controller clocks and input delay, drives manual chip select, transfers command/address/data bytes through TX/RX FIFOs, waits for ready-pin interrupts, and registers a single raw NAND chip.

## Important APIs and Data Structures

- `struct mxic_nand_ctlr` holds the three controller clocks (`ps`, `send`, `send_dly`), ready completion, mapped registers, `struct nand_controller`, device pointer, and embedded `nand_chip`.
- Clock helpers `mxic_nfc_clk_enable()`, `mxic_nfc_clk_disable()`, `mxic_nfc_clk_setup()`, and `mxic_nfc_set_freq()` program frequency, phase, and input delay.
- `mxic_nfc_hw_init()` configures the controller for raw NAND on slave 1, enables interrupt status/signaling for ready pin events, clears ONFI input count and linear-read state, and disables the host controller.
- `mxic_nfc_data_xfer()` is the central byte-transfer helper. It waits for TX empty, writes up to four bytes, waits for RX data, and copies received data when requested.
- Controller callbacks are `mxic_nfc_exec_op()` and `mxic_nfc_setup_interface()`.

## Control Flow

Probe in `mxic_nfc_probe()` allocates controller state, obtains the `ps`, `send`, and `send_dly` clocks, maps the register resource, assigns the first NAND child node to the embedded chip, wires private/controller pointers, requests the IRQ, initializes hardware, calls `nand_scan()` for one chip, registers the MTD, and stores driver data.

Generic NAND operations enter `mxic_nfc_exec_op()`. The driver asserts manual CS, reinitializes completion, and walks each NAND instruction. Command instructions enable the host controller, configure command bus width and dummy cycles, then write the opcode through the FIFO. Address instructions configure address width/byte count and transfer address bytes. Data-in and data-out instructions configure data bus width, optional ONFI input count, and transfer bytes through the same FIFO helper. Wait-ready instructions block on the ready-pin completion. CS is deasserted after the instruction list.

Timing setup in `mxic_nfc_setup_interface()` accepts SDR timings, derives a controller frequency from `tRC_min`, caps it at 50 MHz, disables clocks, applies frequency/phase/input-delay setup, re-enables clocks, and enables EDO data strobe for `tRC_min < 30 ns`.

The IRQ path is minimal: `mxic_nfc_isr()` reads interrupt status and completes only when `INT_RDY_PIN` is set. Other interrupts return `IRQ_NONE`.

## Dependencies

The driver depends on raw NAND/MTD APIs, platform devices, OF matching, clocks with phase support, IRQ/completion support, MMIO polling, and standard MMIO accessors. It includes `internals.h` and the software Hamming ECC header, though this file does not install custom ECC callbacks.

## Integration Points

- OF compatible is `mxic,multi-itfc-v009-nand-controller`.
- Required clocks are named `"ps"`, `"send"`, and `"send_dly"`.
- The driver expects a single NAND child under the controller node and scans one chip.
- NAND core integration is through `nand_controller_ops`, `nand_scan()`, `mtd_device_register()`, and the generic ECC behavior selected by the NAND core/device tree.

## Risks

- Probe calls `mxic_nfc_hw_init()` before explicitly enabling clocks in this file; correct operation depends on clock state from earlier setup or platform behavior until `setup_interface()` runs.
- `mxic_nfc_exec_op()` returns only the final instruction status unless a later instruction overwrites an earlier error; failed intermediate transfer handling is limited.
- FIFO transfers are byte-oriented in chunks of up to four bytes and depend on TX/RX status polling for every chunk, which can be slow and timeout-prone.
- The ready wait has a fixed 1000 ms timeout and depends solely on `INT_RDY_PIN`.
- The driver only registers one embedded chip, so multi-child or multi-CS descriptions are not represented.
- Clock phase calculation assumes a fixed output-delay model documented in comments.

## Test and Build Signals

- Build coverage should include raw NAND/MTD, platform devices, OF, clocks with phase operations, IRQs, and MMIO polling.
- Probe signals include successful clock lookup, register mapping, IRQ request, hardware init, `nand_scan()`, and MTD registration.
- Runtime validation should exercise READID, RESET, STATUS, page read/write through `exec_op`, ready-pin interrupt completion, timing setup across SDR modes, and EDO mode for fast timings.
- Failure signals include FIFO polling timeouts, ready wait timeout, bad ID reads from byte packing/unpacking, and clock setup errors when requested frequency or phase is unsupported.
