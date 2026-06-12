# Research: sources/linux/drivers/cxl/core/pci.c

## Purpose
This file contains PCIe-facing helpers for CXL core. It interprets PCI DVSEC state, waits for media readiness, enables or validates HDM decoding, reads CDAT over DOE, calculates link telemetry, handles GPF timeout configuration, and derives downstream-port topology facts from PCI buses.

## Important APIs and Data Structures
Key exported APIs are `devm_cxl_add_dport_by_dev()`, `cxl_await_media_ready()`, `cxl_dvsec_rr_decode()`, `cxl_hdm_decode_init()`, `read_cdat_data()`, `cxl_pci_setup_regs()`, `cxl_pci_get_latency()`, `cxl_pci_get_bandwidth()`, `cxl_endpoint_decoder_reset_detected()`, `cxl_gpf_get_dvsec()`, `cxl_gpf_port_setup()`, and `cxl_port_get_possible_dports()`.

`struct cxl_endpoint_dvsec_info` is filled here with range-register state that later informs endpoint decoder emulation or HDM enable decisions in `hdm.c`.

`struct cxl_walk_context` is a local helper used to count possible dports on a PCI bus.

## Control Flow
Port discovery starts with `devm_cxl_add_dport_by_dev()`. It validates that the downstream device is PCIe, extracts the port number from link capability, finds the component register block, and delegates final dport creation to common core code.

Media readiness is checked in `cxl_await_media_ready()`. It reads the DVSEC capability, waits for each legacy HDM range to report valid and active through `cxl_dvsec_mem_range_valid()` and `cxl_dvsec_mem_range_active()`, and finally verifies the memdev status register READY bit.

Endpoint DVSEC range decoding lives in `cxl_dvsec_rr_decode()`. It rejects missing or non-MEM-capable DVSEC, records whether MEM_ENABLE is set, and if enabled collects non-zero base/size ranges into `info->dvsec_range[]`.

`cxl_hdm_decode_init()` then decides whether endpoint HDM registers should be enabled, whether existing DVSEC/MEM_ENABLE state is already sufficient, or whether only platform-range validation should be performed. When DVSEC ranges are active and HDM is globally disabled, the function requires at least one DVSEC range to lie within a locked platform RAM window before allowing the configuration to stand.

CDAT reading is a DOE-driven loop. `read_cdat_data()` locates the DOE mailbox on the upstream PCI device, asks for the total CDAT length, allocates a buffer, repeatedly reads DOE table-access entries, validates their shape, checks the checksum, and stores the final table pointer on the port.

The rest of the file provides telemetry and policy helpers: link-flit latency and bandwidth calculation, endpoint-decoder reset detection by checking committed bits in HDM registers, register-block setup including RCRB fallback for restricted devices, and GPF timeout programming for phases 1 and 2.

## Dependencies
This file is the main PCI-side dependency of `hdm.c`; endpoint decoder setup calls `cxl_dvsec_rr_decode()`, `cxl_hdm_decode_init()`, and `cxl_port_get_possible_dports()` from there.

It depends on generic CXL port/memdev/device state objects and on DOE, PCIe, AER, and config-space helpers from the kernel PCI subsystem.

`memdev.c` and higher-level code depend indirectly on the media-ready and register-setup results produced here before mailbox or decoder behavior is usable.

## Integration Points
The DPA/decoder core in `hdm.c` consumes the DVSEC and HDM enable decisions made here.

Port objects get CDAT availability and CDAT table pointers filled by `read_cdat_data()`, making this file the bridge from PCI DOE to later CXL topology consumers.

The exported latency and bandwidth helpers provide PCI-derived performance coordinates that other code can attach to CXL resources.

## Risks
The code uses polling timeouts for DVSEC valid/active bits and for GPF programming assumptions. Slow or nonconforming devices can stall bring-up for long periods or trip hard failures.

`cxl_hdm_decode_init()` has subtle platform-policy logic: it accepts pre-enabled states quickly, but when DVSEC is active and HDM is disabled it relies on root-decoder range coverage checks. Incorrect platform windows or stale decoder topology can cause valid endpoints to be rejected.

DOE CDAT reading has several integrity checks, but malformed tables still cost allocations and bus transactions before rejection.

## Test and Build Signals
There are no tests in this file.

Useful runtime signals are the `media_ready_timeout` module parameter, debug/error logs around DVSEC validity and platform-range checks, CDAT validation failures, and warning logs when GPF DVSECs are absent.
