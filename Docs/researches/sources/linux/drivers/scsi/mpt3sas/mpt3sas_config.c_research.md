# Research: sources/linux/drivers/scsi/mpt3sas/mpt3sas_config.c

## Purpose

`mpt3sas_config.c` implements the driver's common firmware configuration-page access layer. It wraps MPI config requests into synchronized internal commands, manages DMA buffers for page payloads, handles completion and timeout recovery, validates firmware replies, and exposes typed helpers for manufacturing, BIOS, IO Unit, IOC, SAS, PCIe, expander, enclosure, PHY, RAID, physical disk, and persistent driver-trigger pages.

The file is the bridge between higher-level discovery/control logic and the firmware's config-page protocol. Most public functions follow the same pattern: request a page header to learn firmware-provided page metadata, then read or write the current or NVRAM page content using `_config_request`.

## Important APIs/Data Structures

- `MPT3_CONFIG_PAGE_DEFAULT_TIMEOUT` is the standard 15-second timeout for config commands.
- `MPT3_CONFIG_COMMON_SGLFLAGS` and `MPT3_CONFIG_COMMON_WRITE_SGLFLAGS` build common MPI SGE flag words for config-page DMA reads and host-to-IOC writes.
- `struct config_request` tracks one config-page DMA buffer: size, virtual address, and DMA address.
- `_config_display_some_debug()` decodes config page type and extended page type into readable names and logs action, form/page address, SMID, IOC status, and log info when config debugging is enabled or a timeout needs context.
- `_config_alloc_config_dma_memory()` uses the adapter's preallocated `ioc->config_page` buffer for payloads up to `ioc->config_page_sz`, and allocates coherent DMA memory for larger pages. It also records the active virtual address in `ioc->config_vaddr`.
- `_config_free_config_dma_memory()` frees only the dynamically allocated coherent DMA buffer; the shared adapter buffer remains owned by the adapter.
- `mpt3sas_config_done()` is the completion callback registered through the base callback system. It validates the active SMID, marks `ioc->config_cmds` complete, copies a valid reply frame into the command's reply buffer, clears pending status, logs optional debug, resets the SMID, and completes the waiter.
- `_config_request()` is the core request engine. It serializes through `ioc->config_cmds.mutex`, fills page headers from the previous header reply, builds a zero/data SGE, posts a config request through `ioc->put_smid_default`, waits for completion, copies data for successful reads, frees resources, and handles retries/reset decisions.
- Public page helpers include `mpt3sas_config_get_manufacturing_pg0/pg1/pg10/pg11`, `mpt3sas_config_set_manufacturing_pg11`, BIOS page 2/3/4 helpers, IO Unit page 0/1/3/8 helpers, IOC page 1/8 helpers, SAS and PCIe device page helpers, SAS/PCIe IO Unit helpers, expander/enclosure/PHY helpers, RAID volume and physical disk helpers, driver-trigger page helpers, `mpt3sas_config_get_volume_handle()`, and `mpt3sas_config_get_volume_wwid()`.

## Control Flow

The generic config-page transaction is:

1. A typed helper initializes `Mpi2ConfigRequest_t`, sets `Function = MPI2_FUNCTION_CONFIG`, selects `Action = MPI2_CONFIG_ACTION_PAGE_HEADER`, sets page type, page number, page version, and optional extended page type, then builds a zero-length SGE.
2. The helper calls `_config_request()` with no payload to fetch the page header into `Mpi2ConfigReply_t`.
3. For reads or writes, the helper changes `Action` to `MPI2_CONFIG_ACTION_PAGE_READ_CURRENT`, `MPI2_CONFIG_ACTION_PAGE_WRITE_CURRENT`, or `MPI2_CONFIG_ACTION_PAGE_WRITE_NVRAM`, sets `PageAddress` when the page is addressed by handle/PHY/config number, and calls `_config_request()` again with a typed payload buffer and size.
4. `_config_request()` copies header metadata from the header reply into the outgoing request, computes payload length from `Header.PageLength` or `ExtPageLength`, allocates DMA storage, and either copies caller data into the DMA buffer for writes or clears both caller and DMA buffers for reads.
5. `_config_request()` waits for IOC readiness, obtains an SMID using `mpt3sas_base_get_smid(ioc, ioc->config_cb_idx)`, copies the request into the message frame, initializes completion state, posts the request, and waits for `timeout * HZ`.
6. `mpt3sas_config_done()` runs from the completion path, copies the firmware reply, clears pending state, and wakes `_config_request()`.
7. `_config_request()` validates reply page type and extended page type. For successful current-page reads, it also validates the returned config page header bytes before copying the payload back to the caller.
8. Timeout paths log request context, run `mpt3sas_base_check_cmd_timeout()`, retry at most twice if reset status permits, free the SMID if still owned, and may issue fault checks or a hard reset depending on recovery flags and `MPT_DRV_INTERNAL_FIRST_PE_ISSUED`.

Special flows:

