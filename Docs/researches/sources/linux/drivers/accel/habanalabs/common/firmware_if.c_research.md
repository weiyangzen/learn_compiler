# Research: sources/linux/drivers/accel/habanalabs/common/firmware_if.c

## Purpose
This file implements the HabanaLabs firmware-facing control plane for device bring-up and runtime CPU communication. It covers firmware image acquisition from Linux firmware storage, legacy and dynamic firmware loading protocols, CPU-CP packet submission, firmware version parsing, boot/error status handling, and a set of higher-level management requests such as heartbeat, reset, power, frequency, EEPROM, monitor dump, attestation, and generic passthrough.

## Important APIs/data structures
- `hl_fw_version_cmp(struct hl_device *hdev, u32 major, u32 minor, u32 subminor)`: compares cached firmware software version fields in `hl_device`.
- Version parsing helpers:
  - `extract_fw_ver_from_str`
  - `extract_u32_until_given_char`
  - `hl_get_sw_major_minor_subminor`
  - `hl_get_preboot_major_minor`
  These populate `hdev->fw_sw_*` and `hdev->fw_inner_*`.
- Firmware file helpers:
  - `hl_request_fw`
  - `hl_release_firmware`
  - `hl_fw_copy_fw_to_device`
  - `hl_fw_copy_msg_to_device`
  - `hl_fw_load_fw_to_device`
  They validate alignment and a `FW_FILE_MAX_SIZE` cap before copying to BAR-mapped memory.
- CPU messaging path:
  - `hl_fw_send_cpu_message`
  - `hl_fw_send_pci_access_msg`
  - `hl_fw_unmask_irq`
  - `hl_fw_unmask_irq_arr`
  - `hl_fw_test_cpu_queue`
  These serialize access through `hdev->send_cpu_message_lock`, allocate packet buffers from `hdev->cpu_accessible_dma_pool`, submit BDs to `hdev->kernel_queues`, poll for completion, and surface firmware return codes.
- Boot/error handling:
  - `fw_report_boot_dev0`
  - `fw_report_boot_dev1`
  - `fw_read_errors`
  - `detect_cpu_boot_status`
  - `hl_fw_wait_preboot_ready`
  - `hl_fw_read_preboot_status`
  These translate register bits and boot states into driver-visible readiness or failure.
- Dynamic protocol helpers:
  - `hl_fw_dynamic_send_cmd`
  - `hl_fw_dynamic_wait_for_status`
  - `hl_fw_dynamic_send_protocol_cmd`
  - `hl_fw_dynamic_validate_descriptor`
  - `hl_fw_dynamic_read_and_validate_descriptor`
  - `hl_fw_dynamic_request_descriptor`
  - `hl_fw_dynamic_load_image`
  - `hl_fw_dynamic_send_msg`
  These implement the register-level command/status handshake with firmware using `struct fw_load_mgr`, `struct dynamic_fw_load_mgr`, `struct fw_response`, and `struct lkd_fw_comms_desc`.
- Boot orchestration entry points:
  - `hl_fw_dynamic_init_cpu`
  - `hl_fw_static_init_cpu`
  - `hl_fw_init_cpu`
  These are the main bring-up paths selected by `hdev->asic_prop.dynamic_fw_load`.
- Runtime management APIs include:
  - `hl_fw_send_soft_reset`
  - `hl_fw_send_device_activity`
  - `hl_fw_send_heartbeat`
  - `hl_fw_cpucp_info_get`
  - `hl_fw_get_eeprom_data`
  - `hl_fw_get_monitor_dump`
  - `hl_fw_cpucp_pci_counters_get`
  - `hl_fw_cpucp_total_energy_get`
  - `hl_fw_cpucp_pll_info_get`
  - `hl_fw_cpucp_power_get`
  - `hl_fw_dram_replaced_row_get`
  - `hl_fw_dram_pending_row_get`
  - `hl_fw_cpucp_engine_core_asid_set`
  - `hl_fw_get_sec_attest_info`
  - `hl_fw_get_dev_info_signed`
  - `hl_fw_send_generic_request`

## Control flow
Firmware startup begins with `hl_fw_read_preboot_status`, which initializes preload register parameters through `asic_funcs`, polls for preboot readiness, caches capability/status bits, and chooses the boot protocol. If the preboot capability register reports firmware-load communications support, the driver uses the dynamic protocol; otherwise it falls back to the static register protocol.

The dynamic path in `hl_fw_dynamic_init_cpu` is a strict request/response state machine. It resets protocol state, optionally forwards reset-cause metadata, requests a descriptor from firmware, validates the descriptor CRC and target memory region, reads version and optional binning data, and either stops at preboot or continues to load boot-fit and Linux images. Each transfer follows the same sequence: request descriptor, copy image/message into firmware-selected memory, issue `COMMS_DATA_RDY`, then issue `COMMS_EXEC`. After boot-fit and Linux activation polls complete, the code updates cached device state and interrupt-interface configuration.

