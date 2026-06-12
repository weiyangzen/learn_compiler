# Research: sources/linux/drivers/net/ethernet/broadcom/genet/bcmgenet.h

## Purpose

`bcmgenet.h` is the shared private header for the Broadcom GENET driver family. It defines controller register offsets, descriptor and status formats, statistics layouts, hardware-version metadata, private driver state, ring state, and cross-file function prototypes used by `bcmgenet.c`, `bcmmii.c`, and `bcmgenet_wol.c`.

## Important APIs/data structures

- Constants define queue limits (`GENET_MAX_MQ_CNT`), total descriptor count (`TOTAL_DESC`), default descriptor ring index (`DESC_INDEX`), MTU sizing, HFB rule limits, flow-control thresholds, and DMA burst limits.
- `struct status_64` models the 64-byte receive/transmit status block used for checksum and packet metadata.
- `struct bcmgenet_mib_counters`, `struct bcmgenet_rx_counters`, and `struct bcmgenet_tx_counters` mirror hardware MIB counter groups plus software failure counters.
- `struct bcmgenet_tx_stats64` and `struct bcmgenet_rx_stats64` wrap lockless u64 netdev stats with `u64_stats_sync`.
- Register macros cover UniMAC, RBUF/TBUF/HFB, SYS, EXT, interrupt controller, DMA rings, descriptor bits, MDIO command bits, power management, EEE, Wake-on-LAN, and RGMII control.
- `struct enet_cb` is the per-buffer descriptor context storing skb pointer, descriptor address, and DMA unmap metadata.
- `enum bcmgenet_power_mode`, `enum bcmgenet_version`, and hardware flag macros identify PM modes and controller capabilities.
- `struct bcmgenet_hw_params` captures version-specific queue counts, descriptor sizing, offsets, HFB capacity, and backpressure properties.
- `struct bcmgenet_tx_ring`, `struct bcmgenet_rx_ring`, `struct bcmgenet_net_dim`, and `struct bcmgenet_rxnfc_rule` are the key ring/filter state containers.
- `struct bcmgenet_priv` is the netdev private state shared by all GENET compilation units.

## Control flow

- This header does not execute control flow, but it shapes the runtime paths in the C files. Probe fills `struct bcmgenet_priv`, open initializes `bcmgenet_tx_ring` and `bcmgenet_rx_ring`, TX/RX use `enet_cb` to track DMA ownership, ethtool/stat paths read `bcmgenet_mib_counters`, and PM/WOL paths use `enum bcmgenet_power_mode`.
- The `GENET_IO_MACRO()` block generates typed register accessors for EXT, UniMAC, SYS, INTRL2, HFB, HFB_REG, and RBUF blocks. These accessors route MIPS big-endian builds through raw I/O and other builds through relaxed little-endian helpers.
- Hardware capability helpers such as `bcmgenet_has_40bits()`, `bcmgenet_has_ext()`, and `bcmgenet_has_mdio_intr()` centralize feature tests used throughout initialization, MDIO, DMA, and PM paths.

## Dependencies

- Kernel headers for skb, net_device, spinlock, clocks, MII, VLAN, PHY, DIM, and ethtool types.
- `../unimac.h` supplies UniMAC register bits such as `UMAC_CMD`, command flags, mode bits, and other MAC-level definitions consumed by GENET files.
- DMA mapping helper macros from kernel infrastructure are used inside `struct enet_cb`.
- Function prototypes depend on netdev, ethtool WOL, and GENET-private types.

## Integration points

- Cross-file MDIO/PHY prototypes are implemented in `bcmmii.c`: `bcmgenet_mii_init()`, `bcmgenet_mii_config()`, `bcmgenet_mii_probe()`, `bcmgenet_mii_exit()`, `bcmgenet_phy_pause_set()`, `bcmgenet_phy_power_set()`, and `bcmgenet_mii_setup()`.
- Cross-file WOL prototypes are implemented in `bcmgenet_wol.c`: ethtool WOL get/set and power-down/power-up configuration.
- `bcmgenet_eee_enable_set()` is implemented in `bcmgenet.c` and called from PHY link setup.
- Device-tree/ACPI hardware match data in `bcmgenet.c` populates `struct bcmgenet_hw_params` and capability flags declared here.

## Risks

- Register definitions are version-sensitive. A wrong offset or bit assignment can corrupt hardware state across all compilation units.
- `struct bcmgenet_priv` is shared by IRQ, NAPI, PM, MDIO, WOL, and ethtool paths; field lifetime and locking assumptions must remain consistent.
- Descriptor status bit names overlap TX and RX meanings. Call sites must use the correct status layout and endian assumptions.
- `GENET_IO_MACRO()` depends on `priv` for some offsets, especially HFB accessors; misuse outside the expected local variable context would fail or access wrong registers.
- Ring arrays are sized to `GENET_MAX_MQ_CNT + 1`; hardware params must not advertise more queues than that.

## Test/build signals

- Header changes should be validated by compiling all three GENET source files together with PHYLIB, ETHTOOL, NET_DIM, PM, OF, ACPI, and optional 64-bit physical address support.
- Static checks should focus on structure layout changes, missing prototypes, mismatched enum/capability use, and new register definitions that collide with existing bits.
- Runtime signals come indirectly from the main driver: successful probe, ring setup, MDIO attach, WOL configuration, ethtool stats, RXNFC filters, suspend/resume, and traffic with checksum offload.
