# Research: sources/linux/arch/x86/kernel/cpu/mce/internal.h

## Purpose
This internal header defines the shared contracts for the x86 MCE subsystem. It centralizes severity enums, global configuration structures, vendor feature flags, bank metadata, storm tracking structures, optional-subsystem APIs, and inline helpers/stubs used across `core.c`, vendor backends, threshold handling, APEI bridging, and legacy userspace support.

## Important APIs/data structures
- Severity and logging:
  - `enum severity_level`
  - `x86_mce_decoder_chain`
  - `mce_cmp()`
- Event-pool API:
  - `mce_gen_pool_process()`, `mce_gen_pool_add()`, `mce_gen_pool_prepare_records()`
  - `struct mce_evt_llist`
- Global policy/state:
  - `struct mca_config`
  - `struct mce_vendor_flags`
  - per-CPU `mce_num_banks`, `mce_banks_array`
- Per-bank data:
  - `struct mce_bank`
  - `enum mca_msr`
- Storm handling:
  - `struct storm_bank`
  - `struct mca_storm_desc`
- Optional vendor/APEI/legacy interfaces exposed either as declarations or inline stubs depending on config.

## Control flow
This file does not execute control flow itself, but it defines the subsystem’s compile-time branching model. When optional configs like `CONFIG_X86_MCE_INTEL`, `CONFIG_X86_MCE_AMD`, `CONFIG_X86_MCE_THRESHOLD`, `CONFIG_ACPI_APEI`, `CONFIG_X86_MCELOG_LEGACY`, or `CONFIG_X86_ANCIENT_MCE` are off, the header replaces many hooks with trivial inline stubs so callers in `core.c` can remain configuration-agnostic.

It also defines the shape of subsystem state that later code mutates: storm history counters, boot/runtime MCE policy toggles, vendor feature flags for quirks and advanced capabilities, and bank-level control/init metadata. The inline `smca_extract_err_addr()` helper captures a particularly important data-path rule for SMCA address interpretation.

## Dependencies
- Includes `linux/device.h` and `asm/mce.h`.
- Depends heavily on Kconfig to choose between real declarations and inline stubs.

## Integration points
- Every MCE implementation file includes this header.
- It is the contract boundary between the core engine and optional vendor/APEI/legacy components.
- The `struct mca_config` and `struct mce_vendor_flags` definitions are the shared state model used across sysfs, panic logic, polling, and vendor init.

## Risks
- Because optional functionality collapses to stubs here, it is easy for build configurations to change behavior substantially without obvious compiler failures.
- Changes to shared structs or helper semantics have cross-file impact throughout the MCE subsystem.
- Inline helpers like `mce_cmp()` and `smca_extract_err_addr()` encode subtle policy and format assumptions that affect panic deduplication and memory poisoning.

## Test/build signals
- Build signals: the header is the central source of config-dependent symbol availability.
- Runtime signals: indirect only, through the presence or absence of vendor, threshold, APEI, or legacy features enabled by the declared hooks.
