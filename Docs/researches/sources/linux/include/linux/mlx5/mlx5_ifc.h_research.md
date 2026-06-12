# Research: sources/linux/include/linux/mlx5/mlx5_ifc.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_30d742d1314c_0001: lines 1-10840
- chunk_3cac1781d854_0002: lines 10841-13703

## Synthesized Findings

### chunk_30d742d1314c_0001 lines 1-10840

# Chunk Research: chunk_30d742d1314c_0001

Source path: `sources/linux/include/linux/mlx5/mlx5_ifc.h`
Line range: 1-10840

## Scope

This chunk is the first, oversized slice of the Mellanox/NVIDIA mlx5 firmware interface contract header. It opens the `MLX5_IFC_H` include guard, includes `mlx5_ifc_fpga.h`, and then defines most of the generated command opcodes, object type values, capability selectors, command mailbox layouts, context layouts, event layouts, counter layouts, flow steering formats, and access-register formats used by mlx5 core, Ethernet, RDMA, devlink, eswitch, and DevX paths.

The range is declarative C only: enums, `#define`s, structs, unions, flexible-array layouts, and bitfield-sized `u8` arrays. It contains no functions and no executable statements. The visible top-level API surface has 681 top-level enum/define/struct/union declarations in this range. The chunk ends in the middle of `struct mlx5_ifc_mtutc_reg_bits`; lines after 10840 complete that register layout and continue the header.

## APIs And Data Defined

- Public include contract:
  - Include guard: `MLX5_IFC_H`.
  - Dependency include: `mlx5_ifc_fpga.h`, used by `union mlx5_ifc_hca_cap_union_bits` through `struct mlx5_ifc_fpga_cap_bits`.
- Firmware command/event/object numeric APIs:
  - Event type constants such as completion, CQ error, page fault, port state change, page request, command completion, FPGA error, and FPGA QP error.
  - `MLX5_SET_HCA_CAP_OP_MOD_*` selectors for general device, Ethernet offloads, ODP, atomic, RoCE, IPsec, general device 2, and port selection capability pages.
  - General object type values for SW ICM, GENEVE TLV options, virtio objects, match definers, modify-header objects, STC/RTC/STE, page tracking, and legacy object IDs such as MKEY, QP, RQ, SQ, TIR, TIS, CQ, flow counter, and FT alias.
  - `MLX5_CMD_OP_*` command opcodes spanning HCA lifecycle, page management, capabilities, SF/VHCA migration, memory keys, EQ/CQ/QP/SRQ/XRQ/DCT, vports, counters, rate limiting, scheduling, PD/UAR/XRCD/transport domain, congestion, L2 table, LAG, TIR/TIS/RQ/SQ/RMP/RQT, flow tables/groups/FTEs, packet reformat, modify-header contexts, FPGA QP operations, general objects, steering sync, crypto sync, PSP, other-VHCA access, WQE generation, VUID query, and `MLX5_CMD_OP_MAX`.
- Flow steering and match layout APIs:
  - Match-capability layouts: `flow_table_fields_supported`, `flow_table_fields_supported_2`, `flow_table_prop_layout`, and NIC/eswitch/port-selection/WQE-based steering capability structures.
  - Match-value layouts for outer/inner L2-L4 headers, IPv4/IPv6 address unions, MPLS, GRE/NVGRE, VXLAN/Geneve/GTPU/VXLAN-GPE, metadata registers, IPsec/MACsec/PSP syndrome fields, programmable sample fields, MACsec tags, and tunnel header words.
  - Flow destination and action APIs: destination formats, flow counter lists, `flow_context`, VLAN push formats, execute-ASO flow meter controls, packet reformat contexts, modify-header SET/ADD/COPY action layouts, action field IDs, match definer formats 0 through 32, match definer selector/mask layouts, and create/query wrappers for match definers and aliases.
