# Research: sources/linux/drivers/net/ethernet/mellanox/mlx4/cmd.c

## Purpose
This file is the mlx4 firmware command engine and SR-IOV command mediation layer. It posts native HCR commands, switches between polling and event completion modes, processes VF communication-channel commands, wraps or rejects privileged commands, initializes multifunction state, and exposes VF administration/statistics helpers.

## Important APIs/Data Structures
Important APIs include `__mlx4_cmd()`, `mlx4_comm_cmd()`, `mlx4_cmd_event()`, `mlx4_multi_func_init()`, `mlx4_cmd_init()`, `mlx4_cmd_cleanup()`, `mlx4_cmd_use_events()`, `mlx4_cmd_use_polling()`, mailbox allocation/free, active-port conversion helpers, VF MAC/VLAN/rate/spoof/link configuration, counter statistics, and SMI admin helpers. Key structures include `struct mlx4_cmd_context`, `struct mlx4_vhcr_cmd`, `struct mlx4_vhcr`, `struct mlx4_cmd_info`, master/slave state arrays, and command mailboxes.

## Control Flow
Native commands enter `__mlx4_cmd()`, which selects polling or event mode and posts HCR words through `mlx4_cmd_post()`. Multifunction non-native commands go through `mlx4_slave_cmd()`, which fills VHCR and asks the master via the communication channel. The master handles events in `mlx4_master_comm_channel()`, validates command ordering/toggles, reads VF VHCR and mailboxes with `mlx4_ACCESS_MEM()`, looks up `cmd_info[]`, applies wrappers/permission checks, executes allowed commands, and writes results back. Initialization maps HCR/communication pages, allocates VHCR and DMA pools, sets up VF state, workqueues, resource tracking, and QoS VPP state.

## Dependencies
The file depends on PCI/MMIO, DMA pools, semaphores, completions, RDMA SMI definitions, Ethernet helpers, firmware/resource wrappers, QoS helpers, and catastrophic error handling from the mlx4 core.

## Integration Points
`cq.c` and `en_dcb_nl.c` issue firmware commands and allocate mailboxes through this layer. `catas.c` enters error state and wakes command completions. The mlx4 netdev SR-IOV API integrates through exported VF configuration/statistics functions.

## Risks
This is high-concurrency code with semaphores, mutexes, rwsems, spinlocks, completions, workqueues, and MMIO ordering. Command timeout handling can trigger device reset. VF command mediation relies on the accuracy of `cmd_info[]` wrappers and permissions. Toggle desynchronization forces slave reset. Cleanup masks must match initialized resources.

## Test/Build Signals
Build requires every wrapper referenced in `cmd_info[]` and all exported prototypes to match. Runtime validation should cover polling/event command paths, mailbox allocation, command timeout and fatal-error reset flow, VF reset handshake, VHCR command mediation, VF admin changes, and statistics queries.
