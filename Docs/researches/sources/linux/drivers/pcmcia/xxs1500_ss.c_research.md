# Research: sources/linux/drivers/pcmcia/xxs1500_ss.c

## Purpose
Implements PCMCIA socket services for the MyCable XXS1500 Au1x00-based system using fixed memory windows and GPIO-controlled power/status lines.

## Important APIs/data structures
Defines `struct xxs1500_pcmcia_sock`, embedding `struct pcmcia_socket` plus physical IO/attribute/memory bases, remapped IO pointer, and previous socket flags. Provides `xxs1500_pcmcia_operations` for init, suspend, status, socket configure, IO map, and memory map.

## Control flow
Platform probe allocates the socket, reads named resources `pcmcia-attr`, `pcmcia-mem`, and `pcmcia-io`, remaps IO while compensating for `mips_io_port_base`, fills static-map socket fields, requests a card-detect IRQ, and registers the socket. Configure supports only 0V and 3.3V Vcc, controls power, reset, and buffer-enable GPIOs, and delays after reset deassertion. Status samples detect, voltage-key, power, reset/ready, and battery GPIOs.

## Dependencies
Depends on Au1x00/MIPS platform headers, legacy GPIO APIs, platform resources, PCMCIA socket services, and `pccard_static_ops`.

## Integration points
Registers as platform driver `"xxs1500_pcmcia"`. The PCMCIA core sees a static-map `SS_CAP_PCCARD` socket with fixed IO/memory/attribute spaces.

## Risks
Only 3.3V cards are supported; 5V voltage keys are reported as unsupported `SS_XVCARD`. IO remap arithmetic subtracts `mips_io_port_base`, so pointer handling is architecture-specific. Card detect uses one of two detect GPIOs for edge IRQs while status requires both low.

## Test/build signals
Runtime validation includes presence of all three named resources, successful IO remap and card-detect IRQ request, socket registration, and correct GPIO transitions for power/reset.
