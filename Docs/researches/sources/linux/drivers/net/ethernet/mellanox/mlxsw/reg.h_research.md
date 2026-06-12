# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/reg.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_f8358062cd85_0001: lines 1-8859
- chunk_2e46f1e00c5c_0002: lines 8860-13211

## Synthesized Findings

### chunk_f8358062cd85_0001 lines 1-8859

# Chunk Research: chunk_f8358062cd85_0001

Source: `sources/linux/drivers/net/ethernet/mellanox/mlxsw/reg.h`
Line range: 1-8859

## Scope

This chunk is the first large portion of `reg.h`, a Mellanox `mlxsw` register layout header. It defines register metadata, payload lengths, generated field accessors via `MLXSW_ITEM*` macros, enums for field values, and static inline helpers that pack or unpack binary register payloads for the driver core and Spectrum-family subdrivers.

The chunk spans the file prologue through the start of `RIGR2`. It covers switch, FDB, VLAN, flooding, LAG, policy engine / ACL, QoS, physical port, host trap, router, tunnel decap, and part of multicast router interface-group register definitions. It ends mid-register at `RIGR2`, so the final fields and helper functions for that register are outside this chunk.

## Register API Model

The public API exposed by this header is macro-driven:

- `struct mlxsw_reg_info` describes each register with ID, byte length, and symbolic name.
- `MLXSW_REG_DEFINE(name, id, len)` emits a `static const struct mlxsw_reg_info mlxsw_reg_<name>`.
- `MLXSW_REG(type)`, `MLXSW_REG_LEN(type)`, and `MLXSW_REG_ZERO(type, payload)` let callers obtain register descriptors, payload lengths, and zero initialized payloads.
- `MLXSW_ITEM32`, `MLXSW_ITEM64`, `MLXSW_ITEM16_INDEXED`, `MLXSW_ITEM32_INDEXED`, `MLXSW_ITEM_BUF`, `MLXSW_ITEM_BUF_INDEXED`, `MLXSW_ITEM_BIT_ARRAY`, and `MLXSW_ITEM32_LP` define typed `get`, `set`, `memcpy_to`, `memcpy_from`, or bit-array accessors. These are implemented by `item.h` and operate on big-endian register payload layouts.
- Static inline `mlxsw_reg_*_pack()` and `mlxsw_reg_*_unpack()` helpers are convenience builders around the generated field accessors. They typically clear the payload, set index/op fields, then set RW fields.

The control-flow pattern is intentionally shallow: these helpers do not perform I/O and do not call firmware directly. They prepare or decode byte buffers consumed elsewhere by the mlxsw register access path.

## Major API Groups

### Base Switch and FDB Registers

The opening section defines switch-wide and FDB-related registers:

- `SGCR`, `SPAD`, `SSPR`, and `SFDAT` configure switch capabilities, base MAC address, system-port mapping, and FDB aging.
- `SFD` defines bulk FDB query/write operations. It supports unicast, LAG unicast, multicast, and unicast tunnel records with helpers such as `mlxsw_reg_sfd_pack()`, `mlxsw_reg_sfd_uc_pack()`, `mlxsw_reg_sfd_uc_lag_pack()`, `mlxsw_reg_sfd_mc_pack()`, `mlxsw_reg_sfd_uc_tunnel_pack4()`, and `mlxsw_reg_sfd_uc_tunnel_pack6()`.
- `SFN` defines FDB notification polling and unpacking for learned/aged MAC and tunnel entries.

State in this area is mostly record-array state. `SFD` and `SFN` use fixed base lengths, record lengths, and max record counts. `mlxsw_reg_sfd_rec_pack()` updates `num_rec` when a record index extends the current count.

### VLAN, Bridge, Flooding, and LAG Registers

The chunk defines per-port VLAN and bridge controls:

