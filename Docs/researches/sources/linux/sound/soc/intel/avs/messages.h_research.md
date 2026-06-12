# Research: sources/linux/sound/soc/intel/avs/messages.h

## Purpose
`messages.h` is the AVS firmware IPC ABI header. It defines mailbox size, packed request/reply/notification headers, TLV formats, firmware and hardware configuration records, module metadata records, module UUIDs, audio format descriptions, gateway/DMA payloads, module initialization payloads, runtime parameter IDs, and prototypes for IPC helpers implemented in `messages.c`.

## Important APIs/data structures
- `union avs_global_msg`, `union avs_module_msg`, `union avs_reply_msg`, and `union avs_notify_msg` encode IPC headers in the two 32-bit words expected by firmware.
- Macros `AVS_GLOBAL_REQUEST()`, `AVS_MODULE_REQUEST()`, `AVS_NOTIFICATION()`, `AVS_MSG()`, and `avs_msg_is_reply()` standardize header construction and classification.
- `struct avs_tlv` and `avs_tlv_size()` describe variable-length runtime-parameter streams.
- Firmware state and capability structs include `struct avs_fw_cfg`, `struct avs_hw_cfg`, `struct avs_module_entry`, `struct avs_mods_info`, and `struct avs_segment_desc`.
- Module configuration structs include `struct avs_audio_format`, `struct avs_modcfg_base`, `struct avs_modcfg_ext`, `struct avs_copier_cfg`, `struct avs_peakvol_cfg`, `struct avs_probe_cfg`, `struct avs_aec_cfg`, `struct avs_asrc_cfg`, and `struct avs_whm_cfg`.
- Public prototypes expose IPC helpers for boot, code loading, pipeline management, module management, power management, base-firmware parameters, copier sink-format changes, peakvol controls, and probe controls.

## Control flow
- This header does not execute control flow itself, but it defines the field layout that `messages.c`, `path.c`, `pcm.c`, and platform code use to construct IPC requests.
- The request macros initialize only the common header fields; callers then fill operation-specific bitfields and attach payloads.
- Reply and notification unions are consumed by IPC interrupt handlers and response processing code to distinguish acknowledgements, notifications, and payload-bearing replies.

## Dependencies
- Includes `<linux/sizes.h>` and relies on Linux integer, GUID, bit, flexible-array, and packed-structure conventions through transitive kernel headers.
- Forward-declares `struct avs_dev`; implementation files provide the concrete device context.
- Uses `static_assert()` heavily to make firmware ABI size changes fail at build time.

## Integration points
- `messages.c` is the primary implementation consumer.
- `path.c` uses module config payload structs, module UUIDs, DMA/gateway enums, pipeline states, and peakvol/copier IPC prototypes.
- `topology.h` embeds `struct avs_audio_format` and references many module config concepts parsed from topology tuples.
- `probes.c` uses probe DMA and probe-point types for compressed extraction.
- `sysfs.c` exposes `struct avs_fw_version` populated via firmware config IPCs.

## Risks
- C bitfield order and packed layout must match the target compiler/architecture assumptions used by the kernel and firmware contract.
- Duplicate or accidental enum entries can hide ABI drift; this file contains repeated-looking definitions in the source snapshot, so reviews should check generated/preprocessed output.
- Any change to struct size, enum numeric value, UUID, or runtime parameter ID can break firmware compatibility.
- Flexible payload structs require callers to allocate enough trailing storage before copying NHLT, DMA, or pin-format data.

## Test/build signals
- Build failures in `static_assert()` indicate ABI layout drift.
- Successful topology path creation and IPC responses validate that message IDs and payload structs match firmware.
- `CONFIG_DEBUG_FS` builds exercise log/probe prototypes and payload definitions that may otherwise be unused.
- Sparse/clang warnings around packed bitfields, flexible arrays, and enum conversions are useful signals for this ABI-heavy file.
