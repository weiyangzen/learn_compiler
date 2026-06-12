# Research: sources/linux/drivers/net/ethernet/emulex/benet/be_cmds.c

## Purpose

`be_cmds.c` is the Emulex/Broadcom benet firmware-command implementation. It turns driver requests into firmware Work Request Blocks (WRBs), submits them through either the early mailbox path or the Management Command and Control Queue (MCCQ), processes completions and asynchronous events, and exposes command helpers for queue setup, interface setup, link/PHY state, statistics, flash update, diagnostics, WOL, SR-IOV/resource profiles, VXLAN, dump handling, and RoCE passthrough.

The file is the command boundary between the Linux network driver state in `struct be_adapter` and the adapter firmware. Most functions construct one request structure from `be_cmds.h`, set endian-correct fields, submit it, then copy returned IDs or capabilities back into adapter-owned structures.

## Important APIs/Data Structures

- MCC/mailbox core: `be_mcc_notify()`, `be_process_mcc()`, `be_mcc_notify_wait()`, `be_mbox_notify_wait()`, `be_cmd_notify_wait()`, `be_wrb_cmd_hdr_prepare()`, `wrb_from_mbox()`, `wrb_from_mccq()`.
- Firmware readiness: `be_POST_stage_get()`, `be_fw_wait_ready()`, `lancer_wait_ready()`, `be_cmd_fw_init()`, `be_cmd_fw_clean()`.
- Queue lifecycle: `be_cmd_eq_create()`, `be_cmd_cq_create()`, `be_cmd_mccq_create()`, `be_cmd_txq_create()`, `be_cmd_rxq_create()`, `be_cmd_q_destroy()`, `be_cmd_rxq_destroy()`.
- Interface and filtering: `be_cmd_if_create()`, `be_cmd_if_destroy()`, `be_cmd_rx_filter()`, `be_cmd_vlan_config()`, `be_cmd_manage_iface()`, `be_cmd_set_hsw_config()`, `be_cmd_get_hsw_config()`.
- Link, PHY, stats, and flow control: `be_cmd_link_status_query()`, `be_cmd_get_phy_info()`, `be_cmd_query_cable_type()`, `be_cmd_query_sfp_info()`, `be_cmd_get_stats()`, `lancer_cmd_get_pport_stats()`, `be_cmd_set_flow_control()`, `be_cmd_get_flow_control()`.
- Firmware image and dump paths: `be_fw_download()`, `lancer_fw_download()`, `be_cmd_get_fat_dump_len()`, `be_cmd_get_fat_dump()`, `lancer_cmd_read_object()`, `lancer_initiate_dump()`, `lancer_delete_dump()`.
- Diagnostics and ethtool support commands: `be_cmd_set_loopback()`, `be_cmd_loopback_test()`, `be_cmd_ddr_dma_test()`, `be_cmd_enable_magic_wol()`, `be_cmd_get_seeprom_data()`.
- Resource/virtualization commands: `be_cmd_get_func_config()`, `be_cmd_get_profile_config()`, `be_cmd_set_sriov_config()`, `be_cmd_config_qos()`, `be_cmd_enable_vf()`, `be_cmd_get_if_id()`, `be_cmd_set_logical_link_config()`, `be_cmd_set_vxlan_port()`.
- `cmd_priv_map` gates selected firmware operations against `adapter->cmd_privileges`; unauthorized paths return `-EPERM` before submission.
- `be_roce_mcc_cmd()` is exported and lets the RoCE stack submit an MCC command payload through the netdev-backed adapter.

## Control Flow

Command submission starts by preparing a `struct be_mcc_wrb`. `be_wrb_cmd_hdr_prepare()` fills the firmware command header, tags the WRB with the request-header address for completion decoding, marks the WRB embedded or supplies one scatter-gather entry for non-embedded DMA commands, and converts the first WRB dwords to little endian. If the MCCQ exists, `be_cmd_notify_wait()` copies the prepared WRB into the MCCQ, rings `DB_MCCQ_OFFSET`, and waits for completions; otherwise it copies into the mailbox and uses the two-phase mailbox doorbell protocol.

Completion handling is centralized. `be_process_mcc()` drains new MCC completion entries under `mcc_cq_lock`, dispatches asynchronous entries to event handlers, dispatches completed command entries to `be_mcc_compl_process()`, clears valid bits, and rearms/notifies the completion queue. `be_mcc_compl_process()` endian-swaps the completion, decodes the original response header from completion tags, invokes special async-command completion side effects, logs unexpected firmware errors, and returns the encoded status.

Asynchronous events update cached adapter state. Link events invalidate cached link speed and may call `be_link_status_update()`. Group 5 events update VLAN priority maps, QoS link speed, PVID, and OS-to-BMC filtering. QnQ debug events update `adapter->qnq_vid`. SLIPORT events report SFP/optics misconfiguration and set `BE_FLAGS_PHY_MISCONFIGURED`.