- `SPMS`, `SPVID`, `SPVM`, `SPAFT`, `SPVTR`, `SVPE`, `SPVMLR`, `SPFSR`, `SPVC`, `SPEVET` cover STP state, PVID, VLAN membership, acceptable frame types, stacking, virtual-port enablement, per-{port,VID} learning, FDB security, VLAN classification, and egress VLAN EtherType.
- `SFGC`, `SFDF`, `SFMR`, `SFFP`, `SMPE`, and `SMID2` cover flooding table selection, FDB flushing, FID management, FID flooding profiles, multicast egress VID mapping, and multicast ID membership.
- `SLDR`, `SLCR`, and `SLCOR` cover LAG descriptor operations, hash configuration, and collector membership.
- `SVFA` maps VID, `{port,VID}`, or VNI to FID and can bind ingress RIF metadata.

Control flow here is mostly "pack one operation" helpers. Some helpers pack record ranges, for example `mlxsw_reg_spvm_pack()` and `mlxsw_reg_spvmlr_pack()` iterate over VID ranges and populate indexed records. `mlxsw_reg_spvmlr_pack()` emits `WARN_ON()` if the record count is outside 1..255; `mlxsw_reg_spvm_pack()` does not emit the same explicit bound check.

### Congestion and QoS Registers

QoS and congestion-related registers in this chunk include:

- `CWTP` and `CWTPM` configure WRED/ECN profiles and traffic-class profile mappings.
- `QPTS`, `QPCR`, `QTCT`, `QEEC`, `QRWE`, `QPDSM`, `QPDP`, `QPDPM`, `QTCTM`, and `QPSC` cover trust state, policers, priority-to-traffic-class mapping, ETS elements and shapers, rewrite enablement, priority/DSCP mappings, multicast-aware TC selection, and PTP shaper settings.

The helpers set sane baseline defaults such as single-rate discard policers, all traffic colors mapped to the same DSCP, all PFC priorities updated, or bytes-mode shaper limits. Several constants encode hardware ranges for CIR/CBS and shaper burst-size validation, but the pack helpers generally assume callers validate those constraints.

### Policy Engine and ACL Registers

The policy engine area defines ACL binding, allocation, TCAM entries, eRP, and bloom-filter support:

- `PGCR`, `PPBT`, `PACL`, `PAGT`, `PTAR`, `PPRR`, `PPBS`, `PRCR`, `PEFA`, `PEMRBT`.
- `PTCE2` and `PTCE3` describe TCAM entry programming for Spectrum and A-TCAM capable hardware.
- `PERPT`, `PERAR`, `PERCR`, `PERERP`, and `PEABFE` describe eRP tables, region association/configuration, region eRP pointers, and algorithmic bloom filter entries.
- `IEDR` deletes infrastructure entries in KVD/resource tables.

State in this area includes opaque TCAM region-info blobs, flexible key/action buffers, eRP vectors, bloom-filter record arrays, and KVD indices. Helpers such as `mlxsw_reg_pagt_acl_id_pack()`, `mlxsw_reg_peabfe_rec_pack()`, and `mlxsw_reg_iedr_rec_pack()` auto-grow record counts based on `rec_index`.

Dependencies are visible on Spectrum ACL and KVD code: TCAM helpers are consumed by `spectrum_acl_*`, bloom-filter helpers by `spectrum_acl_bloom_filter.c`, and `IEDR` by Spectrum-2 KVDL deletion paths.

### Port and Module Registers

The port-management section defines:

- `PMLP`, `PMTU`, `PTYS`, `PPAD`, `PAOS`, `PFCC`, `PPCNT`, `PPTB`, `PBMC`, `PSPA`, `PMAOS`, `PPLR`, `PMTDB`, `PMECR`, `PMPE`, `PDDR`, `PMMP`, `PLLP`, and `PMTM`.

These cover module/lane to local-port mapping, MTU, speed capabilities/admin/oper state, per-port MAC addresses, admin/oper status, pause/PFC policy, performance counters, priority-to-buffer mapping, port buffer allocation, switch-partition allocation, module admin status, loopback, module mapping database, mapping events, module plug/unplug events, diagnostics, module memory-map override, label-port mapping, and module type.