- Dynamic-size pages such as BIOS page 4, SAS IO Unit pages, PCIe IO Unit page 1, IO Unit page 3, and RAID volume page 0 accept a caller-provided size after the header step.
- `mpt3sas_config_get_number_hba_phys()` reads SAS IO Unit page 0 and returns `NumPhys` only when the masked IOC status is success.
- `mpt3sas_config_get_number_pds()` reads RAID volume page 0 and returns `NumPhysDisks` only on success.
- `mpt3sas_config_set_sas_iounit_pg1()` and driver-trigger set helpers write both current page content and NVRAM content.
- Driver-trigger update helpers first toggle the valid flag in driver trigger page 0, then update the specific trigger page. On error, they attempt to revert the page 0 valid flag.
- `mpt3sas_config_get_volume_handle()` iterates RAID config page 0 using `GET_NEXT_CONFIGNUM`, scans config elements for a physical disk handle, returns the owning volume handle, and treats hot-spare elements as no-volume matches.
- `mpt3sas_config_get_volume_wwid()` reads RAID volume page 1 by handle and returns the little-endian WWID as CPU-endian data.

## Dependencies

- `mpt3sas_base.h` supplies `struct MPT3SAS_ADAPTER`, command status flags, base request/reply/SMID/reset APIs, SGE builder function pointers, logging helpers, firmware page structures, and driver trigger structures.
- Linux kernel headers provide module/kernel types, errno values, block and scheduler context, workqueue and delay facilities, PCI device access, coherent DMA allocation, completions, mutexes, and memory allocation.
- MPI firmware definitions provide `Mpi2ConfigRequest_t`, `Mpi2ConfigReply_t`, page action constants, page type and extended page type constants, page-address forms, IOC status masks, SGE flag bits, and all typed config-page structures.
- The implementation assumes `ioc->config_cmds.reply`, `ioc->config_page`, `ioc->config_page_dma`, `ioc->config_cb_idx`, `ioc->base_add_sg_single`, `ioc->build_zero_len_sge_mpi`, and `ioc->put_smid_default` have already been initialized by base driver setup.

## Integration Points

- Base interrupt/completion logic invokes `mpt3sas_config_done()` for config SMIDs associated with `ioc->config_cb_idx`.
- Discovery code uses SAS/PCIe/expander/enclosure/PHY page helpers to enumerate topology and populate the structures declared in `mpt3sas_base.h`.
- Adapter initialization and tuning code uses manufacturing, BIOS, IOC, and IO Unit helpers to cache static pages in `MPT3SAS_ADAPTER` and configure driver-visible behavior.
- RAID logic uses RAID volume, physical disk, physical disk count, volume handle, and volume WWID helpers to associate hidden components with volumes.
- Diagnostic trigger code uses driver-trigger page 0-4 helpers to persist or clear master, event, SCSI sense, and MPI loginfo trigger settings.
- Reset/error-recovery integration is explicit in `_config_request()` through IOC wait, command timeout checking, host reset/fault reset decisions, and recovery-state checks.

## Risks

- `_config_request()` panics the kernel on firmware reply or config-page type mismatch. This is intentional as a firmware bug workaround, but any incorrect request metadata from callers has severe consequences.
- The shared `ioc->config_page` DMA buffer is protected by `ioc->config_cmds.mutex`; all config access must continue through `_config_request()` or equivalent serialization.
- Several set helpers call a current-page write and ignore its return before attempting the NVRAM write. The final return reflects the NVRAM write, so current-write failures could be masked unless the firmware status in the reply is checked by callers.
- Trigger update helpers trust `ValidEntries` counts from trigger structures when filling fixed firmware arrays. Callers must enforce bounds compatible with `NUM_VALID_ENTRIES`.
- `mpt3sas_config_get_volume_handle()` uses `-1` rather than a specific errno for several failures and loops until firmware stops returning successful next-config pages. Bad firmware responses could make this path expensive or non-terminating.
- Page-size handling depends on header reply values and caller buffer sizes. The implementation uses `min_t` for copies, reducing overflow risk, but undersized buffers can still yield truncated page content that higher layers must understand.
- Timeout/reset behavior depends on multiple adapter flags (`shost_recovery`, `pci_error_recovery`, `MPT_DRV_INTERNAL_FIRST_PE_ISSUED`) and can return either `-EFAULT` or `-EAGAIN`; callers need to treat config failures as potentially transient around reset.

## Test/Build Signals

- Build signals include successful compilation against MPI page structure definitions and no prototype mismatches with `mpt3sas_base.h`.
- Unit-style review targets are the repeated header/read/write wrapper pattern, correct page type/page number/page version constants, correct extended page types, correct `PageAddress` forms, and endian conversions around handles, status, WWIDs, and trigger values.
- Runtime signals include successful manufacturing/BIOS/IOC/IO Unit page reads during adapter initialization, successful SAS/PCIe topology discovery, successful RAID volume to physical disk association, and no config command timeout logs.
- Fault-injection or hardware-debug signals should cover no-SMID paths, IOC wait timeout, config completion with no reply, reply page mismatch, large config pages requiring dynamic DMA allocation, and reset-in-progress behavior.
- Diagnostic trigger validation should confirm that setting and clearing trigger pages updates page 0 valid flags consistently and writes both current and NVRAM pages.
