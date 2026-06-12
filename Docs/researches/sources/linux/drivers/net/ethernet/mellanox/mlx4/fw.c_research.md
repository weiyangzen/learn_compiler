# Research: sources/linux/drivers/net/ethernet/mellanox/mlx4/fw.c

## Purpose

`fw.c` is the mlx4 firmware command and capability translation layer. It issues QUERY/INIT/CLOSE/CONFIG commands, parses mailbox layouts into driver capability structures, prepares INIT_HCA mailbox contents, maps firmware/ICM pages, wraps commands for SR-IOV guests, and exposes helper commands for ports, WoL, diagnostics, MAD demux, access registers, PHV, and MAC fallback.

## Important APIs/Data Structures

- `MLX4_GET` and `MLX4_PUT` are central mailbox access macros that convert big-endian firmware fields into host values and back.
- Capability query APIs include `mlx4_QUERY_FW()`, `mlx4_QUERY_DEV_CAP()`, `mlx4_QUERY_PORT()`, `mlx4_QUERY_FUNC()`, `mlx4_QUERY_FUNC_CAP()`, `mlx4_QUERY_ADAPTER()`, and `mlx4_QUERY_HCA()`.
- Initialization/control APIs include `mlx4_INIT_HCA()`, `mlx4_INIT_PORT()`, `mlx4_CLOSE_PORT()`, `mlx4_CLOSE_HCA()`, `mlx4_RUN_FW()`, `mlx4_SET_ICM_SIZE()`, `mlx4_MAP_FA()`, `mlx4_UNMAP_FA()`, `mlx4_map_cmd()`, and `mlx4_NOP()`.
- Configuration APIs include `mlx4_config_vxlan_port()`, `mlx4_disable_rx_port_check()`, `mlx4_config_roce_v2_port()`, `mlx4_virt2phy_port_map()`, `mlx4_config_dev_retrieval()`, `mlx4_config_mad_demux()`, `mlx4_ACCESS_PTYS_REG()`, `get_phv_bit()`, `set_phv_bit()`, `mlx4_get_is_vlan_offload_disabled()`, and WoL helpers.
- SR-IOV wrappers include `mlx4_QUERY_FUNC_CAP_wrapper()`, `mlx4_QUERY_DEV_CAP_wrapper()`, `mlx4_QUERY_PORT_wrapper()`, `mlx4_QUERY_FW_wrapper()`, `mlx4_INIT_PORT_wrapper()`, `mlx4_CLOSE_PORT_wrapper()`, and `mlx4_ACCESS_REG_wrapper()`.
- Major structures are `struct mlx4_dev_cap`, `struct mlx4_port_cap`, `struct mlx4_func_cap`, `struct mlx4_init_hca_param`, `struct mlx4_adapter`, `struct mlx4_config_dev`, and register/mailbox-specific packed contexts.

## Control Flow

Firmware probing starts with `mlx4_QUERY_FW()`, which reads firmware version, command interface revision, max command count, catastrophic error buffer, interrupt-clear location, communication vector, clock location, and firmware page count. It rejects unsupported command interface revisions and marks old port command mode when needed.

Device capability discovery uses `mlx4_QUERY_DEV_CAP()` to parse resource limits, reserved resource counts, port count, BlueFlame parameters, CQE/EQE size support, steering, RSS, counters, timestamping, QoS, VXLAN, RoCE, port remap, rate limiting, health buffer, and many feature flags. It then queries each port with `mlx4_QUERY_PORT()`. Port query selects old QUERY_DEV_CAP-derived fields for old firmware or the newer QUERY_PORT mailbox layout for link state, supported types, MTUs, MAC/VLAN capacity, default MAC, transceiver data, and DMFS state.

Function capability paths have two modes: a general query for interface support, quotas, EQ limits, reserved lkey, and extra allocation flags; and a logical-port query for physical-port mapping, QP0/QP1 tunnel/proxy QPs, QP0 qkey, physical port ID, PHV, and VLAN-offload-disable state. The master wrapper fabricates or masks these fields for VFs, including VST QinQ activation checks.

`mlx4_INIT_HCA()` builds the INIT_HCA mailbox from `struct mlx4_init_hca_param`, host endianness, cacheline size, feature flags, EQE/CQE stride selection, steering mode, flow steering tables, TPT tables, UAR layout, driver version, and VXLAN parser settings before issuing `MLX4_CMD_INIT_HCA`. `mlx4_QUERY_HCA()` reads back the same layout and decodes enabled features.

Mapping commands use `mlx4_map_cmd()` to iterate `struct mlx4_icm` pages, split mappings by alignment/size into firmware mailbox entries, and issue MAP_FA, MAP_ICM, or MAP_ICM_AUX batches. Configuration helpers allocate a mailbox, populate a small command-specific context, issue `mlx4_cmd()`/`mlx4_cmd_box()`, and free the mailbox.

## Dependencies

This file depends on `fw.h`, `icm.h`, local mlx4 core structures, Linux module parameters, Ethernet address helpers, command mailbox allocation, command execution, endian helpers, SR-IOV resource tracking, multicast attach/detach, VLAN registration, and firmware-defined command opcodes/offsets. It also relies on capability bits consumed by `eq.c`, `icm.c`, `fw_qos.c`, Ethernet, and RDMA code.

## Integration Points

- `fw.h` declares the public structures and prototypes consumed by core, EQ, ICM, Ethernet, and RDMA paths.
- `icm.c` calls `mlx4_map_cmd()` and ICM mapping commands when allocating firmware-backed object tables.
- `eq.c` uses `mlx4_QUERY_PORT()`, `mlx4_NOP()`, and firmware EQ commands declared here.
- `intf.c` bonding calls `mlx4_disable_rx_port_check()` and `mlx4_virt2phy_port_map()`.
- QoS helpers depend on capabilities parsed here and issue additional firmware commands.
- SR-IOV command wrappers sanitize mailbox outputs and input modifiers for VF-visible command behavior.

## Risks

- Mailbox offset definitions are dense and firmware-version-sensitive; incorrect offsets or masks silently corrupt capability negotiation.
- Capability masking for guests is security-sensitive because it hides unsupported or host-owned features such as timestamping, BlueFlame, VXLAN, QoS, port remap, QCN, and write access to registers.
- INIT_HCA choices for CQE/EQE size and stride must match EQ/CQ allocation logic elsewhere.
- ICM mapping requires page address and size alignment at least `MLX4_ICM_PAGE_SIZE`; bad alignment returns `-EINVAL`.
- Port wrapper logic rewrites link state, MAC, GID/PKEY limits, and bonded-port link behavior; changes can break VF semantics.
- Configuration commands are feature-gated inconsistently by callers; unsupported firmware should return `-EOPNOTSUPP` where checked.

## Test/Build Signals

Build coverage should include mlx4 core with Ethernet, RDMA, SR-IOV, old/new port command support, CONFIG_DEV, MAD demux, access register, and QoS feature bits. Runtime signals include successful QUERY_FW/QUERY_DEV_CAP/QUERY_PORT during probe, INIT_HCA and QUERY_HCA consistency, correct CQE/EQE stride behavior, VF capability queries with expected masking, successful VXLAN/RoCE/port-remap/PHV configuration only on supported devices, WoL read/write behavior, MAD demux secure-host logging when active, and no mailbox command failures during probe or port transitions.
