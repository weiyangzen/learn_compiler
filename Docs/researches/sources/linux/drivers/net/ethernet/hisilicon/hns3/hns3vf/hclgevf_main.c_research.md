# Research: sources/linux/drivers/net/ethernet/hisilicon/hns3/hns3vf/hclgevf_main.c

## Purpose
`hclgevf_main.c` is the main HNS3 virtual function acceleration engine implementation. It registers the VF AE algorithm, initializes and tears down VF PCI resources, command queues, MSI/MSI-X vectors, mailbox state, RSS, VLAN, GRO, queue pairs, devlink, and HNAE3 NIC/RoCE client instances. It also owns the VF reset state machine and the periodic service work that keeps PF/VF state synchronized.

## Important APIs/data structures
The file exports `hclgevf_cmd_send()`, `hclgevf_arq_init()`, `hclgevf_ae_get_hdev()`, link and speed update helpers, reset/mailbox scheduling helpers, and port-base-VLAN update handling. The central object is `struct hclgevf_dev` from `hclgevf_main.h`, reached from `struct hnae3_handle` through `hclgevf_ae_get_hdev()`. Major callback surfaces are `struct hnae3_ae_ops hclgevf_ops` and `struct hnae3_ae_algo ae_algovf`. Supporting state includes `reset_pending`, `reset_state`, `rst_stats`, `mac_table`, `rss_cfg`, `htqp`, `nic`, `roce`, vector arrays, and the delayed `service_task`.

## Control flow
Module init creates `hclgevf_wq` and registers `ae_algovf`; module exit unregisters it. Device init allocates `hclgevf_dev`, enables PCI, maps BARs, initializes command queues, queries resources and device specs, allocates interrupts, configures the misc IRQ, fetches PF-provided VF config through mailbox messages, allocates TQPs, wires HNAE3 handles, initializes RSS/GRO/VLAN/rxd layout/devlink, then schedules service work. Runtime service work processes reset events, async mailbox events, keepalive, link-mode polling, stats, VLAN retry cleanup, MAC table sync, and promisc updates. Reset flow brings clients down, disables command processing, handshakes with hardware/PF, waits for reset completion, rebuilds command queues and hardware config, then brings clients back up.

## Dependencies
This file depends on HNAE3 framework types and callbacks, common HCLGE command/RSS/TQP helpers, VF mailbox definitions, VF register helpers, devlink support, PCI and IRQ APIs, rtnetlink locking, delayed work, timers, and tracepoints declared in the sibling VF files. It relies on PF firmware mailbox responses for queue counts, queue depths, media type, link status, VLAN state, MAC, RSS key on older revisions, and reset coordination.

## Integration points
The `hnae3_ae_ops` table is the primary integration contract with upper NIC/RoCE clients and ethtool-facing netdev code. Mailbox messages connect VF operations to PF firmware. `get_regs_len` and `get_regs` delegate ethtool register dump support to `hclgevf_regs.c`. The misc IRQ path bridges vector0 hardware events into mailbox handling and reset scheduling. Devlink initialization is called during HDEV init and torn down during uninit.

## Risks
Reset logic is timing-sensitive and spans PCI, command queue, PF mailbox, client callbacks, and workqueue state. Incorrect bit ordering in `reset_pending`, `reset_state`, or `HCLGE_COMM_STATE_CMD_DISABLE` can strand the VF. MAC and VLAN sync intentionally retry after failures; changes must preserve locking and list ownership. MSI accounting uses vector 0 as misc and the remaining vectors for clients, so off-by-one errors affect RX/TX interrupt mapping. Mailbox calls made while command queues are disabled can fail or stall higher-level operations.

## Test/build signals
Build coverage comes from the HNS3 VF driver module path that compiles `hclgevf_main.c` with the sibling HCLGEVF files. Runtime signals include successful probe logs, PF mailbox responses, interrupt allocation, netdev/RoCE client registration, ethtool RSS/channel/register operations, VLAN and MAC filter updates, keepalive messages, reset counters in logs, and absence of command queue timeout or mailbox response timeout errors.