- Capability and context layouts:
  - HCA capability pages: `cmd_hca_cap`, `cmd_hca_cap_2`, ODP, atomic, RoCE, per-protocol networking offloads, flow table NIC/eswitch, WQE-based flow table, eswitch, e-switch, port selection, QoS, debug, TLS, device memory, virtio emulation, TLP device emulation, MACsec, crypto, IPsec, and PSP.
  - Queue and transport contexts: `wq`, `qpc`, `sqc`, `rqc`, `rmpc`, `srqc`, `xrc_srqc`, `xrqc`, `dctc`, `cqc`, `eqc`, `tirc`, `tisc`, `rqtc`, scheduling context, address vector (`ads`), RoCE address, memory key context (`mkc`), HCA/NIC/eswitch vport contexts, and counter structures.
  - Counter and event unions: Ethernet/IB/physical/PCIe counter group layouts, resource dump layouts, health buffer, command completion event, CQ error, QP/DCT/completion events, page fault events, GPIO/port-state/stall/db-bf congestion events, and event union dispatch storage.
- Command mailbox layouts:
  - Query/create/modify/destroy input and output structs for common firmware objects: HCA, pages, MKEY, EQ, CQ, QP, SRQ, XRC SRQ, XRQ, RQ, SQ, RMP, DCT, TIS, TIR, RQT, scheduling elements, flow tables/groups/FTEs/counters, packet reformat contexts, modify-header contexts, PD, UAR, XRCD, transport domain, Q counters, L2 table entries, VXLAN UDP ports, vport contexts/counters/state, RoCE address, congestion status/statistics/parameters, VNIC environment, monitor counters, delegated VHCA, eswitch vports, and packet pacing rate limits.
  - Many command layouts use a consistent command header shape: `opcode`, optional `uid`, reserved bits, `op_mod`, object identifier fields, context payloads, and `status`/`syndrome` output fields.
- Access-register layouts:
  - Generic `access_register_in/out` with flexible `register_data`.
  - Visible register payloads include SLTP, SLRG, PVLC, PUDE, PTYS, MLCR, PTAS, PSPA, PQDR, PPSC, PPLR, PPLM, PPCNT, MPEIN, MPCNT, PPAD, PMTU, PMPR, PMPE, PMPC, PMLPN, PMLP, PMAOS, PLPC, PLIB, PLBF, PIPG, PIFR, PFCC, PELC, PEIR, MPEG-style congestion config, MPIR, and the beginning of MTUTC.

## Control Flow

There is no direct runtime control flow in this chunk. The control-flow contract is indirect and compile-time driven:

1. Consumer code allocates command buffers using `MLX5_ST_SZ_BYTES(name)`, `MLX5_ST_SZ_DW(name)`, `MLX5_UN_SZ_BYTES(name)`, or related macros from `include/linux/mlx5/device.h`.
2. Call sites populate fields with `MLX5_SET(name, buf, field, value)`, read fields with `MLX5_GET(name, buf, field)`, and take nested pointers with `MLX5_ADDR_OF(name, buf, field)`.
3. A command opcode from this chunk is stored in the visible `opcode` field and submitted through mlx5 command execution helpers outside this file.
4. Firmware interprets the byte layout exactly as described by these generated `*_bits` structs and returns status, syndrome, output identifiers, counters, or context data in the matching output layout.
5. Higher-level driver state machines use those returned identifiers and states to advance object lifecycles, for example QP transitions (`RST2INIT`, `INIT2RTR`, `RTR2RTS`, `RTS2RTS`, error/reset paths), HCA init/teardown, vport enable/disable, flow table creation, CQ/EQ setup, and page-management handshakes.

The chunk therefore influences real control flow by defining the field offsets, sizes, enum values, and opcode values that all command construction and response parsing depend on.

## State And Data Effects

