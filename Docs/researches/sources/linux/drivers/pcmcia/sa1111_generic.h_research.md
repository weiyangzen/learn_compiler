# Research: sources/linux/drivers/pcmcia/sa1111_generic.h

## Purpose
Defines the SA1111 PCMCIA socket wrapper and declares generic plus board-specific SA1111 PCMCIA helpers.

## Important APIs/data structures
`struct sa1111_pcmcia_socket` embeds `struct soc_pcmcia_socket`, stores the owning `struct sa1111_dev`, and links sockets through `next`. `to_skt()` converts from the embedded SoC socket. Prototypes expose generic add/configure/status functions and board initializers.

## Control flow
No standalone control flow exists. The structure supports allocation in `sa1111_generic.c`, where sockets are linked into device driver data for removal.

## Dependencies
Includes `soc_common.h` and `sa11xx_base.h`; relies on SA1111 device declarations from platform headers included by users.

## Integration points
Used by SA1111 generic and board files to share one socket representation while delegating machine-specific power control.

## Risks
The linked-list ownership model means board/generic code must agree that each allocation is freed by the generic remove path. `to_skt()` assumes the `soc` member remains first-class embedded storage.

## Test/build signals
Compile/link success of SA1111 generic and board files validates the declarations. Runtime validation is indirect through socket registration and linked-list cleanup.
