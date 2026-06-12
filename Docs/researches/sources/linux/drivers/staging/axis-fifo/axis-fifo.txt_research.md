# Research: sources/linux/drivers/staging/axis-fifo/axis-fifo.txt

## Purpose
Documents the Device Tree binding and operating constraints for the Xilinx AXI-Stream FIFO v4.1-compatible staging driver.

## Important APIs/Data Structures
Lists compatible strings `xlnx,axi-fifo-mm-s-4.1`, `4.2`, and `4.3`; required register/interrupt properties; FIFO depth and enable flags; and many Xilinx-generated properties ignored or unsupported by the driver.

## Control Flow
The document explains that the C driver creates a character device for standard open/read/write/close access and supports only store-forward mode with a 32-bit AXI4-Lite interface.

## Dependencies
Depends on Xilinx PG080 semantics and Device Tree properties generated for AXI FIFO IP.

## Integration Points
The binding data is consumed by `axis_fifo_parse_dt()` and `axis_fifo_probe()` in `axis-fifo.c`. The example node demonstrates how platform firmware should instantiate the driver.

## Risks
The text is a legacy `.txt` binding, not YAML. It lists properties the driver ignores and unsupported features that firmware may still describe, so mismatches between binding and enforced validation are possible.

## Test/Build Signals
Runtime probe should succeed with one of the listed compatible strings, MMIO resource, IRQ, 32-bit RX/TX data widths, FIFO depth properties, and RX/TX enable flags.
