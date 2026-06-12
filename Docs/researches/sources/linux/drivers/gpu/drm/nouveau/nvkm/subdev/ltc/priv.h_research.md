# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/ltc/priv.h

## Purpose
Defines the private LTC callback table and cross-generation helper declarations shared by LTC base and hardware-specific files.

## Important APIs/Data Structures
`struct nvkm_ltc_func` contains lifecycle callbacks, CBC clear/wait callbacks, ZBC color/depth/stencil capacities and clear callbacks, plus invalidate/flush hooks. It declares `nvkm_ltc_new_()` and helper functions from GF100, GM107, GP100, and GP102.

## Control Flow
Generation files populate a `nvkm_ltc_func` and call `nvkm_ltc_new_()`. The base file dispatches lifecycle and public LTC operations through this table.

## Dependencies
Depends on public `subdev/ltc.h` and `core/enum.h`.

## Integration Points
This header is the contract that lets later GPU families reuse earlier register implementations selectively.

## Risks
A generation file can advertise ZBC counts without providing the corresponding clear function, which would fail during common init. Helper declarations must stay synchronized with implementation signatures.

## Test/Build Signals
Build signals are compile-time type checks across every LTC implementation. Runtime signals are callback dispatch through the common base without NULL dereferences.
