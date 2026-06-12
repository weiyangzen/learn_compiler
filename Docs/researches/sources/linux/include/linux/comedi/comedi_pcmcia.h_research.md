# Research: sources/linux/include/linux/comedi/comedi_pcmcia.h

## Purpose
This header declares PCMCIA bus integration helpers for COMEDI drivers.

## Important APIs/Data Structures
Public APIs include `comedi_to_pcmcia_dev()`, `comedi_pcmcia_enable()`, `comedi_pcmcia_disable()`, `comedi_pcmcia_auto_config()`, `comedi_pcmcia_auto_unconfig()`, driver register/unregister helpers, and `module_comedi_pcmcia_driver()`.

## Control Flow
PCMCIA probe code auto-configures a COMEDI device from a `struct pcmcia_device` and low-level COMEDI driver. Remove paths auto-unconfigure. Drivers can enable or disable PCMCIA configuration using a configuration callback.

## Dependencies
It depends on PCMCIA device and driver types, COMEDI core types, and module registration macros.

## Integration Points
It maps PCMCIA card lifecycle events into COMEDI attach/detach and char-device exposure.

## Risks
The enable helper requires a valid configuration callback and correct card resources. Bus-device conversion assumes the COMEDI device's hardware device was set consistently.

## Test/Build Signals
Build signals include PCMCIA and COMEDI support. Runtime signals include successful card probe auto-configuration and clean teardown when the card is removed.
