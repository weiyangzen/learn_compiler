# Research: sources/linux/drivers/gpu/drm/xe/abi/gsc_command_header_abi.h

## Purpose
This header defines the packed Intel GSC HECI command header used by Xe firmware communication on MTL-style GSC interfaces.

## Important APIs/data structures
`struct intel_gsc_mtl_header` contains the validity marker, HECI client ID, header version, host session handle, firmware message handle, message size, flags, and status. Constants include `GSC_HECI_VALIDITY_MARKER`, `MTL_GSC_HEADER_VERSION`, `GSC_OUTFLAG_MSG_PENDING`, and `GSC_INFLAG_MSG_CLEANUP`.

## Control flow
Callers populate this header before sending GSC commands. Firmware returns status, can set message-pending output state, and can use the message handle for resubmission flows. Input cleanup requests use the cleanup flag.

## Dependencies
The file only includes `<linux/types.h>` but uses `BIT()` through kernel macro availability in including contexts. The packed layout is part of the firmware ABI and must match the GSC HECI transport.

## Integration points
Xe GSC, PXP, proxy, MKHI, and HECI submission code wrap command-specific payloads with this common header when communicating with GSC firmware clients.

## Risks
The structure is packed ABI; field order, width, and constants must not drift. `message_size` reserves upper bits, so callers must mask/validate payload sizes. Flag direction matters because the same field is interpreted for input and output.

## Test/build signals
Build signals include all Xe GSC users compiling with this header. Runtime signals include successful GSC command submission, pending-message retry handling, cleanup handling, and firmware status parsing.
