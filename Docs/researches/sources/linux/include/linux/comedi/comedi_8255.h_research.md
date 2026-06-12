# Research: sources/linux/include/linux/comedi/comedi_8255.h

## Purpose
This header declares COMEDI helper support for 8255-compatible digital I/O chips.

## Important APIs/Data Structures
Macros define register offsets for ports A, B, C, the control register, and control-word bits for port direction/mode. APIs include `subdev_8255_io_init()`, `subdev_8255_mm_init()`, `subdev_8255_cb_init()`, and `subdev_8255_regbase()`.

## Control Flow
A driver initializes an 8255-backed COMEDI subdevice through an I/O-port, MMIO, or callback-based helper. The helper configures instruction handlers and state for digital input/output operations.

## Dependencies
It depends on COMEDI device and subdevice types, `BIT()`, `CONFIG_HAS_IOPORT`, and platform register access. The I/O-port initializer returns `-ENXIO` when port I/O is disabled.

## Integration Points
It integrates common 8255 digital I/O handling into board-specific COMEDI drivers.

## Risks
Port direction control is packed into a single control byte, so incorrect mode bits can invert intended input/output behavior. The I/O-port path is unavailable on architectures without port I/O.

## Test/Build Signals
Build signals include successful compilation for IO, MMIO, and callback users. Runtime signals include correct DIO direction configuration and bit read/write behavior through COMEDI instructions.
