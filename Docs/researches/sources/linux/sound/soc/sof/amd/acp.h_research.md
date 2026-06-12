# Research: sources/linux/sound/soc/sof/amd/acp.h

## Purpose
Defines AMD ACP constants, shared data structures, exported function prototypes, common ops declarations, and chip helper accessors.

## Important APIs/Data Structures
Key structures are `struct acp_atu_grp_pte`, `union dma_tx_cnt`, `struct dma_descriptor`, `struct scratch_ipc_conf`, `struct scratch_reg_conf`, `struct acp_dsp_stream`, `struct sof_amd_acp_desc`, `struct acp_quirk_entry`, and `struct acp_dev_data`.

## Control Flow
No primary control flow, but inline `get_chip_info()` extracts `chip_info` from `struct snd_sof_pdata` and is used throughout AMD code.

## Dependencies
Includes SOF private/audio headers, Linux DMI, and AMD SoundWire context definitions.

## Integration Points
All AMD ACP source files share this contract. PCI descriptors populate `sof_amd_acp_desc`; common probe allocates `acp_dev_data`; PCM/trace/probes consume `acp_dsp_stream`.

## Risks
Scratch mailbox layout must match firmware expectations exactly. `acp_dev_data` carries state shared across IRQ, PM, loader, SoundWire, and stream paths, so field lifetime matters.

## Test/Build Signals
Compile-time users validate prototypes and structure fields. Runtime validation comes from successful SOF AMD module loading and inter-module namespace resolution.
