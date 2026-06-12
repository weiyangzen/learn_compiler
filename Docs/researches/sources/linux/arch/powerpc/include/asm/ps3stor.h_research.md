# Research: sources/linux/arch/powerpc/include/asm/ps3stor.h

## Purpose
Defines the common storage-device wrapper used by PS3 block, optical, and flash drivers to manage DMA, IRQ completion, bounce buffers, LV1 command submission, and accessible-region bookkeeping.

## Important APIs/data structures
The main structures are `struct ps3_storage_region` and `struct ps3_storage_device`, which embeds a `ps3_system_bus_device`, DMA state, interrupt state, completion tracking, bounce-buffer metadata, and a flexible array of accessible regions. Public helpers are `to_ps3_storage_device()`, `ps3stor_setup()`, `ps3stor_teardown()`, `ps3stor_read_write_sectors()`, and `ps3stor_send_command()`.

## Control flow
A storage driver allocates or embeds `struct ps3_storage_device`, calls `ps3stor_setup()` to provision DMA and IRQ handling, issues block I/O or generic LV1 commands, waits for completion using the embedded completion and status fields, and eventually tears the device down. Region and bounce-buffer metadata determine which device ranges can be accessed directly and which need staging.

## Dependencies
This header depends on Linux interrupt and completion infrastructure and on the broader PS3 system-bus definitions from `asm/ps3.h`. The actual command protocol and interrupt completion behavior live in out-of-line PS3 storage implementations.

## Integration points
It is the shared substrate for PS3 disk, ROM, and flash drivers. By embedding `ps3_system_bus_device`, it ties storage directly into PS3 device enumeration and hypervisor-backed resource management.

## Risks
The structure uses a flexible array member for regions, so allocation size must match the reported region count exactly. Bounce-buffer setup, DMA addresses, region accessibility, and asynchronous completion state all need to stay coherent, or reads and writes can fail in ways that look like device errors.

## Test/build signals
Build signals come from PS3 storage drivers compiling and linking against these declarations. Runtime confidence requires successful device setup, interrupt-driven completion, correct sector I/O through direct or bounce-buffered paths, and clean teardown.
