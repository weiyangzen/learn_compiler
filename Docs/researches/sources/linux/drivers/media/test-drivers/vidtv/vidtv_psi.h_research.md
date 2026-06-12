# Research: sources/linux/drivers/media/test-drivers/vidtv/vidtv_psi.h

## Purpose
This header defines the public PSI model and serialization contract for vidtv. It documents DVB/MPEG table constants, table/descriptor packed structures, ownership-assignment helpers, section length update APIs, writer argument structs, and table lifecycle functions.

## Important APIs/Data Structures
- Constants define section length offsets and fixed PIDs for PAT, SDT, NIT, and EIT.
- Descriptor structures cover generic descriptors, service, registration, network name, service list, and short event descriptors.
- Table structures cover `vidtv_psi_table_header`, PAT programs/tables, PMT streams/tables, SDT services/tables, NIT transports/tables, and EIT events/tables.
- Writer argument structs provide destination buffer, offset, table pointer, buffer size, PID where applicable, and continuity counter pointers.
- Public APIs include constructors, destructors, assignment helpers, clone helpers, section length updaters, PMT lookup helpers, and table writers.

## Control Flow
Callers include this header to allocate and populate PSI tables in memory, then hand them to `*_write_into` functions for MPEG-TS serialization. Ownership is explicit: assignment APIs free existing loops and transfer the new loop to the owning table. After content changes, section length update functions keep encoded lengths consistent with linked-list contents.

## Dependencies
The header includes only Linux integer types directly, while the implementation requires kernel allocation, endian conversions, and TS packet writing. The packed structs mirror ISO/IEC 13818-1 and ETSI EN 300 468 bit layouts, so users must respect byte order and bitfield constraints.

## Integration Points
This is the main contract between vidtv channel/mux setup and PSI serialization. Audio/video encoders provide PMT stream metadata, channel/service code creates SDT/NIT/EIT descriptors, and mux code passes buffers and continuity counters into the writer APIs.

## Risks
Packed network-facing structs expose bitfields that must be initialized via helper functions rather than ad hoc writes. Linked lists make ownership easy to mis-handle if callers reuse nodes after assignment. Fixed maximum section lengths require users to consider descriptor and event growth. Header declarations allow passing mutable strings into descriptors; callers need stable content until initialization copies or stores it as implemented.

## Test/Build Signals
Any compile break in vidtv PSI consumers should surface through this header. Functional signals are successful construction and destruction of every declared table type, TS captures with parsable PSI sections, and userspace DVB tools recognizing services, PMTs, network information, and EIT events.
