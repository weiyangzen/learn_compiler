# Research: sources/linux/include/xen/interface/platform.h

## Purpose
`platform.h` defines the Dom0-oriented Xen platform operation ABI for host firmware, time, CPU power, memory type, microcode, ACPI sleep, hotplug, symbol, and console information services.

## Important APIs/data structures
- `XENPF_INTERFACE_VERSION` and `struct xen_platform_op` wrap all platform subcommands.
- Time and memory-type structs include `xenpf_settime32`, `xenpf_settime64`, `xenpf_add_memtype`, `xenpf_del_memtype`, and `xenpf_read_memtype`.
- Firmware/EFI interfaces include `xenpf_efi_runtime_call` and `xenpf_firmware_info`.
- Power-management structs include `xen_processor_cx`, `xen_processor_power`, `xen_processor_px`, `xen_processor_performance`, and `xenpf_set_processor_pminfo`.
- CPU/memory hotplug and observation use `xenpf_pcpuinfo`, `xenpf_cpu_ol`, `xenpf_cpu_hotadd`, and `xenpf_mem_hotadd`.

## Control flow
Dom0 fills `struct xen_platform_op` with `cmd`, interface version, and the matching union member, then invokes the platform hypercall. Most operations are synchronous request/response calls. Some commands publish firmware or ACPI-derived data to Xen, while others query Xen-maintained host state.

## Dependencies
The header includes `xen/interface/xen.h` and relies on guest handles, Xen frame/domain types, EFI data conventions, ACPI processor power descriptions, and architecture-specific MTRR semantics.

## Integration points
It connects Linux Dom0 platform drivers with Xen host services: wallclock updates, EFI runtime mediation, CPU frequency/idle management, ACPI sleep, microcode updates, and Dom0 console discovery.

## Risks
Union member selection must match `cmd`; wrong pairing corrupts ABI interpretation. Many commands are x86- or firmware-specific. Time, microcode, and power-management operations can affect the entire host, so privilege and version checks matter.

## Test/build signals
Compilation verifies all Dom0 platform call sites. Runtime signals include successful `XENPF_*` return codes, valid firmware data, CPU hotplug state changes, working EFI runtime calls, and correct `interface_version` negotiation.
