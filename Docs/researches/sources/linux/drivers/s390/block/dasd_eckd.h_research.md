# Research: sources/linux/drivers/s390/block/dasd_eckd.h

## Purpose

`dasd_eckd.h` defines the ECKD-specific hardware command opcodes, packed command parameter structures, subsystem-query response layouts, out-of-space and CUIR message formats, alias/PAV management structures, and the private state consumed by `dasd_eckd.c` and related DASD alias code. It is the contract that lets the ECKD discipline build CCW/TCW parameter blocks that match IBM Z storage-controller formats.

## Important APIs and Data Structures

- Command constants: `DASD_ECKD_CCW_*` values name ECKD channel commands such as read/write variants, define extent, locate record, prefix, PSF, RSSD, SNSS, reserve/release, and DSO.
- PSF/RSSD constants: `PSF_ORDER_*`, `PSF_SUBORDER_*`, `PPRCEQ_SCOPE_4`, CUIR response constants, CUIR/OOS message codes, attention message lengths/formats, path thresholds, FCX sizing, and max block limits encode storage-subsystem protocol values.
- Record/address structures: `struct eckd_count`, `struct ch_t`, and `struct chr_t` carry CKD count and cylinder/head/record addresses in packed device format.
- I/O parameter blocks: `struct DE_eckd_data`, `struct LO_eckd_data`, `struct LRE_eckd_data`, and `struct PFX_eckd_data` define Define Extent, Locate Record, Locate Record Extended, and Prefix command payloads.
- Characteristics and configuration data: `struct dasd_eckd_characteristics`, `struct dasd_ned`, `struct dasd_sneq`, `struct vd_sneq`, `struct dasd_gneq`, `struct dasd_conf_data`, and `struct dasd_conf` describe read-device-characteristics and read-configuration-data records.
- Subsystem data responses: `struct dasd_rssd_features`, `struct dasd_rssd_messages`, `struct dasd_rssd_vsq`, `struct dasd_ext_pool_sum`, `struct dasd_rssd_lcq`, `struct dasd_psf_query_host_access`, `struct dasd_ckd_host_information`, and `struct dasd_ckd_path_group_entry` represent feature, volume, extent-pool, message, and host-access data.
- Management command payloads: `struct dasd_psf_prssd_data`, `struct dasd_psf_ssc_data`, `struct dasd_dso_ras_data`, `struct dasd_dso_ras_ext_range`, `struct dasd_psf_cuir_response`, `struct dasd_oos_message`, and `struct dasd_cuir_message` are used to issue PSF/DSO requests and parse attention data.
- Alias/PAV state: `enum pavtype`, `struct alias_root`, `struct alias_server`, `struct alias_lcu`, `struct alias_pav_group`, `struct summary_unit_check_work_data`, and `struct read_uac_work_data` model storage-server/LCU grouping and base/alias device membership.
- ECKD private state: `struct dasd_eckd_private` aggregates per-device characteristics, configuration, format-analysis state, cache attributes, feature/volume/pool data, real cylinder count, UID, alias/LCU links, outstanding request count, FCX maximum, and summary-unit-check reason.
- Cross-file declarations: alias management functions and `dasd_eckd_reset_ccw_to_base_io()` are declared for use by the ECKD implementation and alias helpers.

## Control Flow

The header itself has no executable control flow, but its structure reflects the runtime sequence in `dasd_eckd.c`. Device discovery fills `dasd_eckd_characteristics` and `dasd_conf`; UID creation reads NED/SNEQ/GNEQ fields; request builders fill DE/LO/LRE/PFX structures; feature and volume queries use PSF/RSSD data structures; attention handling parses `dasd_rssd_messages` as CUIR or OOS records; and alias logic uses `alias_lcu` and `alias_pav_group` lists to route I/O and path-management operations.

Because most structures are marked `__packed` or `__attribute__((packed))`, the control-flow expectation is that callers write fields exactly once into DMA-visible buffers and the storage subsystem interprets byte-exact layouts. Bitfields in nested packed structures encode device protocol flags rather than C-language-only state.

## Dependencies

This header assumes Linux kernel fixed-width integer typedefs such as `__u8`, `__u16`, `__u32`, `u8`, and list/work/completion primitives are available via including source files and DASD core headers. It depends conceptually on `dasd_int.h` for `struct dasd_device`, `struct dasd_uid`, `struct dasd_ccw_req`, and DASD format/attribute/copy types referenced by function prototypes or private fields.

The packed formats are consumed by `dasd_eckd.c` and likely alias-management code in the same driver directory. They also depend on S390 channel-command semantics: CCW command codes, PSF/RSSD suborders, and path/LCU addressing fields must match hardware documentation.

## Integration Points

- `dasd_eckd.c` includes this header to build ECKD channel programs, parse configuration, track private device state, and register discipline callbacks.
- Alias-management implementation files use the alias structures and exported prototypes to manage LCU membership, PAV groups, active/inactive devices, and summary-unit-check work.
- `dasd_eer.c` includes this header to access `DASD_ECKD_CCW_SNSS` and `DASD_ECKD_MAGIC`-related ECKD request details for extended error reporting on ECKD devices.
- DASD core structures embed or reference items declared here through `device->private`, discipline callbacks, copy relations, and path-management helpers.

## Risks

- Packed bitfield layout is compiler- and target-sensitive. This file is intended for the S390 kernel build; changing field order or types can silently break hardware protocol payloads.
- Many constants are literal protocol values. Renaming is low risk, but changing numeric values, sizes, or max counts can break storage-controller commands.
- Large variable-style response buffers, such as host-access and LCQ data, must stay aligned with allocation sizes in `dasd_eckd.c`. A size mismatch risks truncation or memory overwrite.
- `struct dasd_eckd_private` is shared mutable state across I/O, path events, ioctls, and workqueues. Adding fields or changing semantics requires auditing locks and lifecycle cleanup.
- Some comments distinguish CKD/FBA or base/alias rules. Reusing structures outside those intended paths can lead to invalid commands on alias devices or unsupported storage-server models.

## Test and Build Signals

- Build signals: all consumers should compile without packed-structure warnings, incomplete type errors, or callback prototype mismatches. `sizeof()` assumptions in request builders are a primary compile-time and runtime contract.
- Runtime signals: successful RCD/RDC/RSSD/PSF commands indicate that the command constants and packed payload structures match the hardware format.
- Regression signals: failures in ECKD attach, UID generation, host access reporting, extent-pool queries, CUIR/OOS attention parsing, or PAV alias routing often point back to structures and constants declared here.
- Static verification should focus on structure sizes, offset-sensitive fields, and any changes to bitfields used in DMA-visible command blocks.
