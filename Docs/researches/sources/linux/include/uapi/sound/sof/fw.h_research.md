# Research: sources/linux/include/uapi/sound/sof/fw.h

## Purpose
This UAPI header defines the SOF firmware file container format used by the kernel firmware loader to split images into modules and memory blocks.

## Important APIs/Data Structures
Important constants are `SND_SOF_FW_SIG_SIZE`, `SND_SOF_FW_ABI`, and `SND_SOF_FW_SIG` (`"Reef"`). `snd_sof_fw_header` identifies the file, `snd_sof_mod_hdr` describes base or module sections, and `snd_sof_blk_hdr` describes IRAM, DRAM, SRAM, ROM, IMR, or reserved load blocks.

## Control Flow
The loader validates the top-level signature/header, iterates modules, then iterates each module's blocks and copies block payloads to the memory region implied by block type and offset.

## Dependencies
It depends on `<linux/types.h>` and uses packed structs for fixed binary layout.

## Integration Points
It integrates with SOF firmware build tooling, kernel SOF loaders, and DSP-specific memory copy/setup code.

## Risks
Incorrect size or offset validation can cause out-of-bounds firmware parsing or invalid DSP writes. Reserved block types must be rejected or handled consistently.

## Test/Build Signals
Signals include firmware header parse success, matching file sizes/module counts, correct DSP boot, and loader rejection of bad signatures or truncated block payloads.
