# Research: sources/linux/arch/x86/platform/efi/runtime-map.c

## Purpose
This file exposes the EFI runtime memory map through sysfs and provides simple copy/size helpers for consumers that need the runtime descriptor array.

## Important APIs/Data Structures
- `struct efi_runtime_map_entry` pairs one `efi_memory_desc_t` with a `kobject`.
- `struct map_attribute` wraps per-field sysfs show callbacks.
- `efi_get_runtime_map_size()`, `efi_get_runtime_map_desc_size()`, and `efi_runtime_map_copy()` provide export-style access to the underlying memmap buffer.
- `efi_runtime_map_init()` creates one sysfs directory per EFI descriptor under `runtime-map`.

## Control Flow
- During `subsys_initcall_sync`, the code checks `EFI_MEMMAP` support and `efi_kobj`.
- It allocates an array of entry pointers, iterates `for_each_efi_memory_desc(md)`, and creates a sysfs kobject per descriptor.
- Each entry exposes read-only files for type, physical address, virtual address, page count, and attributes.
- On allocation or registration failure, the init path unwinds previously created kobjects.

## Dependencies
- Relies on global EFI memmap metadata in `efi.memmap`.
- Uses the Linux kobject, kset, and sysfs attribute infrastructure.
- Requires x86 EFI setup to have populated `efi_kobj`.

## Integration Points
- Creates `/sys/firmware/efi/runtime-map/...` style visibility for debugging and userspace tooling.
- Copy helpers allow other kernel code to snapshot the EFI runtime map without knowing sysfs details.

## Risks
- The sysfs view mirrors the current in-memory map; if the map is mutated elsewhere, consumers must treat snapshots as time-sensitive.
- Partial initialization errors destroy the whole kset, so availability is all-or-nothing.
- There is no write path, so recovery from malformed descriptors is not possible here.

## Test/Build Signals
- No dedicated tests are declared in this file.
- `subsys_initcall_sync` and read-only sysfs attributes are the primary runtime signal that initialization succeeded.
- The file is only meaningful when EFI memmap support is enabled and initialized on x86.
