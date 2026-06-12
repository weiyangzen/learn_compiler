# Research: sources/linux/drivers/platform/x86/intel/vsec_tpmi.c

## Purpose
This auxiliary driver binds to the Intel VSEC-created TPMI device, parses TPMI PM Feature Structure tables, creates per-feature auxiliary devices, and provides shared TPMI helper APIs, notifiers, platform mapping, and optional debugfs inspection.

## Important APIs/data structures
Main structures are `intel_tpmi_pfs_entry`, `intel_tpmi_pm_feature`, `intel_tpmi_info`, `tpmi_info_header`, and `tpmi_feature_state`. Exported APIs include `tpmi_register_notifier()`, `tpmi_unregister_notifier()`, `tpmi_get_platform_data()`, `tpmi_get_resource_count()`, `tpmi_get_resource_at_index()`, `tpmi_get_feature_status()`, and `tpmi_get_debugfs_dir()`.

## Control flow
`intel_vsec_tpmi_init()` allocates TPMI state, fetches each PFS header from VSEC resources, derives feature MMIO offsets, processes the TPMI info feature for PCI-to-package mapping, maps the TPMI control feature if present, optionally creates debugfs, then creates auxiliary devices for enabled supported TPMI IDs. `tpmi_create_device()` checks feature state, names supported features (`rapl`, `pem`, `uncore`, `sst`, `plr`), builds memory resources for each instance, and calls `intel_vsec_add_aux()`. Remove notifies clients and removes debugfs.

## Dependencies
The file depends on the Intel VSEC wrapper, auxiliary bus, debugfs, security lockdown checks, raw I/O capability checks, MMIO mapping, polling helpers, notifier chains, and `linux/intel_tpmi.h`. It imports the `INTEL_VSEC` namespace.

## Integration points
It binds to auxiliary device `intel_vsec.tpmi` and creates child auxiliary devices named `intel_vsec.tpmi-<feature>`. Feature drivers such as TPMI uncore consume resources and platform data through the exported TPMI APIs. It also calls `intel_vsec_set_mapping()` after reading TPMI info.

## Risks
PFS entry sizes come from hardware and are bounded by `TPMI_GET_SINGLE_ENTRY_SIZE()`, but bad firmware can still cause skipped features or `-EIO`. Debugfs `mem_write` allows raw register writes only when lockdown policy and `CAP_SYS_RAWIO` permit it. Feature-state reads require TPMI control ownership and can fail on timeout or non-success command status.

## Test/build signals
Build needs VSEC definitions and auxiliary bus support. Runtime signals include child auxiliary devices for enabled TPMI features, optional `tpmi-*` debugfs directories, notifier events `TPMI_CORE_INIT` and `TPMI_CORE_EXIT`, and clean failure when unsupported TPMI IDs are present.
