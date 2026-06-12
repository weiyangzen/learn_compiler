# Research: sources/linux/drivers/gpu/drm/i915/gt/uc/intel_gsc_uc_heci_cmd_submit.h

## Purpose
This header defines the GSC HECI command submission interface, shared packet/header structures, protocol constants, and reply latency.

## Important APIs/Data Structures
It defines `GSC_HECI_REPLY_LATENCY_MS`, `struct intel_gsc_mtl_header`, HECI address constants for MKHI/proxy/PXP/HDCP, host-session and flag masks, `struct intel_gsc_heci_non_priv_pkt`, and prototypes for privileged/non-privileged submission plus MTL header emission.

## Control Flow
No executable flow is present. Callers fill packet/header structures and pass them to implementation helpers that emit ring commands.

## Dependencies
It includes `intel_gsc_uc.h` type declarations indirectly through forward declarations and relies on kernel bit macros.

## Integration Points
GSC firmware version query, proxy exchange, and clients needing HECI-over-GSC command submission include this header.

## Risks
Protocol constants are firmware-facing. The header currently contains a duplicate prototype block for `intel_gsc_uc_heci_cmd_emit_mtl_header()`, so future edits should avoid diverging declarations.

## Test/Build Signals
Build success confirms structure definitions and prototypes satisfy GSC users. Runtime validation occurs in the `.c` submit paths.