`PTYS` exposes both legacy and extended Ethernet speed bitmasks and separate pack/unpack helpers. `PPCNT` defines many 64-bit counter accessors grouped by IEEE, RFC, discard, priority, traffic class, and congestion groups. `PMAOS`, `PMPE`, and related module registers depend on slot/module index conventions used by environment and line-card code.

### Host Trap Registers

`HTGT` and `HPKT` define CPU trap group and trap ID programming:

- `HTGT` maps trap groups to local CPU path, optional policer, mirror behavior, priority, traffic class, and RDQ.
- `HPKT` maps trap IDs to actions and trap groups, with optional control-buffer use.

The `mlxsw_reg_htgt_pack()` helper disables the policer when the ID is `MLXSW_REG_HTGT_INVALID_POLICER`; otherwise it enables the policer and sets `pid`. `mlxsw_reg_hpkt_pack()` chooses control-buffer policy based on `is_ctrl`.

These APIs are consumed by core trap setup and listener programming in `core.c`.

### Router, Tunnel, and LPM Registers

The router section defines:

- `RGCR` for global IPv4/IPv6 router enablement and router feature bits.
- `RITR` for router interface create/delete/configuration, including VLAN, FID, sub-port, and loopback/IPIP RIF variants.
- `RTAR`, `RRCR` for multicast-router TCAM region allocation/copy.
- `RATR`, `RATRAD` for adjacency entries, counters, and activity dumps.
- `RDPM` for routed DSCP-to-priority mapping.
- `RICNT` for router interface counters.
- `RALTA`, `RALST`, `RALTB`, `RALUE`, `RAUHT`, `RALEU`, `RAUHTD` for algorithmic LPM tree allocation, tree structure, VR/protocol binding, route entries, host entries, ECMP action updates, and host-table dumps.
- `RTDP` and `RIPS` for tunnel decapsulation properties and stored IPv6 addresses.
- `RIGR2` begins at the end of this chunk and defines initial multicast egress interface list fields.

Router helpers compose base packers with action-specific packers. For example, `mlxsw_reg_ralue_pack4()`/`pack6()` set route keys, then `mlxsw_reg_ralue_act_remote_pack()`, `act_local_pack()`, or `act_ip2me_*()` fill action fields. `RITR` similarly uses base RIF packing plus type-specific add-ons for VLAN, sub-port, and IPIP loopback.

## Control Flow and Data Flow

The dominant flow is:

1. Caller allocates a payload buffer sized by `MLXSW_REG_LEN(name)` or an equivalent constant.
2. Caller invokes a `mlxsw_reg_*_pack()` helper, which usually calls `MLXSW_REG_ZERO()`.
3. The helper sets index/op fields and the specific RW fields for the desired operation.
4. Caller submits the payload through the register access layer outside this header.
5. For query responses, caller reads fields through generated `get` accessors or helper-specific unpack functions.

For indexed record registers, helpers maintain `num_rec` or `size` fields when adding records. No dynamic allocation happens in this header; all record arrays have compile-time maximum counts and fixed record strides. Opaque binary regions, keys, masks, and action sets are copied with generated buffer accessors.

## State and Invariants

Important state encoded by this chunk includes:

- Register identity and payload length for every defined register.
- Switch partition IDs, local ports, system ports, LAG IDs, FIDs, VIDs, MIDs, RIF IDs, virtual router IDs, trap IDs, trap groups, KVD indices, TCAM region IDs, eRP banks/indices, and counter indices.
- Activity bits for FDB, ACL, route, host, and adjacency entries, with clear-on-read or explicit clear operations.
- Record counts for bulk registers: `SFD`, `SFN`, `SPVM`, `SPVMLR`, `PAGT`, `PEABFE`, `IEDR`, `RAUHTD`, and related arrays.
- Hardware feature mode assumptions, including legacy vs unified bridge model, Spectrum generation differences, CFF vs non-CFF flooding, NVE/IPIP tunnel support, and CPU-port exceptions.

