# Research: sources/linux/sound/soc/sof/compress.c

## Purpose
Implements SOF compressed audio component operations for open/free, parameter setup, trigger, copy, pointer, and fragment elapsed handling.

## Important APIs/Data Structures
Exports `sof_compressed_ops`, `snd_sof_compr_init_elapsed_work()`, and `snd_sof_compr_fragment_elapsed()`. Uses `struct sof_compr_stream`, `struct snd_compr_stream`, `struct snd_sof_pcm`, `struct sof_ipc_pcm_params`, and `struct sof_ipc_stream`.

## Control Flow
Open allocates per-stream state and binds the SOF PCM direction. Set-params verifies firmware ABI, boots firmware if needed, allocates compressed DMA pages, creates a page table, sends IPC PCM params with codec extension data, and stores returned position offset. Trigger sends IPC stream commands. Copy wraps user data around the ring buffer; pointer reports copied bytes and DSP frames.

## Dependencies
Depends on ALSA compressed API, SOF IPC3 stream messages, SOF page-table helpers, runtime PM boot path, and PCM lookup.

## Integration Points
Compiled when `SND_SOC_SOF_COMPRESS` is selected and used by SOF components that expose compressed streams.

## Risks
Only firmware ABI 3.22+ supports params. Default trigger case logs but still sends a base stream command, which callers should avoid.

## Test/Build Signals
Runtime signals include successful compressed hw params, IPC params reply with valid position offset, and advancing `copied_total`.
