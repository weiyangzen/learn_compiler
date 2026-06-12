# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/psoc_spi_regs.h

## Purpose
This header defines the pSOC SPI controller register map. The naming strongly matches a Synopsys DesignWare SSI-style controller with control, FIFO, interrupt, data, and sampling-delay registers.

## Important APIs/Data Structures
The `mmPSOC_SPI_*` namespace includes controller configuration registers `CTRLR0`, `CTRLR1`, `SSIENR`, `MWCR`, chip-select and baud-rate controls `SER` and `BAUDR`, transmit/receive FIFO threshold and level registers, status and interrupt mask/status registers, interrupt clear registers, an identification/version pair, a large contiguous `DR0..DR35` data-register bank, and `RX_SAMPLE_DLY`.

## Control Flow
The implied SPI transaction flow is conventional: disable the controller, program frame format and baud rate, set FIFO thresholds, enable the desired slave select, push or pull words through the data registers while watching FIFO levels and status bits, then service or clear interrupts as needed. Sampling delay can be adjusted for timing closure on marginal links.

## Dependencies
This header depends on external bitfield definitions or controller knowledge because only addresses are present. It also depends on board-specific SPI wiring, attached flash or peripherals, and any boot flow that uses this controller for image retrieval.

## Integration Points
The SPI block integrates with boot media access, firmware update paths, and possibly external management peripherals. Status, interrupt, and FIFO registers connect it to a typical interrupt-driven or polling transfer engine in low-level driver code.

## Risks
Because the data registers are presented as a long indexed bank, code can easily assume the wrong access width or FIFO semantics. Timing is another risk: bad baud-rate or sample-delay programming can produce intermittent data corruption that is hard to distinguish from media faults. Interrupt-clear registers also require care because read-to-clear versus write-to-clear behavior is not documented here.

## Test/Build Signals
Build-time proof is limited to macro expansion. Runtime validation would include successful reads and writes against known SPI devices, FIFO levels behaving as expected under transfer load, status bits transitioning coherently, and stable operation across different baud-rate and sample-delay settings.
