# Research: sources/linux/drivers/comedi/drivers/addi_watchdog.h

## Purpose
This header declares the small shared watchdog helper interface used by several ADDI-DATA Comedi drivers.

## Important APIs/Data Structures
- Forward declaration of `struct comedi_subdevice`.
- `void addi_watchdog_reset(unsigned long iobase);`
- `int addi_watchdog_init(struct comedi_subdevice *s, unsigned long iobase);`

## Control Flow
There is no control flow in the header itself. Drivers include it so they can reset a raw watchdog register block during board reset or initialize a Comedi subdevice slot using the shared watchdog implementation from `addi_watchdog.c`.

## Dependencies
- Consumed by ADDI-DATA board drivers and implemented by `addi_watchdog.c`.
- Requires Comedi subdevice definitions in consumers.

## Integration Points
This header is the coupling point between low-level board drivers and the reusable watchdog helper module. It keeps board code small by hiding the watchdog subdevice implementation details behind two functions.

## Risks
- Very small API surface means any ABI change here would ripple across multiple drivers.
- Because it only forward-declares `struct comedi_subdevice`, consumers must include proper Comedi headers elsewhere.

## Test/Build Signals
- Build success for dependent drivers is the main signal.
- Runtime behavior is validated indirectly through the parent drivers that call the helper functions.