Several helpers encode fixed defaults: `swid` is often zero, sub-port is often zero, VLAN/FID learning defaults are explicit, `RITR` enables IPv4/IPv6 and multicast forwarding by default, and host traps default to local CPU paths.

## Dependencies

Direct includes:

- `<linux/kernel.h>` for `WARN_ON`, `DIV_ROUND_UP`, and kernel helpers.
- `<linux/string.h>` for `memset()` and `memcpy()` paths.
- `<linux/bitops.h>` for `BIT()` and bit iteration.
- `<linux/if_vlan.h>` for VLAN constants used by related port logic.
- `item.h` for all generated field accessors and endian-aware payload manipulation.
- `port.h` for `enum mlxsw_port_admin_status` and port constants used by `PAOS`.

Visible downstream users include:

- `core.c` for trap group and packet trap programming.
- `spectrum_switchdev.c` for FDB, FDB notification, VLAN, and FDB flush operations.
- `spectrum_fid.c` and `spectrum_pgt.c` for FID, flooding, SMPE, and SMID programming.
- `spectrum_acl_*` for TCAM, A-TCAM, eRP, bloom-filter, and action-set programming.
- `spectrum_router.c`, `spectrum1_mr_tcam.c`, and `spectrum_mr_tcam.c` for router, route, adjacency, multicast, RIF, and tunnel programming.
- `core_env.c`, `core_linecards.c`, `core_hwmon.c`, and `core_thermal.c` for module, line-card, sensor, and environment registers beyond or around this chunk.

## Risks and Edge Cases

- `mlxsw_reg_slcor_col_disable_pack()` sets `MLXSW_REG_SLCOR_COL_LAG_COLLECTOR_ENABLED`, the same value as the enable helper. Based on the enum and helper name, this appears suspicious and may be a bug unless callers intentionally avoid this helper or the hardware treats the value differently elsewhere.
- Many pack helpers trust callers to pass field values within documented hardware ranges. Overlarge record indexes, VLAN ranges, ECMP sizes, TCAM sizes, rate values, and bit-vector sizes can silently truncate through bitfield setters or overrun semantic limits even if the payload memory remains within the fixed register buffer.
- Record-count auto-growth helpers only compare `rec_index` against the current count; they generally do not guard against max record counts. `SPVMLR` has an explicit `WARN_ON()`, but similar range packers such as `SPVM` do not.
- Several operation enums overload the same numeric values for query and write operations. Correctness depends on the register access method selecting the proper interpretation.
- Activity clear operations have side effects by design. Query helpers using clear-on-read or dump-and-clear can alter device state while reading.
- Some helpers set reserved or generation-specific fields unconditionally to zero or a provided value. Correct behavior depends on higher-level code checking hardware capabilities and bridge/flooding/tunnel modes.
- `RDPM` uses a negative indexed step from the last byte of the register. This is intentional but unusual; any change to the register length or entry count must preserve the reverse indexing calculation.
- Buffer-copy helpers assume non-NULL source pointers except where explicitly checked, such as `mlxsw_reg_pefa_pack()` for the optional action-set pointer.

## Unresolved Cross-Chunk References

- `RIGR2` begins at lines 8801-8859 but is not complete in this chunk. The remaining ERIF fields and likely `mlxsw_reg_rigr2_pack()` / `mlxsw_reg_rigr2_erif_entry_pack()` helpers are outside the requested range.
- Later register definitions after line 8859 are not covered, including additional router multicast, resource, management, tunnel, and shared-buffer registers referenced by downstream code.
- `mlxsw_reg_id_str()` and event register definitions near the end of `reg.h` are outside this chunk, so this report does not cover the final register ID string mapping or event payload helpers.
- Hardware capability constants referenced in comments, such as `cap_max_*`, `CONFIG_PROFILE.*`, CFF flood mode, and Spectrum-generation support, are not defined here and must be resolved through device capability discovery and profile code in other chunks.


### chunk_2e46f1e00c5c_0002 lines 8860-13211

