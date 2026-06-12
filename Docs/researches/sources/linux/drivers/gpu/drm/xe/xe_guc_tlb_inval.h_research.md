# Research: sources/linux/drivers/gpu/drm/xe/xe_guc_tlb_inval.h

## Purpose
`xe_guc_tlb_inval.h` declares the GuC TLB invalidation backend interface used during GT/GuC initialization and GuC CT completion dispatch.

## Important APIs/Data Structures
- `xe_guc_tlb_inval_init_early(struct xe_guc *guc, struct xe_tlb_inval *tlb_inval)` installs GuC-backed operations into a generic TLB invalidation client.
- `xe_guc_tlb_inval_done_handler(struct xe_guc *guc, u32 *msg, u32 len)` handles GuC completion messages.
- The header uses forward declarations for `struct xe_guc` and `struct xe_tlb_inval`.

## Control Flow
- Initialization callers provide both the GuC object and the generic TLB invalidation object before invalidations are issued.
- GuC CT message routing calls the done handler when firmware reports an invalidation seqno complete.

## Dependencies
- Includes `<linux/types.h>` for `u32`.
- The actual backend depends on GuC CT and generic TLB invalidation structures, but this header keeps those dependencies forward-declared.

## Integration Points
- Included by GuC and GT setup code that wires invalidation ops.
- Included by CT action dispatch code that needs the completion handler prototype.

## Risks
- The done handler accepts raw message data; callers must pass the exact GuC message payload and length.
- Initialization must happen before generic TLB invalidation users issue GuC-backed operations.

## Test/Build Signals
- Build validation is prototype consistency with `xe_guc_tlb_inval.c`.
- Runtime validation comes from successful invalidation completion dispatch and correct choice of ASID versus context invalidation ops.
