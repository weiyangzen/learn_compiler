# Research: sources/linux/drivers/net/ethernet/netronome/nfp/nfpcore/nfp_nsp.h

## Purpose
This header defines the public NSP management API and Ethernet-port data model. It also provides ABI feature predicates for optional NSP capabilities.

## Important APIs/Data Structures
Important types include opaque `struct nfp_nsp`, enums for Ethernet interface/media/autoneg/FEC/link modes, `struct nfp_eth_table`, `struct nfp_eth_table_port`, `struct nfp_nsp_identify`, `enum nfp_nsp_sensor_id`, `struct nfp_eth_media_buf`, and version enums. It declares NSP command APIs and Ethernet table/configuration helpers.

## Control Flow
Callers open an NSP handle for command sequences, use feature predicates based on ABI minor version, execute operations, then close the handle. Port configuration uses `nfp_eth_config_start()`, one or more `__nfp_eth_set_*()` mutations, and commit or cleanup end.

## Dependencies
It includes Linux types and Ethernet address definitions. Implementations are in `nfp_nsp.c`, `nfp_nsp_cmds.c`, and `nfp_nsp_eth.c`.

## Integration Points
This header is consumed by PF/app code that needs firmware management, port discovery, link configuration, sensors, module EEPROM, and media capability information.

## Risks
Feature predicates encode ABI minor-version thresholds, so mismatched firmware support can lead to unsupported operations. Flexible array sizing for `struct nfp_eth_table` requires correct allocation through the implementation.

## Test/Build Signals
Compile signals include correct struct and enum visibility. Runtime signals include feature-dependent behavior such as FEC, pause, media, and EEPROM operations returning `-EOPNOTSUPP` on older NSP ABIs.
