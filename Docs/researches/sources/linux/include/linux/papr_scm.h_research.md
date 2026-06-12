# Research: sources/linux/include/linux/papr_scm.h

## Purpose
Defines PAPR SCM persistent-memory health and performance-stat constants for Power architecture persistent memory devices.

## Important APIs/Data Structures
The header is macro-only. Individual 64-bit health bits include `PAPR_PMEM_UNARMED`, dirty or clean shutdown indicators, empty restore status, critical/fatal/unhealthy/non-critical health, encryption, scrubbed/locked state, and save failure. Composite masks group unarmed, bad shutdown, bad restore, SMART-event, and save-failure conditions. It also defines `PAPR_SCM_PERF_STATS_EYECATCHER` and version `PAPR_SCM_PERF_STATS_VERSION`.

## Control Flow
There is no executable flow. Consumers test firmware-provided bitmaps against these masks to classify persistent-memory state.

## Dependencies
Relies on integer constant expressions and `__stringify()` availability from the including environment.

## Integration Points
PAPR SCM/NVDIMM drivers use these constants when decoding DIMM health, exposing SMART-like events, and validating performance-stat blocks.

## Risks
The bit positions are high-bit indexed and must match the PAPR firmware ABI. Incorrect masks could misclassify data persistence or health, leading to unsafe use of memory with failed persistence.

## Test/Build Signals
Build checks are simple macro availability. Runtime validation should compare decoded health output against known firmware bitmaps and ensure composite masks trigger expected user-visible health states.
