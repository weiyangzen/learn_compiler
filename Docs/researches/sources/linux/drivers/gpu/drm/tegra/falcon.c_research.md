# Research: sources/linux/drivers/gpu/drm/tegra/falcon.c

## Purpose
`falcon.c` implements the common boot and firmware-loading helper for Tegra Falcon microcontrollers used by engines such as NVDEC and NVJPG. It abstracts register polling, firmware image parsing, DMA transfer into Falcon IMEM/DMEM, CPU startup, and method execution.

## Important APIs/data structures
The exported API is `falcon_init()`, `falcon_exit()`, `falcon_read_firmware()`, `falcon_load_firmware()`, `falcon_boot()`, `falcon_execute_method()`, and `falcon_wait_idle()`. The implementation operates on `struct falcon`, especially `falcon->regs`, `falcon->dev`, and `falcon->firmware`. Firmware metadata is parsed from `struct falcon_fw_bin_header_v1` and `struct falcon_fw_os_header_v1` into `bin_data`, `code`, and `data` sections.

## Control flow
Clients initialize the object, request firmware by name, allocate a DMA-visible memory buffer externally, and set `firmware.virt`/`firmware.iova`. `falcon_load_firmware()` copies the firmware as little-endian words, validates magic/version/size, records section offsets, releases the original firmware blob, and leaves the DMA buffer as the boot source. `falcon_boot()` waits for scrub completion, programs DMA base, copies data then code in 256-byte chunks, waits for DMA idle, configures interrupts and interface access, starts the CPU, and waits for idle completion.

## Dependencies
This file depends on Linux firmware loading, DMA address types, MMIO accessors, PCI vendor IDs, and `readl_poll_timeout()`. It uses register and firmware layout definitions from `falcon.h` and device logging through `falcon->dev`.

## Integration points
NVDEC and NVJPG embed `struct falcon`, assign register windows from their platform resources, and provide firmware storage allocated either coherently or through the shared Tegra DRM allocator. Engine runtime-resume paths call the Falcon boot sequence before accepting host1x jobs.

## Risks
Firmware parsing only supports version 1 and checks only top-level size consistency; malformed offsets inside the declared image can still be hazardous if not constrained by firmware provenance. DMA chunk copies ignore any error returned by `falcon_copy_chunk()` inside the loops, so a transient queue-full timeout during intermediate transfers would be masked until final DMA idle polling. Boot depends on correct 256-byte alignment assumptions and a valid DMA context.

## Test/build signals
Build coverage comes from Tegra DRM engine configurations that compile NVDEC/NVJPG. Runtime signals are firmware request success, absence of "incorrect firmware magic", "unsupported firmware version", "firmware image size inconsistency", and no Falcon boot timeout from `falcon_boot()`.
