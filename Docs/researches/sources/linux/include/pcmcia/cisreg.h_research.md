# Research: sources/linux/include/pcmcia/cisreg.h

## Purpose
This header defines PCMCIA Configuration and Status Register offsets and bit masks for classic PC Card, CardBus function event registers, and indirect memory access registers.

## Important APIs/Data Structures
- `CISREG_*` offsets name COR, CCSR, PRR, SCR, ESR, I/O base/size, CardBus function event/mask/state/force, and indirect-control/address/data registers.
- `COR_*` bits control function enable, address decode, interrupt request enable, level request, and soft reset.
- `CCSR_*`, `PRR_*`, `SCR_*`, `ESR_*`, `CBFN_*`, `FEMR_*`, and `ICTRL0_*` macros describe status, event, socket/copy, attention, wake, interrupt, and indirect-access control fields.

## Control Flow
Socket or client drivers read and write these offsets in a card's configuration space to enable functions, configure I/O decoding, acknowledge interrupts/events, inspect ready/write-protect/battery signals, control power/audio, and access indirect memory windows.

## Dependencies
The header is self-contained and relies on PCMCIA/CardBus register layout defined by hardware specifications. Actual accessors are provided by socket services and client drivers.

## Integration Points
It integrates with PCMCIA core configuration, CardBus event handling, multifunction card setup, and drivers that manipulate card configuration registers after parsing CIS tuples.

## Risks
Register offsets and bit meanings are hardware ABI. Writing the wrong COR/CCSR bits can disable a function, reset a card, or lose interrupts. CardBus and classic PCMCIA fields are adjacent but not interchangeable. Access width and attribute/common-memory space selection must be handled by callers.

## Test/Build Signals
Build signal is inclusion by PCMCIA/CardBus code. Runtime tests require card or emulator coverage for function enable/reset, interrupt acknowledgement, event masks, power-down, indirect access, and multifunction configuration.
