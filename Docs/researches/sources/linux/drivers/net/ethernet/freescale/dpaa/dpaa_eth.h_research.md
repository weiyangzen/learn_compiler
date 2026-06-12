# Research: sources/linux/drivers/net/ethernet/freescale/dpaa/dpaa_eth.h

## Purpose
This header defines the shared private state and interfaces for the original DPAA Ethernet driver across its main, ethtool, sysfs, and trace files.

## Important APIs/Data Structures
- `enum dpaa_fq_type` classifies RX default/error/PCD, TX, TX confirmation, multi-queue confirmation, and TX error frame queues.
- `struct dpaa_fq` wraps `qman_fq` with list membership, netdev, FQID, flags, channel, work queue, type, and XDP RX queue info.
- `struct dpaa_bp` describes a BMan buffer pool, including per-CPU counts, raw/usable size, seed/free callbacks, BPID, and references.
- `struct dpaa_percpu_priv` contains per-CPU stats, NAPI portal state, RX error counters, ERN counters, and TX confirmation counters.
- `struct dpaa_priv` is the netdev private state for MAC, DMA devices, queue arrays, congestion groups, buffer layout, timestamping, traffic classes, and XDP program.
- `dpaa_num_txqs_per_tc()` and `dpaa_max_num_txqs()` define queue scaling by CPU count and four traffic classes.

## Control Flow
The header provides declarations and inline sizing helpers only. Runtime flow is implemented in the C files that allocate and populate these structures during probe and use them on RX/TX, ethtool, sysfs, and trace paths.

## Dependencies
It depends on `netdevice`, `refcount`, XDP, QMan, BMan, FMan, MAC interfaces, and the DPAA trace header.

## Integration Points
`dpaa_eth.c` owns most structure initialization and packet flow. `dpaa_ethtool.c` reads stats and MAC/phylink state through `dpaa_priv`. `dpaa_eth_sysfs.c` lists FQIDs and BPIDs through `dpaa_fq` and `dpaa_bp`. The trace header consumes QMan and netdev types declared here.

## Risks
- Queue counts depend on `num_possible_cpus()`, so CPU-count changes alter memory and queue allocation sizes.
- The shared structures are touched from per-CPU NAPI, QMan callbacks, ethtool, sysfs, and teardown paths; lifetime and synchronization assumptions are important.
- Buffer pool reference tracking must match allocation/free behavior or BPIDs can leak or be freed while still referenced.

## Test/Build Signals
Build signals include consistent declarations for `dpaa_ethtool_ops` and sysfs helpers. Runtime signals include correct queue counts, valid XDP RX queue registration, stable per-CPU stats, and clean teardown without QMan/BMan warnings.
