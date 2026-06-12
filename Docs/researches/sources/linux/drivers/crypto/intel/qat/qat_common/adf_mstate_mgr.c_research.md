# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_mstate_mgr.c

## Purpose
Implements a compact migration-state serialization manager that builds, validates, updates, and parses sectioned state blobs exchanged between parent/child devices or processes.

## Important APIs/Data Structures
Provides manager constructors/init helpers, preamble add/update, section add/update/lookup, remote-buffer validation, and size calculators.

## Control Flow
The manager wraps a caller-provided buffer and tracks the current write/read cursor. Preamble helpers stamp magic/version/section-count metadata. Section helpers append typed variable-register or custom-populated sections, update parent metadata, validate incoming section headers, and allow remote state to be walked and acted upon via callbacks. Remote size helpers parse the preamble first, then derive the expected payload size for migration handshakes.

## Dependencies
Uses slab allocation, memcpy/string helpers, and the types/macros declared in `adf_mstate_mgr.h`.

## Integration Points
Consumed by VF migration code and PF/VF migration ops wiring; the section identifiers in the header suggest it carries ETR, interrupt, SLA, IOV, compat, and PF/VF register state.

## Risks
This is serialization code, so bounds validation is the main correctness property. Bad section lengths, mismatched preamble fields, or stale IDs could corrupt migration state or accept malformed remote data.

## Test/Build Signals
Debug logging, successful preamble/section validation, and consistent computed state sizes are the main signals. There are no direct self-tests in this file.
