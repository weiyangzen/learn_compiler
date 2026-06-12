# Research: sources/linux/arch/mips/kernel/mips-cpc.c

## Purpose
This file probes and manages the MIPS Cluster Power Controller (CPC). It finds or enables the CPC mapping, ioremaps the register block, and provides serialized access to another core's CPC view on pre-CM3 systems.

## Important APIs/Data Structures
- `mips_cpc_base` stores the mapped CPC base.
- `mips_cpc_default_phys_base()` and `mips_cpc_phys_base()` determine where the CPC should live.
- `mips_cpc_probe()`, `mips_cpc_lock_other()`, and `mips_cpc_unlock_other()` are the core public functions.
- Per-CPU `cpc_core_lock` and `cpc_core_lock_flags` serialize core-redirect usage when needed.

## Control Flow
- `mips_cpc_probe()` initializes the per-CPU locks, finds the CPC base through CM state or DT defaults, then maps the register block.
- `mips_cpc_phys_base()` first confirms that CM exists and that CPC presence is advertised, then either uses the already enabled base or enables the CPC at the discovered default address.
- `mips_cpc_lock_other()` is a no-op on CM3+ systems because CM handles the locking there; on older systems it disables preemption, locks the current core's CPC lock, programs the target core, and barriers before access.
- `mips_cpc_unlock_other()` reverses that older-system lock path.

## Dependencies
- Depends on the CM helper layer via `mips_cm_present()`, `mips_cm_revision()`, and GCR CPC accessors.
- Uses device tree address lookup for the default physical base.

## Integration Points
- Provides support infrastructure for later CPC power-management or remote-core control code.
- Couples tightly to `mips-cm.c`, especially for presence detection and CM3+ behavior differences.

## Risks
- Enabling the CPC at the wrong physical address would expose bogus MMIO and may interfere with platform firmware assumptions.
- Older revisions require software serialization around a shared redirect register, so nested or missing locks would create cross-core register races.

## Test/Build Signals
- Runtime signals are successful `mips_cpc_probe()` on CPC-capable systems and correct remote-core access when the lock helpers are used.
- DT-based default-base lookup should be validated on systems that rely on `mti,mips-cpc`.
