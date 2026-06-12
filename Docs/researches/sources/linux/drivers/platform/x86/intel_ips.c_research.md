# Research: sources/linux/drivers/platform/x86/intel_ips.c

## Purpose
This PCI driver implements Intel Intelligent Power Sharing for older MCP platforms. It monitors CPU/MCH/GPU thermal and power telemetry, adjusts CPU and GPU turbo limits, and exposes debugfs readings.

## Important APIs/data structures
`struct ips_driver` is the central state object, holding PCI device data, thermal register mapping, worker threads, timers, power/temperature samples, turbo state, i915 callback pointers, and platform limits. `struct ips_mcp_limits` defines MCP-specific temperature and power limits for SV/LV/ULV classes. Key loops are `ips_adjust()` for turbo policy and `ips_monitor()` for telemetry sampling. `ips_link_to_i915_driver()` is exported so i915 can provide GPU turbo hooks after IPS loads.

## Control flow
Probe rejects blacklisted systems, enables the thermal PCI device, maps the thermal BAR, detects CPU/platform limits from MSRs, locates i915 symbols or waits for late linking, configures thermal registers and interrupts, starts monitor and adjustment threads, and initializes debugfs. The monitor samples temperatures and power at 200 ms cadence and updates moving averages. The adjust loop periodically raises or lowers CPU/GPU turbo based on busy status and exceeded limits. Remove stops threads/timers, disables turbo, cleans debugfs, frees IRQs, and unmaps resources.

## Dependencies
The file depends on PCI, DMI, debugfs, kthreads, timers, IRQs, x86 MSR access, thermal MMIO registers, and optional i915 integration via function pointers. It includes `intel_ips.h` for the exported i915 link function.

## Integration points
It binds to Intel thermal sensor PCI device ID `0x3b32`. It coordinates with i915 for GPU busy and turbo operations and uses debugfs for CPU/MCH temperature, power, and clamp state. Module registration is through `module_pci_driver()`.

## Risks
The driver manipulates low-level turbo MSRs and chipset thermal registers, so incorrect limits or failed detection can affect performance and thermals. GPU integration may be unavailable at probe time and depends on late linking. Thread shutdown, IRQ handling, and register programming must stay ordered to avoid stale turbo state. DMI blacklisting exists for known-bad systems.

## Test/build signals
Build requires x86 PCI/MSR support and optional debugfs sections. Runtime signals include successful probe of the thermal sensor, debugfs entries, monitor/adjust threads running, i915 link messages when late-loaded, and clean removal restoring turbo state.
