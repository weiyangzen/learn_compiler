# Research: sources/linux/drivers/remoteproc/remoteproc_elf_loader.c

## Purpose
This file implements the default remoteproc ELF firmware backend. It validates ELF32/ELF64 firmware, extracts the boot address, loads PT_LOAD segments into remote-accessible memory, locates `.resource_table`, caches it, and finds the already-loaded resource table in device memory.

## Important APIs/Data Structures
Exports are `rproc_elf_sanity_check()`, `rproc_elf_get_boot_addr()`, `rproc_elf_load_segments()`, `rproc_elf_load_rsc_table()`, and `rproc_elf_find_loaded_rsc_table()`. It uses `struct firmware`, ELF headers/program headers/section headers through `remoteproc_elf_helpers.h`, and remoteproc table fields `cached_table`, `table_ptr`, and `table_sz`.

## Control Flow
Sanity checking verifies firmware presence, minimum header size, ELF magic, supported class, host-compatible endianness, section-header availability, at least one program header, and valid program-header offset. Segment loading walks program headers, skips non-PT_LOAD or zero-sized segments, rejects `filesz > memsz`, rejects truncated file contents, checks `memsz` fits in `size_t`, translates device physical address with `rproc_da_to_va()`, copies file data using normal or I/O memory copies, and zeroes BSS. Resource-table loading finds a section named `.resource_table`, validates bounds/version/reserved fields/offset array, duplicates it into `cached_table`, and makes `table_ptr` point to the cache. Loaded resource-table lookup finds the section address and translates it to a live virtual address.

## Dependencies
The file depends on firmware loading structures, Linux ELF definitions, `remoteproc_internal.h`, and the helper accessors in `remoteproc_elf_helpers.h`. It relies on platform drivers or core carveouts to make `rproc_da_to_va()` succeed for target addresses.

## Integration Points
`remoteproc_core.c` installs these functions as default ops when platform drivers do not provide a custom loader. ST, STM32, and other platform drivers in this group explicitly use some of these callbacks. The resource table produced here feeds core resource handling and virtio registration.

## Risks
Resource-table section-name handling assumes the ELF section string table is accessible after earlier sanity checks; malformed section metadata remains a sensitive input surface. Segment load addresses are trusted after translation, so incorrect `da_to_va()` implementations can copy firmware into the wrong memory. The loader assumes firmware endianness matches the host. Missing resource tables return `-EINVAL` from `rproc_elf_load_rsc_table()`, although platform parse callbacks can choose to treat that as non-fatal.

## Test/Build Signals
Runtime signals include "Firmware is an elf32/elf64 file", "Booting fw image", truncated/bad phdr errors, resource table validation errors, and successful creation of vdev/trace/carveout resources after parsing. Build signals are exported symbols and default callback assignment in `remoteproc_core.c`.
