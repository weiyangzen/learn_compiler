# Research: sources/linux/arch/m68k/include/asm/amipcmcia.h

## Purpose
This header provides the Amiga PCMCIA control interface layered on top of the Gayle chip. It exposes reset/configuration routines, status helpers, IRQ toggles, and card-information tuple constants.

## Important APIs/Data Structures
The exported functions are `pcmcia_reset`, `pcmcia_copy_tuple`, `pcmcia_program_voltage`, `pcmcia_access_speed`, `pcmcia_write_enable`, and `pcmcia_write_disable`. Inline helpers `pcmcia_read_status`, `pcmcia_get_intreq`, `pcmcia_ack_int`, `pcmcia_enable_irq`, and `pcmcia_disable_irq` operate directly on Gayle registers. The header also defines voltage/speed constants and a broad set of tuple IDs such as `CISTPL_CONFIG`, `CISTPL_CFTABLE_ENTRY`, `CISTPL_MANFID`, and `CISTPL_FUNCID_*`.

## Control Flow
The expected flow is: detect insertion via `PCMCIA_INSERTED`, configure voltage and access speed, read tuples through `pcmcia_copy_tuple`, enable IRQs, and acknowledge pending interrupts by writing the Gayle request register. All of that is encoded as simple MMIO helpers rather than a larger abstraction.

## Dependencies
It depends directly on `asm/amigayle.h`, inheriting the Gayle register block and bit definitions.

## Integration Points
This header connects Amiga machine code to PCMCIA/card services, low-level CIS tuple parsing, and interrupt setup for inserted cards.

## Risks
The inline acknowledgment helper writes a fixed mask (`0xf8`) rather than the caller-provided value, so consumers must understand the hardware’s write-to-clear behavior. Incorrect voltage or speed selection is also a real hardware risk on physical cards.

## Test/Build Signals
The strongest signals are runtime: card insertion detection, tuple reads, stable interrupt delivery, and successful I/O on supported PCMCIA devices. Build-time validation is simple inclusion by Amiga PCMCIA support code.
