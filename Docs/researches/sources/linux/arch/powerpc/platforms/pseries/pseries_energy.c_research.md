# Research: sources/linux/arch/powerpc/platforms/pseries/pseries_energy.c

## Purpose
This module exposes pseries energy-management hints from the `H_BEST_ENERGY` hypercall. It provides both global activate/deactivate CPU hint lists and per-CPU hint values through sysfs under the CPU subsystem.

## Important APIs/Data Structures
- `cpu_to_drc_index()` and `drc_index_to_cpu()`: OF-property translators between Linux CPU IDs and firmware DRC indexes.
- `get_best_energy_list()` and `get_best_energy_data()`: wrappers around `H_BEST_ENERGY` mode 1 and mode 2 queries.
- Four sysfs attributes: `pseries_activate_hint_list`, `pseries_deactivate_hint_list`, `pseries_activate_hint`, and `pseries_deactivate_hint`.

## Control Flow
`module_init(pseries_energy_init)` first checks `FW_FEATURE_BEST_ENERGY`, creates the global CPU-subsystem files, and then creates per-CPU files for every possible CPU. Reads issue `H_BEST_ENERGY`, interpret returned DRC indexes or numeric scores, and format sysfs output. `module_exit(pseries_energy_cleanup)` removes those files if registration succeeded.

## Dependencies
It depends on OF CPU topology properties (`ibm,drc-info` or `ibm,drc-indexes`), the CPU subsystem root device, and pseries hypercall wrappers. It also uses CPU online-state inspection and thread/core mapping helpers.

## Integration Points
The only external interface is sysfs, but the content is suitable for user-space power managers or diagnostic tooling. Its CPU/DRC translation logic also reflects assumptions shared with hotplug and topology code elsewhere on pseries.

## Risks
The DRC-index parsing has multiple firmware-layout branches and will fail noisily if expected OF properties are malformed. Sysfs creation loops do not fully unwind partially created per-CPU files on intermediate failure. Hypercall return-code handling is narrow and maps any non-success to `-EINVAL`.

## Test/Build Signals
Build signals are standard `module_init/module_exit` hooks and dependence on `FW_FEATURE_BEST_ENERGY`. Runtime validation is the presence of the sysfs files and plausible hint output on a platform implementing `H_BEST_ENERGY`. Logging is limited mostly to warnings in the CPU/DRC conversion helpers.
