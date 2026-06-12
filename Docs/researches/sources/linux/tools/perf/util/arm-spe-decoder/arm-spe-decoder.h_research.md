# Research: sources/linux/tools/perf/util/arm-spe-decoder/arm-spe-decoder.h

## Purpose
This header defines the public Arm SPE record decoder interface and semantic flags. It exposes event masks, operation-type bit flags, data-source enumerations, decoded record layout, trace-buffer callback contracts, and decoder lifecycle functions.

## Important APIs/data structures
Important enums include `arm_spe_op_type`, `arm_spe_2nd_op_ldst`, `arm_spe_2nd_op_branch`, `arm_spe_common_data_source`, `arm_spe_ampereone_data_source`, and `arm_spe_hisi_hip_data_source`. Important structs are `arm_spe_record`, `arm_spe_buffer`, `arm_spe_params`, and `arm_spe_decoder`. Public functions are `arm_spe_decoder_new()`, `arm_spe_decoder_free()`, and `arm_spe_decode()`.

## Control flow
The header defines no executable flow. It specifies that users provide a `get_trace` callback through `arm_spe_params`, the decoder stores a current buffer and packet, and successful decode updates `decoder->record` for consumption by callers.

## Dependencies
It includes standard bool/size/integer headers and `arm-spe-pkt-decoder.h` for packet-level event indexes and packet declarations. Event mask macros use `BIT()` and event enum values from the packet header.

## Integration points
Arm SPE auxtrace processing code uses this API to instantiate a decoder, fetch decoded records, and interpret `record.type`, `record.op`, address fields, latency, timestamp, context, and data source. The packet decoder is the lower-level dependency, while perf reporting/synthesis code is the likely higher-level consumer.

## Risks
Operation flags share bit ranges across first-level, load/store second-level, and branch second-level enums; callers must interpret combinations by context. Vendor-specific data-source enums are exposed side by side and require external knowledge to select the right interpretation. The header embeds decoder internals in the public struct, so callers could accidentally depend on fields beyond the lifecycle API.

## Test/build signals
Build validation should include all files including this header. Runtime tests should verify record consumers correctly interpret event masks, operation class combinations, vendor data sources, and the `context_id` default of `(u64)-1` set by the implementation.
