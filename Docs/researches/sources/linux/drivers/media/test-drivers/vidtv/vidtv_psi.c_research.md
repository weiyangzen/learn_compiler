# Research: sources/linux/drivers/media/test-drivers/vidtv/vidtv_psi.c

## Purpose
This implementation builds and serializes DVB/MPEG Program Specific Information for the virtual DVB driver. It models PAT, PMT, SDT, NIT, and EIT sections plus descriptor loops, updates section lengths and versions, packetizes PSI into MPEG-TS packets, and computes table CRCs.

## Important APIs/Data Structures
- Exported constructors include `vidtv_psi_pat_table_init`, `vidtv_psi_pmt_table_init`, `vidtv_psi_sdt_table_init`, `vidtv_psi_nit_table_init`, `vidtv_psi_eit_table_init`, descriptor initializers, PAT program, PMT stream, SDT service, transport, and EIT event initializers.
- Exported writers `vidtv_psi_pat_write_into`, `vidtv_psi_pmt_write_into`, `vidtv_psi_sdt_write_into`, `vidtv_psi_nit_write_into`, and `vidtv_psi_eit_write_into` serialize sections through a shared TS packetization helper.
- Assignment helpers transfer ownership of linked lists into tables while recomputing descriptor loop lengths and table section lengths.
- Destroy helpers walk linked lists of descriptors, programs, streams, services, transports, events, and full tables.
- Internal helpers manipulate packed bitfields, CRCs, descriptor loop lengths, section lengths, and continuity-counter-driven TS packet headers.

## Control Flow
The normal flow is construct a table, append linked-list entries/descriptors, assign them to the table, recompute section length, then call a table-specific writer. Writers emit the common table header, table-specific fields, descriptor loops or entry loops, and finally the CRC, using `vidtv_psi_ts_psi_write_into` to split the bytes across 188-byte MPEG-TS packets. Version numbers are advanced when table content changes, and NIT/EIT/SDT/PMT helpers update nested loop lengths before the final section length is stored.

## Dependencies
This file depends on Linux kernel allocation, endian, CRC, string, and printk facilities, plus `vidtv_common.h`, `vidtv_psi.h`, and `vidtv_ts.h`. It relies on MPEG-TS constants and packet writers from the TS layer and on the header contracts for all packed PSI structures.

## Integration Points
`vidtv_mux` and channel setup code can use these APIs to build service metadata and repeatedly write PSI packets into the transport stream. PMT helpers integrate with PAT entries by mapping program numbers to PMT PIDs. Descriptor APIs integrate with stream encoders, for example registration descriptors for private stream formats, and EIT/NIT/SDT data feeds DVB userspace scan and guide behavior.

## Risks
The code performs many manual length, bitfield, and ownership updates; missed recomputation or assigning a list after using it elsewhere can corrupt output or double free. Packetization must preserve pointer-field and CRC boundaries across TS packets. Section length caps are enforced by warnings rather than full recovery paths. Flexible descriptor layouts and string lengths depend on allocation success and correct caller-provided data.

## Test/Build Signals
Build coverage comes from compiling the `vidtv` test driver with this file. Runtime signals include successful DVB scans, valid PAT/PMT/SDT/NIT/EIT parsing by userspace tools, stable continuity counters, and CRC-accepted PSI sections in captured TS output. Memory debugging should focus on descriptor/table destroy paths and assignment ownership changes.
