# Research: sources/linux/include/xen/interface/io/vscsiif.h

## Purpose
`vscsiif.h` defines the Xen paravirtual SCSI frontend/backend ABI: XenStore negotiation keys, request and response ring layouts, scatter/gather grant descriptors, and result decoding constants. It is a public wire-format header, so its structure sizes and numeric values are part of the guest/backend contract.

## Important APIs/data structures
- `struct scsiif_request_segment` describes one grant-backed buffer fragment with `gref`, `offset`, and `length`.
- `struct vscsiif_request` carries SCSI CDB, target tuple, action, request id, data direction, and direct or indirect SG segment references.
- `struct vscsiif_response` returns request id, sense data, SCSI/host result, and residual length.
- `VSCSIIF_ACT_SCSI_CDB`, `VSCSIIF_ACT_SCSI_ABORT`, and `VSCSIIF_ACT_SCSI_RESET` identify frontend operations.
- `VSCSIIF_SG_GRANT`, `VSCSIIF_SG_TABLESIZE`, and `VSCSIIF_SG_PER_PAGE` define SG indirection capacity.
- `DEFINE_RING_TYPES(vscsiif, ...)` instantiates the ring type names used by drivers.

## Control flow
Frontend and backend first negotiate XenStore nodes such as `ring-ref`, `event-channel`, `protocol`, and optional `feature-sg-grant`. The frontend enqueues `vscsiif_request` entries into the shared ring and signals the backend via the event channel. The backend maps grant references, issues or aborts/resets SCSI work, writes a matching `vscsiif_response`, and signals completion. Device add/remove flows are represented by XenBus state changes under `vscsi-devs/dev-N`.

## Dependencies
The header depends on Xen ring helpers from `ring.h`, grant references from `grant_table.h`, XenBus state conventions, and SCSI result semantics used by Linux SCSI midlayer-facing drivers.

## Integration points
It integrates Xen vSCSI frontend and backend drivers, libxl/toolstack XenStore setup, grant table mapping, event channels, and SCSI command execution. The documented XenStore paths are the control plane; the ring structures are the data plane.

## Risks
Changing constants, field order, or structure sizes would break ABI compatibility with existing guests/backends. SG indirection requires careful validation of grant-page counts, lengths, and `nr_segments` low bits. Mis-negotiated XenStore state can leave devices stuck in `Initialising`, `Reconfiguring`, or `Closing`.

## Test/build signals
Build coverage comes from Xen SCSI frontend/backend users including this header. Runtime signals include successful XenBus transition to `Connected`, event-channel activity, valid request/response ids, correct sense data propagation, and host result codes such as `XEN_VSCSIIF_RSLT_HOST_OK`.
