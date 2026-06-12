# Research: sources/linux/include/pcmcia/ciscode.h

## Purpose
This header is a catalog of known PCMCIA manufacturer and product IDs used to identify legacy cards from CIS manufacturer/product tuples.

## Important APIs/Data Structures
- `MANFID_*` macros define manufacturer IDs for vendors such as 3Com, Accton, Adaptec, IBM, Intel, Linksys, Megahertz, Nokia, Olicom, Quatech, Socket, TDK, Xircom, and others.
- `PRODID_*` macros define product IDs for specific cards or product families.
- No functions or structs are declared.

## Control Flow
There is no executable flow. PCMCIA drivers or matching tables compare parsed CIS manufacturer/card IDs against these constants to identify hardware or apply quirks.

## Dependencies
The header is self-contained and depends on the PCMCIA CIS tuple convention that manufacturer and product identifiers are 16-bit values.

## Integration Points
PCMCIA client drivers, device ID tables, and CIS parsing paths can include this file to avoid duplicating numeric IDs. It complements `cistpl.h` tuple parsing and `device_id.h` table macros.

## Risks
The IDs are historical hardware identifiers; wrong values cause devices to bind incorrectly or miss driver quirks. Some vendors share manufacturer IDs or have broad product-family constants, so matching should remain as specific as practical.

## Test/Build Signals
Build signal is successful inclusion by PCMCIA drivers. Runtime validation requires probing known cards or CIS fixtures and confirming parsed MANFID/PRODID values match the intended driver tables.