- The header itself has no mutable state and performs no reads or writes.
- Its declarations define the binary ABI between host driver code and mlx5 firmware. Consumers use the layouts to modify device state through firmware commands.
- Device state affected by consumers includes HCA lifecycle state, capability settings, ISSI, driver version, page ownership, memory keys and translations, PD/UAR/XRCD/transport domains, EQ/CQ/QP/SRQ/XRQ/RQ/SQ/RMP/TIR/TIS/RQT/DCT objects, flow tables/groups/FTEs, flow counters, packet reformat and modify-header contexts, scheduling hierarchy, vport state/context/counters, L2 table entries, RoCE addresses, congestion controls, packet pacing, monitor counters, delegated VHCA/eswitch vports, and port/register state.
- The bitfield model intentionally uses arrays such as `u8 field[0x20]`, not C bitfields. The true semantic size is in bits; byte offsets and masks are computed by macros in `device.h`.
- Flexible tails such as `pas[]`, `register_data[]`, `flow_statistics[]`, `destination[]`, `actions[]`, `record[]`, `payload[]`, `gid[]`, `pkey[]`, `current_uc_mac_address[]`, and `vuid[]` are variable-length firmware payloads. Callers must size command buffers separately from the fixed struct size.
- Unions encode firmware variants selected by op_mods, capability selectors, register IDs, flow table type, packet reformat type, or context flags. The header does not enforce the selector-to-union-member relationship at compile time.

## Dependencies

- `sources/linux/include/linux/mlx5/device.h` defines the token-pasting access macros that turn names like `create_qp_in`, `qpc`, and `mkc` into `struct mlx5_ifc_*_bits` offsets and sizes.
- `sources/linux/include/linux/mlx5/mlx5_ifc_fpga.h` is included by this chunk and supplies FPGA capability/layout types used inside the HCA capability union.
- Later mlx5-specific IFC headers depend on shared general-object command headers from this chunk; for example `sources/linux/include/linux/mlx5/mlx5_ifc_vdpa.h` uses `mlx5_ifc_general_obj_in_cmd_hdr_bits` and `mlx5_ifc_general_obj_out_cmd_hdr_bits`.
- mlx5 core consumers include command builders in `drivers/net/ethernet/mellanox/mlx5/core/`, especially transport object, flow steering, vport, eswitch, counters, page management, rate limiting, PD/MR, ECPF, and access-register code.
- RDMA consumers in `drivers/infiniband/hw/mlx5/` use these layouts for QP, CQ, SRQ/XRC/XRQ, MR/MKEY/UMR, MAD, counters, ODP page-fault resume, congestion, packet pacing, and DevX command validation.
- Firmware command transport, endian conversion, allocation, and execution are external to this chunk. This file defines what bytes must be sent or received, not when commands are legal or how completions are synchronized.

## Risks And Invariants

- ABI fidelity is the primary invariant. Any field-size, field-order, enum-value, opcode, or reserved-padding change can corrupt firmware command buffers while still compiling.
- The `u8 field[bit_count]` convention is non-obvious. Treating these as byte arrays during manual edits or external parsing would produce wrong offsets by a factor of eight.
- Access macros rely on exact token names. Renaming a struct suffix, field, enum, or union member can break many `MLX5_SET/GET/ADDR_OF` call sites even if the numeric layout is unchanged.
- Reserved fields are part of the layout. Removing or resizing `reserved_at_*` arrays shifts later fields and breaks the ABI.
- Flexible-array payloads require caller-side length calculations. Using only `MLX5_ST_SZ_BYTES(...)` for commands with trailing PAS lists, actions, counters, register data, destinations, or context arrays can under-allocate.
- Many objects have create/query/modify/destroy pairs with similar but not identical layouts. Copying fields across command families can silently set the wrong object ID, uid, op_mod, or context location.
- QP, CQ, EQ, DCT, RQ/SQ/RMP/SRQ/XRQ, and vport state enums are firmware state contracts. Higher layers may validate transitions, but this header does not encode transition legality.
- Several out layouts use the common `status`/`syndrome` prefix, but some also return object IDs or ICM addresses in nearby fields. Consumers must use the exact matching output layout for the command opcode.
- Object type capability bitmasks mix direct object IDs and low numbered bit positions, including high object IDs near `0xffxx`. Bit shifts must stay in the intended integer width.
- Some definitions use kernel helpers such as `BIT()` and `DECLARE_FLEX_ARRAY()`, so this header assumes normal Linux kernel include context rather than standalone C compilation.
- The chunk includes generated-looking spelling and naming quirks, such as repeated `emualtion` field names and mixed uppercase hex literals. These names are part of the API surface and should not be normalized casually.

## Unresolved Cross-Chunk References

