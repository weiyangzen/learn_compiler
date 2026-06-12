# Research: sources/linux/net/ethtool/cmis_cdb.c

## Purpose
This file implements the low-level CMIS Command Data Block engine used by ethtool module firmware flashing. It discovers CMIS capabilities, validates optional passwords, composes CDB commands, writes LPL/EPL payloads through module EEPROM pages, polls completion/status/module conditions, and reads replies.

## Important APIs and Data Structures
Exported internal APIs include `ethtool_cmis_get_max_lpl_size()`, `ethtool_cmis_cdb_compose_args()`, `ethtool_cmis_page_init()`, `ethtool_cmis_cdb_check_completion_flag()`, `ethtool_cmis_cdb_init()`, `ethtool_cmis_cdb_fini()`, `ethtool_cmis_wait_for_cond()`, and `ethtool_cmis_cdb_execute_cmd()`. Important local layouts model CMIS revision, CDB advertisement, password entry, query status, module features, wait-state replies, and generic reply headers.

## Control Flow
Initialization allocates `struct ethtool_cmis_cdb`, reads CMIS revision from page 0, rejects revisions below 4, reads CDB advertisement from page 1, optionally writes and validates a password through Query Status, then queries Module Features for maximum completion time. Command execution computes the checksum over the request up to the EPL pointer, checks LPL size against the negotiated extension, writes the request body to page 0x9f, writes EPL data across pages 0xa0-0xaf if present, writes the command ID last to trigger execution, waits for completion and status as requested by flags, and reads the reply payload if expected.

## Dependencies
The file depends on driver `get_module_eeprom_by_page` and `set_module_eeprom_by_page`, jiffies/time polling, netlink extack for driver callback errors, firmware notification helpers from `module_fw.h`, and CMIS layouts from `cmis.h`.

## Integration Points
`cmis_fw_update.c` builds firmware-management commands on top of this command engine. Device drivers or SFP infrastructure provide page read/write callbacks. Error strings in `args->err_msg` are propagated to ethtool module firmware flash notifications.

## Risks
Checksum coverage, endian conversion, offsets, and page ranges are critical. EPL writes must respect page and offset limits and negotiated read/write length extension. Polling uses `-EBUSY`, timeout conversion, and optional fail predicates; wrong flags can hang until timeout or miss failures. Reply validation currently depends on reply length and check-code presence.

## Test and Build Signals
Build coverage comes through `cmis_cdb.o` in `ethtool_nl.o`. Runtime signals include successful capability discovery, correct failure notifications for unsupported CMIS/CDB/password cases, and firmware flashing progressing past command execution without timeout or CDB status errors.
