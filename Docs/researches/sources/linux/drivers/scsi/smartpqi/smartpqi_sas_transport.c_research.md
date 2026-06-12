# Research: sources/linux/drivers/scsi/smartpqi/smartpqi_sas_transport.c

## Purpose
This file bridges the SmartPQI controller's internal device model to the Linux SAS transport class. It creates SAS host, port, phy, and remote-phy objects for controller and disk/enclosure/expander devices, exposes SAS transport callbacks, and handles SMP passthrough BSG jobs for expander management.

## Important APIs/Data Structures
The core objects are `struct pqi_sas_node`, `struct pqi_sas_port`, `struct pqi_sas_phy`, and SmartPQI `struct pqi_scsi_dev` references. Linux SAS APIs used here include `sas_port_alloc_num`, `sas_port_add`, `sas_phy_alloc`, `sas_phy_add`, `sas_port_add_phy`, `sas_end_device_alloc`, `sas_expander_alloc`, `sas_rphy_add`, and the exported `struct sas_function_template pqi_sas_transport_functions`.

## Control Flow
Host setup starts in `pqi_add_sas_host()`: allocate a SAS node, create a controller port with the controller SAS address, allocate one phy, add it to the port, then attach the node to `ctrl_info->sas_host`. Device setup starts in `pqi_add_sas_device()`: allocate a port for the device address, allocate end-device or expander rphy, populate `device->sas_port`, and call `pqi_sas_port_add_rphy()`. Teardown walks lists through `pqi_free_sas_node()`, `pqi_free_sas_port()`, and `pqi_free_sas_phy()`. SMP passthrough validates the BSG job and expander rphy, builds a CSMI SMP buffer, calls `pqi_csmi_smp_passthru()`, copies response and sense data back, and completes the BSG job.

## Dependencies
This file depends on SmartPQI definitions from `smartpqi.h`, including controller/device structures, CSMI buffer formats, `pqi_csmi_smp_passthru()`, `pqi_ctrl_info`, and device-type constants. It depends on Linux SCSI/SAS transport, BSG, scatterlist copy helpers, list handling, and unaligned endian helpers.

## Integration Points
The SAS function template is registered by the SmartPQI host driver outside this file. `pqi_find_device_by_sas_rphy()` links SAS remote-phy objects back to `ctrl_info->scsi_device_list`. Enclosure and bay callbacks surface storage topology to userspace through the SAS transport class.

## Risks
SMP passthrough allocates `smp_buf` but the local function does not visibly free it before `bsg_job_done()`, so memory ownership must be verified. `pqi_find_device_by_sas_rphy()` contains a duplicate `return NULL;`. `pqi_build_csmi_smp_passthru_buffer()` copies request data using `job->reply_payload.sg_cnt` rather than the request SG count, which is suspicious even though callers reject counts greater than one.

## Test/Build Signals
Build coverage requires `CONFIG_SCSI_SMARTPQI` and SAS transport support. Compile-time checks are indirect through `smartpqi.h` structure contracts. Runtime signals include SAS sysfs topology, BSG SMP behavior against expander rphys, and error paths for missing enclosure/bay metadata.
