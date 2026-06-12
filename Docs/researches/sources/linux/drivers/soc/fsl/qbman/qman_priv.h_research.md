# Research: sources/linux/drivers/soc/fsl/qbman/qman_priv.h

## Purpose
This private header shares QMan internal definitions between the CCSR driver, portal platform driver, and core portal/FQ implementation. It defines management command result layouts, congestion group bit helpers, portal configuration, revision constants, global allocator declarations, SDQCR encoding macros, and internal function prototypes.

## Important APIs/Data Structures
Important structures include `struct qm_mcr_querywq`, `struct qm_mcr_querycongestion`, `struct qm_mcr_querycgr`, `struct qman_cgrs`, and `struct qm_portal_config`. `qman_cgrs_*()` inline helpers implement initialization, fill, get, copy, and bitwise operations over the 256-CGR state bitmap. The header declares `qman_create_affine_portal()`, `qman_destroy_affine_portal()`, `qman_query_fq()`, `qman_alloc_fq_table()`, `qman_shutdown_fq()`, `qman_requires_cleanup()`, and portal/CCSR glue helpers.

## Control Flow
This header does not execute control flow by itself, but it defines the contracts that shape the runtime sequence: CCSR setup seeds allocator state and revision data, portal probing fills `qm_portal_config`, core portal creation consumes that config, and higher-level APIs use the SDQCR and CGR helper macros to program dequeue and congestion behavior.

## Dependencies
It includes `dpaa_sys.h`, public QMan definitions, DMA mapping, IOMMU, and optional PAMU stash headers. It depends on external constants such as `QMAN_CHANNEL_POOL1`, `QMAN_CHANNEL_CAAM`, `QM_SDQCR_*`, and public QMan frame descriptor and FQ types.

## Integration Points
`qman.c`, `qman_ccsr.c`, `qman_portal.c`, and the QMan tests include this header. It is the boundary between public `<soc/fsl/qman.h>` APIs and private implementation details such as CCSR register setup, portal affinity, and cleanup.

## Risks
Because this header exposes shared mutable globals and private prototypes, changes can silently affect multiple translation units. The CGR bitmap assumes 8 32-bit words and big-endian-style bit numbering via `BIT(31) >> offset`. `qm_portal_config` lifetime is owned by the platform device path, so users must not outlive mapped portal resources.

## Test/Build Signals
Build failures in this header usually indicate mismatched public QMan structure definitions or missing DPAA/PAMU/IOMMU symbols. Runtime validation comes indirectly through successful QMan CCSR probe, portal probe, congestion callback delivery, and frame queue API tests.
