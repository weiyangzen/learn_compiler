# Research: sources/linux/drivers/cdx/controller/mcdid.h

## Purpose
This header provides shared low-level MCDI definitions used by the CDX controller implementation. It bridges the protocol catalog to the generic MCDI engine with helper macros, buffer sizing rules, and a small amount of inline access logic.

## Important APIs/data structures
- `MCDI_BUF_LEN`: transport-side buffer sizing constant derived from header bytes plus maximum SDU length.
- `cdx_mcdi_if()`: inline accessor from `struct cdx_mcdi` to its embedded interface state.
- Declarations for `cdx_mcdi_rpc_async()` and `cdx_mcdi_wait_for_quiescence()`.
- Field extraction/population macros such as `MCDI_BYTE`, `MCDI_WORD`, `MCDI_SET_QWORD`, and `MCDI_QWORD`.
- Debug-only `CDX_WARN_ON_*_PARANOID` wrappers.

## Control flow
- No runtime flow beyond `cdx_mcdi_if()`. Most of the file defines macros that callers use while composing or decoding MCDI buffers.
- `mcdi.c` and `mcdi_functions.c` rely on these helpers for endian-safe field access.

## Dependencies
- Includes locking/refcount/RPMsg kernel headers because `struct cdx_mcdi` and related types need them transitively.
- Includes `mc_cdx_pcol.h` for field widths, offsets, and command metadata.

## Integration points
- Sits at the center of the controller-side MCDI stack: protocol header, engine, typed helper wrappers, and transport all include or depend on it.
- `MCDI_BUF_LEN` is used by `cdx_rpmsg.c` to reject oversize responses.

## Risks
- Macro-heavy field access is efficient but easy to misuse.
- The file assumes 64-bit MCDI fields may be only 32-bit aligned; callers that bypass these macros risk alignment bugs.
- The transitive include set is larger than the header’s visible API suggests, which can hide coupling.

## Test/build signals
- Successful compilation of `mcdi.c`, `mcdi_functions.c`, and `cdx_rpmsg.c` is the immediate build signal.
- Correct response parsing and absence of oversize-buffer errors are the main runtime signals.
