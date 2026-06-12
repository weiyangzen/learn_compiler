# Research: sources/linux/drivers/dma/ti/k3-psil-priv.h

## Purpose
This private header defines the internal data model for TI K3 PSI-L endpoint maps and declares the SoC-specific map objects and lookup API used by the PSI-L library.

## Important APIs/Data Structures
- `struct psil_ep`: one PSI-L thread ID paired with a `struct psil_endpoint_config`.
- `struct psil_ep_map`: named source/destination endpoint-map bundle for one SoC, with array pointers and counts.
- `struct psil_endpoint_config *psil_get_ep_config(u32 thread_id)`: core lookup function implemented in `k3-psil.c`.
- `extern struct psil_ep_map ..._ep_map`: declarations for all supported SoC-specific map tables.

## Control Flow
- This header itself has no executable control flow.
- Its documented symmetry rule is important: destination-thread lookups may fall back to a source-thread entry with the destination offset bit cleared when a separate destination entry is absent.

## Dependencies
- Public kernel header `<linux/dma/k3-psil.h>` for `struct psil_endpoint_config` and PSI-L thread ID constants.

## Integration Points
- Included by the core PSI-L implementation and by every SoC-specific endpoint-map source file.
- The `extern` declarations are what allow `k3-psil.c` to build a runtime SoC selector table from the per-SoC map definitions.

## Risks
- Any mismatch between the declared externs and the Makefile’s object list will fail linking.
- The fallback symmetry rule is only documented here; if a map author assumes explicit destination entries are mandatory, they may duplicate or inconsistently define endpoints.

## Test/Build Signals
- Compile-time signal is straightforward inclusion and successful linkage of the declared `*_ep_map` symbols.
- The header comments serve as a design constraint for runtime lookup behavior.