- The range ends at line 10840 inside `struct mlx5_ifc_mtutc_reg_bits`, after `freq_adj_units` and before `log_max_freq_adjustment`, `operation`, `freq_adjustment`, UTC seconds/nanoseconds, and time adjustment fields. The complete MTUTC register layout is outside this chunk.
- The closing brace for `mlx5_ifc_mtutc_reg_bits`, subsequent register/object definitions, any trailing command layouts, and the final `#endif` are after line 10840.
- The `mlx5_ifc_fpga.h` contents are outside this chunk, so the exact FPGA capability fields embedded in `mlx5_ifc_hca_cap_union_bits` are not described here.
- Command legality, object lifecycle validation, locking, memory allocation, firmware submission, completion handling, and error recovery live in mlx5 core/RDMA source files outside this chunk.
- The authoritative generator or firmware specification behind these layouts is not visible here; field meanings are inferred from names and consumers, while exact hardware semantics remain external.


### chunk_3cac1781d854_0002 lines 10841-13703

# Chunk Research: chunk_3cac1781d854_0002

Source: `sources/linux/include/linux/mlx5/mlx5_ifc.h`  
Line range: 10841-13703

## Scope

This chunk is the final large segment of the mlx5 firmware interface contract. It contains generated-style C bitfield layouts, enums, and a few macros for Mellanox/NVIDIA mlx5 device registers, command mailbox records, events, general objects, security offloads, virtualization migration, page tracking, SyncE/PTM, PCIe congestion notification, and PSP key/SPI operations. There is no executable function body in this range; behavior is encoded as binary ABI layouts that other driver code reads and writes through generated accessors/macros.

The chunk starts inside `struct mlx5_ifc_mtutc_reg_bits` at line 10841 and ends with `#endif /* MLX5_IFC_H */` at line 13703, so both the struct opening and the header guard/opening declarations are outside this chunk.

## APIs And ABI Surfaces

- Port, management, and QoS capability registers:
  - `mlx5_ifc_pcam_*`, `mlx5_ifc_mcam_*`, and `mlx5_ifc_qcam_*` expose capability masks and feature flags for port access registers, management access registers, and QoS registers.
  - `mlx5_ifc_pcap_reg_bits`, `paos`, `pamp`, `pcmr`, `bufferx`, `pptb`, `pbmc`, `sbcam`, `sbpr`, `sbcm`, `qetc`, `qpdpm`, `qpts`, and `qtct` define port admin state, buffer ownership/thresholds, ETS/DCBX/QoS trust, DSCP mapping, shared buffer, and traffic-class mapping registers.
  - `mlx5_ifc_ports_control_registers_document_bits` is a broad union that aliases many port control register payload types into one document-sized access surface.

- Command, event, and memory translation primitives:
  - `mlx5_ifc_eqe_bits` defines event queue entries with `event_type`, `event_sub_type`, an `event_data` union, signature, and owner bit.
  - `mlx5_ifc_cmd_queue_entry_bits`, `cmd_in`, `cmd_out`, and `cmd_if_box` define command queue/mailbox transport records, inline input/output areas, mailbox pointers, tokens, signatures, status, and ownership.
  - `mlx5_ifc_mtt_bits`, `umr_pointer_desc_argument_bits`, `umem`, `uctx`, and related create/destroy command structs define memory translation table entries, user memory objects, and user contexts.

- Firmware, reset, diagnostics, and telemetry:
  - `mlx5_ifc_initial_seg_bits` defines the PCI initial segment: firmware revisions, command queue physical address and sizing, NIC interface state/support, embedded CPU flag, health buffer, clear interrupt, health syndrome, and health counter.
  - `mtpps`, `mtppse`, `mrtc`, `mtcap`, `mtmp`, `mtptm`, `mtctr`, `msecq`, `msees`, and `mrtcq` define time sync, PPS pins, real-time clock, temperature sensors, PTM clock timestamps, SyncE status, and clock identity registers.
  - `mcqs`, `mcqi`, `mcc`, `mcda`, `mfrl`, `mirc`, and `pddr` define firmware component status/info/data access, reset negotiation, reset levels/types, reset status, and troubleshooting pages.
  - `mtrc_*` structs define tracer capability, configuration, string database reads, and trace control.