Early initialization uses mailbox-only commands for firmware init/cleanup and EQ/CQ/MCCQ creation. Once the MCCQ is created, most runtime commands use synchronous MCC under `mcc_lock`; some commands issue asynchronous MCC and rely on later completion processing, for example stats updates, EQ delay changes, flash writes, loopback mode changes, and die-temperature reads.

Firmware update paths split by chip family. BEx/Skyhawk firmware updates parse UFI headers and flash sections, optionally compare on-device CRCs to skip unchanged regions, and submit 32 KiB flash chunks. Lancer firmware uses object write commands to `/prg`, commits with a zero-length EOF write, then may trigger a firmware reset through the physical-device control register.

Resource-profile paths parse variable descriptor lists returned by firmware. Helpers walk PCIe, NIC, VF-template, and port descriptors, copy resource limits into `struct be_resources`, and build invalid-field-masked descriptors for QoS, SR-IOV, and VXLAN profile changes.

## Dependencies

- Local headers: `be.h` supplies `struct be_adapter`, queue objects, stats structures, chip-family predicates, flags, locks, and helper macros; `be_cmds.h` supplies firmware command structures, opcodes, status encodings, and prototypes.
- Register/descriptor constants: `be_hw.h` is indirectly required for doorbell offsets, SLIPORT registers, queue doorbells, and descriptor layouts.
- Linux kernel APIs: PCI config access, DMA coherent allocation, endian helpers, spinlocks/mutexes/completions, `dev_*` logging, delays, network address helpers, firmware image storage, and exported symbols.
- Firmware conventions: command subsystems/opcodes, embedded vs non-embedded WRBs, mailbox ready bit semantics, MCC completion tags, UFI flash layout, Lancer object paths, and chip-specific command versions.

## Integration Points

- Probe/open setup code uses readiness, firmware config, queue creation, interface creation, RSS, link, privilege, and resource-profile helpers.
- Interrupt/NAPI or service paths call `be_process_mcc()` to drain command completions and asynchronous firmware events.
- Ettool support in `be_ethtool.c` calls command helpers for WOL, link settings, pause parameters, EEPROM/module data, dumps, self-tests, firmware flashing, RSS configuration, channel changes, and beacon identification.
- TX/RX data paths depend on queue IDs and capabilities populated here.
- SR-IOV and VF management code depends on domain-aware MAC, interface, privilege, profile, QoS, spoof-check, logical-link, and VF-enable commands.
- RoCE integration enters through `be_roce_mcc_cmd()`, which reuses the NIC MCCQ and completion machinery.

## Risks

- Many commands assume a valid MCCQ and return `-EBUSY` if the ring is full; callers must handle retry or failure without corrupting adapter state.
- Completion tags encode kernel virtual addresses into two 32-bit fields; this depends on the original request buffer lifetime lasting until completion.
- Some command paths issue asynchronous firmware work and then wait on `adapter->et_cmd_compl`; missing completions or stale completion state can cause timeouts or misreported flash/diagnostic status.
- Endian conversions are manual and structure-specific. Incorrect use of `be_dws_cpu_to_le()`, `be_dws_le_to_cpu()`, or direct field assignment can break firmware ABI.
- Flash update paths parse untrusted firmware blobs and include bounds checks, but mistakes in section offsets, sizes, CRC decisions, or old/new firmware fallback logic could brick or partially update an adapter.
- Variable-length descriptor walking trusts firmware-provided descriptor lengths with fallback defaults; malformed descriptor counts or lengths can lead to wrong resource interpretation.
- Several paths allocate DMA memory with `GFP_ATOMIC` while holding or soon taking command locks; allocation failure handling is present but these paths are sensitive under memory pressure.
- Privilege checks are local and table-driven for selected commands only; commands omitted from `cmd_priv_map` rely on firmware or caller policy.

## Test/Build Signals

- Compile signals include correct prototypes from `be_cmds.h`, visible fields in `be.h`, and valid command/descriptor definitions. Type or layout drift should fail the benet driver build.
- Runtime smoke signals include successful firmware POST wait, mailbox ready polling, EQ/CQ/MCCQ creation, interface creation, and link-status query.
- Ettool can exercise many command paths: `-i` for firmware version, `-S` for stats after async stats commands, `-k/-l/-x/-X` style RSS/channel paths, `-p` beacon control, `-t` self-tests, `-e/-m` EEPROM/module reads, `-w/-W` dump paths, and `-f` firmware flashing.
- Error-path signals are kernel logs from `be_mcc_compl_process()`, mailbox timeouts, `FW not responding`, `POST timeout`, flash signature/CRC errors, and unauthorized VF opcode warnings.
- No standalone unit tests are visible in the listed files; validation is primarily kernel build coverage plus hardware or emulated adapter exercise.
