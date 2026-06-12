# Research: sources/linux/drivers/ps3/ps3stor_lib.c

## Purpose
`ps3stor_lib.c` is a shared PS3 storage helper library. It opens/closes PS3 hypervisor storage devices, sets up event/IRQ and DMA bounce-buffer state, probes accessible regions, and provides synchronous sector I/O and device command submission for PS3 storage drivers.

## Important APIs/Data Structures
- `ps3_flash_workaround` tracks flash/disk open state to delay disk close while flash is open, avoiding known flash I/O errors on systems without OtherOS-formatted disks.
- Exported APIs are `ps3stor_setup()`, `ps3stor_teardown()`, `ps3stor_read_write_sectors()`, and `ps3stor_send_command()`.
- `struct ps3_storage_device` supplies the system bus device, regions, selected `region_idx`, bounce buffer, DMA region, IRQ, completion, LV1 status, and command tag.

## Control Flow
`ps3stor_setup()` opens the HV device, creates an event receive port, requests the caller-provided IRQ handler, validates bounce-buffer alignment to choose 4K or 64K DMA pages, creates and maps the DMA region, converts the bounce buffer to LPAR/DMA addresses, then calls `ps3stor_probe_access()` to find readable regions. Failures unwind in reverse order. `ps3stor_probe_access()` treats ROM as always accessible; other devices are probed by attempting a one-sector read per region and selecting the first accessible bit. `ps3stor_teardown()` unmaps DMA, frees the DMA region and IRQ, destroys the event port, and closes the HV device. Synchronous read/write and command paths initialize `dev->done`, call LV1 storage operations, wait for completion, then return either zero, `-1` for submission failure, or the LV1 status.

## Dependencies
The library depends on PS3 LV1 hypervisor calls (`lv1_storage_read`, `lv1_storage_write`, `lv1_storage_send_device_command`), PS3 system bus/device helpers (`ps3_open_hv_device`, event receive port setup/destroy, DMA region helpers), Linux DMA mapping APIs, completions, IRQ registration, and `asm/ps3stor.h` definitions.

## Integration Points
PS3 disk, flash, and ROM drivers call `ps3stor_setup()` during probe with their interrupt handler, then use the exported read/write/command helpers for actual operations. Interrupt handlers are expected to fill `dev->lv1_status`, set `dev->tag` correlation state, and complete `dev->done`.

## Risks
The synchronous helpers can wait indefinitely if the IRQ/completion path is broken. The flash/disk close workaround uses global state and is not explicitly locked, so it assumes serialized device lifetime operations. Bounce-buffer alignment is mandatory and setup fails below 4K alignment. Region probing performs real sector reads and only uses the first accessible region when several are present.

## Test/Build Signals
Build requires PS3 storage platform support and LV1 call definitions. Runtime signals include successful DMA mapping, event port and IRQ setup, probe logs naming the first accessible region, successful sector read/write completions, and clean teardown without event-port or HV close errors.
