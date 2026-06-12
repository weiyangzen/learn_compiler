# Research: sources/linux/tools/testing/selftests/powerpc/nx-gzip/include/nxu.h

## Purpose
Defines the main NX-GZIP hardware ABI structures, constants, endian field accessors, and utility declarations used by user-space compression/decompression tests.

## Important APIs/Data Structures
Important data structures include `union nx_qw_t`, `struct nx_dde_t`, `struct nx_csb_t`, `struct nx_ccb_t`, stamped CRB structures, `struct nx_gzip_cpb_t`, and combined CRB/CPB request layouts. It also defines DHT/DDE sizes, timer/debug macros, and maximum fault counts.

## Control Flow
Test code builds DDE lists for source/target buffers, fills CPB metadata and CRB command fields, submits the command via VAS, then reads CSB/CPB output fields through endian-aware helpers to update stream state.

## Dependencies
Includes `stdint.h`, `endian.h`, `nx.h`, and optionally PowerPC timebase support. The structures depend on exact 16-byte alignment and hardware-defined field packing.

## Integration Points
This is the central shared contract among `gzfht_test.c`, `gunz_test.c`, and `gzip_vas.c`.

## Risks
Layout, alignment, and endian conversion mistakes can cause accelerator faults or corrupted gzip streams. Because many fields are unions over bit ranges, incorrect accessor use is a high-risk maintenance area.

## Test/Build Signals
Successful hardware jobs with correct processed-byte counts, checksums, and completion codes indicate the structure definitions and accessors match the NX-GZIP ABI.
