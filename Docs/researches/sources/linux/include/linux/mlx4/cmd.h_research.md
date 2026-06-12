# Research: sources/linux/include/linux/mlx4/cmd.h

## Purpose
This header defines the mlx4 firmware command ABI: command opcodes, modifiers, mailbox layout, command wrappers, VF configuration helpers, stats retrieval, and communication-channel utilities.

## Important APIs/Data Structures
Important constants include initialization, HCA, port, TPT, EQ, CQ, SRQ, QP, multicast, Ethernet, virtual, debug, stats, and flow-steering command opcodes. `struct mlx4_config_dev_params` carries device configuration values, and `struct mlx4_cmd_mailbox` pairs a CPU buffer with DMA address. APIs include `__mlx4_cmd()`, wrappers `mlx4_cmd()`, `mlx4_cmd_box()`, `mlx4_cmd_imm()`, mailbox alloc/free, counter/VF stats, VF MAC/VLAN/rate/spoof/link configuration, config retrieval, and command completion wakeups.

## Control Flow
Callers choose a command opcode/modifier, optionally allocate a mailbox, invoke a wrapper that funnels to `__mlx4_cmd()`, then consume immediate or mailbox output. VF and configuration helpers wrap common firmware command sequences.

## Dependencies
It includes DMA mapping, if_link, mlx4 device definitions, and netdevice types. It depends on the `struct mlx4_dev` capability/state model from `device.h`.

## Integration Points
This file is the firmware-command boundary for mlx4 core, Ethernet, RDMA, SR-IOV, stats, and flow-steering management.

## Risks
Wrong opcode, modifier, timeout class, native/wrapped mode, or mailbox DMA handling can wedge firmware communication. VF configuration helpers must validate port/VF indexes and security-sensitive settings.

## Test/Build Signals
Build coverage comes from mlx4 core and auxiliary protocol drivers. Runtime signals include successful firmware initialization, port commands, VF netlink operations, stats retrieval, command timeouts, and internal-error communication events.
