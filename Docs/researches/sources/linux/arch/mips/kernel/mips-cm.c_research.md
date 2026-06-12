# Research: sources/linux/arch/mips/kernel/mips-cm.c

## Purpose
This file manages the MIPS Coherence Manager (CM) global control registers. It probes the CM mapping, configures auxiliary regions such as L2-only sync, serializes access to other-core register windows, reports CM error syndromes, and exposes helper logic for cluster-topology decisions.

## Important APIs/Data Structures
- Global state includes `mips_gcr_base`, `mips_cm_l2sync_base`, `mips_cm_is64`, and `mips_cm_is_l2_hci_broken`.
- Core entry points are `mips_cm_probe()`, `mips_cm_lock_other()`, `mips_cm_unlock_other()`, `mips_cm_error_report()`, and `mips_cps_first_online_in_cluster()`.
- Per-CPU `cm_core_lock` and `cm_core_lock_flags` serialize redirect-window access.
- The file also carries string tables that decode CM2/CM3 error reports.

## Control Flow
- `mips_cm_phys_base()` discovers whether CMGCRBase exists and extracts its physical address from CP0 config state.
- `mips_cm_probe()` maps the GCR block, verifies it, sets default target routing, disables CM regions, probes the optional L2-sync window, determines 32/64-bit register width, and initializes per-CPU locks.
- `mips_cm_lock_other()` disables preemption and locks either per-core or per-CPU state depending on CM revision before programming the cross-core redirect register; `mips_cm_unlock_other()` undoes that.
- `mips_cm_error_report()` reads error registers, decodes the format according to CM revision, logs human-readable diagnostics, and re-primes the cause register.

## Dependencies
- Uses MIPS CPS/CM register helpers from `<asm/mips-cps.h>` and `<asm/smp-cps.h>`.
- Optionally consults device tree for the `mobileye,eyeq6-cm` compatibility quirk in `mips_cm_update_property()`.
- Depends on CPU topology helpers such as `cpu_cluster()` and `cpu_core()`.

## Integration Points
- CM probing is foundational for later CPC, CPS, coherency, and SMP support on relevant MIPS systems.
- The `lock_other` helpers are consumed by code that needs to touch another core's redirected register window.
- Error reporting feeds platform diagnostics for coherence, parity, and ECC failures.

## Risks
- The file programs global coherency hardware; a wrong base, width, or redirect value can break SMP coherence or remote-core control.
- CM revision-specific logic is dense and hardware-dependent, especially in error decoding and redirect-window programming.

## Test/Build Signals
- Good runtime signals include successful CM probe, correct `mips_cm_is64` detection, functioning remote-core register access, and readable error logs when CM error paths are exercised.
- DT-based quirk handling for EyeQ6 should be validated on affected hardware.
