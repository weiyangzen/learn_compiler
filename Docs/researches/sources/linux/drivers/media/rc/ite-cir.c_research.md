# Research: sources/linux/drivers/media/rc/ite-cir.c

## Purpose
`sources/linux/drivers/media/rc/ite-cir.c` is the Linux rc-core PNP driver for ITE Tech CIR transceivers, covering IT8712-style direct I/O devices and IT8512-based bridge variants identified as ITE8704, ITE8713, ITE8708, and ITE8709. It receives raw IR samples, converts them to rc-core raw events, and transmits IR pulse/space sequences through the hardware TX FIFO.

## Important APIs/Data Structures
- Module parameters: `sample_period` controls the hardware sampling period used for RX decoding and TX run-length conversion; `model_number` can override PNP model autodetection.
- `struct ite_dev` from `ite-cir.h` stores the PNP device, `rc_dev`, spinlock, TX wait queues, carrier frequencies, duty cycle, I/O base, IRQ, and selected model operations.
- `struct ite_dev_params` dispatches model-specific register operations such as `get_irq_causes`, `enable_rx`, `get_rx_bytes`, `put_tx_byte`, `init_hardware`, and `set_carrier_params`.
- rc-core callbacks implemented here include `ite_open`, `ite_close`, `ite_s_idle`, `ite_set_rx_carrier_range`, `ite_tx_ir`, `ite_set_tx_carrier`, and `ite_set_tx_duty_cycle`.
- Hardware families have separate helpers: `it87_*` for direct IT87 registers, `it8708_*` for ITE8708 bridge registers, and `it8709_*` for SRAM-mediated bridge access through `it8709_rm/wm/rr/wr`.

## Control Flow
- `module_pnp_driver(ite_driver)` registers a PNP driver with `ite_ids`; `ite_probe()` allocates `ite_dev` and `rc_dev`, selects model parameters, validates PNP I/O and IRQ resources, initializes hardware, registers the rc device, claims the I/O region, and installs `ite_cir_isr()`.
- RX flow starts when `ite_open()` enables the receiver. Interrupts call `get_irq_causes()`, pull bytes from the RX FIFO, release the spinlock around rc-core delivery, decode bit runs in `ite_decode_bytes()`, and push `ir_raw_event` pulse/space durations followed by `ir_raw_event_handle()`.
- TX flow enters `ite_tx_ir()`, marks `dev->transmitting`, switches carrier parameters to TX, disables RX, encodes alternating pulse/space microsecond durations into 7-bit run-length FIFO bytes, sleeps on `tx_queue` when the FIFO is full, waits for remaining FIFO time, restores RX carrier settings, re-enables RX, and wakes `tx_ended`.
- Power-management and teardown paths (`ite_suspend`, `ite_resume`, `ite_shutdown`, `ite_remove`) serialize against transmissions where needed and disable/reinitialize hardware through the selected `ite_dev_params` operations.

## Dependencies
- Kernel subsystems: PNP discovery, I/O port access (`inb/outb`, `request_region`), shared IRQ handling, wait queues, spinlocks, module parameters, and PM callbacks.
- Media rc-core: `rc_allocate_device`, `rc_register_device`, raw IR event helpers, protocol masks, default timeouts, and keymap name `RC_MAP_RC6_MCE`.
- Header dependency: `ite-cir.h` supplies register offsets, bit masks, FIFO sizes, frequency limits, and device operation structures.
- Input identity uses host bus type and `PCI_VENDOR_ID_ITE` so userspace sees a stable ITE CIR input device.

## Integration Points
- PNP IDs `ITE8704`, `ITE8713`, `ITE8708`, and `ITE8709` bind the driver to firmware-advertised CIR resources.
- The rc-core device exposes both RX and TX capabilities: all IR decoder protocols are allowed for raw RX, and TX callbacks allow carrier and duty-cycle control.
- The default keymap is `RC_MAP_RC6_MCE`, connecting this hardware to the standard MCE remote mapping unless userspace overrides it.
- The model abstraction lets one rc-core driver support direct registers and bridge protocols while sharing carrier calculation, event decoding, interrupt handling, and TX scheduling.

## Risks
- FIFO and wait-queue logic is timing-sensitive; incorrect `sample_period`, run-length conversion, or FIFO slot accounting can truncate TX pulses or delay RX re-enable.
- The ISR intentionally drops the spinlock while delivering RX events because rc-core can call back into `ite_s_idle()`; changing this ordering could deadlock.
- `it8709_get_rx_bytes()` notes a racy FIFO clear caused by bridge protocol limitations, so heavy interrupt traffic may expose lost bytes on that variant.
- Resource cleanup has coupled ownership between `rc_unregister_device()`, `rc_free_device()`, IRQ, and I/O region release; probe failure paths must preserve that order.
- Carrier-range math clamps allowances and frequencies; protocol regressions can appear as poor receive sensitivity rather than obvious driver failures.

## Test/Build Signals
- Build coverage requires this file to compile with `ite-cir.h`, rc-core, PNP, IRQ, and I/O-port APIs enabled in the kernel configuration.
- Probe tests should verify each PNP ID selects the expected `ite_dev_descs[]` entry and validates the correct I/O resource number and region length.
- RX runtime tests should confirm interrupts produce `ir_raw_event` pulse/space sequences with expected durations and overflow reporting.
- TX runtime tests should exercise carrier changes, duty-cycle changes, long pulse/space buffers that fill the FIFO, and interruption-free close/suspend waiting on `tx_ended`.
- Suspend/resume testing should confirm hardware is disabled during suspend and reinitialized plus RX-enabled on resume.
