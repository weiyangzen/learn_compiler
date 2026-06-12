# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/top/base.c

## Purpose
Implements common TOP topology lookup helpers, reset/intr-mask/fault-id accessors, device list lifetime, and construction.

## Important APIs and Data Structures
- Functions/entry points visible in this file: `files`, `nvkm_top_addr`, `list_for_each_entry`, `nvkm_top_reset`, `nvkm_top_intr_mask`, `nvkm_top_fault_id`, `nvkm_top_fault`, `nvkm_top_parse`, `nvkm_top_dtor`, `list_for_each_entry_safe`, `nvkm_top_new_`.
- Static tables/objects visible in this file: `nvkm_top`.
- Struct types referenced: `nvkm_top_device`, `nvkm_top`, `nvkm_device`, `nvkm_subdev`, `nvkm_subdev_func`, `nvkm_top_func`.

## Control Flow
- The base code walks the parsed TOP device list to answer address, reset, interrupt-mask, and fault-id queries.
- Construction allocates the subdevice and invokes the generation parser callback, which fills the list consumed by the lookup helpers.

## Dependencies
- Includes visible in this file: `priv.h`.
- Depends on TOP device descriptors and register reads that expose per-engine reset, interrupt, fault, and address metadata.

## Integration Points
- Integrates with engine discovery by publishing TOP-derived addresses, reset IDs, interrupt masks, and fault IDs to other Nouveau subsystems.
- Generation parsers feed a common device list queried later by subsystem constructors.

## Risks
- TOP parsing drives engine discovery; an incorrect type/instance/reset/fault mapping can misconfigure unrelated Nouveau subdevices later.
- Unknown table encodings need conservative handling because parser mistakes pollute the shared device list.

## Test and Build Signals
- Build signal is successful compilation/linkage of the chip-specific object selected by its Kbuild/Kconfig path.
- Runtime signal is successful Nouveau subdevice probe plus exercised callbacks for top operations without timeout, fault, or warning logs.
