# Research: sources/linux/drivers/net/ethernet/mellanox/mlxbf_gige/mlxbf_gige.h

## Purpose
`mlxbf_gige.h` is the internal interface for the BlueField Gigabit Ethernet driver. It defines queue limits, DMA alignment constants, interrupt indexes, stats, MDIO gateway descriptors, link configuration, the private driver state, descriptor formats, resource indexes, and cross-file function prototypes.

## Important APIs And Data Structures
- `struct mlxbf_gige` stores MMIO bases, platform/netdev pointers, MDIO/clock mappings, queue DMA memory, producer/consumer indexes, SKB arrays, IRQs, NAPI state, statistics, hardware version, MDIO gateway layout, and previous link speed.
- `struct mlxbf_gige_stats` collects hardware and software error counters plus filter counters.
- `struct mlxbf_gige_mdio_gw` describes hardware-version-specific MDIO gateway register fields.
- `struct mlxbf_gige_link_cfg` binds PHY-mode setup and link-adjust callbacks.
- Descriptor and queue macros define RX/TX WQE/CQE sizes, CQE status bits, TX checksum/length fields, queue size bounds, and DMA page constraints.

## Control Flow
The header has no standalone runtime flow. It shapes the driver by allowing `main`, `rx`, `tx`, `intr`, `mdio`, and `ethtool` files to share the same private state and helper prototypes. Queue arrays and indexes initialized in open paths are consumed by NAPI, TX completion, and xmit logic.

## Dependencies
- Kernel netdev, IRQ, PHY, and IO helper headers.
- Register offsets from `mlxbf_gige_regs.h` are used by implementations with the structures declared here.
- DMA mapping APIs and SKB lifetime rules are assumed by the function prototypes and private fields.

## Integration Points
- `netdev_priv()` returns `struct mlxbf_gige` in the netdev ops and NAPI paths.
- The MDIO layer fills `mdiobus`, `mdio_io`, `clk_io`, and `mdio_gw`; PHY setup in main consumes it.
- RX/TX files use queue dimensions, SKB arrays, and DMA addresses declared here.
- Ettool and interrupt paths read and update `struct mlxbf_gige_stats`.

## Risks
- Fixed SKB arrays are sized to maximum queue limits; runtime queue entries must stay within the declared bounds.
- Descriptor bit masks must match silicon layout exactly or RX/TX parsing and WQE construction break.
- `struct mlxbf_gige` is shared across interrupt, NAPI, and netdev contexts, so field ownership and locking must remain clear.
- Hardware-version fields drive register choices; forgetting to initialize them causes BF2/BF3 mismatches.

## Test/Build Signals
- Build coverage comes from all BlueField GigE objects including this header.
- Runtime validation includes queue init/deinit, RX/TX traffic, ethtool stats, PHY link changes, and interrupt accounting.
- Static checks should ensure queue sizes do not exceed `MLXBF_GIGE_MAX_*Q_SZ` and descriptor constants match register documentation.
