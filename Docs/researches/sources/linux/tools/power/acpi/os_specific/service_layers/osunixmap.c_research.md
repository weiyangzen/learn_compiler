# Research: sources/linux/tools/power/acpi/os_specific/service_layers/osunixmap.c

## Purpose

`osunixmap.c` provides a compact Unix implementation of ACPICA physical memory mapping through `/dev/mem`.

## Important APIs and Data Structures

The exported APIs are `acpi_os_map_memory()` and `acpi_os_unmap_memory()`. The helper `acpi_os_get_page_size()` caches the page size, and macros define `SYSTEM_MEMORY`, `O_BINARY`, and `MMAP_FLAGS`.

## Control Flow

Mapping aligns the requested physical address down to a page boundary, opens `/dev/mem`, mmaps enough bytes to cover offset plus length, closes the fd, and returns the adjusted pointer. Unmapping reverses the offset adjustment and calls `munmap()` on the aligned region.

## Dependencies

It depends on POSIX `open()`, `mmap()`, `munmap()`, `sysconf(_SC_PAGESIZE)`, and permissions to read `/dev/mem`.

## Integration Points

ACPICA table and memory access code can use this file when a smaller standalone mapping layer is selected instead of the fuller `osunixxf.c` implementation.

## Risks

Access to `/dev/mem` is often restricted. Mapping flags vary between `MAP_SHARED` and `MAP_PRIVATE` depending on build defines, and the caller must pass the same length to unmap.

## Test and Build Signals

Signals include successful mapping of ACPI table physical addresses, clean failure when `/dev/mem` is unavailable, and no leaks or invalid unmaps under tools such as acpidump.
