# Research: sources/linux/include/dt-bindings/net/pcs-rzn1-miic.h

## Purpose
Defines Renesas RZ/N1 MIIC internal Ethernet port selectors.

## Important APIs/Data Structures
The constants enumerate GMAC, RTOS, SERCOS, EtherCAT, switch, and HSR ports in the MIIC connection matrix.

## Control Flow
Device trees use these IDs to describe internal Ethernet-port connections. The PCS/MIIC driver programs the matrix according to the selected port combination.

## Dependencies
Self-contained; values come from the RZ/N1 internal connection matrix.

## Integration Points
Integrated by RZ/N1 Ethernet switch, GMAC, industrial Ethernet, and PCS/MIIC device-tree nodes.

## Risks
The header notes that only some combinations are valid in hardware. Individual constants can compile while the aggregate port matrix is unsupported.

## Test/Build Signals
Signals include dtbs_check, MIIC/PCS probe success, and Ethernet/industrial-network ports connected to the intended internal MAC or switch path.
