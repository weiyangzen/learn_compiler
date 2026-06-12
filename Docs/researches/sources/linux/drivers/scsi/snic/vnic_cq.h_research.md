# Research: sources/linux/drivers/scsi/snic/vnic_cq.h

## Purpose
This header defines vNIC completion queue control structures, the `struct vnic_cq` software object, and the generic CQ service loop for descriptor-based completions.

## Important APIs/Data Structures
`struct vnic_cq_ctrl` mirrors the CQ MMIO control block. `struct vnic_cq` stores index, vNIC device, control pointer, descriptor ring, next entry to clean, and current color. `svnic_cq_service()` is an inline poll/service loop that decodes descriptors with `cq_desc_dec()` and invokes a caller-supplied callback.

## Control Flow
The service loop reads the descriptor at `to_clean`, decodes type/color/queue/completed index, and processes entries while descriptor color differs from `last_color`. After each callback succeeds, it advances `to_clean`, wraps at ring size, toggles `last_color`, rereads the next descriptor, and stops on budget or callback request.

## Dependencies
The header depends on `cq_desc.h` for descriptor layout and `vnic_dev.h` for ring/device definitions. It assumes the hardware color-bit protocol where producer color differs from consumer `last_color` for new entries.

## Integration Points
`snic_io.c` uses `svnic_cq_service()` for WQ acknowledgement completions. `vnic_cq.c` provides allocation and register initialization for the structures declared here.

## Risks
The work budget parameter is unsigned; callers passing `-1` convert to a very large budget, which is intentionally used by the driver to drain all entries but should be understood. Callback failures stop the loop without consuming the current descriptor.

## Test/Build Signals
Runtime signals are correct completion draining, color toggle behavior at ring wrap, and no missed or repeated completions under interrupt and cleanup contexts.
