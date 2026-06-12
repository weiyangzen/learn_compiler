# Research: sources/linux/drivers/scsi/mpt3sas/mpt3sas_ctl.h

## Purpose

`mpt3sas_ctl.h` defines the user/kernel ABI and exported control-plane declarations for the MPT3SAS management module. It assigns miscdevice names and minors, declares ioctl opcodes, describes all ioctl payload layouts, defines diagnostic-buffer flags and unique IDs, and exposes kernel-callable MCTP passthrough helpers.

The header is the contract between management applications, `mpt3sas_ctl.c`, and selected in-kernel callers. Its layout choices matter because ioctl payload structures are copied directly across the user/kernel boundary.

## Important APIs/Data Structures

- `MPT2SAS_MINOR`, `MPT3SAS_MINOR`, `MPT2SAS_DEV_NAME`, and `MPT3SAS_DEV_NAME` define the two control misc devices, `mpt2ctl` and `mpt3ctl`.
- `MPT3_MAGIC_NUMBER` and ioctl macros such as `MPT3IOCINFO`, `MPT3COMMAND`, `MPT3EVENTQUERY`, `MPT3EVENTENABLE`, `MPT3EVENTREPORT`, `MPT3HARDRESET`, `MPT3BTDHMAPPING`, `MPT3DIAGREGISTER`, `MPT3DIAGRELEASE`, `MPT3DIAGUNREGISTER`, `MPT3DIAGQUERY`, `MPT3DIAGREADBUFFER`, `MPT3ADDNLDIAGQUERY`, and `MPT3ENABLEDIAGSBRRELOAD` define the ioctl command numbers and expected payload structures.
- `struct mpt3_ioctl_header` is embedded at the front of most payloads and carries `ioc_number`, `port_number`, and `max_data_size`.
- `struct mpt3_ioctl_iocinfo` returns adapter type, PCI identity, firmware/BIOS versions, driver version, SCSI ID, capability bits, and packed PCI bus/device/function information.
- `MPT3SAS_CTL_EVENT_LOG_SIZE`, `struct mpt3_ioctl_eventquery`, `struct mpt3_ioctl_eventenable`, `struct MPT3_IOCTL_EVENTS`, and `struct mpt3_ioctl_eventreport` define the event filtering and reporting ABI.
- `struct mpt3_ioctl_command` is the generic firmware passthrough wrapper. It holds timeout, user pointers for reply/data/sense buffers, transfer sizes, `data_sge_offset`, and a flexible one-byte `mf` request-frame tail. `struct mpt3_ioctl_command32` provides 32-bit pointer fields for compat mode.
- `struct mpt3_ioctl_btdh_mapping` maps between bus/target IDs and firmware device handles.
- Diagnostic buffer structures include `struct mpt3_diag_register`, `struct mpt3_diag_unregister`, `struct mpt3_diag_query`, `struct mpt3_diag_release`, `struct mpt3_diag_read_buffer`, `struct mpt3_addnl_diag_query`, and `struct mpt3_enable_diag_sbr_reload`.
- Diagnostic constants include `MPT2DIAGBUFFUNIQUEID`, `MPT3DIAGBUFFUNIQUEID`, `MPT3_DIAG_UID_NOT_FOUND`, `MPT3_APP_FLAGS_*`, `MPT3_FLAGS_REREGISTER`, and `MPT3_PRODUCT_SPECIFIC_DWORDS`.
- `struct mpt3_passthru_command` is the in-kernel MCTP passthrough command wrapper used by exported helper functions.
- `mpt3sas_get_device_count()` and `mpt3sas_send_mctp_passthru_req()` are declared for external kernel users.

## Control Flow

This header does not execute control flow, but it shapes `mpt3sas_ctl.c` dispatch. User-space callers place a `struct mpt3_ioctl_header` at the start of a command-specific payload. `_ctl_ioctl_main()` uses the header to select an adapter and then checks the ioctl number and encoded structure size before copying or returning the command-specific payload.

For generic passthrough, callers provide `struct mpt3_ioctl_command` followed by the MPI message frame in `mf`. The driver uses `data_sge_offset` to know how many bytes of request frame precede the SGL area, then uses the pointer and size fields to copy user data into coherent DMA buffers or copy data/replies back out after firmware completion. Compat mode uses `struct mpt3_ioctl_command32` to translate 32-bit user pointers before entering the native command path.

For diagnostic buffers, callers first register a buffer with `struct mpt3_diag_register`, discover status through query structures, release firmware ownership with `struct mpt3_diag_release`, copy data through `struct mpt3_diag_read_buffer`, optionally reregister with `MPT3_FLAGS_REREGISTER`, and unregister with a unique ID.

## Dependencies

The header includes `mpt3sas_base.h`, so it depends on the driver's base adapter definitions, MPI constants, firmware structures, and types such as `struct htb_rel_query` and `Mpi26MctpPassthroughRequest_t`. When compiled inside the kernel, it includes `<linux/miscdevice.h>` for miscdevice-related definitions. It also relies on fixed-width integer types and `void __user *` annotations for user-space pointer fields.

## Integration Points

- Management applications must match these ioctl numbers and structure layouts exactly.
- `mpt3sas_ctl.c` includes this header to implement all ioctl handlers and exported MCTP helpers.
- Other kernel code can include this header to call `mpt3sas_get_device_count()` and `mpt3sas_send_mctp_passthru_req()`.
- The control ABI distinguishes MPI2 adapters from MPI25/MPI26 adapters through the separate mpt2 and mpt3 misc devices, while reusing many shared payloads.

## Risks

- Structure layout is ABI. Changing field order, field width, pointer representation, ioctl numbers, or encoded structure sizes would break existing management tools.
- `struct mpt3_ioctl_command` contains user pointers and a trailing message-frame byte, so callers and the driver must agree on payload sizing beyond the nominal structure size.
- `MPT3EVENTENABLE` declares `event_types[4]`, while event masks elsewhere use `MPI2_EVENT_NOTIFY_EVENTMASK_WORDS`; these are expected to match the firmware mask shape used by this driver.
- Diagnostic buffer unique IDs are security and ownership tokens within the driver. Reuse or mismatch can cause commands to operate on the wrong buffer type or fail with `MPT3_DIAG_UID_NOT_FOUND`.
- Compat support exists only for `MPT3COMMAND32`; other payloads must remain naturally compatible or be handled by the generic ioctl copying logic.

## Test/Build Signals

Build signals include successful compilation of both normal and `CONFIG_COMPAT` configurations, with ioctl macros resolving against the payload types and all MPI/base types available from `mpt3sas_base.h`. Runtime ABI signals include user-space tools successfully opening `mpt2ctl`/`mpt3ctl`, retrieving `MPT3IOCINFO`, issuing `MPT3COMMAND`, enabling/reporting events, mapping bus-target-device handles, and registering/querying/releasing/reading diagnostic buffers. Kernel integration is indicated by successful linkage of exported MCTP helper callers.
