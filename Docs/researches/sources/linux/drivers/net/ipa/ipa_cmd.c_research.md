# Research: sources/linux/drivers/net/ipa/ipa_cmd.c

## Purpose

This file implements IPA immediate command payload construction, validation, command-payload pool management, and command transaction allocation. Immediate commands are issued through the AP command TX GSI channel to initialize route/filter/header tables, write IPA registers, DMA IPA-local memory, and clear the IPA pipeline.

## Important APIs/Data Structures

- Hardware payload structures include `ipa_cmd_hw_ip_fltrt_init`, `ipa_cmd_hw_hdr_init_local`, `ipa_cmd_register_write`, `ipa_cmd_ip_packet_init`, `ipa_cmd_hw_dma_mem_mem`, and `ipa_cmd_ip_packet_tag_status`.
- `union ipa_cmd_payload` is the DMA-coherent command payload unit allocated from the command channel pool.
- Validation APIs include `ipa_cmd_table_init_valid()` and internal checks for header table and register-write offset encodability.
- Pool APIs `ipa_cmd_pool_init()` and `ipa_cmd_pool_exit()` initialize the command channel's DMA payload pool through GSI transaction pool helpers.
- Command builders include `ipa_cmd_table_init_add()`, `ipa_cmd_hdr_init_local_add()`, `ipa_cmd_register_write_add()`, `ipa_cmd_dma_shared_mem_add()`, and internal packet-init/tag-status/transfer helpers.
- Pipeline helpers include `ipa_cmd_pipeline_clear_add()`, `ipa_cmd_pipeline_clear_count()`, and `ipa_cmd_pipeline_clear_wait()`.
- `ipa_cmd_trans_alloc()` allocates command-channel transactions, and `ipa_cmd_init()` runs build/runtime validation.

## Control Flow

- `ipa_cmd_init()` runs build-time structural checks, validates that the modem/AP header memory range fits immediate-command fields, and validates register-write offsets used for hash/cache flush and endpoint status reset.
- Command-channel setup calls `ipa_cmd_pool_init()` with `tre_max`, creating a DMA-coherent payload pool sized so command payload allocation should succeed after TRE reservation succeeds.
- Each command add function allocates one `union ipa_cmd_payload`, fills little-endian hardware fields, and calls `gsi_trans_cmd_add()` with the payload DMA address and immediate command opcode.
- Table init commands encode hashed and non-hashed table offsets/sizes plus DMA addresses. Header init commands encode local header table location and source DMA address. Register writes encode version-specific offset and pipeline-clear options. DMA shared-memory commands encode local IPA memory offset, size, direction, and system address.
- Pipeline clear creates a four-TRE transaction: a no-op register write with full pipeline clear, a packet-init command to direct the next packet, a tag-status command, and a small data transfer. The wait path blocks on `ipa->completion`, which is completed by the endpoint/status path outside this file.

## Dependencies

The file depends on Linux bitfield, device, DMA direction, and type helpers. It uses GSI transaction APIs, the central `struct ipa`, endpoint names/configuration, memory lookup, IPA register descriptors, and table hash-support helpers. Version checks drive command encoding differences for v4.0+ and v5.0+ hardware.

## Integration Points

IPA table setup calls table-init builders for route/filter tables. IPA memory/header setup calls header and DMA shared-memory builders. Endpoint and modem recovery paths use register-write commands. GSI command transactions carry the payloads to hardware and call back into IPA on completion. `ipa_cmd_trans_alloc()` depends on `ipa->name_map[IPA_ENDPOINT_AP_COMMAND_TX]` being initialized.

## Risks

Immediate command fields have tight bit-width limits; memory offsets, table sizes, and register offsets must be validated before commands are built. Version-specific encoding is easy to regress: v4.0+ moves pipeline clear options into opcodes and extends register offset bits, while v5.0+ widens endpoint ids. Command payload memory is DMA coherent and must not be treated like ordinary mapped scatterlist memory. Pipeline clear waits can hang if status completion is not generated or endpoint maps are wrong.

## Test/Build Signals

Build checks verify table field symmetry and endpoint-id width assumptions. Init-time validation should reject oversized header/table/register offsets before hardware commands are issued. Runtime signals include successful command payload pool allocation, synchronous command transaction completion through `gsi_trans_commit_wait()`, successful route/filter/header initialization, register-write effects, DMA shared-memory transfers, and pipeline clear completion.
