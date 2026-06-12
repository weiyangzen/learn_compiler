# Research: sources/linux/sound/soc/sof/amd/acp-stream.c

## Purpose
Manages ACP DSP stream tags and programs ATU page table entries for PCM, trace, and probe DMA buffers.

## Important APIs/Data Structures
Exports `acp_dsp_stream_config()`, `acp_dsp_stream_get()`, `acp_dsp_stream_put()`, and `acp_dsp_stream_init()`. Uses eight `struct acp_dsp_stream` slots and the PTE arrays embedded in `struct scratch_reg_conf`.

## Control Flow
Stream config maps tag 1 through 8 to one ATU group, writes the firmware-visible physical address offset, enables the ATU group, fills low/high PTE words from the scatter-gather DMA buffer, and flushes the ATU cache. Get returns the first inactive stream or a requested tag; put marks it inactive.

## Dependencies
Depends on ACP descriptor SRAM PTE offset, SOF DSP MMIO write helpers, ALSA scatter-gather DMA address lookup, and ACP ATU registers.

## Integration Points
Used by ACP PCM, trace, and probe callbacks before firmware receives stream parameters.

## Risks
Only eight streams exist; trace reserves tag 8. PTE arrays contain 16 entries per group, so buffers with more pages depend on surrounding firmware/hardware assumptions.

## Test/Build Signals
Successful hw_params or trace/probe setup should program ATU group registers and avoid “stream active or no inactive stream” errors.
