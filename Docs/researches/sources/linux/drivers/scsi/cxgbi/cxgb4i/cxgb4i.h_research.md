# Research: sources/linux/drivers/scsi/cxgbi/cxgb4i/cxgb4i.h

## Purpose

`cxgb4i.h` is the small adapter-specific header for the Chelsio T4/T5/T6 iSCSI offload driver. It centralizes constants used by `cxgb4i.c` for SCSI host sizing, connection limits, LUN limits, transmit headroom, and a T5/T6 active-open option bit.

The file does not declare functions or structs. Its role is to keep a few hardware/transport sizing values visible to the implementation while avoiding duplication.

## Important APIs and Data Structures

There are no callable APIs and no data structures in this header.

Important constants are `CXGB4I_SCSI_HOST_QDEPTH`, `CXGB4I_MAX_CONN`, `CXGB4I_MAX_TARGET`, `CXGB4I_MAX_LUN`, `CXGB4I_TX_HEADER_LEN`, and `T5_ISS_VALID`.

`CXGB4I_TX_HEADER_LEN` is the most structurally coupled macro. It computes required SKB transmit headroom from `sizeof(struct fw_ofld_tx_data_wr) + sizeof(struct sge_opaque_hdr)`. The `fw_ofld_tx_data_wr` type is supplied by Chelsio firmware headers included before this header in `cxgb4i.c`; `struct sge_opaque_hdr` comes from the common `libcxgbi.h` include sequence.

## Control Flow

This header has no runtime control flow. At compile time, `cxgb4i.c` includes it before including `../libcxgbi.h`, then uses the constants to initialize driver templates and device fields.

`CXGB4I_SCSI_HOST_QDEPTH` feeds `cxgb4i_host_template.can_queue` and the maximum command count in `t4_uld_add`. `CXGB4I_MAX_CONN` bounds the `cxgb4i_max_connect` module parameter and informs per-adapter connection capacity. `CXGB4I_MAX_TARGET` mirrors the connection limit for target count sizing. `CXGB4I_MAX_LUN` is passed to `cxgbi_hbas_add`.

`CXGB4I_TX_HEADER_LEN` is assigned to `cdev->skb_tx_rsvd`, which later controls SKB allocation and headroom checks in the common PDU allocation/transmit path. `T5_ISS_VALID` is ORed into T5/T6 active-open option fields when the driver supplies an initial sequence number.

## Dependencies

The header depends indirectly on Chelsio firmware work-request definitions and the common `sge_opaque_hdr` definition being visible in translation units that evaluate `CXGB4I_TX_HEADER_LEN`. It is guarded by `__CXGB4I_H__` and otherwise has no includes of its own.

Its constants are specific to the cxgb4i hardware driver and are not the same as the common cxgbi library's generic `CXGBI_MAX_CONN` definition, even though the value currently matches.

## Integration Points

The direct integration point is `cxgb4i.c`. The SCSI host template, HBA creation path, active-open builders, and transmit allocation path all consume these macros.

The transmit-reservation macro also integrates indirectly with `libcxgbi.c`: `t4_uld_add` stores `CXGB4I_TX_HEADER_LEN` into `struct cxgbi_device::skb_tx_rsvd`, and common functions such as `cxgbi_conn_alloc_pdu`, `cxgbi_conn_init_pdu`, and `cxgbi_sock_tx_queue_up` use that reservation to allocate and validate SKB headroom.

## Risks

Changing queue depth or connection constants affects SCSI command pressure, target numbering, source-port map sizing, and adapter TID limits. Raising them without matching firmware or adapter capacity can cause allocation failure or queueing behavior that the rest of the driver does not expect.

`CXGB4I_TX_HEADER_LEN` is compile-order sensitive because it refers to types not declared in this header. If include order changes, this macro can fail to compile. If the required hardware header or opaque SGE header layout changes, under-reserving headroom can corrupt SKBs when transmit work requests are pushed.

`T5_ISS_VALID` is a raw bit constant. Incorrect reuse on the wrong chip generation or option field would alter active-open semantics and could prevent connection establishment.

## Test and Build Signals

Build validation should confirm that `cxgb4i.c` compiles with this header in its current include order and that `CXGB4I_TX_HEADER_LEN` sees both required structure definitions.

Runtime smoke signals are indirect: SCSI host queue depth reports match the template, HBA max LUN and max target sizing are accepted, adapter connection limits are capped at `CXGB4I_MAX_CONN`, and TX SKB headroom checks in the common path do not report insufficient headroom.

Connection tests on T5/T6 adapters are the practical signal for `T5_ISS_VALID`: active-open requests should establish normally when the driver supplies a firmware-visible initial sequence number.
