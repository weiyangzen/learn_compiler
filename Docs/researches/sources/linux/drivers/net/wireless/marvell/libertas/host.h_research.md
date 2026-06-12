# Research: sources/linux/drivers/net/wireless/marvell/libertas/host.h

## Purpose
`host.h` is the central firmware ABI header for the full Libertas driver. It defines command identifiers, action values, event codes, packet descriptors, and packed command payloads exchanged between host-side transport drivers and Marvell firmware.

## Important APIs/data structures
The file is data-structure heavy rather than function-oriented. Important definitions include `CMD_*` command numbers, `CMD_RET(cmd)`, command action constants such as `CMD_ACT_GET` and `CMD_ACT_SET`, MAC control bits, power-save actions, mesh actions, and firmware event codes `MACREG_INT_CODE_*`. `struct txpd` and `struct rxpd` describe transmit and receive packet descriptors placed before data frames. `struct cmd_header` is embedded in every firmware command. The many `cmd_ds_*` structures model specific command payloads for scan, association, SNMP MIB, radio control, sleep, key material, mesh config/access, host sleep, and hardware spec exchange.

## Control flow
There is no executable control flow. Runtime control flow in the C files depends on these numeric contracts: bus drivers receive command responses, copy bytes into `cmd_header`-based buffers, and the core command path sends `CMD_*` requests and checks `CMD_RET(*)` responses. TX/RX paths inspect and populate `txpd`/`rxpd` fields before handing packets to firmware or the network stack.

## Dependencies
The header depends on kernel integer/endian types and on Libertas TLV definitions from related headers. All structures are packed or little-endian where firmware layout requires exact byte representation.

## Integration points
`main.c`, `mesh.c`, `rx.c`, `tx.c`, and the SDIO/SPI/USB transports all consume command IDs and descriptor layouts from this file. Mesh integration relies on `CMD_MESH_CONFIG`, `CMD_MESH_ACCESS`, `MESH_STATS_NUM`, and mesh interface bit placement. Power management uses sleep and wake command structures.

## Risks
The main risk is ABI drift: changing field order, packing, sizes, endian annotations, or command numbers would break firmware communication. `txpd`/`rxpd` unions and bit fields require careful interpretation across old and new mesh firmware. Several constants encode undocumented firmware behavior, so cleanup can regress hardware compatibility.

## Test/build signals
Build coverage comes from every Libertas transport and core object that includes this header. Useful signals are compile-time layout warnings, sparse endian checks, successful command exchange at probe, correct association/scan behavior, and no command timeout or invalid response logs.
