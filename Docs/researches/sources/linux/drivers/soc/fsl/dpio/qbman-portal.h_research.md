# Research: sources/linux/drivers/soc/fsl/dpio/qbman-portal.h

## Purpose
Declares DPAA2 QBMan software portal structures, descriptors, result parsers, inline wrappers, and management/query APIs.

## Important APIs/Data Structures
Defines `struct qbman_swp_desc`, `struct qbman_pull_desc`, `struct qbman_eq_desc`, `struct qbman_release_desc`, and `struct qbman_swp`. It also defines result-type constants, portal interrupt bits, enqueue/pull/release function pointers, and inline helpers for SCN, FQDAN, CDAN, BPSCN, FQRN, and queue state operations.

## Control Flow
No standalone runtime flow. Inline wrappers call function pointers initialized by `qbman_swp_init()`, while result helpers decode `struct dpaa2_dq` fields.

## Dependencies
Includes DPAA2 frame descriptor definitions and assumes data layouts used by QBMan hardware.

## Integration Points
Used by both the portal implementation and DPIO service layer. Public-like helper APIs support enqueue, pull dequeue, notification parsing, CDAN control, FQ/BP queries, and IRQ moderation.

## Risks
The header exposes hardware ABI layouts; alignment, endian fields, and valid-bit conventions must match `qbman-portal.c` and hardware. Function-pointer wrappers require initialization before use.

## Test/Build Signals
Compilation of DPIO service and portal code verifies declarations. Runtime DPIO operations validate descriptor/result field interpretations.
