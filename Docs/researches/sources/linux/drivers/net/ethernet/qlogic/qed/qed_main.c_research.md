# Research: sources/linux/drivers/net/ethernet/qlogic/qed/qed_main.c

## Purpose

This file is the central QED core driver entry point. It handles module initialization, PCI probing/removal, interrupt mode setup, slowpath start/stop, firmware loading and unzip support, device information reporting, link configuration/reporting, NVM flashing, recovery and hardware error callbacks, management TLV data collection, and the exported `qed_common_ops_pass` operation table used by protocol drivers.

## Important APIs/Data Structures

- `qed_common_ops_pass` is the main exported common-ops table. It wires probe/remove, slowpath lifecycle, interrupt setup, status block management, link operations, debug collection, NVM operations, coalescing, LED control, recovery, doorbell recovery, module EEPROM, GRC config, MFW reporting, SB debug, and ESL status.
- `qed_selftest_ops_pass` maps common selftest operations to memory, interrupt, register, clock, and NVRAM selftests.
- `struct qed_mfw_speed_map` maps MFW speed capability bits to ethtool link mode masks. The file maintains extended and legacy speed map arrays and initializes their masks at module load.
- PCI lifecycle helpers include `qed_probe()`, `qed_remove()`, `qed_init_pci()`, `qed_free_pci()`, `qed_alloc_cdev()`, and `qed_free_cdev()`.
- Slowpath lifecycle helpers include `qed_slowpath_start()`, `qed_slowpath_stop()`, `qed_nic_setup()`, `qed_nic_stop()`, `qed_slowpath_wq_start()`, `qed_slowpath_wq_stop()`, and `qed_slowpath_task()`.
- Interrupt helpers include `qed_set_int_mode()`, `qed_enable_msix()`, `qed_disable_msix()`, `qed_slowpath_setup_int()`, `qed_slowpath_vf_setup_int()`, `qed_slowpath_irq_req()`, `qed_slowpath_irq_sync()`, `qed_single_int()`, and `qed_msix_sp_int()`.
- Link helpers include `qed_set_link()`, `qed_get_current_link()`, `qed_fill_link()`, `qed_fill_link_capability()`, `qed_set_ext_speed_params()`, `qed_link_update()`, and `qed_bw_update()`.
- NVM helpers include `qed_nvm_flash()`, image validation and command parsers, config read/write helpers, image CRC calculation, and `qed_nvm_get_image()`.

## Control Flow

- Module load calls `qed_init()`, prints the version string, and converts the init-only speed arrays into persistent link mode masks. Module exit intentionally has no teardown body.
- `qed_probe()` allocates `struct qed_dev`, initializes debug settings and protocol flags, initializes PCI BARs and DMA mask, and calls `qed_hw_prepare()`. `qed_remove()` reverses the path through hardware remove, PCI unmap/disable, power-state handling, and device free.
- `qed_slowpath_start()` starts IOV and slowpath workqueues, requests firmware for PFs, acquires the aRFS PTT for single-hwfn PFs, allocates resources, configures interrupts, allocates zlib stream memory for firmware decompression, initializes hardware, allocates LL2 interface storage when needed, sends driver version to MFW, and resets vport stats.
- `qed_slowpath_stop()` stops workqueues, deallocates LL2 interface storage, releases PF-only resources, disables SR-IOV for Ethernet PFs, stops hardware, frees interrupts and MSI/MSI-X state, frees resources, stops IOV work, and releases firmware.
- Interrupt setup prefers MSI-X, can fall back to MSI or INTx, and partitions MSI-X vectors between slowpath, L2 fastpath, and RDMA when applicable. Single interrupt mode dispatches both slowpath tasklets and registered fastpath SIMD handlers from the IGU status bits.
- Slowpath delayed work processes MFW TLV requests and periodic doorbell recovery. It uses a PTT if available and reschedules immediately if one cannot be acquired.
- Link setting maps public link parameters into MCP link parameters, handles VF link requests by scheduling a VF link query, supports legacy and extended speed advertisements, applies pause/FEC/EEE/loopback options, and asks MFW to set link state.
- Link reporting gathers PF or VF link data, fills supported/advertised/link-partner phylink masks using media/transceiver/board data, reports pause/FEC/EEE fields, informs VFs, and calls protocol callbacks on lead-hwfn link updates.
- NVM flashing requests a firmware image, validates the batch header, parses commands for file data, file start, NVM image changes, and NVM config IDs, writes through MCP NVM operations, and optionally checks MCP responses.
- Error and recovery paths report hardware error types to protocol callbacks when available, otherwise clear attention enablement, and expose `qed_recovery_process()` for MFW recovery start.

