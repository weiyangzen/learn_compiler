# Research: sources/linux/sound/soc/sof/ipc4-topology.h

## Purpose
`ipc4-topology.h` defines the IPC4 topology data model shared by IPC4 topology, control, and PCM code. It contains constants, node/gateway helpers, module configuration structures, copier/gain/mixer/SRC/ASRC/process private data, control payload definitions, and the exported copier format helper prototype.

## Important APIs/data structures
- Firmware page/object-size constants support memory-usage calculation in topology preparation.
- Module type/domain/init-config masks describe load type, auto-start, LL/DP scheduling, library-code flag, and base-config extension use.
- Node helpers encode/decode host and DAI gateway node IDs, including SSP and DMIC index macros plus special ChainDMA/invalid node IDs.
- `enum sof_ipc4_copier_module_config_params` defines copier large-config parameter IDs such as timestamp init, set sink format, LLP reading, and attenuation.
- `struct sof_ipc4_pipeline` stores scheduler configuration, state, ChainDMA flag, IPC message template, trigger-skip flag, and direction.
- `struct sof_ipc4_available_audio_format` and `struct sof_ipc4_pin_format` describe topology-advertised input/output pin formats.
- Copier structs describe base config, output format, gateway config, gateway attributes, DMA config TLVs, DAI identity, and IPC payload storage.
- Control structs define channel/value arrays, binary payloads, parameter IDs, and gain parameters.
- Module structs define gain, mixer, SRC, ASRC, base-config extension, and generic process-module private data.
- Declares `sof_ipc4_copier_is_single_bitdepth()`.

## Control flow
- This header has no executable control flow.
- `ipc4-topology.c` allocates and fills these structures during topology load and PCM preparation.
- `ipc4-control.c` uses the control/gain structures to send runtime control updates.
- `ipc4-pcm.c` reads pipeline/copier fields for triggers, ChainDMA, DAI fixups, and delay calculations.

## Dependencies
- Includes `<sound/sof/ipc4/header.h>` for IPC4 base module and audio format definitions.
- Relies on Linux bit macros and flexible-array helpers from including translation units.
- Struct fields embed IPC4 message and base config structures defined outside this header.

## Integration points
- Acts as the shared ABI between IPC4 topology setup and later runtime PCM/control paths.
- Constants such as `SOF_IPC4_MIN_DMA_BUFFER_SIZE`, `SOF_IPC4_CHAIN_DMA_BUFFER_SIZE`, and DMA config TLV IDs must match firmware expectations.
- Control parameter IDs must match firmware notification IDs and `ipc4-control.c` dispatch.
- Node ID macros must match firmware gateway addressing for HDA, ALH, SSP, DMIC, ChainDMA, and invalid gateways.

## Risks
- Many structures are copied directly into IPC payloads; packing, alignment, and field order must remain firmware-compatible.
- Flexible-array unions in `sof_ipc4_control_data` require callers to allocate enough trailing storage for either channel values or bytes data.
- Gateway config lengths are expressed in dwords in some fields, while host allocation sizes are bytes; conversion mistakes can corrupt IPC payloads.
- ChainDMA and ALH multi-gateway constants encode firmware-specific behavior and should not be changed casually.

## Test/build signals
- Compile all IPC4 source files that include this header to catch missing dependencies and type mismatches.
- Runtime topology tests should validate module init payload sizes, gateway config lengths, control payload sizes, and node IDs against firmware acceptance.
- PCM/control regression tests should confirm structures remain compatible with existing consumers after any field or constant change.
