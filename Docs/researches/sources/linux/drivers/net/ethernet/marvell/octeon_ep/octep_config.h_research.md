# Research: sources/linux/drivers/net/ethernet/marvell/octeon_ep/octep_config.h

## Purpose

This header centralizes default limits, thresholds, accessor macros, and configuration structures for the Octeon EP NIC driver. It is the shared contract between hardware-generation setup files and common TX/RX/control paths.

## Important APIs and Data Structures

- Constants define IQ/OQ descriptor counts, instruction sizes, doorbell minimums, interrupt thresholds, output buffer size, refill threshold, watermark, MSI-X name size, queue wake threshold, MTU defaults, and firmware heartbeat defaults.
- `CFG_GET_*` macros provide consistent access to nested configuration fields.
- `struct octep_iq_config` describes input/TX queue size, instruction type, doorbell minimum, and interrupt threshold.
- `struct octep_oq_config` describes output/RX queue size, buffer size, refill threshold, interrupt coalescing, and backpressure watermark.
- `struct octep_pf_ring_config`, `struct octep_sriov_config`, `struct octep_msix_config`, and `struct octep_ctrl_mbox_config` describe PF rings, VF layout, MSI-X allocation, and control mailbox BAR memory.
- `struct octep_fw_info` stores firmware-provided packet kind, front size, heartbeat settings, offload flags, feature bits, and reserved fields.
- `struct octep_config` groups all configuration blocks.

## Control Flow

This header does not execute control flow. Hardware-specific setup code populates `struct octep_config`, and common paths read it through `CFG_GET_*` macros while allocating rings, configuring interrupts, setting up mailboxes, and reporting ethtool channels.

## Dependencies

The header depends on networking constants such as `ETH_MIN_MTU`, `IFNAMSIZ`, `PAGE_SIZE`, and `SKB_WITH_OVERHEAD()` being available through including translation units. It is included by Octeon EP PF setup, control mailbox, control network, ethtool, and common driver files.

## Integration Points

CN9K and CNXK PF setup files fill this structure from hardware CSRs. TX/RX paths consume IQ/OQ limits and thresholds. EtHTool reports active/max channel counts from the PF ring config. Control network initialization reads the control mailbox BAR memory address from this config.

## Risks

Constants such as descriptor counts must remain powers of two where required by ring logic. Accessor macros do not validate null pointers or ranges. Defaults are overridden by hardware setup in some fields; missing initialization can propagate zeros into queue counts, interrupt counts, or mailbox addresses. `CFG_GET_IQ_INSTR_SIZE()` always returns 64, so any real support for 32-byte instructions would require revisiting that macro.

## Test and Build Signals

Build signals are successful compilation across all Octeon EP files using these structures and macros. Runtime signals include sane ring counts, queue sizes, buffer sizes, MSI-X counts, MTU bounds, firmware heartbeat cadence, and control mailbox initialization from a non-null BAR memory address.