## Dependencies

- Kernel facilities include PCI, DMA mapping, interrupts, MSI/MSI-X, workqueues, tasklets, firmware loading, zlib inflate, vmalloc, ethtool link mode masks, phylink helpers, CRC32, crash-dump detection, module metadata, and net/devlink declarations.
- Driver-private dependencies visible in the file include `qed.h`, `qed_sriov.h`, `qed_sp.h`, `qed_dev_api.h`, `qed_ll2.h`, `qed_fcoe.h`, `qed_iscsi.h`, `qed_mcp.h`, `qed_reg_addr.h`, `qed_hw.h`, `qed_selftest.h`, `qed_debug.h`, and `qed_devlink.h`.
- Firmware and MFW dependencies include `QED_FW_FILE_NAME`, `request_firmware()`, MCP link/NVM/OV/LED/TLV APIs, driver load parameters, and MFW response codes.
- LL2 integration depends on `qed_ll2_alloc_if()` and `qed_ll2_dealloc_if()` for personalities that set `using_ll2`.

## Integration Points

- Protocol drivers obtain core functionality through `qed_common_ops_pass` and provide callbacks through `cdev->protocol_ops.common` plus `cdev->ops_cookie`.
- PCI and hardware layers integrate through `qed_hw_prepare()`, `qed_hw_init()`, `qed_hw_stop()`, `qed_hw_remove()`, resource allocation/setup/free helpers, PTT acquisition/release, and hardware timer/attention handling.
- The interrupt layer integrates through slowpath request/free helpers, status block init/release, queue coalescing, SIMD fastpath handler registration, and doorbell recovery callbacks.
- The management firmware integrates through driver version reporting, link state setting/querying, NVM reads/writes/configs, recovery, over-current configuration updates, LED control, SFP EEPROM reads, TLV requests, and raw debug reports.
- SR-IOV/VF paths are handled through VF link getters, VF interrupt vector discovery, VF link-state notifications, IOV workqueue start/stop, and VF forced link queries.
- LL2 is allocated during slowpath start for non-Ethernet personalities and is deallocated during slowpath stop; `qed_main.c` does not implement LL2 packet logic itself.

## Risks

- Slowpath start has many staged allocations and PF/VF conditionals; unwind order must match acquisition order to avoid leaked firmware references, PTTs, workqueues, MSI-X tables, resources, or stream workspaces.
- Interrupt mode fallback must preserve vector counts that are valid for CMT and VF configurations; VF MSI-X exactness is required by the code comments to avoid queue startup crashes.
- `qed_alloc_stream_mem()` returns early on per-hwfn allocation failure without freeing earlier hwfn allocations in that helper, so callers rely on later cleanup paths to clear partial state.
- Link capability reporting combines default capabilities, configured advertisements, media type, transceiver type, board config, and speed masks; unsupported combinations can silently omit expected ethtool modes.
- NVM flashing parses binary data using direct typed reads and pointer increments. Corrupt or malformed images are partly checked by signature/size/command validation, but individual command length consistency depends on the batch data being well formed.
- Many PF operations return success or no-op for VFs, so behavior differs sharply by `IS_PF()` and `IS_VF()` paths.
- Error callbacks are optional; without protocol-provided handlers the fallback only prevents hardware attentions from being reasserted.

## Test/Build Signals

- Build signal: the file must compile with module firmware metadata, ethtool/phylink link mode helpers, zlib inflate support, PCI/MSI APIs, and the QED private headers listed above.
- Probe signal: a successful probe logs PCI initialization and hardware prepare completion, while `qed_fill_dev_info()` should populate firmware, PCI, MAC, tunnel, WoL, and capability fields.
- Slowpath signal: successful slowpath start should request firmware for PFs, allocate resources, set interrupts, initialize hardware, optionally allocate LL2, send driver version, and reset vport stats; stop should free all corresponding resources.
- Interrupt signal: MSI-X, MSI, and INTx modes should request/free IRQs correctly and dispatch slowpath tasklets or SIMD fastpath handlers as appropriate.
- Link signal: `set_link`, `get_link`, `qed_link_update()`, and `qed_bw_update()` should exercise MCP link parameters and protocol callbacks, with VF paths using bulletin/link-query behavior.
- NVM signal: valid flash images pass header validation, execute supported command types, optionally receive acceptable MCP response codes, and release firmware images on all exits.
- Recovery signal: `qed_hw_error_occurred()` and `qed_recovery_process()` should either call protocol recovery/error hooks or execute the documented fallback attention handling.
