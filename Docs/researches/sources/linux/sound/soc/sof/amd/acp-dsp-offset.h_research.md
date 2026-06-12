# Research: sources/linux/sound/soc/sof/amd/acp-dsp-offset.h

## Purpose
Centralizes AMD ACP register offsets for DMA, DSP run/stall, ATU page tables, power gating, interrupts, SHA firmware validation, scratch memory, cache windows, and ACP7 SoundWire wake registers.

## Important APIs/Data Structures
This header is macro-only. Key groups include `ACP_DMA_*`, `ACP70_DMA_*`, `ACPAXI2AXI_ATU_*`, `ACP*_PGFSM_*`, `ACP*_EXT_INTR_*`, `ACP*_DSP_SW_INTR_BASE`, `ACP_SHA_*`, `ACP_SCRATCH_REG_0`, and ACP70 wake/status masks.

## Control Flow
No executable control flow exists. Runtime files select offsets based on `pci_rev` and `struct sof_amd_acp_desc` fields.

## Dependencies
Depends only on C preprocessor use and `BIT()` availability through including translation units.

## Integration Points
Used by `acp.c`, `acp-loader.c`, `acp-ipc.c`, `acp-stream.c`, PCI descriptors, and platform files to address generation-specific registers.

## Risks
Incorrect offsets can silently corrupt hardware state, mailbox PTEs, interrupt handling, or firmware loading. ACP70 offsets intentionally alias several ACP6X names and must stay synchronized with hardware revisions.

## Test/Build Signals
Compile-time success checks macro availability. Runtime validation comes from ACP power-on, DMA completion, interrupt delivery, and successful firmware boot.
