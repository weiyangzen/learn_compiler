# Research: sources/linux/drivers/net/ethernet/mellanox/mlxbf_gige/mlxbf_gige_ethtool.c

## Purpose
`mlxbf_gige_ethtool.c` implements ethtool operations for the BlueField Gigabit Ethernet driver. It exposes register dumps, ring parameters, driver-specific statistics, pause settings, and pause counters.

## Important APIs And Data Structures
- `mlxbf_gige_ethtool_ops` is the exported `struct ethtool_ops` assigned to the netdev.
- Register dump helpers use `MLXBF_GIGE_MMIO_REG_SZ`, `MLXBF_GIGE_REGS_VERSION`, and 64-bit MMIO reads.
- A local statistics table maps ethtool names to offsets in `struct mlxbf_gige_stats`.
- Pause counter helpers read LLU registers selected through BF2/BF3 register macros and hardware-version state.

## Control Flow
Ettool callbacks are invoked by the networking core. Register dump length and content callbacks expose the MMIO register space. Ring parameter callbacks report fixed RX/TX pending limits from the driver constants. String/count/stat callbacks iterate the stats table and return current software counters plus cached hardware counters.

Pause callbacks report pause capabilities and read hardware pause counters when LLU counters are enabled. Hardware-version-specific offsets from `mlxbf_gige_regs.h` select the correct BF2 or BF3 counter registers.

## Dependencies
- Netdev and ethtool core APIs.
- `mlxbf_gige.h` for private state, stats layout, and exported ops declaration.
- `mlxbf_gige_regs.h` for register size and pause-counter offsets.
- PHY state for link and pause behavior where applicable.

## Integration Points
- `mlxbf_gige_main.c` assigns `mlxbf_gige_ethtool_ops` to the net device during probe.
- Stats updated by RX/TX/interrupt/main paths are surfaced here to userspace.
- Register dumps help diagnose hardware state for the same MMIO region programmed by RX/TX/main code.

## Risks
- Stats table offsets must remain synchronized with `struct mlxbf_gige_stats`; field reordering without updating names changes userspace-visible values.
- Register dump length must match the real MMIO window to avoid invalid reads or incomplete diagnostics.
- Pause counter offsets vary by hardware version and can report wrong values if `hw_version` detection is wrong.
- Reading hardware counters concurrently with reset/clean-port can produce transient or cleared values.

## Test/Build Signals
- Build signals include ethtool ops resolving inside the composite driver.
- Runtime checks include `ethtool -S`, `ethtool -d`, `ethtool -g`, and pause-stat queries on BF2/BF3 hardware.
- Regression coverage should verify stat names/counts match returned values and survive interface open/close cycles.
