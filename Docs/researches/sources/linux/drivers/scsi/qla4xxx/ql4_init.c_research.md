# Research: sources/linux/drivers/scsi/qla4xxx/ql4_init.c

## Purpose
`ql4_init.c` implements adapter initialization and selected DDB session state transitions for the qla4xxx iSCSI HBA driver. It configures PCI space, starts firmware, initializes request/response rings, reads flash/NVRAM identity data, waits for firmware readiness, allocates firmware-dump buffers, frees reserved firmware DDB slots, and reacts to firmware DDB state changes.

## Important APIs/Data Structures
Public APIs include `qla4xxx_free_ddb`, `qla4xxx_init_rings`, `qla4xxx_get_sys_info`, `qla4xxx_alloc_fw_dump`, `qla4_8xxx_pci_config`, `qla4xxx_pci_config`, `ql4xxx_lock_drvr_wait`, `qla4xxx_start_firmware`, `qla4xxx_free_ddb_index`, `qla4xxx_initialize_adapter`, `qla4xxx_ddb_change`, `qla4xxx_arm_relogin_timer`, `qla4xxx_flash_ddb_change`, `qla4xxx_process_ddb_changed`, and `qla4xxx_login_flash_ddb`.

Key data structures are `struct scsi_qla_host`, `struct ddb_entry`, `struct response`, `struct flash_sys_info`, `struct qla4_8xxx_minidump_template_hdr`, `struct addr_ctrl_blk`, and `struct dev_db_entry`. The file also uses host flags such as `AF_ONLINE`, `AF_INIT_DONE`, `AF_LINK_UP`, `AF_GET_CRASH_RECORD`, DPC flags such as `DPC_GET_DHCP_IP_ADDR`, and firmware states such as `FW_STATE_READY`, `FW_STATE_CONFIG_WAIT`, `FW_STATE_CONFIGURING_IP`, and `FW_STATE_WAIT_AUTOCONNECT`.

## Control Flow
The main initialization flow is `qla4xxx_initialize_adapter()`: reset EEPROM command state, call the chip-specific `pci_config`, disable interrupts, start firmware through `isp_ops->start_firmware`, enable 83xx mailbox interrupts when needed, query firmware version and system info, initialize local AEN data, initialize firmware control blocks and wait for readiness, optionally rebuild DDB state after reset, and set `AF_ONLINE`.

The 40xx firmware-start flow is `qla4xxx_start_firmware()`: determine MAC number on 4022/4032, acquire the driver semaphore, inspect existing hardware/firmware state, issue soft reset when needed, configure NVRAM, start firmware from flash, release the driver semaphore, get crash records if flagged, and initialize rings. `qla4xxx_fw_ready()` loops up to `ADAPTER_INIT_TOV`, issuing an initialize firmware command if firmware reports config-wait, collecting DHCP IP state when requested, tolerating selected IP-configuration/autoconnect waits, and deciding when firmware is ready enough for SCSI commands.

The DDB flow is event driven. `qla4xxx_process_ddb_changed()` looks up an internal `ddb_entry` by firmware index and delegates to the entry's `ddb_change` callback, usually `qla4xxx_ddb_change()` for normal sessions or `qla4xxx_flash_ddb_change()` for flash DDBs. These functions update session state, unblock or block libiscsi sessions, trigger login failure notifications, clear index bits, or arm relogin timers.

## Dependencies
This file depends on `ql4_def.h`, `ql4_glbl.h`, `ql4_dbg.h`, `ql4_inline.h`, and `<scsi/iscsi_if.h>`. It relies heavily on mailbox functions from `ql4_mbx.c`, NVRAM reads and semaphores from `ql4_nvram.c`, inline DDB lookup and interrupt helpers from `ql4_inline.h`, IOCB ring structures from `ql4_fw.h`, PCI helpers, DMA allocation, libiscsi session APIs, spinlocks, atomics, bits, and wait/sleep primitives.

## Integration Points
`qla4xxx_initialize_adapter()` is the integration point from probe and reset paths into this subset. `qla4xxx_init_rings()` prepares ring state consumed by `ql4_iocb.c` and `ql4_isr.c`. `qla4xxx_alloc_fw_dump()` relies on minidump mailbox wrappers in `ql4_mbx.c`. `qla4xxx_process_ddb_changed()` is called by `ql4_isr.c` after database-changed AENs. `qla4xxx_login_flash_ddb()` uses mailbox DDB commands to drive flash-backed target login from iSCSI session state.

## Risks
Initialization is sensitive to chip-family branching and hardware ordering. Missing barriers or register read-backs can leave firmware seeing stale queue state. Locking risks include driver semaphore acquisition around soft reset and flash/NVRAM locks during configuration. Firmware readiness tolerates some non-ready states, so changing those conditions can cause false failures or premature I/O. DDB state transitions interact with libiscsi session blocking/unblocking and relogin timers; incorrect transitions can produce repeated login failure, leaked DDB indices, or I/O to missing devices.

## Test/Build Signals
Build signals include successful compilation against all declared mailbox, NVRAM, and libiscsi APIs. Runtime signals include PCI configuration logs, firmware-start success, ring indices reset to zero, firmware version/status discovery, `AF_ONLINE` being set, correct DDB rebuild after reset, link and DHCP state settling, flash DDB login working, and firmware dump allocation on 80xx adapters. Negative-path signals include clean failure on invalid NVRAM checksum, mailbox timeout, missing link, and firmware error states.
