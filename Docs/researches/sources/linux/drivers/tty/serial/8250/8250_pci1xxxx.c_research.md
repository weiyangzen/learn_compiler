# Research: sources/linux/drivers/tty/serial/8250/8250_pci1xxxx.c

## Purpose
This file implements a dedicated 8250 PCI driver for Microchip/Efar PCI1XXXX PCIe-to-UART devices. It handles PCI11010, PCI11101, PCI11400, PCI11414, and PCI12000 variants, including subdevice layouts with one to four active UART ports. Compared with the generic PCI driver, it adds PCI1XXXX-specific revision detection, fractional baud programming, RS-485 control, burst-mode RX/TX handling on newer revisions, wake handling, and suspend/resume reset control.

## Important APIs/Data Structures
- `struct pci1xxxx_8250` stores the device-wide MMIO base, device revision, number of ports, and registered 8250 line numbers.
- PCI device and subdevice IDs distinguish chip variants and logical port population patterns.
- `logical_to_physical_port_idx[][MAX_PORTS]` maps subsystem IDs to physical UART blocks, allowing sparse one-, two-, and three-port devices.
- `pci1xxxx_rs485_supported` advertises supported RS-485 flags and delay limits to the serial core.
- `pci1xxxx_get_divisor()` and `pci1xxxx_set_divisor()` replace standard divisor programming with PCI1XXXX fractional divisor registers.
- `pci1xxxx_handle_irq()` is a custom interrupt handler for C0-and-newer devices using burst status, burst RX FIFO, and burst TX FIFO registers.
- `pci1xxxx_setup()` populates `uart_8250_port` fields and calls `serial8250_pci_setup_port()` from the local PCI helper library.
- `pci1xxxx_pm_ops` wires suspend and resume into the device model.

## Control Flow
1. `module_pci_driver(pci1xxxx_pci_driver)` registers the PCI driver named `"pci1xxxx serial"`.
2. `pci1xxxx_serial_probe()` enables the PCI device with `pcim_enable_device()`, determines the exposed port count from `pci1xxxx_get_num_ports()`, allocates `struct pci1xxxx_8250`, and maps BAR 0.
3. Probe reads the device revision through `pci1xxxx_get_device_revision()`, which acquires the device system lock, reads `UART_DEV_REV_REG`, and releases the lock.
4. Probe sets PCI bus mastering and allocates IRQ vectors. If the device provides enough vectors for the highest physical port, it enables multiple MSI routing in `UART_PCI_CTRL_REG`; otherwise all ports share vector zero.
5. For each logical port, probe translates to a physical port index, chooses the corresponding IRQ vector, calls `pci1xxxx_setup()`, and registers the port through `serial8250_register_8250_port()`.
6. `pci1xxxx_setup()` sets fixed type `PORT_MCHP16550A`, installs divisor and RS-485 callbacks, optionally installs burst IRQ handling for revision C0 or RTS workaround logic for revision B0, maps port registers at `PORT_OFFSET * port_idx`, activates the UART block, and configures wake sources.
7. RX/TX interrupts on C0+ devices read `UART_BURST_STATUS_REG`. RX moves bytes or dwords into the tty flip buffer; TX pulls data from the tty transmit kfifo into byte or dword FIFO registers.
8. Suspend walks registered ports, suspends each 8250 line, prepares wake state, sets reset-disable bits, optionally enables D3 clocking, and enables PCI wake from D3.
9. Resume clears reset-disable bits, reactivates each port, restores OUT2 where appropriate, and resumes the 8250 line.
10. Remove unregisters all valid lines, frees IRQ vectors, and unmaps BAR 0.

## Dependencies
- Linux PCI APIs for device matching, enablement, IRQ vector allocation, BAR mapping, bus mastering, and D3 wake.
- Shared 8250 core APIs from `8250.h` and `serial_8250.h`, including port registration, suspend/resume, `serial8250_do_set_termios()`, and modem-control helpers.
- Local PCI setup helper `serial8250_pci_setup_port()` from `8250_pcilib.c`, imported through `MODULE_IMPORT_NS("SERIAL_8250_PCI")`.
- TTY buffering and transmit kfifo APIs for custom burst-mode RX and TX.
- MMIO helpers and bitfield helpers for device-specific registers, including system lock, wake, reset, divisor, RS-485, and burst FIFO/status registers.

## Integration Points
- Hardware binding is through `pci1xxxx_pci_tbl[]`, matching Efar/Microchip PCI1XXXX device IDs.
- Serial integration occurs by registering each configured `uart_8250_port` with `serial8250_register_8250_port()`.
- Per-port `uart_port` callbacks integrate custom hardware behavior into the common 8250 layer: divisor programming, RS-485 configuration, optional modem-control workaround, and optional interrupt handling.
- Power management integrates with device PM through `DEFINE_SIMPLE_DEV_PM_OPS`.
- Wake configuration integrates with PCI D3 wake by programming per-port wake registers and calling `pci_wake_from_d3()`.
- Sparse-port subdevices integrate through the logical-to-physical mapping table rather than assuming logical port index equals register block index.

## Risks
- Subdevice mapping is delicate. A wrong entry in `logical_to_physical_port_idx` or an incorrect `pci1xxxx_get_num_ports()` result can register non-existent ports or skip valid ones.
- Multiple MSI routing depends on `max_vec_reqd` and physical port indexes. If fewer vectors are allocated, ports share vector zero, so interrupt handling must remain correct in both modes.
- Revision-specific behavior changes are significant: C0+ uses burst IRQ handling, B0 uses an RTS modem-control workaround, and suspend reset handling changes for revisions at or above C0.
- Custom RX/TX burst code manipulates tty buffers and kfifo contents directly. Off-by-one mistakes around `RX_BUF_SIZE`, dword transfers, or FIFO counts could lose data or miscount errors.
- RS-485 delay conversion writes back the quantized delay value, so callers see the hardware-supported delay rather than their original millisecond value.
- Suspend manually remaps BAR 0 even though the driver already has `priv->membase`; mapping failures during PM transitions become suspend/resume failures.

## Test/Build Signals
- Build signal: successful compilation requires both generic 8250 symbols and the local `SERIAL_8250_PCI` namespace import for `serial8250_pci_setup_port()`.
- Build signal: the `static_assert` checks that the logical-to-physical mapping array covers subdevice IDs through `PCI_SUBDEVICE_ID_EFAR_PCI1XXXX_1p3`.
- Runtime probe signal: expected hardware bring-up includes BAR 0 mapping, system lock acquisition, device revision read, IRQ vector allocation, active-block writes, wake register writes, and nonnegative 8250 line numbers.
- Runtime data-path signal: C0+ devices should exercise `pci1xxxx_handle_irq()` and update RX/TX/error counters through burst status; older revisions should fall back to standard 8250 IRQ handling.
- Runtime PM signal: suspend should leave wake sources armed, D3 reset disabled, and PCI wake enabled; resume should clear reset-disable state and successfully resume all registered 8250 ports.
