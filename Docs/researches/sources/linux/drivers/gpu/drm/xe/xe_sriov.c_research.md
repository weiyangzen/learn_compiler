# Research: sources/linux/drivers/gpu/drm/xe/xe_sriov.c

## Purpose
Implements SR-IOV mode probing, common initialization, info printing, function naming, and late initialization dispatch for PF and VF modes.

## Important APIs/Data Structures
- `xe_sriov_mode_to_string()` formats `enum xe_sriov_mode`.
- `xe_sriov_probe_early()` detects PF/VF/native mode.
- `xe_sriov_init()` initializes PF/VF early data and creates the SR-IOV workqueue.
- `xe_sriov_print_info()` prints support/enabled/mode state.
- `xe_sriov_function_name()` formats PF/VF names.
- `xe_sriov_init_late()` dispatches late PF/VF initialization.

## Control Flow
Early probing checks the platform SR-IOV flag, tests VF capability through MMIO, asks PF readiness for PF mode, or disables advertised VFs if the platform flag says SR-IOV is unsupported. Common init runs PF or VF early hooks, allocates a per-CPU SR-IOV workqueue, and registers managed cleanup. Late init dispatches to PF or VF-specific late setup.

## Dependencies
Depends on PCI SR-IOV APIs, Xe MMIO, device/assert helpers, SR-IOV PF/VF modules, VF CCS support, DRM managed cleanup, and fault injection for init.

## Integration Points
Called during device probe and teardown; provides common mode helpers used throughout PXP, RTP, query, ring ops, and register programming.

## Risks
Mode must be set exactly once and is asserted nonzero. Incorrect platform flags or VF capability reads can select the wrong mode. Workqueue allocation failure aborts SR-IOV init.

## Test/Build Signals
Build coverage depends on PF/VF config symbols. Runtime signals include probe logs showing SR-IOV mode, PCI total VFs adjustment, and successful PF/VF late initialization.
