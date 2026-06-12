# Research: sources/linux/arch/x86/kernel/quirks.c

## Purpose
- Collects x86 platform and chipset workarounds applied through PCI fixups or early DMI checks, primarily around HPET, IRQ balancing, NUMA tagging, and machine-check resilience.

## Important APIs/Data Structures
- HPET quirk state: `force_hpet_address`, `force_hpet_resume_type`, `cached_dev`, `rcba_base`.
- Numerous PCI fixup callbacks including `quirk_intel_irqbalance()`, `ich_force_enable_hpet()`, `old_ich_force_enable_hpet()`, `vt8237_force_enable_hpet()`, `ati_force_enable_hpet()`, `nvidia_force_enable_hpet()`, `quirk_amd_nb_node()`, and RAS capability quirks.
- `force_hpet_resume()`: resume-time dispatcher that reapplies forced HPET enablement after suspend/resume.
- `early_platform_quirks()`: early DMI probe for Apple machines.

## Control Flow
- PCI fixup callbacks run at defined points in enumeration and mutate device config space or global flags to compensate for firmware/chipset bugs.
- HPET-related callbacks either discover an already-enabled timer omitted by BIOS tables or forcibly enable/configure it and record which resume routine is needed later.
- NUMA fixups derive AMD northbridge node ids from config space and stamp them onto devices.
- Intel/AMD RAS-related fixups enable special machine-check copy behavior when platform capabilities imply fragile or recoverable memory semantics.
- `early_platform_quirks()` sets the exported `x86_apple_machine` flag from DMI vendor data.

## Dependencies
- Depends heavily on PCI core fixup infrastructure, HPET globals, DMI, NUMA helpers, and machine-check policy helpers.
- Some quirks are additionally gated by IRQ affinity, IO-APIC, SMP, or HPET configuration support.

## Integration Points
- Runs mostly automatically through `DECLARE_PCI_FIXUP_*` hooks; the rest is consumed by suspend/resume (`force_hpet_resume()`) and early platform policy checks.
- Affects timers, IRQ balancing, NUMA locality, and machine-check recovery behavior beyond this file.

## Risks
- These paths intentionally write undocumented or poorly documented chipset registers; a wrong match or changed hardware behavior can cause regressions.
- HPET forcing is user-policy-sensitive on several platforms and can expose firmware-buggy hardware in exchange for timer functionality.
- Because most effects are global, a quirk mistake is rarely isolated to one driver.

## Test/Build Signals
- The many `DECLARE_PCI_FIXUP_*` entries are the main build-time signal that behavior is tied to PCI enumeration order.
- Runtime clues include HPET force-enable debug logs, IRQ-affinity suppression, corrected NUMA node assignments, and Apple-machine detection.

