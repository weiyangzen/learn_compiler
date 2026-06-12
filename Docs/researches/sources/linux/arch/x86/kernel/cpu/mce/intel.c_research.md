# Research: sources/linux/arch/x86/kernel/cpu/mce/intel.c

## Purpose
This file implements Intel-specific MCE features: Corrected Machine Check Interrupt (CMCI) discovery and ownership, Local Machine Check Exception (LMCE) enablement, integrated memory-controller logging quirks, Intel-specific error filtering, and Intel address-interpretation helpers.

## Important APIs/data structures
- CMCI lifecycle:
  - `intel_init_cmci()`
  - `cmci_discover()`, `cmci_recheck()`, `cmci_clear()`, `cmci_rediscover()`, `cmci_reenable()`
  - `cmci_disable_bank()`
- LMCE helpers: `intel_init_lmce()`, `intel_clear_lmce()`.
- Storm integration: `mce_intel_handle_storm()`.
- Filtering/address helpers: `intel_filter_mce()`, `intel_mce_usable_address()`.
- Per-CPU/shared state: `mce_banks_owned`, `cmci_threshold[]`, `cmci_discover_lock`, `cmci_poll_lock`.

## Control flow
`intel_init_cmci()` first checks whether CMCI is supported and not disabled by policy. If unsupported, it switches corrected-error polling to a serialized poll-lock-based path. If supported, it installs `intel_threshold_interrupt` as the threshold vector, discovers bank ownership following Intel’s shared-bank algorithm, programs the APIC LVTCMCI vector, and performs an immediate recheck.

Discovery walks each MCA bank, skips firmware-first or already-owned banks, preserves inherited storm thresholds when needed, optionally honors BIOS-programmed thresholds, attempts to set `MCI_CTL2_CMCI_EN`, and either claims bank ownership or falls back to polling for banks where the enable bit does not stick. CPU hotplug and bank disablement are handled by `cmci_clear()`, `cmci_rediscover()`, and `cmci_reenable()`.

`intel_init_lmce()` enables local machine checks when the CPU advertises both SER and LMCE and BIOS enabled/locked FEAT_CTL LMCE support. Additional setup includes IMC error-control enabling on selected server families and a quirk that suppresses writing CTL0 on older family 6 parts. Filtering suppresses a known bogus bank-0 error signature on several Intel families, and address usability requires physical-address mode with granularity no wider than a page.

## Dependencies
- Shared MCE core state and threshold storm helpers from `internal.h`.
- APIC, MSR, CPU-feature, and CPU-model matching infrastructure.
- FEAT_CTL state prepared earlier in generic Intel CPU initialization.

## Integration points
- Called from `core.c` vendor feature init/clear hooks.
- Cooperates with `threshold.c` storm tracking and `core.c` polling logic via `mce_poll_banks` ownership and threshold callbacks.
- `intel_mce_usable_address()` is consumed by generic recovery and page-poison paths.

## Risks
- Shared-bank ownership and hotplug rediscovery are concurrency-sensitive; mistakes cause duplicate logging or missed corrected errors.
- Threshold programming is safety critical during storms: too low floods the CPU, too high can hide useful corrected-error telemetry.
- LMCE enablement depends on a precise BIOS/FEAT_CTL contract; writing the wrong MSR on unsupported hardware would fault.

## Test/build signals
- Build signals: compiled only with `CONFIG_X86_MCE_INTEL`.
- Runtime signals: CMCI/LMCE behavior, APIC CMCI vector delivery, hotplug ownership reassignment, storm threshold messages, and suppression of known bogus error signatures.
