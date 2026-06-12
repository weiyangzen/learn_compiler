# Research: sources/linux/drivers/gpu/drm/xe/tests/xe_gt_sriov_pf_config_kunit.c

## Purpose
This KUnit file validates fair PF-side SR-IOV GT resource configuration for contexts, doorbells, GGTT, and VRAM across different VF counts and VRAM sizes.

## Important APIs/Data Structures
It uses `TEST_MAX_VFS`, `TEST_VRAM`, `pf_set_admin_mode()`, `pf_set_usable_vram()`, `num_vfs_gen_param()`, `pf_gt_config_test_init()`, and test cases for fair contexts, doorbells, GGTT, and VRAM. It parameterizes VF counts and VRAM sizes.

## Control Flow
Initialization allocates a fake Xe device, sets PF/admin state, and prepares GT SR-IOV PF configuration. Test cases set the number of VFs or usable VRAM, invoke fairness helpers, and assert per-VF allocations match expectations.

## Dependencies
It depends on KUnit, Xe KUnit fake-device helpers, PF SR-IOV configuration data, and resource helper APIs for GT contexts, doorbells, GGTT, and VRAM.

## Integration Points
The suite runs as a normal fake-device KUnit suite named `pf_gt_config`. It protects PF resource partitioning logic used before enabling or configuring VFs.

## Risks
Fairness formulas can break at boundary VF counts or low VRAM sizes. Admin-only behavior is explicitly tested for VRAM and must remain distinct from non-admin paths.

## Test/Build Signals
Passing signals include all parameterized VF-count and VRAM-size cases producing expected fair allocations. Build success confirms fake-device helper and SR-IOV config interfaces remain compatible.
