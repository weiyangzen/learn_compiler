# Research: sources/linux/drivers/cpufreq/longhaul.c

## Purpose
`longhaul.c` is the legacy VIA C3/Cyrix cpufreq driver for Longhaul and Powersaver CPUs. It supports multiple hardware generations, optional software-managed voltage scaling, and several platform-specific transition mechanisms.

## Important APIs/data structures
- Global state tracks CPU model/version, FSB, multiplier tables, voltage tables, ACPI C3 support, northbridge support, and the dynamically built `longhaul_table`.
- Multiplier and voltage encodings are sourced from `longhaul.h`; `driver_data` in the cpufreq table packs multiplier and optional VID information.
- Main entry points are `longhaul_target()`, `longhaul_get()`, `longhaul_cpu_init()`, and module init/exit helpers.

## Control flow
- `longhaul_init()` gates the driver behind the explicit `enable` module parameter and rejects SMP, APIC, and unsupported CPU models.
- `longhaul_cpu_init()` identifies the exact VIA core generation, installs the matching multiplier decoding tables, probes southbridge/ACPI support, determines allowable frequency ranges, optionally enables voltage scaling, and publishes the cpufreq table.
- `longhaul_target()` either performs a direct state transition or walks intermediate VID steps before calling `longhaul_setstate()` to reduce voltage-jump risk.
- `longhaul_setstate()` invokes either `do_longhaul1()` or `do_powersaver()`, which program MSRs and use halt/C3 entry to trigger the hardware transition.
- `longhaul_exit()` forces the CPU back to the maximum multiplier before unregistering the driver and freeing the table.

## Dependencies
- x86 MSR access, ACPI processor/C3 support, PCI hostbridge/southbridge probing, cpufreq core, and the model-specific encodings from `longhaul.h`.
- Optional platform cooperation comes from ACPI bus-master control or VIA northbridge arbitration-disable support.

## Integration points
- Registers as a late-init cpufreq driver named `longhaul`.
- Uses cpufreq generic table verification but custom transition logic.
- Depends on external CPU/board behavior more than on generic kernel services.

## Risks
- The source itself labels the code as potentially dangerous; incorrect voltage or multiplier programming can freeze or power off systems.
- Driver enablement is intentionally opt-in because many configurations are known-bad.
- Transition correctness depends on old ACPI/PCI quirks and on model/stepping-specific tables being accurate.
- Exit path assumes the max-multiplier entry is usable and reachable.

## Test/build signals
- Clear runtime guardrails exist: explicit `enable`, vendor/model match, SMP/APIC rejection, and ACPI/northbridge capability checks.
- Build signals are module parameters `disable_acpi_c3`, `scale_voltage`, `revid_errata`, and `enable`, which materially alter behavior.
- `pr_info`/`pr_err` logging around CPU type, support path, and ACPI I/O discovery provides the main validation surface.
