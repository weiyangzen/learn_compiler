# Research: sources/linux/include/linux/nvmem-provider.h

## Purpose
`nvmem-provider.h` defines the provider-side API for registering non-volatile memory devices, cells, keepout ranges, and layout drivers. It describes how hardware-backed storage exposes readable/writable cells to NVMEM consumers.

## Important APIs/Data Structures
- Callback types include `nvmem_reg_read_t`, `nvmem_reg_write_t`, and `nvmem_cell_post_process_t`.
- `enum nvmem_type` classifies unknown, EEPROM, OTP, and battery-backed RAM providers.
- `struct nvmem_keepout` marks inaccessible byte ranges.
- `struct nvmem_cell_info` describes a named cell, offset, byte/bit length, flags, raw length, private data, and optional post-processing.
- `struct nvmem_config` contains device, name, ID policy, owner, cells, keepouts, stride, word size, size, root-only/read-only flags, callbacks, and layout compatibility.
- `struct nvmem_layout` and `struct nvmem_layout_driver` support dynamic cell discovery.
- Registration APIs include `nvmem_register()`, `devm_nvmem_register()`, `nvmem_unregister()`, `nvmem_add_one_cell()`, layout register/unregister, and layout driver registration macros.

## Control Flow
A provider fills `nvmem_config` with storage geometry and read/write callbacks, registers it, and optionally adds cells or layouts. Consumers later resolve cells by firmware, lookup table, or layout discovery and call back through the provider's read/write operations. Disabled `CONFIG_NVMEM` builds return unsupported stubs.

## Dependencies
The header depends on device model, errno/error pointers, module ownership, property helpers, and OF layout helpers when enabled. It is paired with `nvmem-consumer.h`.

## Integration Points
EEPROM, OTP, fuse, secure storage, and RTC/NVRAM drivers register providers through this API. Layout drivers parse provider contents or firmware descriptions to add cells dynamically, and consumers bind through the common NVMEM core.

## Risks
Provider geometry fields must match hardware constraints; bad stride, word size, or keepout ranges can allow invalid access. Cell bit offsets and byte counts must be consistent for typed consumers. Post-processing callbacks can alter data semantics and must be documented by providers.

## Test/Build Signals
Tests should register providers, reject invalid configs, read/write raw data, enforce read-only/root-only/keepout policy, add cells dynamically, run layout discovery, and verify disabled-config stubs. Device-managed registration cleanup should be tested on probe failure and driver removal.
