# Research: sources/linux/include/uapi/sound/asoc.h

## Purpose
This header defines the ALSA System-on-Chip topology binary-file ABI. It describes how firmware/topology blobs encode controls, DAPM widgets and graphs, PCM/DAI capabilities, stream and hardware configurations, manifests, vendor tuples, and private driver data.

## Important APIs and Data Structures
Constants define topology limits, control/widget types, DAPM widget IDs, magic value `SND_SOC_TPLG_MAGIC`, ABI version bounds, topology block types, stream directions, tuple types, DAI/link flags, clock-gating values, and DAI physical formats. The common block header is `struct snd_soc_tplg_hdr`.

Data payloads include vendor tuple arrays, `snd_soc_tplg_private`, TLV data, channel descriptors, operation IDs, control headers, stream capabilities/configs, hardware configs, manifests, mixer/enum/bytes controls, DAPM graph elements, DAPM widgets, PCM descriptions, link configs, and physical DAI descriptions. Most structures are explicitly little-endian and packed.

## Control Flow
An ASoC topology loader reads a file as a sequence of `snd_soc_tplg_hdr` blocks. For each block, it validates magic/ABI/type/size/count, then dispatches to the matching object parser. Parsed controls, DAPM widgets/routes, DAIs, and links are registered with the component driver; private and vendor data is passed through to component-specific handlers.

## Dependencies
It includes `linux/types.h` and `sound/asound.h`, especially for `SNDRV_CTL_ELEM_ID_NAME_MAXLEN`, PCM format/rate bit definitions, and control TLV type integration. It uses `__le*` storage because topology files are little-endian on disk.

## Integration Points
The header is consumed by topology compilers, firmware packages, kernel ASoC topology parser code, component drivers, and userspace tools that inspect topology files. It bridges ALSA control IDs, PCM caps, DAPM power graph representation, and driver-private configuration.

## Risks
Packed little-endian structures are ABI files, so natural C structure access on unaligned buffers must be careful. Variable private-data sections mean parsers must compute offsets from `size` fields, not from fixed `sizeof` assumptions alone. Vendor blocks are intentionally opaque and require per-driver validation. The listed source shows a stray duplicate closing packed attribute near `struct snd_soc_tplg_ctl_tlv`, which is a compile-signal risk if this copy is built as-is.

## Test and Build Signals
Tests should compile the UAPI header, validate topology files with each generic block type, check ABI version rejection, and fuzz malformed `size`, `count`, and `payload_size` combinations. Cross-endian tests should confirm all on-disk scalar parsing uses `__le*` conversions.
