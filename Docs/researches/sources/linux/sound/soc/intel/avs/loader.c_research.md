# Research: sources/linux/sound/soc/intel/avs/loader.c

## Purpose
Implements AVS firmware, library, and module loading over CLDMA, HDA streams, or IMR, plus firmware manifest/version validation and first-boot resource allocation.

## Important APIs/data structures
Key data includes ROM/FW timeout constants, firmware path constants, manifest structs, module parameter `ignore_fw_version`, CLDMA loaders, HDA stream loaders, IMR boot helper, `avs_dsp_load_libraries()`, `avs_dsp_boot_firmware()`, `avs_dsp_first_boot_firmware()`, and resource allocator `avs_dsp_alloc_resources()`.

## Control flow
Loading first strips optional extended manifests, finds SKL/APL manifest offsets, and verifies minimum firmware version unless overridden. CLDMA flow powers/resets/unstalls main core, starts CLDMA transfer, and polls ROM status. HDA flow prepares a host stream with SPIB, initializes ROM with boot config, triggers DMA, and polls firmware-entered state. IMR flow asks ROM to boot cached firmware and waits for FW_READY. Full boot disables HDA gating, loads base firmware, loads topology-requested libraries, restores gating, refreshes module info, and optionally calls platform basefw configuration. First boot initializes CLDMA if needed, disables the main core, boots firmware with purge, then queries HW/FW config and allocates core/lib resources.

## Dependencies
Depends on Linux firmware API, HDA stream/DSP DMA helpers, AVS CLDMA, IPC boot/load messages, topology library descriptors, module-info helpers, and platform ops selected in `core.c`.

## Integration points
Called from `core.c` first probe, resume, and IPC recovery. `dsp.c` module lifecycle uses `transfer_mods` ops supplied by these loader paths for loadable module code.

## Risks
Firmware path/name/version mismatches fail boot early. Error paths must release streams, restore gating, stop DMA, and release firmware references correctly. IMR fallback and purge behavior affect whether stale DSP code can remain resident. Library deduplication uses fixed eight-byte manifest names.

## Test/build signals
Build signals include `MODULE_FIRMWARE` declarations in `core.c` and successful linkage with CLDMA/HDA ops. Runtime signals are firmware request errors, manifest validation warnings, ROM/FW timeout logs, FW_READY completion, and module/library IPC load status.
