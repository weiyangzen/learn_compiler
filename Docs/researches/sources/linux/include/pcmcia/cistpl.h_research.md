# Research: sources/linux/include/pcmcia/cistpl.h

## Purpose
This header defines PCMCIA Card Information Structure tuple codes and parsed tuple data structures. It is the shared representation used after raw CIS bytes are decoded into device, version, manufacturer, function, configuration, power, I/O, IRQ, memory, geometry, and format metadata.

## Important APIs/Data Structures
- `cisdata_t` and `CISTPL_*` macros identify tuple codes including device, longlink, config, CFTABLE, MANFID, FUNCID, FUNCE, link target, and layer 2/3 tuples.
- Parsed tuple structs include `cistpl_device_t`, `cistpl_vers_1_t`, `cistpl_manfid_t`, `cistpl_funcid_t`, serial/modem/LAN/IDE extension structs, `cistpl_config_t`, `cistpl_power_t`, `cistpl_io_t`, `cistpl_irq_t`, `cistpl_mem_t`, and CFTABLE variants.
- `union cisparse_t` overlays all parsed tuple result types.
- `struct tuple_t` describes raw tuple search/request state and buffers.

## Control Flow
PCMCIA CIS walking code fills a `tuple_t` request, retrieves raw tuple bytes, and parses them into the corresponding member of `cisparse_t` based on `TupleCode`. Client drivers then use parsed configuration-table entries to select power, I/O, IRQ, memory, and function-specific settings.

## Dependencies
The header depends on legacy kernel typedefs (`u_char`, `u_short`, `u_int`) and PCMCIA CIS binary layout. It contains no parsing code; parser implementations must honor maximum counts and variable-length arrays.

## Integration Points
It is used by PCMCIA core tuple readers, socket services, client driver probe/configuration paths, and ID matching using `ciscode.h` and `device_id.h`.

## Risks
Many structures represent variable-length, untrusted card ROM data. Parsers must enforce maxima such as `CISTPL_MAX_DEVICES`, `CISTPL_IO_MAX_WIN`, `CISTPL_MEM_MAX_WIN`, and tuple data lengths before writing arrays. Union use requires matching the active tuple code. Legacy integer widths and alignment must match parser assumptions.

## Test/Build Signals
Build signal is successful inclusion by PCMCIA tuple parsers and drivers. Runtime/fixture tests should parse representative CIS images, malformed tuple lengths, multifunction longlinks, CFTABLE entries, serial/LAN/IDE FUNCE tuples, MANFID/PRODID tuples, and boundary counts.
