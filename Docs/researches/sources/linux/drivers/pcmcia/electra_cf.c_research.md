# Research: sources/linux/drivers/pcmcia/electra_cf.c

## Purpose
This file implements the PA Semi Electra CompactFlash socket driver. It exposes the board's CompactFlash slot as a static-map PCMCIA socket, handles GPIO-based card detect and voltage switching, and uses polling plus IRQ handling to notify the PCMCIA core.

## Important APIs/data structures
- `struct electra_cf_socket` embeds `struct pcmcia_socket` and stores timer state, mapped memory/I/O/GPIO bases, physical memory details, IRQ, and GPIO bit numbers.
- `electra_cf_ops` implements `pccard_operations` for init, status, socket power/reset, I/O map, and memory map.
- `electra_cf_driver` is an OF platform driver matching compatible string `"electra-cf"`.

## Control flow
Probe reads two OF address resources for memory and I/O, maps them, maps the fixed GPIO controller base, maps the OF IRQ, requests the IRQ, reads GPIO properties, reserves memory and I/O regions, fills static socket fields, registers the socket, marks it active, and starts detection through the timer. The timer compares current GPIO card-detect state to cached `present` and calls `pcmcia_parse_events()` on changes, then rearms while active. `set_socket()` treats reset as power-off, selects 3.3 V or 5 V GPIO output bits, and writes through GPIO enable-write bits. Memory mapping rejects nonzero `card_start`, maps attribute memory at the base, and common memory at base plus `0x800`.

## Dependencies
The driver depends on Open Firmware address/IRQ/property helpers, PA Semi platform device support, little-endian GPIO register accessors, PCMCIA socket services, Linux IRQ/timer APIs, and static resource operations.

## Integration points
It integrates with the PCMCIA core via `pcmcia_register_socket()` and `pccard_static_ops`. Device tree supplies the `electra-cf` node, memory ranges, IRQ, and GPIO bit properties `card-detect-gpio`, `card-vsense-gpio`, `card-3v-gpio`, and `card-5v-gpio`.

## Risks
The GPIO base is hard-coded to `0xfc103000`, making this driver tightly coupled to the board. `card-vsense-gpio` is parsed but not used in status selection; the driver reports CF as always 3 V. The `set_socket()` switch accepts `5`, while the PCMCIA core commonly uses `50` for 5.0 V, so voltage units are a point to verify against platform expectations. Polling remains necessary even with IRQs.

## Test/build signals
Build is controlled by `CONFIG_ELECTRA_CF`. Runtime signals include OF match, successful region reservation, `pcmcia_register_socket()` success, device info logging with memory/I/O/IRQ, timer-driven detect events, and correct CF resource mapping.
