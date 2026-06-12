# Research: sources/linux/drivers/net/fddi/skfp/h/fddimib.h

## Purpose
This header defines the SKFP driver's in-memory FDDI SMT MIB model. It stores station, MAC, path, port, ESS/SBA, private counter, status, timer, and OID data used by station management, hardware programming, and reporting.

## Important APIs/Data Structures
Foundational typedefs include `Counter`, `TimeStamp`, `LongAddr`, `Timer_2`, `Timer`, `ResId`, `SMTEnum`, and `SMTFlag`. `SetCountType` combines a counter with a timestamp.

The central type is `struct fddi_mib`. It contains station-wide SMT identity/config/status fields, optional ESS static allocation fields, optional SBA command fields, one `m[]` MAC array with timer values, neighbor addresses, counters, RMT state, duplicate-address flags, and hardware-present flags, one `a[]` path array with SBA payload/overhead and RTM timers, one `p[]` port array with port type, path, requested paths, LER/LEM counters, PCM state, withhold state, and hardware-present flags, plus private SMT counters. `MAC0` and `PATH0` name the primary single MAC/path indexes.

OID constants at the end map internal MIB fields to statistics identifiers such as CFM state, PCM states, RMT state, UNA/DNA, MAC error/lost counters, LEM counters, and private ECF/PMF/RDF counters.

## Control Flow
The header does not execute code. State machines and hardware modules mutate the MIB directly: CFM writes station status, port current paths, MAC placement, and downstream port type; ECM writes ECM state and bypass/remote disconnect flags; FORMAC updates MAC timers/counters and duplicate-address-related fields; ESS updates path SBA payload and overhead.

## Dependencies
It depends on `struct fddi_addr` from `fddi.h`, `struct smt_sid` from `smt.h`, feature macros such as `ESS` and `SBA`, and sizing macros `NUMMACS`, `NUMPATHS`, and `NUMPHYS` from `cmtdef.h`.

## Integration Points
`struct fddi_mib` is embedded in `struct s_smc`, making it the shared contract among all SMT, RMT, CFM, ECM, PCM, ESS, FORMAC, and OS reporting paths. SMT parameter construction reads these fields to build NIF/SIF/RAF responses, while hardware code reads timer/address values to program FORMAC.

## Risks
The MIB is mutable shared state with no locking visible at this layer; interrupt and timer paths must be serialized by the surrounding driver. Feature macros change struct layout, so binary assumptions across modules must use the same config. Timer fields use FDDI-specific units and signed negative values in some MAC calculations. OID constants are external reporting contracts and should remain stable.

## Test/Build Signals
Build with and without `ESS`/`SBA` to catch layout and field reference issues. Runtime checks should verify MIB updates after CFM path transitions, ECM connect/disconnect, MAC counter overflow, ESS allocation changes, PCM state changes, and OID-based statistic reads.
