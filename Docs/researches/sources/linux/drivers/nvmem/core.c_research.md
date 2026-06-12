# Research: sources/linux/drivers/nvmem/core.c

## Purpose
This file implements the Linux NVMEM framework core. It registers NVMEM provider devices, exposes optional sysfs binary access, manages NVMEM cells, handles device-tree and lookup-based consumer APIs, enforces keepout regions and alignment, and initializes the NVMEM and layout buses.

## Important APIs/data structures
Internal structures include `struct nvmem_cell_entry`, representing registered provider-side cells, and `struct nvmem_cell`, representing consumer handles. Provider state is `struct nvmem_device` from `internals.h`. Public provider APIs include `nvmem_register()`, `devm_nvmem_register()`, `nvmem_unregister()`, `nvmem_add_one_cell()`, notifier registration, and layout registration hooks. Public consumer APIs include `nvmem_device_get()/put()`, `devm_nvmem_device_get()/put()`, `nvmem_cell_get()/put()`, `devm_nvmem_cell_get()/put()`, `nvmem_cell_read()/write()`, typed read helpers, variable-width little-endian read helpers, direct device read/write helpers, and lookup add/delete APIs.

## Control flow
Provider registration validates callbacks, allocates an ID and device, obtains optional write-protect GPIO, initializes fields from `nvmem_config`, validates keepouts, sets up compatibility sysfs, adds static config cells, parses legacy/fixed-layout OF cells, adds the device, populates dynamic layout devices, populates sysfs cell attributes, and emits add notifications. Unregistration drops the reference, emits removal notification, removes compatibility files, removes cells, destroys layout devices, and unregisters the provider device.

Raw read/write paths dispatch to provider callbacks, optionally splitting around sorted keepout ranges. Sysfs `nvmem` and `cells/*` attributes enforce stride and word-size rules. Consumer lookup first tries device tree phandles, including layout-produced cells under `nvmem-layout`, then falls back to explicit lookup tables. Cell reads allocate a raw buffer, read aligned raw data, shift bitfields in place, and run optional post-processing. Cell writes reject read-only providers, post-processed cells, and invalid lengths, and preserve neighboring bits for partial-byte cells.

## Dependencies
The file depends on Linux device model, bus registration, IDA allocation, krefs, module ownership, GPIO descriptors, sysfs, OF helpers, blocking notifier chains, and NVMEM provider/consumer public headers. It calls layout bus helpers declared in `internals.h`.

## Integration points
Provider drivers call `devm_nvmem_register()` with backend callbacks and optional cells. Consumers call cell/device get/read/write APIs from arbitrary drivers. `layouts.c` is integrated through `nvmem_populate_layout()` and `nvmem_layout_register()`. Device tree integration parses `nvmem`, `nvmem-cells`, `nvmem-cell-names`, fixed-layout child nodes, and optional cell arguments. Sysfs exposes `/sys/bus/nvmem/devices/*/nvmem`, `type`, `force_ro`, compatibility `eeprom`/`fram`, and cell files when enabled.

## Risks
The core is sensitive to lifetime and locking: device references, module references, layout module references, and cell entry lists must remain balanced. Keepouts must be sorted and aligned or reads/writes can expose/prog protected regions. Bitfield shifting and write preparation can corrupt neighboring bits if raw lengths or offsets are wrong. Runtime `force_ro` can make writable providers accessible through sysfs if permissions allow. Layout-produced cells may defer consumer probes until the layout driver binds.

## Test/build signals
Build signals include `CONFIG_NVMEM`, optional `CONFIG_NVMEM_SYSFS`, and OF/non-OF variants compiling. Runtime signals include NVMEM bus registration at `subsys_initcall`, provider registration under `/sys/bus/nvmem/devices`, cell add/remove notifier events, successful DT and lookup cell reads, correct bitfield/typed helper behavior, keepout masking, write-protect GPIO toggling, and layout-cell deferral behavior.
