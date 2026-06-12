# Research: sources/linux/drivers/net/fddi/skfp/h/smt.h

## Purpose
This header defines SMT 7.2 frame classes, types, versions, station IDs, the packed SMT header, and many SMT parameter structures used to build and parse station-management frames.

## Important APIs/Data Structures
Core definitions include SMT version IDs, frame type codes (`SMT_ANNOUNCE`, `SMT_REQUEST`, `SMT_REPLY`), class codes (`SMT_NIF`, `SMT_SIF_CONFIG`, `SMT_SIF_OPER`, `SMT_ECF`, `SMT_RAF`, `SMT_RDF`, `SMT_SRF`, `SMT_PMF_GET`, `SMT_PMF_SET`, `SMT_ESF`), maximum echo/info lengths, `struct smt_sid`, and packed `struct smt_header`.

The generic `struct smt_para` and `SMTSETPARA()` macro underpin parameter encoding. The file defines many concrete parameters such as UNA, station descriptor, station state, timestamp, policies, latency, neighbors, path descriptors, MAC status/counters, priority values, PHY LEM/EB data, and supporting PHY/MAC record types.

## Control Flow
The header does not execute code. SMT builders allocate an `SMbuf`, write `struct smt_header`, append parameter structures with `smt_para` headers, and set class/type/version/tid fields. Parsers use parameter IDs and sizes to locate typed structures.

## Dependencies
It depends on `struct fddi_addr`, `_packed`, and SKFP integer types. Feature macros such as `ESS`, `SBA`, `CONC`, and `CONC_II` affect available parameter IDs and test echo lengths.

## Integration Points
`ess.c` uses `struct smt_header` and SBA/RAF parameter structures to parse and construct allocation frames. `fddimib.h` embeds `struct smt_sid`. SMT core code uses these definitions for NIF/SIF/ECF/RDF/SRF/PMF processing. `fplustm.c` and FDDI frame code rely on SMT frame-control constants from `fddi.h` while payloads follow this header.

## Risks
The packed header and parameter structures are wire formats; padding or endian mistakes break interoperability. `smt_len` and parameter `p_len` must match actual appended data. Several comments note alignment requirements, so changing field order or packing is risky. Optional feature macros can hide parameter definitions needed by a frame path.

## Test/Build Signals
Build should verify packed layout and all parameter users under ESS and default SMT 7.2 support. Runtime tests should parse/build NIF/SIF/RAF/RDF/SRF/PMF frames, validate parameter length checks, swap parameter endianness, and ensure transaction IDs and station IDs are preserved.
