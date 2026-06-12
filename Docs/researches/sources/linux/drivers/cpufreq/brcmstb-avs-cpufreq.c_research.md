# Research: sources/linux/drivers/cpufreq/brcmstb-avs-cpufreq.c

## Purpose
`brcmstb-avs-cpufreq.c` is a Broadcom STB cpufreq driver that delegates voltage/frequency changes to an external AVS firmware co-processor. The driver translates cpufreq operations into mailbox commands, derives the supported frequency table from firmware P-states, and exposes firmware state through sysfs.

## Important APIs/data structures
- Firmware command protocol constants for mailbox registers, commands, statuses, and P-state/P-map encoding.
- `struct pmap`: cached firmware mode and PLL mapping values.
- `struct private_data`: driver state with MMIO bases, completion, semaphore, cached P-map, and optional host IRQ.
- Core protocol helpers:
  - `__issue_avs_command()`
  - `wait_for_avs_command()`
  - `brcm_avs_get_pmap()/set_pmap()`
  - `brcm_avs_get_pstate()/set_pstate()`
- cpufreq callbacks:
  - `brcm_avs_cpufreq_get()`
  - `brcm_avs_target_index()`
  - `brcm_avs_suspend()/resume()`
  - `brcm_avs_cpufreq_init()`

## Control flow
- Platform probing starts in `brcm_avs_cpufreq_probe()`.
- `brcm_avs_prepare_init()` maps mailbox and interrupt regions, initializes synchronization primitives, optionally requests an IRQ, verifies firmware presence with magic plus a functional command check, and fetches the initial P-map.
- `brcm_avs_get_freq_table()` temporarily cycles firmware through all supported P-states, reading back `AVS_MBOX_FREQUENCY` to populate a cpufreq table, then restores the original state.
- `brcm_avs_cpufreq_init()` installs that table and shared-policy assumptions into the cpufreq policy.
- Runtime transitions call `brcm_avs_set_pstate()` through `brcm_avs_target_index()`.
- Suspend caches current P-map and current P-state, then best-effort notifies firmware with `S2_ENTER`; resume sends `S2_EXIT`, restores P-map and P-state.
- Removal unregisters the cpufreq driver resources and unmaps/unwinds firmware communication state.

## Dependencies
- OF platform-device probing and MMIO mapping.
- AVS co-processor firmware implementing the documented mailbox protocol.
- cpufreq core and sysfs attribute helpers.

## Integration points
- Registers a platform driver and an internal cpufreq driver named `"brcmstb-avs"`.
- Exposes extra per-policy sysfs attributes:
  - `pstate`
  - `mode`
  - `pmap`
  - `voltage`
  - `frequency`
- Supports both interrupt-driven and polling completion paths depending on platform wiring.

## Risks
- All real DVFS work is offloaded to firmware; mismatched firmware version or protocol breaks the driver even if Linux-side code is correct.
- Command submission is serialized with a semaphore and relies on mailbox idle detection; stuck firmware yields `-EAGAIN` or `-ETIMEDOUT`.
- The frequency table is discovered by actively switching P-states during init, which assumes those transitions are safe early in boot/probe.

## Test/build signals
- Firmware validation uses both a magic constant and command behavior, which is a strong runtime health signal.
- `module_platform_driver()` indicates normal platform-driver build integration.
- Sysfs readouts of `mode`, `pstate`, and `frequency` provide practical post-boot verification hooks.
