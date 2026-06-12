# Research: sources/linux/drivers/platform/x86/intel/pmc/ssram_telemetry.c

## Purpose
`ssram_telemetry.c` is a PCI driver that discovers PMC information from SSRAM telemetry. It records PMC device IDs and PWRM base addresses for the main, IOE, and PCH PMC slots, registers embedded PMT telemetry tables, and exports an API used by `core.c` during multi-PMC initialization.

## Important APIs/Data Structures
- `struct pmc_ssram_telemetry` stores a discovered PMC `devid` and PWRM `base_addr`.
- `pmc_ssram_telems` is the discovered array indexed by `PMC_IDX_MAIN`, `PMC_IDX_IOE`, and `PMC_IDX_PCH`.
- `device_probed` gates consumers until probe has completed.
- `pmc_ssram_telemetry_get_pmc_info()` is the exported lookup API.
- `pmc_ssram_telemetry_get_pmc()` maps an SSRAM header, discovers secondary PMC SSRAM bases, records PWRM base/device ID, and registers PMT telemetry.
- `intel_pmc_ssram_telemetry_pci_ids` lists SSRAM devices for MTL, ARL, LNL, PTL, and WCL.

## Control Flow
Probe allocates the telemetry array, enables the PCI device, discovers the main PMC, then attempts IOE and PCH discovery from offsets in the primary SSRAM header. Secondary PMC absence is represented by a zero base and is not fatal. Each discovered SSRAM region provides a PWRM base, device ID, and DVSEC pointer used to build an `intel_vsec_platform_info` and call `intel_vsec_register()`. At probe exit, a write memory barrier is issued before `device_probed = true`.

Consumers call `pmc_ssram_telemetry_get_pmc_info()`. If probe has not finished it returns `-EAGAIN`; invalid indices return `-EINVAL`; missing PMCs return `-ENODEV`; present PMCs return copied device ID and base address after a read memory barrier.

## Dependencies
The file depends on PCI, MMIO mapping, `linux/intel_vsec.h`, low/high 64-bit MMIO reads, and PMC constants from `core.h`. It imports the Intel VSEC namespace.

## Integration Points
`core.c` calls `pmc_ssram_telemetry_get_pmc_info()` from `pmc_core_pmc_add()`. The Intel VSEC registration path creates PMT devices that later provide telemetry endpoints for LPM requirement decoding. The device ID list must match the platform regmap lists in MTL/ARL/LNL/PTL/WCL files.

## Risks
The global `pmc_ssram_telems` and `device_probed` support a single active device; multiple matching SSRAM devices would need scrutiny. Missing or malformed DVSEC data can prevent PMT registration. Memory barriers protect ordering, but there is no locking around reads after probe because data is treated as immutable.

## Test/Build Signals
Build signals include successful compilation with Intel VSEC support. Runtime validation includes PCI probe, registered VSEC/PMT devices, successful `core.c` SSRAM init without `-EPROBE_DEFER`, and discovery of optional IOE/PCH PMCs when present.
