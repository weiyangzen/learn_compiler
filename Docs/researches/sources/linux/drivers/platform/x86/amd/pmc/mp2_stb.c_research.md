# Research: sources/linux/drivers/platform/x86/amd/pmc/mp2_stb.c

## Purpose
`mp2_stb.c` adds optional AMD MP2 Smart Trace Buffer support for retrieving previous-boot STB data through an MP2 PCI device.

## Important APIs/Data Structures
The file defines command/response bitfield structures `struct mp2_cmd_base`, `struct mp2_cmd_response`, and `struct mp2_stb_data_valid`. It uses `struct amd_mp2_dev` from `pmc.h`. Public entry points are `amd_mp2_stb_init()` and `amd_mp2_stb_deinit()`.

## Control Flow
`amd_mp2_stb_init()` allocates MP2 state, finds PCI device `PCI_DEVICE_ID_AMD_MP2_STB`, opens a devres group, enables the device, maps BAR 2, enables bus mastering, sets a 64-bit DMA mask, and registers debugfs `stb_read_previous_boot`. Opening that file validates MP2-provided data length, allocates coherent DMA and a kernel copy buffer, sends a command with the DMA address, waits for a valid response, copies data from the DMA buffer, and serves reads from memory.

## Dependencies
It depends on PCI, DMA coherent allocation, MMIO polling, debugfs, IO accessors including `writeq()`, and the PMC debugfs directory.

## Integration Points
The PMC core calls init/remove when `CONFIG_AMD_MP2_STB` is enabled. The exposed debugfs file lives under `amd_pmc` and complements MP1 STB trace collection.

## Risks
The driver caches STB data after the first successful read, so repeated opens return the stored copy. PCI resource cleanup relies on `amd_mp2_stb_deinit()` and devres grouping. Unsupported MP2 length/status values reject the dump.

## Test/Build Signals
Build with `CONFIG_AMD_MP2_STB`. Runtime validation should find the MP2 PCI device, map BAR 2, set DMA mask, create debugfs, retrieve 2 KiB or 16 KiB STB data, and cleanly release PCI references on removal.
