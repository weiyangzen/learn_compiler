# Research: sources/linux/drivers/scsi/snic/cq_enet_desc.h

## Purpose
This header defines the Ethernet work-queue completion descriptor used by the `snic` vNIC work queue. It is a type-specific wrapper around the generic CQ descriptor layout.

## Important APIs/Data Structures
`struct cq_enet_wq_desc` is a 16-byte descriptor with completed index, queue number, reserved type-specific bytes, and a type/color byte. `cq_enet_wq_desc_dec()` delegates decoding to `cq_desc_dec()` by casting to the generic `struct cq_desc`.

## Control Flow
There is no standalone control flow. Work-queue completion code receives a CQ descriptor, decodes it through the generic helper, and then passes the completed index into work-queue service logic.

## Dependencies
The header includes `cq_desc.h` and depends on identical layout between `struct cq_enet_wq_desc` and `struct cq_desc`. It also depends on the generic descriptor barrier semantics.

## Integration Points
`snic_res.c` allocates CQ entries for WQ acknowledgements using `sizeof(struct cq_enet_wq_desc)`. `snic_io.c` services these completions through `svnic_cq_service()`.

## Risks
The cast-based decoder requires the Ethernet descriptor to remain layout-compatible with the generic CQ descriptor. Any future type-specific field insertion must preserve completed-index, queue-number, and type/color offsets.

## Test/Build Signals
Compilation with `snic_res.c` covers the type size and inclusion path. Runtime signal is successful WQ acknowledgement processing without descriptor decode faults.