# Chunk Research: chunk_2e46f1e00c5c_0002

Source path: `sources/linux/drivers/net/ethernet/mellanox/mlxsw/reg.h`  
Line range: 8860-13211

## Scope

This chunk is the late portion of `reg.h`. It continues the Mellanox `mlxsw` register catalog, defining register metadata, field accessors, enums, and small static inline pack/unpack helpers for router multicast, environmental management, firmware update, line-card/downstream-device access, monitoring/PTP, tunneling, shared buffers, and finally the register-info lookup table plus the beginning of a port-up/down event layout.

The code is declarative and payload-oriented: each `MLXSW_REG_DEFINE()` creates a `struct mlxsw_reg_info` object, each `MLXSW_ITEM*()` macro creates typed field accessors over a packed `char *payload`, and each `*_pack()` helper zeroes a register payload then fills required index/op/RW fields.

## APIs And Register Families

### Router / ECMP / Multicast / Egress VID

- `mlxsw_reg_rigr2_pack()` and `mlxsw_reg_rigr2_erif_entry_pack()` complete the RIGR2 helper surface started before this chunk. The visible helper initializes ECMP/recursive-interface group state, clears VRMID/RMID fields, and packs indexed eRIF entries with a valid bit.
- `RECR2` (`0x8025`, length `0x38`) describes Spectrum-2 ECMP hash configuration. It exports:
  - `mlxsw_reg_recr2_pack(payload, seed)` for global hash setup.
  - bit-array accessors for outer and inner header enables and field enables.
  - enum constants for IPv4/IPv6/TCP/UDP header classes and individual outer/inner fields, sized by `__MLXSW_REG_RECR2_HEADER_CNT`, `__MLXSW_REG_RECR2_FIELD_CNT`, and `__MLXSW_REG_RECR2_INNER_FIELD_CNT`.
- `RMFT2` (`0x8027`, length `0x174`) models router multicast forwarding TCAM entries. It exports IPv4/IPv6 pack helpers that set validity, type, operation, TCAM offset, virtual router, optional ingress RIF compare key, source/destination address keys and masks, and an optional flexible ACL action set.
- `REIV` (`0x8034`) maps `{eRIF, egress_port}` to VID by port page and indexed records. `mlxsw_reg_reiv_pack()` prepares the page/eRIF selector, while per-record setters control update-enable and egress VID.

### Fan, Temperature, Cable, And General Management

- `MFCR`, `MFSC`, `MFSM`, `MFSL`, and `FORE` define fan PWM frequency, PWM duty cycle, tachometer reads, tachometer min/max thresholds, and fan-under-limit event reads. Helpers include packers plus `mlxsw_reg_mfcr_unpack()`, `mlxsw_reg_mfsl_unpack()`, and `mlxsw_reg_fore_unpack()`.
- `MTCAP`, `MTMP`, `MTWE`, and `MTBR` define temperature capabilities, per-sensor temperature reads/configuration, warning bit vectors, and bulk temperature reads. `MLXSW_REG_MTMP_TEMP_TO_MC()` converts 0.125 degree Celsius units to millidegrees, including signed 16-bit negative values. `mlxsw_reg_mtmp_pack()` initializes thresholds and max-temperature control; `mlxsw_reg_mtmp_unpack()` converts reported temperatures and can copy the sensor name.
- `MCIA` defines cable EEPROM access, status codes, module IDs/revisions, page constants, I2C addresses, and `mlxsw_reg_mcia_pack()`. The register exposes a 128-byte EEPROM buffer, while comments and capability bits elsewhere indicate older devices may support only 48 bytes.
- `MGIR`, `MRSR`, `MLCR`, `MCION`, `MTPPS`, and `MTUTC` provide hardware/FW version reads, reset/shutdown command payloads, LED beacon control, module presence/low-power status, virtual PPS pin programming, and UTC/frequency/time adjustment. Most helpers are simple payload initialization functions, with `MGIR` also unpacking hardware revision, PSID, and extended FW version.

### Mirroring, Sampling, PTP, And Monitoring

