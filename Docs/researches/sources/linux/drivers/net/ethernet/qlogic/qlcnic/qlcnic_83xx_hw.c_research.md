# Research: sources/linux/drivers/net/ethernet/qlogic/qlcnic/qlcnic_83xx_hw.c

## Purpose

`qlcnic_83xx_hw.c` implements the 83xx/84xx hardware-facing operations for the `qlcnic` driver. It supplies the generation-specific hardware operation table, NIC lifecycle hooks, mailbox command engine, interrupt setup and handlers, RX/TX context creation, link and port configuration, MAC/VLAN programming, diagnostics, flash access, register tests, statistics collection, PCI AER callbacks, and mailbox workqueue management.

This file is the main bridge between generic `qlcnic` code and the 83xx firmware/register interface.

## Important APIs and Data Structures

- `qlcnic_83xx_hw_ops` fills `struct qlcnic_hardware_ops` with 83xx handlers for CRB/register access, MAC address reads, interrupts, mailbox allocation/issue, API locking, sysfs, context creation/destruction, link events, NIC/PCI info, MAC/VLAN changes, NAPI, coalescing, RSS, LRO, promiscuous mode, AER, interrupt masking, minidump template helpers, and encapsulation offload checks.
- `qlcnic_83xx_ops` fills `struct qlcnic_nic_template` with bridged-mode, LED, reset, IDC cancellation, NAPI, IP address, legacy interrupt, shutdown, and resume hooks.
- `qlcnic_83xx_mbx_tbl` maps mailbox command opcodes to expected input and output word counts used by `qlcnic_83xx_alloc_mbx_args()`.
- `qlcnic_83xx_reg_tbl` and `qlcnic_83xx_ext_reg_tbl` define register-table indexes consumed by register dump and shared-register macros.
- Public entry points include `qlcnic_83xx_register_map()`, `qlcnic_83xx_get_fw_version()`, `qlcnic_83xx_setup_intr()`, `qlcnic_83xx_issue_cmd()`, `qlcnic_83xx_create_rx_ctx()`, `qlcnic_83xx_create_tx_ctx()`, `qlcnic_83xx_config_rss()`, `qlcnic_83xx_config_hw_lro()`, `qlcnic_83xx_get_link_ksettings()`, `qlcnic_83xx_set_link_ksettings()`, flash helpers, diagnostics, and mailbox work initialization/freeing.
- The file uses shared structures from `qlcnic.h` and `qlcnic_83xx_hw.h`, especially `struct qlcnic_adapter`, `struct qlcnic_hardware_context`, `struct qlcnic_cmd_args`, mailbox payload structs, interrupt config structs, and IDC state.

## Control Flow

Registration starts with `qlcnic_83xx_register_map()`, which installs the hardware ops table and register tables into `adapter->ahw`. Firmware version collection reads shared version registers and stores `adapter->fw_version`.

Mailbox command flow starts with `qlcnic_83xx_alloc_mbx_args()`, which uses `qlcnic_83xx_mbx_tbl` to allocate request and response arrays and initialize the command header. `qlcnic_83xx_issue_cmd()` enqueues the command through mailbox ops and then waits, returns immediately, or busy-polls depending on command type. The mailbox worker encodes request words into host mailbox registers, notifies firmware, waits for completion, decodes response words from firmware mailbox registers, handles errors and timeouts, dequeues the command, and completes waiting callers.

Interrupt flow configures MSI-X, MSI, or legacy INTx state, sets mailbox interrupts, and routes interrupt handlers through `qlcnic_83xx_intr()`, `qlcnic_83xx_tmp_intr()`, `qlcnic_83xx_handle_aen()`, and legacy clear helpers. AEN processing updates link state, loopback IDC completion, DCB events, mailbox response completion, or IDC work scheduling.

Context flow creates RX and TX firmware contexts using mailbox commands. RX setup packs SDS and RDS ring DMA addresses into mailbox payloads, reads returned context IDs and CRB offsets, and adds extra rings when the requested SDS count exceeds the base mailbox capacity. TX setup packs command-ring and consumer-index DMA addresses, assigns interrupt IDs, then records firmware-provided producer CRBs and context IDs.

Configuration flow sends mailbox commands for LED/beacon state, NIC init/stop event registration, port config, link event registration, promiscuous mode, loopback mode, IP address notification, hardware LRO, RSS, MAC/VLAN filter changes, interrupt coalescing, NIC/PCI info, and interrupt table programming.

