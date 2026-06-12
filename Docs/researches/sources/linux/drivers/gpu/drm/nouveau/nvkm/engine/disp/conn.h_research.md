# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/disp/conn.h

## Purpose
This header defines the internal connector object used by nouveau display initialization and detection. It also centralizes connector-scoped logging helpers.

## Important APIs/Data Structures
- `struct nvkm_conn` stores the parent display, connector index, normalized `nvbios_connE` information, list linkage, and an embedded object placeholder.
- `nvkm_conn_new()` and `nvkm_conn_del()` are the lifecycle entry points.
- `CONN_ERR`, `CONN_DBG`, and `CONN_TRACE` format messages with connector index, location, and type.

## Control Flow
The header itself only declares the contract. Connectors are allocated by display oneinit, linked into `disp->conns`, referenced by one or more `nvkm_outp` objects, and destroyed through the display object's cleanup path outside this file subset.

## Dependencies
It includes `priv.h`, `subdev/bios.h`, and `subdev/bios/conn.h`, so it is tied to VBIOS connector parsing and the internal `struct nvkm_disp` definition.

## Integration Points
Output construction uses `struct nvkm_conn` to group one or more DCB output paths behind one physical connector. Output detection and DP AUX power paths read connector type and HPD information from this structure.

## Risks
The object contains both list linkage and a raw embedded object, but the implementation in this subset only manages the allocation and list membership externally. Incorrect connector sharing can cause one output path to observe another connector's HPD/type information.

## Test/Build Signals
Compile-time signals come from `conn.c`, `outp.c`, and `nv50.c`. Runtime signals are connector debug logs, correct grouping of DVI/HDMI/DP output pairs, and stable HPD-based detect results.
