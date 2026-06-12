# Research: sources/linux/drivers/gpu/nova-core/gsp/fw/commands.rs

## Purpose

This file wraps selected generated GSP firmware command payloads in Rust types with safer constructors and byte-conversion traits. It focuses on payloads used by Nova's GSP command queue: system information, registry tables, and static GPU configuration data.

## Important APIs/Data Structures

- `GspSetSystemInfo` is a transparent wrapper over `bindings::GspSystemInfo` and is constrained to fit in one GSP page.
- `GspSetSystemInfo::init()` builds the firmware payload from a bound PCI device's BAR resources and PCI IDs.
- `PackedRegistryEntry::new()` creates DWORD registry entries for the GSP `SetRegistry` command.
- `PackedRegistryTable::init()` initializes the table header with an entry count and byte size.
- `GspStaticConfigInfo` wraps `bindings::GspStaticConfigInfo_t` and exposes `gpu_name_str()`.
- Manual `AsBytes` and `FromBytes` implementations make these payloads usable with command serialization/deserialization code.

## Control Flow

- Callers use the initializer returned by `GspSetSystemInfo::init()` to fill a zeroed firmware structure with BAR0, framebuffer, instance-memory, bus/device/function, and PCI identity fields.
- Registry callers build a table header, append one or more `PackedRegistryEntry` values elsewhere, and rely on the generated layout.
- Static config responses are received from firmware, treated as raw bytes, and then queried through the wrapper for known fields such as the GPU name.

## Dependencies

- Kernel Rust PCI/device APIs provide resource and identity data.
- `kernel::transmute::{AsBytes, FromBytes}` connects the wrappers to raw command buffers.
- `crate::gsp::GSP_PAGE_SIZE` enforces the page-size payload bound.
- `super::bindings` supplies the generated C-compatible firmware layouts and constants.

## Integration Points

- The GSP command queue layer can send `GspSetSystemInfo` and registry payloads as binary RPC bodies.
- Firmware response handling can decode `GspStaticConfigInfo` after a `GetGspStaticInfo`-style command.
- PCI probe/boot code feeds device-specific BAR and PCI config values into `GspSetSystemInfo`.

## Risks

- The unsafe byte traits intentionally bypass no-padding guarantees for some structs; this depends on zeroed initialization and internal-only use.
- `maxUserVa` is hard-coded to a 47-bit userspace range minus one page and may not match every architecture or task configuration.
- Only DWORD registry entries are supported, so future firmware registry types need new constructors and layout validation.
- Resource indices 0, 1, and 3 are assumed to map to the GPU physical, framebuffer, and instance-memory addresses expected by firmware.

## Test/Build Signals

- Rust compilation should fail if generated binding names or field types drift.
- `static_assert!(size_of::<GspSetSystemInfo>() < GSP_PAGE_SIZE)` catches payload growth that would break command transport.
- Boot logs around GSP system-info and registry setup are the practical runtime signal for malformed payloads.
- A useful focused test would construct the initializers for a mocked PCI device and verify byte layout and zeroed padding assumptions.
