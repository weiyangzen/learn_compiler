# Research: sources/linux/drivers/net/dsa/ocelot/felix_vsc9959.c

## Purpose

This file is the chip-specific PCI front end for the VSC9959 Felix switch embedded in the NXP LS1028A. It supplies register maps, resources, regfields, VCAP layouts, PTP capabilities, reset logic, internal MDIO/PCS setup, traffic-control offloads, PSFP stream filtering, cut-through forwarding policy, IRQ handling, and the `felix_info` instance consumed by the shared Felix DSA library.

## Important APIs/Data Structures

- `vsc9959_port_modes[]`: supported PHY interface modes for the six ports.
- `vsc9959_*_regmap[]`, `vsc9959_regmap`, `vsc9959_resources`, and `vsc9959_resource_names`: target register layout and PCI BAR-relative memory resources used by common regmap setup.
- `vsc9959_regfields[]`: named register fields used by the Ocelot library.
- `vsc9959_vcap_es0_keys/actions`, `vsc9959_vcap_is1_keys/actions`, `vsc9959_vcap_is2_keys/actions`, and `vsc9959_vcap_props`: VCAP key/action bit layouts and table properties.
- `vsc9959_ptp_caps`: PTP clock operations delegated to Ocelot PTP helpers.
- `vsc9959_ops`: chip-specific `ocelot_ops`, including reset, watermark encode/decode/stat, PSFP, cut-through, TAS clock adjustment, stats update, and guard-band update callbacks.
- `felix_info_vsc9959`: complete chip descriptor passed to `felix_register_switch()`.
- PSFP data structures: `felix_stream`, `felix_stream_filter`, `felix_stream_gate`, and `felix_stream_gate_entry`.

## Control Flow

PCI probe enables the device, sets it bus master, obtains the switch base from BAR 4, and calls `felix_register_switch()` with PTP and MAC Merge enabled, initial `DSA_TAG_PROTO_OCELOT`, one flooding PGID per traffic class, and `felix_info_vsc9959`. Remove unregisters the DSA switch and disables PCI; shutdown shuts the switch down and clears driver data.

The reset path asserts the GCB software reset bit, polls until reset clears, initializes switch SRAM, waits for RAM init completion, and enables the switch core. Watermark helpers encode/decode buffer thresholds for Ocelot shared-buffer logic.

Internal MDIO setup maps the internal MDIO BAR resource, allocates an ENETC MDIO bus, registers it, and creates Lynx PCS instances for non-internal, used ports. Free destroys PCS instances and unregisters/frees the bus.

Traffic-control setup handles taprio, mqprio, CBS, and capability queries. Taprio programming validates cycle times and GCL length, configures TAS registers, computes a future base time from the PTP clock, writes gate control list entries, waits for config-change completion, stores a taprio offload reference, and updates guard bands. Guard-band logic computes minimum open gate windows per traffic class, accounts for MAC Merge preemptible classes, updates per-TC max SDU registers, writes port max SDU, and recalculates cut-through forwarding. CBS programming maps idleslope and hicredit into hardware rate/burst units.

PSFP flow parses flower rules that match destination MAC, VID, and optional PCP. It programs stream identification through the MAC table, allocates/reuses stream filters and stream gates with refcounts, optionally configures VCAP policers, writes SFID masks, and maintains software lists under `ocelot->psfp.lock`. Delete reverses gate, policer, SFI, and stream state, restoring shared streams where needed. Stats flow reads and clears per-SFID counters under `stat_view_lock`.

Cut-through forwarding flow scans each forwarding domain under `fwd_domain_lock`, computes the minimum active link speed, and enables cut-through only on egress ports at that minimum speed and only for traffic classes that are not preemptible and do not have oversized dropping enabled.

The IRQ handler services PTP TX timestamp availability and MAC Merge events. IRQ registration uses the PCI interrupt as a threaded IRQ.

## Dependencies

This file depends on PCI, ENETC MDIO, Lynx PCS, Ocelot switch-library register definitions, VCAP, PTP, taprio/CBS/mqprio traffic-control offload types, flower flow dissector/actions, MAC Merge helpers, DSA, and the shared `felix.h` interface. It does not implement DSA callbacks directly except by supplying hooks through `felix_info_vsc9959`.

## Integration Points

- PCI binding uses vendor `PCI_VENDOR_ID_FREESCALE` and device `0xEEF0`.
- Shared Felix library integration is through `felix_register_switch()` and `felix_info_vsc9959`.
- Ocelot library integration is through `vsc9959_ops`, register maps, regfields, VCAP props, and resource tables.
- Phylink PCS integration is through internal ENETC MDIO and Lynx PCS.
- TC integration is through `port_setup_tc` for taprio, mqprio, CBS, and capability queries.
- PTP integration is through `vsc9959_ptp_caps`, `tas_clock_adjust`, and IRQ-driven TX timestamp collection.
- PSFP integrates flower rules, stream gates, policers, MAC table stream data, SFID counters, and Ocelot stats update hooks.

## Risks

- Register maps and VCAP bit positions are hard-coded; any mismatch with silicon or Ocelot library definitions would cause silent hardware misprogramming.
- Taprio hardware programming has strict limits: maximum 63 GCL entries, cycle time below one second, cycle extension below one second, and no overwrite while config is pending.
- Guard-band computation depends on current link speed and MAC Merge state; stale speed or preemption state can drop too much traffic or allow underruns.
- PSFP stream identification requires the destination MAC to already exist in the MAC table; otherwise add fails with `-EOPNOTSUPP`.
- PSFP list/refcount rollback is complex, especially when the same stream appears on two ports and dummy stream entries are used.
- In `vsc9959_psfp_filter_del()` and `vsc9959_psfp_stats_get()`, local `static struct felix_stream_filter *sfi` variables are used where automatic locals would normally be expected; locking may make it safe, but the storage duration is surprising.
- Cut-through forwarding deliberately disables classes with QMAXSDU dropping or preemption; tests must confirm this matches latency and correctness expectations.

## Test/Build Signals

- Build coverage should include PCI, ENETC MDIO, Lynx PCS, PTP, MAC Merge, and TC offload configurations selected by Kconfig.
- Probe tests should confirm PCI enable, BAR resource mapping, common Felix registration, reset, regmap creation, internal MDIO registration, PCS discovery, and IRQ request.
- Taprio tests should cover replace/destroy, invalid cycle times, excessive GCL entries, pending-config rejection, base-time adjustment, and guard-band changes after MTU/link speed changes.
- PSFP tests should cover unsupported match keys, absent learned MAC, gate/policer programming, shared SFI reuse, two-port stream handling, delete rollback, and stats retrieval.
- Runtime tests should cover PTP TX timestamps, MAC Merge IRQ handling, cut-through state changes across bridge/LAG/link-speed changes, and remove/shutdown cleanup.