Flash flow locks flash through shared registers, reads manufacturer and descriptor data, performs direct-window reads, enables/disables writes when needed, erases sectors, writes single or bulk words, polls status, and releases the flash lock.

Diagnostics and ethtool flows temporarily detach normal resources, create diagnostic contexts, run interrupt or loopback tests, restore normal resources, read link settings, set link/pause parameters, gather stats, and read register snapshots.

PCI error flow marks AER/reset state, stops polling, disables PCI on error detection, re-enables and resets in slot reset, then restarts polling on resume.

## Dependencies

This file includes Linux VLAN, IPv6, ethtool, and interrupt headers plus local `qlcnic.h` and `qlcnic_sriov.h`. It depends on local helpers declared in other qlcnic files for NAPI management, attach/detach, firmware context lifecycle, RX buffer posting, loopback test traffic, IDC initialization, vNIC state, SR-IOV interface IDs, DCB AEN handling, minidump helpers, and register access macros.

Hardware dependencies include 83xx mailbox register ownership bits, shared CRB register tables, firmware mailbox command semantics, flash controller registers, interrupt source/mask registers, link status registers, and IDC shared state registers.

## Integration Points

- Generic code reaches this file through `adapter->ahw->hw_ops` and `adapter->nic_ops` dispatch from `qlcnic.h`.
- `qlcnic_main.c` uses the installed ops for probe, attach, detach, shutdown, resume, reset, interrupt setup, and netdev lifecycle.
- `qlcnic_ethtool.c` uses link settings, pause settings, LED, register dump, flash test, interrupt test, loopback test, and statistics functions.
- `qlcnic_io.c` and NAPI code depend on the context-created CRB pointers and interrupt masks stored in ring structures.
- SR-IOV PF/VF support integrates through checks such as `qlcnic_sriov_pf_check()` and PF interface-ID helper calls before mailbox commands.
- Firmware dump and IDC logic integrate through reset request hooks, mailbox timeout handling, minidump capability extension, and AEN/IDC work scheduling.

## Risks

- Mailbox command sizing is table-driven. A wrong input/output count in `qlcnic_83xx_mbx_tbl` can cause truncated commands, overwritten response buffers, or bad firmware interpretation.
- The mailbox worker coordinates a queue, completions, firmware ownership registers, AEN locks, and timeout-triggered reset requests. Race mistakes can lose completions or leave the mailbox marked unavailable.
- Several no-wait commands allocate `struct qlcnic_cmd_args` dynamically and rely on completion cleanup in `qlcnic_83xx_notify_cmd_completion()`. Failed enqueue paths must free correctly to avoid leaks.
- RX/TX context creation manually packs hardware-specific mailbox structs into `u32` arrays. Structure size, endian conditionals, and index constants must stay aligned with firmware expectations.
- Flash operations can modify persistent device state. Locking, manufacturer-specific write-enable behavior, address alignment, sector-window updates, and status polling are critical.
- Diagnostic flows detach and reattach normal netdev resources. Error exits must restore ring counts, diagnostic state, device attachment, and diagnostic locks.
- Link and pause configuration update cached `ahw->port_config` before issuing firmware commands; failures must restore the previous value.

## Test and Build Signals

- Build signals include successful compilation with base qlcnic, SR-IOV-enabled builds, and DCB-enabled builds because this file references optional integration points.
- Mailbox validation should cover wait, no-wait, and busy-wait command types; success, firmware error, timeout, and mailbox-not-ready cases; and cleanup of queued commands.
- Runtime probe should verify `qlcnic_83xx_register_map()` installs operation tables, firmware version reads work, and interrupt mode selection handles MSI-X, MSI, and legacy INTx.
- Context tests should create and destroy RX/TX contexts with normal and expanded SDS ring counts, loopback diagnostic interrupt IDs, and SR-IOV PF/VF interface IDs.
- Ettool-facing tests should cover link get/set, pause get/set, LED identify, register dump length/content, stats collection, interrupt test, loopback test, and flash test.
- Flash tests should include aligned reads, descriptor-table reads, manufacturer ID reads, lock timeout behavior, write bounds, erase status polling, and multi-sector direct-window reads.
- Reset/AER tests should exercise mailbox timeout reset requests, IDC work cancellation/restart, shutdown/resume, and PCI error recovery callbacks.
