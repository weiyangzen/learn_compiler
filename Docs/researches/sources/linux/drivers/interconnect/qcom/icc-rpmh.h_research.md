# Research: sources/linux/drivers/interconnect/qcom/icc-rpmh.h

## Purpose

This header defines the shared data model and exported entry points for Qualcomm RPMh interconnect providers. It is the contract between generic RPMh provider code in `icc-rpmh.c`, RPMh SoC topology files, and BCM voting support. The header intentionally contains no topology data; instead it standardizes provider, node, BCM, QoS, and descriptor structures used to describe RPMh NoC fabrics.

## Important APIs/Data Structures

- `to_qcom_provider()` converts a generic `struct icc_provider` to the Qualcomm wrapper.
- `struct qcom_icc_provider` stores the generic provider, BCM array, voter, qnode array, optional QoS regmap, and clocks needed for register access.
- `struct bcm_db` mirrors command-db auxiliary data for a BCM: unit, width, virtual clock domain, and reserved byte.
- `struct qcom_icc_qosbox` describes static QoS programming for one node, including priority, urgency forwarding, priority-forwarding disable, port count, and up to `MAX_PORTS` register offsets.
- `struct qcom_icc_node` is the RPMh qnode description: name, runtime `icc_node`, link count, channels, bus width, per-bucket aggregate state, attached BCM pointers, optional QoS box, and a flexible array of linked qnodes.
- `struct qcom_icc_bcm` describes a Bus Clock Manager resource, including command-db name, type, address, per-bucket votes, scaling, enable mask, keepalive state, command-db aux data, list hooks, and member qnodes.
- `struct qcom_icc_desc` is the per-provider descriptor consumed by probe: optional regmap config, node array, BCM array, and whether QoS requires clocks.
- Exported functions declare aggregate, set, BCM init, pre-aggregate, probe, and remove entry points.

## Control Flow

The header shapes control flow rather than implementing it. SoC files allocate static `qcom_icc_node` and `qcom_icc_bcm` instances and group them into `qcom_icc_desc` objects. `qcom_icc_rpmh_probe()` consumes the descriptor and mutates selected fields: it fills `qcom_icc_provider`, assigns dynamic `icc_node` objects to qnodes, stores back-pointers in `node->data`, and connects qnodes to BCMs. Runtime aggregation updates `qcom_icc_node.sum_avg` and `max_peak`; commit code uses qnode-to-BCM associations to create RPMh votes.

## Dependencies

The header depends on dt-binding tag definitions from `dt-bindings/interconnect/qcom,icc.h`, Linux regmap declarations, Linux container macros through included kernel headers, and opaque types supplied by local BCM and interconnect code. It assumes `QCOM_ICC_NUM_BUCKETS` is available through the included binding header or related include chain.

## Integration Points

Every RPMh SoC driver in this subset includes this header and populates its structs directly. The interconnect core sees only the generic `icc_provider` and `icc_node` objects, while Qualcomm-specific state remains in `qcom_icc_provider` and `qcom_icc_node`. The BCM voter consumes `qcom_icc_bcm` instances and their command-db aux data. Device-tree bindings provide array indices used by the descriptor node arrays, and command-db resource names in BCMs must match firmware resources.

## Risks

Several limits are fixed in this header: `MAX_PORTS`, `MAX_LINKS`, `MAX_BCMS`, `MAX_BCM_PER_NODE`, and `MAX_VCD`. Descriptor writers must stay within those limits because not every runtime path checks them. The flexible-array layout of `qcom_icc_node.link_nodes[]` and `qcom_icc_bcm.nodes[]` requires static initializers to allocate enough trailing pointer storage. Field names overlap with older RPM provider concepts but the structs are RPMh-specific; mixing `icc-rpm.h` and `icc-rpmh.h` data models would be unsafe.

## Test/Build Signals

Compilation of RPMh SoC topology files is the primary API-compatibility signal. Warnings about incompatible pointer types in node, BCM, or descriptor initializers would indicate contract drift. Runtime validation comes indirectly through successful `qcom_icc_rpmh_probe()` registration, sane debugfs node names, successful command-db reads into `bcm_db`, and valid QoS programming for any qnode carrying `qosbox` data.
