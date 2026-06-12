# Research: sources/linux/drivers/net/ethernet/hisilicon/hns3/hns3vf/hclgevf_main.h

## Purpose
`hclgevf_main.h` is the main private interface for the HNS3 VF AE driver. It centralizes VF register offsets, hardware limits, state bits, core device structures, and cross-file prototypes used by `hclgevf_main.c`, `hclgevf_mbx.c`, `hclgevf_regs.c`, and trace support.

## Important APIs/data structures
Key structures are `struct hclgevf_dev`, `struct hclgevf_hw`, `struct hclgevf_mac`, `struct hclgevf_misc_vector`, `struct hclgevf_rst_stats`, `struct hclgevf_mac_addr_node`, and `struct hclgevf_mac_table_cfg`. Important enums describe vector0 event causes, device/task state bits, MAC address type, and MAC node state. Public helpers include `hclgevf_send_mbx_msg()`, `hclgevf_mbx_handler()`, `hclgevf_mbx_async_handler()`, link/speed update helpers, reset/mailbox task schedulers, port-base-VLAN update handling, and `hclgevf_ae_get_hdev()`.

## Control flow
The header does not execute logic, but it defines the state vocabulary used by the implementation. Initialization code fills `hclgevf_dev` with PCI, AE, hardware, queue, MSI, RSS, mailbox, workqueue, and client fields. IRQ handling uses register offsets and event enum values. Reset and service logic use the state bits to guard concurrent work. MAC/VLAN/RSS operations rely on the data members declared here to maintain shadow state between mailbox transactions.

## Dependencies
The header includes Linux filesystem, VLAN, type, and devlink headers plus local HNS3/HNAE3 headers: `hclge_mbx.h`, `hclgevf_cmd.h`, `hnae3.h`, `hclge_comm_rss.h`, and `hclge_comm_tqp_stats.h`. It also uses PCI resource helpers indirectly in macros for VF device memory offsets.

## Integration points
This file is the shared contract between the VF core, mailbox, register dump, and external HNAE3 clients. Register macros are consumed by command, interrupt, reset, queue, RSS, GRO, rxd-layout, and ethtool register dump paths. The exported prototypes form the cross-translation-unit boundary for mailbox and reset/event dispatch.

## Risks
Because this header defines register offsets and bit meanings, incorrect constants can produce silent hardware misconfiguration. `struct hclgevf_dev` is broad and mutable from IRQ, workqueue, reset, and client paths, so new fields require careful locking and lifetime analysis. State bit reuse or reordering can break existing logic that assumes specific bit identities.

## Test/build signals
Compilation of all HNS3 VF objects is the immediate build signal because this header is included broadly. Runtime confidence comes from successful VF probe, MSI allocation, mailbox exchange, ethtool register dump, RSS/channel configuration, reset recovery, VLAN/MAC sync, and no warnings about invalid vector, mailbox, or reset states.
