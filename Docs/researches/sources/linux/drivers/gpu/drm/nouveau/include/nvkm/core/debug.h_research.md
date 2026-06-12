# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvkm/core/debug.h

## Purpose
Defines the NVKM debug-level numeric constants used by NVIF/NVKM logging filters.

## Important APIs/Data Structures
- Macro/register families: `NV_DBG_ERROR`, `NV_DBG_WARN`, `NV_DBG_INFO`, `NV_DBG_DEBUG`, `NV_DBG_TRACE`, `NV_DBG_PARANOIA`, `NV_DBG_SPAM`.
- Defines 7 non-guard macro entries in this header.

## Control Flow
The header defines server-side object contracts; concrete implementation files fill function tables and call these helpers during device/client/engine/event/firmware setup, operation dispatch, interrupt handling, and teardown.

## Dependencies
- No direct includes; dependencies are supplied by the translation units that include this ABI header.

## Integration Points
- Integrated with NVKM internal object, subdevice, engine, interrupt, firmware, and memory layers.
- Declarations present: structs none declared; functions none declared.

## Risks
These headers define internal lifecycle and dispatch contracts. Incorrect function-table semantics, ownership rules, or register access assumptions can affect many GPU generations and are hard to detect from compile success alone.

## Test/Build Signals
- Build signal: protected by an include guard.
- validated through Nouveau build coverage and subsystem-specific initialization, interrupt, firmware, or object lifecycle tests/execution.
