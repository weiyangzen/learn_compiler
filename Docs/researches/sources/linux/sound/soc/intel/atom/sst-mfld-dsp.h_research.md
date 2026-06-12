# Research: sources/linux/sound/soc/intel/atom/sst-mfld-dsp.h

## Purpose
This header defines the Merrifield/Baytrail SST DSP IPC protocol, mailbox offsets, codec/stream parameter structures, firmware response formats, timestamp layout, and generic byte-stream message format shared by the Atom platform and SST core.

## Important APIs/Data Structures
- Mailbox/register constants include `SST_MAILBOX_SIZE`, `SST_MAILBOX_SEND`, `SST_TIME_STAMP_MRFLD`, and `PROCESS_MSG`.
- IPC message constants cover firmware load/init, stream alloc/free/start/pause/resume/drop/drain, runtime parameter updates, period elapsed, drain notifications, and async errors.
- Headers include `ipc_dsp_hdr`, `ipc_header_high`, `ipc_header_mrfld`, and legacy `ipc_header`.
- Firmware and stream structures include `ipc_header_fw_init`, `snd_sst_tstamp`, `snd_sst_params`, `snd_sst_alloc_mrfld`, `snd_sst_alloc_response`, and codec-specific PCM/MP3/AAC/WMA parameter unions.
- `ipc_post` is the queued IPC envelope used by the SST core.
- `snd_sst_bytes_v2` is the control-layer byte stream wrapper used for arbitrary command/parameter IPCs.

## Control Flow
The header supplies passive ABI definitions. Runtime flow is implemented by `sst_stream.c`, `sst_ipc.c`, `sst_loader.c`, and `sst-atom-controls.c`: callers fill these structures, queue them in `ipc_post`, write mailbox data, and match firmware replies by `msg_id` and private driver ID.

## Dependencies
It relies on Linux integer types and list infrastructure through including C files. The data definitions are shared with firmware and with the platform header `sst-mfld-platform.h`. The ASoC control path depends on `SST_MAX_BIN_BYTES` for byte-stream buffer sizing.

## Integration Points
`sst-mfld-platform-compress.c` and `sst-mfld-platform-pcm.c` fill `snd_sst_params`. `sst_stream.c` converts those params into `snd_sst_alloc_mrfld` IPC payloads. `sst_ipc.c` interprets `ipc_header_mrfld`, `ipc_dsp_hdr`, firmware init messages, and timestamps. `sst-atom-controls.c` writes `snd_sst_bytes_v2` payloads for routing and control commands.

## Risks
Most structs are packed and firmware ABI-sensitive. Bitfield ordering in IPC headers is architecture/compiler sensitive and assumes the kernel build target matches the intended hardware ABI. `SST_MAILBOX_SIZE` bounds large IPC data; callers must validate lengths before copying. Misspelled or duplicate protocol constants are hard to detect because firmware behavior is the only full validator.

## Test/Build Signals
Build signals include successful compilation of the Atom SST platform/core. Runtime signals include firmware init completion, stream allocation replies, correct period elapsed callbacks, valid timestamps, and no mailbox-size or invalid-stream firmware errors.
