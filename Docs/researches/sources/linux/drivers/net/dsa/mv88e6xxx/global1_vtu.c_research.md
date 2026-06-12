# Research: sources/linux/drivers/net/dsa/mv88e6xxx/global1_vtu.c

## Purpose
`global1_vtu.c` implements VLAN Translation Unit and Spanning Tree Unit operations for several mv88e6xxx generations, plus VTU violation interrupt handling.

## Important APIs/data structures
Important functions are `mv88e6xxx_g1_vtu_getnext()`, generation-specific VTU getnext/loadpurge functions for 6185/6352/6390 layouts, `mv88e6xxx_g1_vtu_flush()`, `mv88e6xxx_g1_stu_getnext()`, generation-specific STU getnext/loadpurge functions, and VTU problem IRQ setup/free. It operates on `struct mv88e6xxx_vtu_entry` and `struct mv88e6xxx_stu_entry`.

## Control flow
The common VTU path waits for BUSY clear, optionally writes the starting VID for the first invalid iterator entry, issues VTU_GET_NEXT, then reads validity and VID. Generation-specific wrappers decode membership, FID, SID, state, and policy fields from either three 6185-style VTU/STU data registers or two 6390-style packed data registers. Load/purge waits, writes VID and only writes membership/FID/SID when the entry is valid, then issues VTU_LOAD_PURGE or STU_LOAD_PURGE. Flush zeros `chip->fid_bitmap` before issuing FLUSH_ALL. VTU IRQ handling clears violation state, reads SPID and VID, traces member/miss violations, and increments per-port counters.

## Dependencies
The file depends on `global1.h` register definitions, Global1 accessors, chip size helpers such as `mv88e6xxx_num_ports()` and `mv88e6xxx_num_databases()`, Linux IRQ/irqdomain APIs, and tracepoints. It shares register offsets with `devlink.c` snapshot code.

## Integration points
VLAN and bridge STP programming call the VTU/STU load and iteration functions through chip ops. Devlink VTU/STU snapshots use the get-next helpers and raw register reads. The IRQ setup maps `MV88E6XXX_G1_STS_IRQ_VTU_PROB` from the Global1 IRQ domain.

## Risks
The data packing differs by generation; using a 6185 helper on 6390-style data, or the reverse, corrupts member/state interpretation. VTU iteration relies on callers setting `entry->valid = false` for the initial seek. Flush also clears software FID tracking, so callers must rebuild it as VLANs are reinstalled. Violation handling indexes `chip->ports[spid]` without a visible bounds check in this file.

## Test/build signals
Runtime signals include VLAN add/delete/show working across ports, STP state changes reflected in hardware, devlink VTU/STU snapshots showing expected raw entries, VTU flush clearing VLANs and FID bitmap, and VTU violation trace/counter increments under invalid VLAN traffic.