- Flow table and steering adjuncts:
  - `set_flow_table_root_*` and `modify_flow_table_*` commands manipulate flow table roots and selected flow table context fields.
  - `sw_icm`, `geneve_tlv_option`, `sampler_obj`, and `flow_meter_aso_obj` define general-object or steering support for software ICM, Geneve TLV option matching, sampling, and ASO flow metering.
  - `adv_rdma_cap_bits` adds RDMA transport manager capabilities and associated flow table properties/field support.

- LAG, MEMIC, embedded switch functions, and SFs:
  - `lagc_bits` plus create/modify/query/destroy LAG and vport LAG commands encode LAG state, active port, port selection mode, and TX remap affinity.
  - `modify_memic`, `alloc_memic`, and `dealloc_memic` command layouts encode device memory allocation/deallocation and MEMIC address ranges.
  - `query_esw_functions`, `host_params_context`, `sf_partition`, `query_sf_partitions`, `alloc_sf`, and `dealloc_sf` define embedded switch host/SF partition discovery and SF allocation APIs.

- Security and crypto general objects:
  - General object type enums include encryption key, IPsec, sampler, flow meter ASO, MACsec, internal KEK, RDMA control, PCIe congestion event, and flow table alias types.
  - IPsec layouts include `ipsec_aso`, `ipsec_obj`, create/query/modify commands, ICV length, ASO return register selection, ASO mode, replay-protection mode, and ESN modify bitmasks.
  - MACsec layouts mirror the IPsec ASO shape with EPN, confidentiality settings, SCI, salt, MACsec access PD, and modify bitmasks.
  - `wrapped_dek`, `encryption_key_obj`, and `int_kek_obj` encode key state, purpose, size, PD, opaque data, wrapped key material, KEK metadata, and authentication tag fields.
  - TLS static/progress parameter layouts define record numbers, TCP sequence resync points, IV material, DEK index, and hardware record/auth state.
  - PSP commands include rotate-key and generate-SPI layouts plus returned `key_spi[]` records.

- Migration and page tracking:
  - Suspend/resume VHCA commands define initiator/responder op_mod values and target `vhca_id`.
  - Query/save/load VHCA migration state layouts carry incremental/chunk flags, migration state, required/remaining UMEM sizes, image address/mkey/size, and actual image size.
  - Advanced virtualization and page tracking layouts define tracking capacity, dirty page report entries, range descriptors, page track object state, reporting QPN, page/message sizes, and variable-length track ranges.

## Control Flow

This chunk has declarative control flow rather than code branches:

- Command pairs follow a common request/response pattern: input structs contain `opcode`, optional `uid`, `op_mod`, selectors, object identifiers, and payload context; output structs begin with `status`, `syndrome`, and optional returned identifiers or context.
- Capability structs gate later control paths in driver code. For example MCAM/PCAM/QCAM flags advertise whether registers such as MTUTC, MTCTR, PPLM, PBMC, QPDPM, or PTP/SyncE features are valid to access.
- Union fields act as firmware-selected or caller-selected variants:
  - Capability unions reinterpret the same 0x80-bit mask by group.
  - `mcqi_reg.data[]` depends on `info_type`.
  - `pddr_reg.page_data` depends on `page_select`, and troubleshooting page status depends on `group_opcode`.
  - `ports_control_registers_document_bits` depends on the access register ID used by the caller.
- Ownership/status bits provide producer-consumer sequencing for hardware queues: command queue entries have `ownership`, EQEs have `owner`, and command/mailbox records include signatures/tokens for integrity checks.

## State And Data Model

