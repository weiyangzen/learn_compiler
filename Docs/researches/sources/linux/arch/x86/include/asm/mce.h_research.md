# Research: sources/linux/arch/x86/include/asm/mce.h

## Purpose
Captures the x86 Machine Check Architecture contract: register bit definitions, error record structures, logging state, polling helpers, and Intel/AMD-specific extension declarations.

## Important APIs/Data Structures
- `MCG_*`, `MCI_STATUS_*`, `MCACOD_*`, and related macros decode the architectural and AMD-specific MCE register fields.
- `struct mce_log_buffer` and `struct mce_hw_err` define the in-kernel log layout and the richer hardware-error wrapper used for vendor extensions.
- `mcheck_init()`, `mcheck_cpu_init()`, `machine_check_poll()`, `do_machine_check()`, `mce_log()`, and `mce_prep_record()` are the major lifecycle and reporting hooks.
- Vendor hooks such as `mce_intel_feature_init()`, `mce_amd_feature_init()`, `smca_get_bank_type()`, and `apei_smca_report_x86_error()` connect the generic contract to platform-specific handling.

## Control Flow
- Most runtime flow starts with hardware state in `MCG_*`/`MCi_*` MSRs, then moves through polling or exception handlers that prepare an `mce_hw_err`, log it, and notify decode chains.
- Polling is parameterized by `enum mcp_flags`, which controls timestamping, uncorrected-error focus, and whether records are only queued.
- The file also encodes the notifier priority ordering so that core MCE logging, EDAC, NFIT, and correction/error-count logic run in a predictable sequence.

## Dependencies
- Builds on the UAPI `struct mce` definition, plus per-CPU and atomic infrastructure.
- Ties into APEI/CPER reporting via forward declarations, and into vendor-specific MCE code through numerous config-guarded declarations.

## Integration Points
- This header is the common language shared by x86 MCE exception handlers, polling code, firmware-first error reporting, EDAC/NFIT decoders, and vendor SMCA decoders.
- It also exposes `copy_mc_fragile()` support for architectures that recover from machine-check-capable copies.

## Risks
- The MCE space is vendor- and generation-specific. Misinterpreting bits such as deferred-error flags, SMCA register numbering, or address-validity fields can produce false diagnostics or unsafe recovery.
- The log and vendor supplemental structures are layout-sensitive because external decoders inspect them.
- Many interfaces become stubs when config options are off, so call sites need to tolerate reduced functionality.

## Test/Build Signals
- Key build signals are `CONFIG_X86_MCE`, `CONFIG_X86_MCE_INTEL`, `CONFIG_X86_MCE_AMD`, `CONFIG_X86_MCE_THRESHOLD`, and `CONFIG_ARCH_HAS_COPY_MC`.
- Per-CPU exception/poll counters, bank bitmaps, and decode notifier registration are strong signs that the header feeds runtime diagnostics and test coverage.
