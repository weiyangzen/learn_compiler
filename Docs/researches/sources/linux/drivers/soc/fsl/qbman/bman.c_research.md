# Research: sources/linux/drivers/soc/fsl/qbman/bman.c

## Purpose
Implements the DPAA1 BMan portal runtime API for buffer pool allocation, release, acquire, portal creation, and portal interrupt handling.

## Important APIs/Data Structures
Low-level structures include `struct bm_portal`, `struct bm_rcr`, `struct bm_mc`, release command entries, and management command/result unions. High-level objects are `struct bman_portal` and `struct bman_pool`. Exported APIs include `bman_new_pool()`, `bman_free_pool()`, `bman_get_bpid()`, `bman_release()`, and `bman_acquire()`.

## Control Flow
Portal creation initializes RCR and management command state, disables BSCN interrupts, clears stale IRQs, requests an IRQ, and sets CPU affinity. Releases reserve an RCR entry, fill buffer descriptors, commit with valid-bit semantics, and update availability. Acquires issue a management command and poll for a result. Pool allocation uses the global BPID gen_pool and shutdown drains pools before freeing IDs.

## Dependencies
Depends on `bman_priv.h`, `dpaa_sys.h` cache/ring helpers, `soc/fsl/bman.h` buffer types, per-CPU portal storage, genalloc BPID pool from `bman_ccsr.c`, and platform portal setup from `bman_portal.c`.

## Integration Points
`bman_portal.c` calls `bman_create_affine_portal()`. BMan users call exported pool/acquire/release APIs. Error and cleanup state comes from CCSR initialization.

## Risks
RCR and management command handling is sensitive to valid-bit, cache flush/invalidate, and IRQ-disabled sections. `bman_acquire()` copies `num` buffers even if fewer are returned before converting to `-ENOMEM`, so callers rely on the return value. Portal affinity assumes per-CPU portal availability.

## Test/Build Signals
BMan API self-test releases and re-acquires generated buffers. Runtime signals include successful portal initialization logs, no RCR timeout, and clean pool shutdown on free.
