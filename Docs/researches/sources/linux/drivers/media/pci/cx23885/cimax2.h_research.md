# Research: sources/linux/drivers/media/pci/cx23885/cimax2.h

## Purpose
Declares the CIMax2 CI callback and lifecycle interface used inside the cx23885 driver.

## Important APIs/Data Structures
Declares CAM attribute/control read/write callbacks, slot reset/shutdown/TS enable callbacks, slot status polling, PCI interrupt status handling, `netup_ci_init`, and `netup_ci_exit`.

## Control Flow
No executable flow. The declarations match `struct dvb_ca_en50221` callback operations and cx23885 transport-port lifecycle hooks.

## Dependencies
Includes `<media/dvb_ca_en50221.h>` and requires `struct cx23885_dev` and `struct cx23885_tsport` declarations to be available to including files.

## Integration Points
Implemented by `cimax2.c` and used by cx23885 board/DVB setup paths for CI-capable boards.

## Risks
The header exposes low-level CI operations directly; callers must honor the single-slot assumption and pass initialized port/device state.

## Test/Build Signals
Compile/link checks ensure the cimax2 implementation is included in `cx23885.o`. Runtime validation follows CAM slot registration and interrupt behavior.