The static path in `hl_fw_static_init_cpu` waits for boot-fit request states on fixed registers, optionally copies boot-fit into device memory, acknowledges through message/status registers, waits for boot progress transitions, optionally loads the Linux image, and again acknowledges readiness through fixed register writes. At each boundary it samples boot status/error registers and maps failures through `fw_read_errors` and `detect_cpu_boot_status`.

Independent of boot, runtime CPU-CP operations funnel through `hl_fw_send_cpu_message`. That path allocates a DMA-visible packet, blocks concurrent submissions with `send_cpu_message_lock`, rejects sends when the device or CPU is disabled, posts a BD into the CPU queue, polls packet fence/ack state in memory, scrubs the submitted descriptor control field on completion, and converts firmware packet return codes into Linux errors. Most exported helpers simply populate a `struct cpucp_packet` and delegate through `asic_funcs->send_cpu_message`.

## Dependencies
- Internal driver state from `habanalabs.h`, especially `struct hl_device`, `struct fw_load_mgr`, queue state, PCI BAR mappings, and ASIC callback table.
- Firmware protocol definitions from `linux/habanalabs/hl_boot_if.h` and `linux/habanalabs/cpucp_if.h` via the header include chain. This file relies on packet layouts, command/status bitfields, boot status constants, and dynamic descriptor/message structures defined there.
- Linux kernel services:
  - firmware loader: `request_firmware`, `release_firmware`
  - memory allocators: `kmalloc`, `kzalloc`, `vzalloc`, `gen_pool_alloc`, `gen_pool_free`
  - MMIO helpers: `memcpy_toio`, `memcpy_fromio`
  - polling/macros supplied by the driver header: `hl_poll_timeout`, `hl_poll_timeout_memory`
  - CRC: `crc32_le`
  - logging and tracing: `dev_*`, `trace_habanalabs_*`
- ASIC-specific hooks through `hdev->asic_funcs`, especially `send_cpu_message`, `init_firmware_preload_params`, `init_firmware_loader`, `load_boot_fit_to_device`, `load_firmware_to_device`, `set_dram_properties`, `set_binning_masks`, and `init_cpu_scrambler_dram`.

## Integration points
- Consumes and mutates `hdev->fw_loader`, `hdev->asic_prop`, `hdev->kernel_queues`, `hdev->pci_mem_region`, `hdev->pcie_bar`, `hdev->reset_info`, and cached firmware version fields in `hl_device`.
- Acts as the implementation behind firmware-related ASIC callbacks and higher-level device-management flows elsewhere in the driver stack.
- Relies on queue submission helpers such as `hl_hw_queue_submit_bd` and completion accounting such as `hl_hw_queue_inc_ci_kernel`, so the firmware path is coupled to the driver’s queueing subsystem.
- Updates runtime policy decisions used elsewhere, including:
  - whether dynamic or static loading is active
  - whether firmware security or GIC interrupt modes are enabled
  - which firmware components are loaded
  - current/reset-related device status
- Exposes runtime management services to other code paths through exported non-static helpers like `hl_fw_init_cpu`, `hl_fw_send_heartbeat`, and clock/power/attestation query functions.

## Risks
- Version parsing assumes specific string formats and silently falls back to zeroed version fields on parse failure. Firmware format drift can break feature gating or compatibility checks.
- `hl_request_fw` enforces 4-byte-aligned file sizes and a fixed 20 MB maximum. Legitimate larger or differently packed images would fail early.
- Dynamic descriptor validation logs invalid magic/version only at debug level, while CRC and address-range validation are fatal. A partially incompatible descriptor format might therefore fail later than expected.
- The dynamic memory-bound checks use end-address comparisons against BAR and region bounds; any mismatch between `pci_mem_region` metadata and real device mapping can cause invalid copies or false failures.
- `hl_fw_send_cpu_message` marks `device_cpu_disabled` after timeout. A transient firmware stall can therefore shut down future CPU messaging until broader recovery occurs.
- Boot error interpretation is heavily tied to register bit definitions. If firmware reuses bits or changes semantics, the driver can misclassify warnings vs fatal conditions.
- The protocol depends on polling with driver-configured intervals/timeouts. Under slow boot environments, PLDM, or secure firmware, mis-tuned timeouts can convert slow progress into hard failures.

## Test/build signals
- Build signal: this file is part of the Linux HabanaLabs driver and includes kernel-only headers and tracepoints, so successful integration depends on the kernel build system resolving those interfaces and struct definitions.
- Control-flow signal: both boot paths have explicit success markers by setting `fw_comp_loaded` bits and logging successful firmware load, which can be correlated with bring-up logs.
- Error signal: most failures emit `dev_err` with boot status, protocol state, or packet opcode, providing kernel-log observability for runtime validation.
- Protocol signal: tracepoints `trace_habanalabs_comms_*` instrument dynamic command and status waits, which can be used when trace events are enabled.
- No dedicated unit tests are present in this file. Validation is primarily by compile-time interface consistency, boot-time logs, queue/CPUCP behavior, and hardware-in-the-loop execution.
