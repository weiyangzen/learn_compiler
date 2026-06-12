# Research: sources/linux/sound/soc/intel/catpt/loader.c

## Purpose
`loader.c` manages CATPT firmware image parsing, SRAM resource allocation, firmware/module loading, Dx state context save/restore, and first/restore firmware boot sequencing.

## Important APIs/Data Structures
Key public functions are `catpt_sram_init()`, `catpt_sram_free()`, `catpt_request_region()`, `catpt_store_streams_context()`, `catpt_store_module_states()`, `catpt_store_memdumps()`, `catpt_boot_firmware()`, and `catpt_first_boot_firmware()`. Firmware records are represented by `struct catpt_fw_hdr`, `struct catpt_fw_mod_hdr`, and `struct catpt_fw_block_hdr`, using the `$SST` signature and RAM types IRAM, DRAM, and INSTANCE.

## Control Flow
First boot stalls the DSP, requests the configured firmware, validates the signature, copies it into coherent DMA memory, loads every module block into IRAM/DRAM with optional SRAM resource reservation, releases the DSP stall, waits for firmware-ready, updates SRAM power gating, and switches clocks. Restore boot uses saved Dx context to restore base firmware image ranges, memory dumps, module instance state, and stream persistent context. After first boot, the code reserves firmware core-dump/BASE_FW trailing DRAM, queries mixer stream info, arms PCM stream templates, and reserves shared scratch memory.

## Dependencies
It depends on Linux firmware loading, DMA mapping, resources, slab allocation, and local DMA/DSP/register helpers. It relies on `messages.h` for Dx context and mixer IPC structures.

## Integration Points
`device.c` calls first boot during probe and restore boot during resume. Suspend code calls the store functions after firmware enters D3. `pcm.c` consumes module metadata initialized by firmware loading to construct stream templates and allocate persistent/scratch memory.

## Risks
Firmware parsing uses manual offsets and flexible payload layout; malformed size fields can break traversal if not constrained by the firmware loader's trusted image assumptions. `catpt_request_region()` assumes ordered resource children and returns `NULL` at end without trying trailing space after the final child. Restore paths rely on Dx context entries being valid and matching DRAM ranges. INSTANCE block offsets are used as host Dx buffer offsets, so offset-domain mistakes would break module state restore.

## Test/Build Signals
Runtime success signals include firmware signature validation, no module signature mismatch, no SRAM region allocation failures, `fw_ready` completion inside 250 ms, successful mixer info IPC, and stream-template arming without missing module entries.
