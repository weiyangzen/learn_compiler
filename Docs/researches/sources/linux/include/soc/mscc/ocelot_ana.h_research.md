# Research: sources/linux/include/soc/mscc/ocelot_ana.h

## Purpose
This header defines bit masks, field encoders, field masks, extraction helpers, register strides, and command constants for the Microsemi/Microchip Ocelot switch ANA block. The ANA block covers ingress analysis features such as MAC learning and aging, VLAN and ISDX table access, flooding, port parsing, sFlow sampling, storm limiting, policing, mirroring, sequence/stream filtering, and PTP-related classification controls.

## Important APIs/Data Structures
There are no functions or C structs in this file. The exported interface is a large macro register contract: `ANA_*_RSZ` stride constants, `ANA_*_M` masks, `ANA_*_X(x)` extractors, and command values such as `MACACCESS_CMD_*`, `ANA_TABLES_VLANACCESS_CMD_*`, and `SFIDACCESS_CMD_*`. These macros are intended to be consumed by Ocelot switch driver register read/modify/write helpers.

## Control Flow
The header has no executable control flow. Runtime flow is encoded indirectly through table command macros: callers compose data/index registers, issue a command field such as learn, forget, age, get-next, read, write, or init, then poll the hardware command state elsewhere.

## Dependencies
The file assumes Linux bit helpers `BIT()` and `GENMASK()` are already available through includers. It has only a local include guard and does not include other headers itself.

## Integration Points
It integrates with the Ocelot ANA target register map and with higher-level bridge, VLAN, forwarding database, traffic policing, TSN/stream filtering, and timestamping code that programs ANA registers. Its field names mirror hardware register names, so generated or table-driven Ocelot register access code can use them directly.

## Risks
The main risk is silent hardware misprogramming from wrong shifts, masks, or command values. Because macros do not type-check ranges, callers can pass oversized values that are truncated. Several table-access command fields rely on strict sequencing and polling outside this header.

## Test/Build Signals
Build coverage comes from compiling Ocelot switch drivers that include this header with `BIT()` and `GENMASK()` in scope. Functional signals are hardware-level tests around MAC learning/aging, VLAN membership, flooding, sFlow, storm control, stream filtering, policing, and PTP classification.
