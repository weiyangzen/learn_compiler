# Research: sources/linux/arch/mips/cavium-octeon/executive/cvmx-helper-rgmii.c

## Purpose
Implements bring-up, loopback, and link-speed reconfiguration for RGMII/GMII/MII style interfaces handled through GMX and ASX blocks.

## Important APIs/Data Structures
- `__cvmx_helper_rgmii_probe()`, `__cvmx_helper_rgmii_enable()`, `__cvmx_helper_rgmii_link_get()`, and `__cvmx_helper_rgmii_link_set()` are the core interface hooks.
- `cvmx_helper_rgmii_internal_loopback(int port)` programs a port into internal loopback.
- `__cvmx_helper_errata_asx_pass1()` encodes a CN38XX pass 1 water-mark workaround.
- The file heavily manipulates GMX, ASX, NPI debug, and PKO queue QoS CSRs.

## Control Flow
Probe reads `CVMX_GMXX_INF_MODE(interface)` and infers whether the interface is wired as RGMII or GMII/MII, returning 2 to 4 ports depending on family and mode. Enable validates that the GMX interface is active, programs ASX TX/RX port enables, sets pause timing and clock values per port, applies pass-1 errata or preamble-relaxation settings, calls `__cvmx_helper_setup_gmx()`, then enables each GMX port and the related interrupt blocks. Link-get first checks ASX internal loopback, otherwise delegates to board-specific link retrieval. Link-set is the most complex path: it disables RX and PKO queue traffic, suppresses backpressure, waits for GMX idle through `CVMX_DBG_DATA`, disables the port, rewrites duplex, speed, slot/burst timing, handles special MII clocks on CN30XX/CN50XX, then restores RX, queue QoS masks, backpressure, and the original port enable state.

## Dependencies
Depends on helper port-number translation, board link helpers, PKO queue query helpers, and a wide range of GMX/ASX/NPI register definitions. It also relies on `cvmx_sysinfo_get()` for simulator detection and CPU clock.

## Integration Points
This file is the RGMII/GMII implementation behind `cvmx_helper_link_get()/set()` and the helper initialization flow. It coordinates closely with PKO queue management and interrupt enable helpers.

## Risks
Live speed changes are disruptive because the code temporarily disables RX, TX scheduling, and backpressure. The idle waits can still time out while the function proceeds, and comments note a chance of GMX lockup if speed changes happen while not idle. Board-specific link reporting is a separate risk surface.

## Test/Build Signals
Runtime confidence comes from successful interface enable, expected link transitions, and lack of `cvmx_dprintf()` model/clock errors. The code also emits behaviorally visible changes such as queue quiescing and loopback forcing a 1 Gbps full-duplex status.