- `MPAT` configures analyzer sessions, including local SPAN, remote VLAN SPAN, and remote L3 GRE SPAN. `mlxsw_reg_mpat_pack()` defaults QoS maintain and best-effort mode to enabled; additional helpers fill VLAN, L2, IPv4, or IPv6 encapsulation fields.
- `MPAR`, `MPAGR`, and `MOMTE` configure per-port and trigger-based mirroring with probability rates up to `3500000000UL`, analyzer IDs, and traffic-class enable masks.
- `MPSC` configures packet sampling on a local port with an enable bit and rate.
- `MGPC` supports general-purpose flow counter clear/no-op operations and 64-bit byte/packet counter fields.
- `MPRS` sets parser depth, NVE parsing enable, and VXLAN UDP destination port.
- `MOGCR`, `MTPPPC`, `MTPPTR`, `MTPTPT`, and `MTPCPC` cover PTP trap/FIFO/correction configuration. `mlxsw_reg_mtpptr_unpack()` combines two 32-bit timestamp fields into a 64-bit timestamp for a selected FIFO record.
- `MFGD` and `MFDE` expose FW debug control and detailed FW fatal/debug event payload layouts, including CR-space timeout, KVD insertion-machine stop, firmware assert variables, fatal cause IDs, severities, and command metadata.

### Firmware Components And Line Cards

- `MCQI`, `MCC`, and `MCDA` define firmware component query, component-control FSM commands, and component data access. `mlxsw_reg_mcqi_pack()` requests capability info; `mlxsw_reg_mcc_pack()` sends FSM instructions such as lock, release, update, verify, activate, and cancel; `mlxsw_reg_mcda_pack()` copies data as DWORDs into the payload.
- `MCAM` reports management capability bits. Because its bit ordering differs from other masks, the chunk declares four separate DWORD bit arrays and `mlxsw_reg_mcam_unpack()` chooses the appropriate getter from a local function-pointer table.
- `MGPIR`, `MBCT`, `MDDT`, `MDDQ`, and `MDDC` cover peripheral information, binary-code transfer for line-card INI images, downstream-device register tunneling, downstream-device query records, and downstream-device control. `mlxsw_reg_mddt_pack()` embeds another PRM register into an MDDT payload and returns an inner payload pointer for the caller to populate.

### Tunneling And Shared Buffers

- `TNGCR`, `TNUMT`, `TNQCR`, `TNQDR`, `TNEEM`, `TNDEM`, and `TNPC` configure NVE tunnels, underlay multicast records, tunnel QoS defaults, ECN encapsulation/decapsulation mappings, and tunnel-port learning. `mlxsw_reg_tngcr_pack()` sets default TTLs, disables flow-label copy, enables UDP source-port hashing, and defaults multicast/flood group size to 1.
- `TIGCR`, `TIEEM`, and `TIDEM` provide analogous IP-in-IP TTL and ECN mapping controls.
- `SBPR`, `SBCM`, `SBPM`, `SBMM`, `SBSR`, and `SBIB` define shared-buffer pools, per-port/per-PG/per-pool quotas, multicast buffer quotas, bulk buffer status reads, and internal port buffers. `SBXX` direction enum is shared by `SBPR`, `SBCM`, and `SBPM`. Dynamic thresholds share `MLXSW_REG_SBXX_DYN_MAX_BUFF_MIN/MAX`.

### Register Lookup And Event Tail

- `mlxsw_reg_infos[]` is a static table of all register metadata pointers known to this header. The visible entries include many earlier-register definitions from prior chunks and all register definitions introduced in this chunk.
- `mlxsw_reg_id_str(u16 reg_id)` linearly scans `mlxsw_reg_infos[]` and returns the matching register name or `"*UNKNOWN*"`. This is consumed by core logging/tracing code.
- The chunk ends with the start of `PUDE` port-up/down event fields. No `MLXSW_REG_DEFINE()` is visible for PUDE here; it appears to be an event payload layout rather than a normal request/response register in this tail.

