# Research: sources/linux/sound/soc/sof/amd/acp-pcm.c

## Purpose
Provides ACP PCM callbacks for stream allocation, hardware parameter programming, close, and pointer reporting.

## Important APIs/Data Structures
Exports `acp_pcm_open()`, `acp_pcm_close()`, `acp_pcm_hw_params()`, and `acp_pcm_pointer()`. Uses `struct acp_dsp_stream`, `struct snd_sof_platform_stream_params`, `struct snd_sof_pcm`, and `struct sof_ipc_stream_posn`.

## Control Flow
Open reserves an inactive ACP stream and stores it in PCM runtime private data. HW params attaches the DMA buffer, computes page count, configures ATU PTEs, returns physical address and stream tag to firmware, and writes buffer size to scratch registers. Pointer reads stream position from IPC data and converts host bytes to frames.

## Dependencies
Depends on SOF PCM lookup, ACP stream management, ALSA runtime DMA buffer state, and ACP scratch mailbox IPC.

## Integration Points
Installed as common AMD SOF PCM callbacks and used by all AMD ACP DAI platform variants.

## Risks
Missing `runtime->private_data` or unknown DAI IDs degrade to errors or zero position. Buffer size scratch indexing assumes stream tags are 1-based and bounded.

## Test/Build Signals
Functional signals include PCM open/close success, hw_params returning stream tags, and advancing ALSA pointers during playback/capture.
