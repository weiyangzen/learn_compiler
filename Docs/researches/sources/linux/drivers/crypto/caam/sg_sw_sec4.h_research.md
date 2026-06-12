# Research: sources/linux/drivers/crypto/caam/sg_sw_sec4.h

## Purpose
- Defines the generic SEC4 scatter/gather entry format used by CAAM descriptor code and bridges it to either native SEC4 layout or DPAA2 SG layout.

## Important APIs/Data Structures
- `struct sec4_sg_entry` is the native SEC4 SG element with pointer, length, and BPID/offset fields.
- `dma_to_sec4_sg_one()` emits one entry and switches between DPAA2 formatting and native SEC4 formatting based on `caam_dpaa2`.
- `sg_to_sec4_sg()`, `sg_to_sec4_set_last()`, and `sg_to_sec4_sg_last()` build full tables and apply the final marker.

## Control Flow
- Header-only helpers branch on the global `caam_dpaa2` mode.
- In DPAA2 mode they delegate to the DPAA2 SG helper; otherwise they endian-convert the SEC4 fields directly and optionally set `SEC4_SG_LEN_FIN` on the last entry.
- The file also emits a debug hex dump for each single-entry conversion.

## Dependencies
- Includes `ctrl.h`, `regs.h`, `sg_sw_qm2.h`, and DPAA2 frame-descriptor headers.
- Relies on `caam_dpaa2` and SEC4 constants defined elsewhere in the CAAM subsystem.

## Integration Points
- Used by descriptor-building code that needs a hardware SG table independent of whether the underlying queueing path is classic SEC4 or DPAA2-backed.
- Sits directly on the boundary between Linux scatterlists and CAAM descriptor data structures.

## Risks
- The file overlays `struct sec4_sg_entry` with `struct dpaa2_sg_entry` in DPAA2 mode, so layout compatibility is critical.
- Callers still own DMA mapping and entry-count correctness; wrong lengths or a missing final flag can cause descriptor walk failures.

## Test/Build Signals
- Build signal: depends on the CAAM control header and DPAA2 definitions compiling together.
- Runtime signal: descriptor execution that uses SG tables should succeed in both classic and DPAA2 modes if this translation layer is correct.