## Control Flow

There is no autonomous runtime control flow in this chunk. Control is encoded in helper call sequences:

- Pack helpers generally call `MLXSW_REG_ZERO(name, payload)` first, then write mandatory index/op/config fields via generated setters.
- Common helpers factor shared setup. `mlxsw_reg_rmft2_ipv4_pack()` and `mlxsw_reg_rmft2_ipv6_pack()` both call `mlxsw_reg_rmft2_common_pack()` before filling protocol-specific keys and masks. MDDQ query-specific packers call `__mlxsw_reg_mddq_pack()` before adding query-specific fields.
- Optional unpack outputs are sometimes guarded by null checks (`MFCR`, `MFSL`, `FORE`, `MTMP`, `MTBR`, `MCC`, `MGPIR`, `MBCT`), but several unpackers require all output pointers to be valid (`MGIR`, `MCQI`, `MTPPTR`, `MDDQ` helpers, `SBPM`, `SBSR`).
- `mlxsw_reg_mcda_pack()` loops over `size / 4` and stores each 32-bit word from the input data buffer with `mlxsw_reg_mcda_data_set()`.
- `mlxsw_reg_mcam_unpack()` computes a DWORD and bit offset from a feature bit number, selects a generated getter, and uses `WARN_ON_ONCE()` to avoid out-of-range access.
- `mlxsw_reg_mddt_pack()` computes inner register payload length, warns and clamps if the embedded register would exceed MDDT length, fills method/register/read/write sizes, and returns the inner payload address.
- `mlxsw_reg_id_str()` is a simple linear search across the static register table.

## State And Data Model

- The primary state is packed hardware register payload state. No persistent driver objects are declared in this chunk.
- Field access is by fixed byte offsets and bit ranges. Many fields are marked by comments as `Index`, `OP`, `RW`, `RO`, or `WO`; the helpers rely on callers using the right mailbox operation and register lifecycle.
- Indexed records use base length plus record stride constants, for example REIV records, MTBR temperature records, MTPPTR timestamp FIFO records, TNUMT underlay destination slots, MCDA data DWORDs, and SBSR occupancy records.
- Register IDs and lengths are state contracts with firmware. Incorrect constants or mismatched accessors would corrupt firmware command payloads.
- Several registers encode hardware generation restrictions in comments, such as fields reserved on Spectrum-1, Spectrum-2, SwitchX/-2, Quantum, or legacy bridge mode. The helpers generally do not enforce these restrictions.
- Temperature state uses raw signed 16-bit fixed-point values from firmware and converts to millidegrees Celsius in software.
- Firmware update state is represented by component update handles, MCC FSM instructions/state/error codes, MCDA offsets/sizes, MBCT operation/status/FSM values, and downstream-device line-card query/control fields.
- Shared-buffer state includes pool modes, static sizes, dynamic alpha values, infinite-size flags, port/PG/class/pool selectors, and occupancy counters.

## Dependencies

- Depends heavily on generated-accessor macros defined earlier in `reg.h` or included headers: `MLXSW_REG_DEFINE`, `MLXSW_REG`, `MLXSW_REG_ZERO`, `MLXSW_ITEM32`, `MLXSW_ITEM64`, `MLXSW_ITEM_BUF`, `MLXSW_ITEM_BIT_ARRAY`, `MLXSW_ITEM32_INDEXED`, and `MLXSW_ITEM32_LP`.
- Depends on common Linux/kernel types and helpers: `u8`, `u16`, `u32`, `u64`, `s16`, `bool`, `BIT()`, `GENMASK()`, `ARRAY_SIZE()`, `WARN_ON()`, `WARN_ON_ONCE()`, and `struct in6_addr`.
- Depends on earlier register constants and types from other chunks:
  - `MLXSW_REG_FLEX_ACTION_SET_LEN` for RMFT2 action sets.
  - `enum mlxsw_reg_tunnel_port` for TNUMT/TNPC.
  - `enum mlxsw_reg_flow_counter_set_type` for MGPC.
  - many earlier register definitions referenced by `mlxsw_reg_infos[]`.
