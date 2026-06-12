# Research: sources/linux/arch/x86/kernel/cpu/mce/amd.c

## Purpose
This file implements AMD and Hygon-specific Machine Check Architecture behavior, including SMCA topology/type decoding, threshold block management, deferred and threshold interrupt handling, vendor-specific filtering and address decoding, and sysfs device creation for thresholding banks.

## Important APIs/data structures
- `mce_amd_feature_init(struct cpuinfo_x86 *c)`: main vendor feature bring-up.
- `smca_bsp_init()`: boot-CPU setup for SMCA bank naming and topology metadata.
- Error classification helpers: `amd_filter_mce()`, `amd_mce_is_memory_error()`, `amd_mce_usable_address()`, `amd_clear_bank()`.
- Threshold/storm hooks: `mce_amd_handle_storm()`, `mce_threshold_create_device()`, `mce_threshold_remove_device()`.
- Interrupt handlers: `sysvec_deferred_error`, `amd_deferred_error_interrupt()`, `amd_threshold_interrupt()`.
- Key per-CPU state: `mce_amd_data`, `smca_banks`, `smca_bank_counts`, `threshold_banks`, `bank_map`.

## Control flow
Bring-up starts by determining whether the CPU uses legacy MCA thresholding or SMCA and then configuring per-bank capabilities, naming, and interrupt vectors. `smca_configure()` decodes hardware IDs into SMCA bank types and tracks per-type instance counts. Threshold-related initialization discovers per-bank blocks, determines whether local APIC threshold interrupts are supported, and constructs per-CPU sysfs objects exposing control, count, and interrupt metadata.

Runtime error processing is split by source. Deferred errors arrive through `sysvec_deferred_error`, threshold interrupts through `amd_threshold_interrupt`, and ordinary machine-check polling/exception paths call helpers such as `amd_filter_mce()` or `amd_clear_bank()`. Memory-error classification differs between legacy and SMCA modes, and address usability is conditioned on how AMD reports granularity and error-address validity. Storm handling adjusts threshold limits during bursts of corrected errors.

The latter half of the file is dedicated to threshold sysfs plumbing: building kobjects per threshold bank/block, exposing attributes through `threshold_ops`, and creating/removing those devices as CPUs come and go.

## Dependencies
- Shared MCE interfaces from `internal.h` and `asm/mce.h`.
- APIC vector/trap setup, per-CPU storage, sysfs/kobject infrastructure.
- CPU feature bits such as `SMCA`, plus AMD-specific MSR ranges.
- Threshold interrupt common code in `threshold.c`.

## Integration points
- Called from `core.c` vendor dispatch for AMD and Hygon CPUs.
- Supplies AMD/Hygon implementations for helpers that `core.c` uses generically for filtering, bank clearing, and address parsing.
- Exports sysfs threshold devices layered on top of MCE CPU device lifetime.
- Works with storm tracking logic in `threshold.c` and generic poll/exception handling in `core.c`.

## Risks
- This file manages large amounts of vendor-specific register layout knowledge; wrong SMCA type decoding or threshold-block parsing can break both logging and interrupt delivery.
- Sysfs threshold devices mirror low-level hardware state, so hotplug ordering bugs can leak stale objects or miss reinitialization.
- Storm handling and interrupt-vector configuration are safety critical for preventing corrected-error interrupt floods.

## Test/build signals
- Build signals: compiled only with `CONFIG_X86_MCE_AMD`; threshold-related behavior expands with `CONFIG_X86_MCE_THRESHOLD`.
- Runtime signals: deferred-error and threshold interrupt delivery, threshold sysfs device presence, SMCA bank naming, and vendor-specific MCE decoding/logging correctness.
