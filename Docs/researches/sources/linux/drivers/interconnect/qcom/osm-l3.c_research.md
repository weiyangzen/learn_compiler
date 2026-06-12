# Research: sources/linux/drivers/interconnect/qcom/osm-l3.c

## Purpose

This file implements a Qualcomm OSM/EPSS L3 interconnect provider. Unlike the mostly static SoC topology files, it programs an L3 performance-state register directly based on interconnect peak bandwidth requests.

## Important APIs/Data Structures

- `struct qcom_osm_l3_icc_provider` stores the MMIO base, selected performance-state register offset, discovered maximum state, LUT frequency table, and embedded `icc_provider`.
- `struct qcom_osm_l3_node` stores per-node name and bus width for the master/slave pair exposed to the interconnect core.
- `struct qcom_osm_l3_desc` describes a hardware variant: node table, LUT row size, frequency LUT register offset, and performance-state register offset.
- Descriptors `osm_l3`, `epss_l3_perf_state`, and `epss_l3_l3_vote` cover OSM and EPSS register layouts.
- `qcom_osm_l3_set()` is the provider `.set` callback and writes the selected LUT index to hardware.

## Control Flow

- `qcom_osm_l3_probe()` obtains the `xo` and `alternate` clocks, derives XO and alternate hardware rates, maps the MMIO resource, and verifies `REG_ENABLE`.
- It selects the descriptor from OF match data, reads up to `LUT_MAX_ENTRIES` frequency LUT rows, decodes `LUT_SRC` and `LUT_L_VAL`, and stops when two adjacent rows have the same frequency.
- It allocates one-cell interconnect data, initializes `icc_provider`, creates dynamic interconnect nodes, attaches node-specific bus-width data, and links master to slave.
- On bandwidth changes, `qcom_osm_l3_set()` converts destination peak bandwidth to bytes-per-second units, divides by source bus width, selects the first LUT entry that satisfies the rate, and writes the index to `reg_perf_state`.
- Remove deregisters the provider and removes the dynamic nodes.

## Dependencies

- Binding IDs come from `<dt-bindings/interconnect/qcom,osm-l3.h>`.
- Kernel dependencies include the interconnect provider core, clocks, MMIO accessors, bitfield helpers, platform devices, OF match data, and module support.
- The hardware must expose `xo` and `alternate` clocks and an enabled OSM/EPSS register block.
- The provider uses standard interconnect helpers `icc_std_aggregate` and `of_icc_xlate_onecell`.

## Integration Points

- Supported compatibles include generic `qcom,osm-l3` and `qcom,epss-l3` plus SoC-specific variants such as `qcom,sc7180-osm-l3`, `qcom,sc7280-epss-l3`, `qcom,sdm845-osm-l3`, `qcom,sm8150-osm-l3`, `qcom,sc8180x-osm-l3`, `qcom,sm8250-epss-l3`, and `qcom,sa8775p-epss-l3`.
- Interconnect consumers vote from `MASTER_OSM_L3_APPS` to `SLAVE_OSM_L3` or from `MASTER_EPSS_L3_APPS` to `SLAVE_EPSS_L3_SHARED`, depending on the descriptor.
- EPSS variants differ mainly in whether the selected state is written to `EPSS_REG_PERF_STATE` or `EPSS_REG_L3_VOTE`.
- The driver participates in interconnect sync through `icc_sync_state`.

## Risks

- The link creation uses `MASTER_OSM_L3_APPS` and `SLAVE_OSM_L3` indexes even after assigning EPSS node tables. This depends on the OSM and EPSS binding indexes being layout-compatible.
- LUT parsing assumes adjacent duplicate frequencies mark the end of the table; unusual hardware tables could truncate valid states.
- `static unsigned long hw_rate, xo_rate` inside probe makes those variables shared across probes, which is harmless for normal single-instance use but worth noticing for multi-instance variants.
- If hardware is not enabled at probe time, the driver returns `-ENODEV`; platform ordering must ensure the L3 block is ready.
- An incorrect bus width directly changes selected performance state because requested bandwidth is divided by that width.

## Test/Build Signals

- Build signal: the file should compile with `qcom,osm-l3.h` binding IDs and interconnect provider support.
- Probe signal: successful probe requires `xo` and `alternate` clocks, a mapped MMIO resource, and bit 0 set in `REG_ENABLE`.
- Runtime signal: interconnect requests should cause writes to the configured performance-state register and should select monotonically higher LUT indexes for higher peak bandwidth.
- Debug signal: dynamic interconnect nodes named `osm_l3_master`, `osm_l3_slave`, `epss_l3_master`, or `epss_l3_slave` should appear for the matched variant.
- Failure signal: `error hardware not enabled` indicates the register block was mapped but not enabled when probed.
