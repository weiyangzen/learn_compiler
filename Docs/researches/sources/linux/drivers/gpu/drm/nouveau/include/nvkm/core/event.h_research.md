# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvkm/core/event.h

## Purpose
Declares the NVKM event notification core, callback contracts, event initialization/finalization, notifier add/delete, send, and user-event construction helpers.

## Important APIs/Data Structures
- Structs: `nvkm_object`, `nvkm_oclass`, `nvkm_uevent`, `nvkm_event`, `nvkm_event_func`, `nvkm_subdev`, `list_head`, `nvkm_event_ntfy`.
- Functions/prototypes: `__nvkm_event_init`, `nvkm_event_fini`, `nvkm_event_ntfy`, `nvkm_event_ntfy_valid`, `nvkm_event_ntfy_del`, `nvkm_event_ntfy_allow`, `nvkm_event_ntfy_block`, `nvkm_uevent_new`, `nvkm_uevent_add`.
- Macro/register families: `NVKM_EVENT_KEEP`, `NVKM_EVENT_DROP`.
- Defines 2 non-guard macro entries in this header.

## Control Flow
The header defines server-side object contracts; concrete implementation files fill function tables and call these helpers during device/client/engine/event/firmware setup, operation dispatch, interrupt handling, and teardown.

## Dependencies
- Direct includes: `core/os.h`.
- Relies on the standard Linux/Nouveau include path to resolve those headers and on fixed-width integer types from the included layers.

## Integration Points
- Integrated with NVKM internal object, subdevice, engine, interrupt, firmware, and memory layers.
- Declarations present: structs `nvkm_object`, `nvkm_oclass`, `nvkm_uevent`, `nvkm_event`, `nvkm_event_func`, `nvkm_subdev`, `list_head`, `nvkm_event_ntfy`; functions `__nvkm_event_init`, `nvkm_event_fini`, `nvkm_event_ntfy`, `nvkm_event_ntfy_valid`, `nvkm_event_ntfy_del`, `nvkm_event_ntfy_allow`, `nvkm_event_ntfy_block`, `nvkm_uevent_new`, `nvkm_uevent_add`.

## Risks
These headers define internal lifecycle and dispatch contracts. Incorrect function-table semantics, ownership rules, or register access assumptions can affect many GPU generations and are hard to detect from compile success alone.

## Test/Build Signals
- Build signal: protected by an include guard.
- validated through Nouveau build coverage and subsystem-specific initialization, interrupt, firmware, or object lifecycle tests/execution.
