# Research: sources/linux/net/ethtool/cmis.h

## Purpose
This header defines the local CMIS CDB support contract used by ethtool module firmware flashing. It describes command payload sizes, command IDs, request/reply layouts, validation flags, and helper function prototypes.

## Important APIs and Data Structures
Core constants include `ETHTOOL_CMIS_CDB_LPL_MAX_PL_LENGTH`, `ETHTOOL_CMIS_CDB_EPL_MAX_PL_LENGTH`, `ETHTOOL_CMIS_CDB_CMD_PAGE`, and the CDB I2C address. Important structures are `struct ethtool_cmis_cdb`, `struct ethtool_cmis_cdb_request`, `struct ethtool_cmis_cdb_cmd_args`, `struct ethtool_cmis_cdb_rpl_hdr`, and `struct ethtool_cmis_cdb_rpl`. The command enum names query status, module features, firmware management, start/write/complete download, run image, and commit image commands. Validation flags include completion, status, and module-state polling.

## Control Flow
The header establishes the flow implemented by `cmis_cdb.c` and `cmis_fw_update.c`: initialize CMIS CDB state, compose command arguments, execute commands through module EEPROM page writes/reads, wait for requested conditions, and clean up.

## Dependencies
The declarations depend on `struct net_device`, `struct ethtool_module_eeprom`, firmware flashing parameter types, and CMIS page semantics from the ethtool module interface. The actual functions are provided by `cmis_cdb.c`.

## Integration Points
`cmis_fw_update.c` uses this header to perform firmware download and activation. `cmis_cdb.c` uses it as its exported internal API. The CDB request layout is also an integration point with the CMIS module specification and device EEPROM callbacks.

## Risks
The packed logical layout is represented with C structs and offsets; changing fields can break checksums and page writes. Maximum LPL/EPL sizes must match the CMIS command page constraints. Flags drive polling behavior, so incorrect flag selection can skip required readiness checks or wait on unsupported status bits.

## Test and Build Signals
Compiler checks ensure users match function prototypes. Runtime signals are successful CMIS firmware flashing, meaningful netlink error notifications, and EEPROM callbacks receiving correct page, offset, and length values.
