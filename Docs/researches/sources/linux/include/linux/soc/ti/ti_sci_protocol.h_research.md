# Research: sources/linux/include/linux/soc/ti/ti_sci_protocol.h

## Purpose
This header is the client-facing contract for the Texas Instruments System Control Interface (TI SCI) firmware protocol. It exposes opaque handles, operation tables, resource descriptors, and helper APIs used by in-kernel TI SoC drivers to request device, clock, power-management, interrupt, ring accelerator, PSI-L, UDMA, and processor-control services from firmware.

## Important APIs/data structures
The central objects are `struct ti_sci_handle`, `struct ti_sci_ops`, and the operation groups such as `ti_sci_dev_ops`, `ti_sci_clk_ops`, `ti_sci_pm_ops`, `ti_sci_rm_irq_ops`, `ti_sci_rm_ringacc_ops`, `ti_sci_rm_psil_ops`, `ti_sci_rm_udmap_ops`, and `ti_sci_proc_ops`. Configuration payloads include `ti_sci_msg_rm_ring_cfg`, `ti_sci_msg_rm_udmap_tx_ch_cfg`, `ti_sci_msg_rm_udmap_rx_ch_cfg`, and `ti_sci_msg_rm_udmap_flow_cfg`, each controlled by `valid_params` bit definitions. `struct ti_sci_resource` and `struct ti_sci_resource_desc` model firmware-assigned resource ranges and allocation bitmaps.

## Control flow
Clients obtain a handle with `ti_sci_get_handle()`, devres variants, or phandle lookup; then they call function pointers in `handle->ops`. Resource users obtain a `ti_sci_resource`, allocate IDs with `ti_sci_get_free_resource()`, and return them with `ti_sci_release_resource()`. When `CONFIG_TI_SCI_PROTOCOL` is disabled, inline stubs return `-EINVAL`, `ERR_PTR(-EINVAL)`, zero, or `TI_SCI_RESOURCE_NULL`.

## Dependencies
The header depends on kernel integer types, `struct device`, `struct device_node`, bit macros, raw spinlocks, and error-pointer conventions supplied by surrounding kernel headers.

## Integration points
It integrates TI platform drivers with TI SCI firmware and with resource-management consumers such as DMA, IRQ routing, ring accelerators, clocks, resets, and remote processors.

## Risks
Usage counts are explicitly client-managed for devices and clocks; unbalanced get/put calls can leak ownership. `valid_params` mistakes can program incomplete hardware state. Disabled-configuration stubs compile but fail at runtime, so callers must handle error pointers and negative status.

## Test/build signals
Build coverage should include both `CONFIG_TI_SCI_PROTOCOL=y/m` and disabled builds to verify real declarations and stubs. Runtime signals are successful handle acquisition, valid firmware ABI data, and correct resource allocation/release behavior.