- Consuming code visible by repository search includes:
  - `spectrum_router.c` for RECR2 ECMP hash bitmap programming.
  - `spectrum1_mr_tcam.c` for RMFT2 multicast route programming.
  - `core_env.c` for MCIA cable EEPROM/module access and MCAM MCIA payload capability probing.
  - `spectrum_span.c` for MPAT mirror session programming.
  - `pci.c` for MCAM PCI reset capability probing.
  - `core_linecards.c` for MDDT/MDDQ line-card and downstream-device operations.
  - `spectrum_nve_vxlan.c` for TNGCR VXLAN/NVE programming.
  - `spectrum_buffers.c` for SBSR bulk occupancy reads.
  - `core.c` for `mlxsw_reg_id_str()` diagnostic output.

## Risks And Edge Cases

- Most helpers do not validate field ranges documented in comments. Callers must ensure IDs, ports, rates, counters, masks, record indexes, and hardware-generation-specific fields are valid for the target ASIC/FW.
- `mlxsw_reg_mcda_pack()` casts `&data[i * 4]` to `u32 *`; callers must provide DWORD-aligned size and enough data, and this may be sensitive to unaligned access expectations and endian conventions imposed by the register-access macros.
- `mlxsw_reg_mbct_dt_pack()` warns if `data_size > 1024`, but then copies `MLXSW_REG_MBCT_DATA_LEN` worth of data through the generated buffer copy helper regardless of `data_size`; callers must provide at least the register data buffer size or rely on macro semantics that copy the fixed field length.
- Several unpackers dereference output pointers unconditionally. Passing null to `mlxsw_reg_mgir_unpack()`, `mlxsw_reg_mcqi_unpack()`, `mlxsw_reg_mtpptr_unpack()`, MDDQ unpack helpers, `mlxsw_reg_sbpm_unpack()`, or `mlxsw_reg_sbsr_rec_unpack()` would crash.
- `mlxsw_reg_mcam_unpack()` leaves `*p_mng_feature_cap_val` untouched if the requested bit maps beyond the four declared DWORDs; callers need initialized defaults or must avoid unsupported bit IDs.
- `mlxsw_reg_mddt_pack()` clamps an oversized inner register length after warning, but still exposes an inner payload pointer. A caller that blindly writes the full embedded register length could overflow unless it respects the MDDT length limit.
- `mlxsw_reg_mtmp_unpack()` treats raw 16-bit values as signed temperatures through a macro. Incorrect type promotion at call sites or future changes to field widths could affect negative-temperature conversion.
- The `mlxsw_reg_infos[]` table must stay synchronized with `MLXSW_REG_DEFINE()` declarations. Omitting a register affects lookup/logging and any code that iterates available register metadata.
- Comments contain hardware-generation reservations, but helper APIs are generic. Misuse on unsupported hardware can produce firmware errors rather than compile-time protection.

## Unresolved Cross-Chunk References

- The beginning of RIGR2 is outside this chunk, so the full meaning of `rigr_index`, `vnext`, `next_rigr_index`, `vrmid`, and `rmid_index` must be completed from the previous chunk.
- The macro definitions that generate all field accessors are outside this line range; this report assumes normal mlxsw bitfield packing semantics from earlier in `reg.h`.
- `MLXSW_REG_FLEX_ACTION_SET_LEN` and the flexible action-set layout are not defined here; RMFT2 action semantics require earlier ACL/action-set definitions.
- `enum mlxsw_reg_tunnel_port` is defined earlier and is required to interpret TNUMT and TNPC tunnel-port values.
- `enum mlxsw_reg_flow_counter_set_type` is defined outside this chunk and is required to interpret MGPC counter-set types.
- The large `mlxsw_reg_infos[]` table references many register definitions from earlier chunks. Full coverage and ordering validation require those chunks.
- `PUDE` starts at the end of the chunk without the rest of its event fields or surrounding event registration context.

