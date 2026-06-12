# Research: sources/linux/include/linux/nvme-fc.h

## Purpose
`nvme-fc.h` defines wire-format structures, constants, and helpers for the FC-NVME protocol. It covers command and response IUs, status/retry IUs, link-service descriptors, association and connection LS payloads, reject/accept payloads, default timeouts, and FC transport address string sizing.

## Important APIs/Data Structures
- `struct nvme_fc_cmd_iu`, `nvme_fc_ersp_iu`, `nvme_fc_nvme_sr_iu`, and `nvme_fc_nvme_sr_rsp_iu` model command, extended response, sequence retry, and retry response IUs.
- `fccmnd_set_cat_admin()` and `fccmnd_set_cat_css()` set command category fields.
- `fcnvme_lsdesc_len()` computes descriptor payload lengths in big-endian form.
- Link-service descriptor structures cover request, reject, create association, create connection, disconnect, connection ID, and association ID descriptors.
- Link-service request/accept structures compose descriptors for create association, create connection, disconnect association, and disconnect connection.

## Control Flow
NVMe-FC transports construct LS payloads from descriptor structures, set descriptor lengths, and exchange them over FC link services. Command IUs carry NVMe submission queue entries and data direction flags; response IUs carry completion queue entries or FC-NVME status. Retry and reject structures encode protocol-level recovery decisions.

## Dependencies
The header depends on FC frame constants from `uapi/scsi/fc/fc_fs.h`, NVMe command/completion structures from `nvme.h` through including contexts, endian types, and `uuid_t`.

## Integration Points
`nvme-fc-driver.h` LLDD interfaces use these structures as payloads for LS and FCP operations. Host and target NVMe-FC transports use the TRADDR sizing macros to parse and format `nn-...:pn-...` Fibre Channel addresses.

## Risks
These structures describe wire layout, so endian conversions and padding must be exact. Minimum-length macros must be used when validating variable-length association descriptors. TRADDR parsing must accept kernel-supported forms while respecting the FC-NVME standard's preferred `0x` prefix.

## Test/Build Signals
Protocol tests should validate serialized LS payload sizes, descriptor lengths, endian fields, reject reason/explanation handling, command category flag setting, and TRADDR minimum/maximum forms. Interop testing against FC-NVME initiators and targets is the strongest runtime signal.
