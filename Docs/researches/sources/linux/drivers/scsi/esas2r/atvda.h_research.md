# Research: sources/linux/drivers/scsi/esas2r/atvda.h

## Purpose

`atvda.h` is the firmware wire-protocol contract for the ATTO VDA interface used by the `esas2r` driver. It defines packed request, response, event, discovery, flash, configuration, and scatter/gather structures that are DMA-visible to the adapter firmware. The file is not an implementation unit; it is the shared binary layout that the rest of the driver must obey when building VDA requests and decoding completions.

## Important APIs/Data Structures

- `struct atto_dev_addr` and `struct atto_dev_addr2` describe firmware device addresses, including device port, HBA port, LUN, SATA/SSD flags, and link speed. `dev_addr2` pads the structure for 64-bit alignment.
- `struct atto_vda_sge` is the legacy VDA scatter/gather element with `length` flags such as `SGE_LAST`, `SGE_ADDR_64`, and `SGE_CHAIN`, plus a 64-bit DMA address.
- `RS_*` constants define request completion status values shared by SCSI, management, flash, configuration, and firmware-specific requests. These are consumed heavily by completion and error paths.
- `VDA_FUNC_*`, `VDA_FLASH_*`, `VDA_IOCTL_*`, `VDAMGT_*`, and `VDA_CFG_*` constants select the top-level request type and subfunction carried in `union atto_vda_req`.
- Management payloads include `struct atto_vda_devinfo`, `struct atto_vda_devinfo2`, `struct atto_vda_grp_info`, `struct atto_vdapart_info`, drive-health, metrics, schedule, temperature, fan, and buzzer records.
- Asynchronous event records are represented by `struct atto_vda_ae_hdr`, LU/RAID/disk/log variants, and `union atto_vda_ae`.
- Request/response wire records include `struct atto_vda_scsi_req`, `atto_vda_flash_req`, `atto_vda_ae_req`, `atto_vda_ioctl_req`, `atto_vda_cfg_req`, `atto_vda_mgmt_req`, `union atto_vda_req`, `union atto_vda_func_rsp`, `struct atto_vda_ob_rsp`, and `union atto_vda_rsp_data`.
- `struct atto_physical_region_description` and its `PRD_*` flags provide the newer PRD list format used when firmware API version 1 is detected.

## Control Flow

This header has no executable control flow. It drives runtime control flow indirectly through numeric states and function codes. The driver fills a VDA request union, posts its DMA address to the inbound list, then receives an outbound response containing a request handle, `req_stat`, and a function-specific response union. Discovery control flow depends on `VDAMGT_DEV_SCAN`, `VDAMGT_GRP_INFO`, `VDAMGT_PART_INFO`, and `VDAMGT_DEV_PT_INFO`; flash control flow depends on `VDA_FLASH_BEGINW`, `WRITE`, `COMMIT`, `READ`, and `CANCEL`; event control flow depends on `VDAAE_HDR_TYPE_*` and LU state fields.

## Dependencies

The file depends on kernel fixed-width integer types and packed-structure support supplied by the surrounding kernel build. It is included by `esas2r.h`, which makes these wire structures available to all listed `.c` files. It also depends conceptually on the firmware ABI: structure packing, field order, endian conversions, status values, and bit definitions must match firmware exactly.

## Integration Points

- `esas2r_io.c` uses SGE and PRD definitions when building DMA scatter/gather lists and posts `union atto_vda_req` entries to the inbound queue.
- `esas2r_int.c` reads `struct atto_vda_ob_rsp`, decodes `req_stat`, copies function-specific responses, and parses `union atto_vda_ae` asynchronous event payloads.
- `esas2r_disc.c` builds management requests and reads `atto_vda_grp_info`, `atto_vdapart_info`, and `atto_vda_devinfo` to populate the driver target database.
- `esas2r_flash.c` builds flash requests, interprets flash status values, and uses configuration/NVRAM-related protocol structures.
- `esas2r_init.c` exchanges configuration init messages using `struct atto_vda_cfg_init` and detects firmware API capabilities that select SGE versus PRD request formatting.

## Risks

- Any layout, packing, or endian mistake can corrupt DMA-visible firmware messages. This file is especially sensitive because most structures are declared `__packed` and are copied to or from coherent memory.
- Several unions reuse the same byte fields for operational control and status; callers must select the correct interpretation for the request direction and subfunction.
- Status values span several domains but share the same `req_stat` byte, so completion code must avoid treating management, flash, and SCSI errors as interchangeable.
- Chained SGE and PRD length flags share fields with byte counts; incorrect masking or size arithmetic can create malformed DMA lists.
- Versioned structures such as `atto_vda_devinfo2` require consumers to understand which trailing fields are valid.

## Test/Build Signals

There are no in-file tests or compile-time assertions validating structure sizes. Build coverage comes from every listed implementation file including `esas2r.h`, which includes this header. Practical validation depends on successful kernel compilation for the driver plus hardware or firmware-level exercise of SCSI I/O, discovery, flash/NVRAM access, and asynchronous events.