- All layouts use `u8 name[bit_width]` fields to define hardware bit offsets, not normal C byte arrays. Correct use depends on mlx5 bitfield accessor macros defined elsewhere in the header or driver tree.
- Most state is firmware/device state projected into host-visible command/register layouts:
  - Port state: local port, PNAT, admin/oper status, buffer sizes, thresholds, pause/flow-control capabilities, traffic-class mappings, DCBX settings.
  - Device health and initialization: firmware revision, command queue address, health buffer, syndromes, clear interrupt.
  - Firmware update/reset: component indices, update handles, control progress/state, reset type/level/state, PCI reset method.
  - Time and sync: UTC time/frequency adjustment, PPS pin configuration, real-time clock, PTM timestamp requests, SyncE admin/oper/failure state.
  - Security object state: crypto key material, PDs, salts/IVs, ASO state, replay windows, lifetimes, key purposes.
  - Virtualization state: VHCA migration state, dirty page tracking ranges, SF function IDs/partitions, host PF/VF/SF topology.
- Several structs use flexible or zero-length trailing arrays: `cmd_in.command[]`, `mcqi_reg.data[]`, `mcda_reg.data[]`, `umem.mtt[]`, `query_esw_functions_out.host_sf_enable[]`, `query_sf_partitions_out.sf_partition[]`, `page_track_bits.track_range[0]`, and `psp_gen_spi_out.key_spi[]`. Callers must size command buffers from count/size fields and firmware capability limits.

## Dependencies

- This range depends on many structs declared in earlier chunks, including `mlx5_ifc_health_buffer_bits`, `mlx5_ifc_event_auto_bits`, many `eth_*_cntrs_*` layouts, `mlx5_ifc_peir_reg_bits`, `pfcc`, `pmlp`, `ppcnt`, FPGA register layouts, `mlx5_ifc_flow_table_context_bits`, `mlx5_ifc_flow_table_prop_layout_bits`, `mlx5_ifc_flow_table_fields_supported_2_bits`, and the general object command headers.
- Enum values use `BIT()` and `BIT_ULL()` macros from kernel headers or earlier includes.
- Consumers outside this header are expected to use generated mlx5 access helpers for endian-safe bit extraction/insertion. The layouts are not safe for ordinary C field dereference semantics.
- Hardware and firmware documentation define the semantic validity of reserved bits, capability masks, op_mod values, page selectors, object types, and register IDs; this file only encodes the binary shape.

## Risks And Edge Cases

- ABI drift is the primary risk. A single bit width, reserved gap, or union size error can corrupt firmware command buffers or cause driver/firmware incompatibility.
- Several security-related layouts carry key material, salts, IVs, replay windows, and lifetime controls. Logging or copying these structures carelessly can expose secrets; modify bitmasks must be honored to avoid unintended key or replay-state changes.
- Flexible array layouts require precise buffer sizing. Under-allocation can truncate firmware output or cause out-of-bounds accessor use; over-trusting returned counts such as `num_sf_partitions`, `num_ranges`, or `num_of_spi` can be unsafe if not bounded by capabilities.
- Capability bit interpretation depends on group selectors. Reading the wrong union member for a PCAM/MCAM/QCAM group can make unsupported registers appear available.
- Reset and firmware update registers (`mfrl`, `mcc`, `mcda`, `mirc`) encode multi-step state machines. Misordered commands can leave reset negotiation, component update, or PCI sync in inconsistent states.
- Command queue and EQ ownership/signature fields are concurrency-sensitive. Driver code must preserve memory ordering and doorbell sequencing outside this declarative chunk.
- `struct mlx5_ifc_page_track_bits` contains both single `range_start_address`/`length` fields and a trailing `track_range[0]`; callers must know from object mode/count whether one or multiple ranges are encoded.
- This chunk closes the include guard. Any appended definitions after line 13703 would fall outside `MLX5_IFC_H` protection.

## Unresolved Cross-Chunk References

- The opening of `mlx5_ifc_mtutc_reg_bits` and its adjacent MTUTC operation/frequency enums begin before line 10841. This chunk only contains the tail of the struct.
- `mlx5_ifc_event_auto_bits`, general object command headers, flow table context/property/field support structs, health buffer, numerous port counter/register structs, and FPGA register structs are referenced but defined in earlier chunks.
- Opcode numeric values for the command input structs are not defined in this chunk; only per-command layouts and selected op_mod enums are visible here.
- Accessor macros and packing helpers that make these bit arrays meaningful are outside this range.
- The high-level call sites that decide when to issue each command or register access are outside this header segment; this chunk alone cannot prove ordering, locking, or error-handling behavior.

