# Research: sources/linux/arch/x86/boot/cpu.c

## Purpose
Adds user-facing messaging around low-level CPU validation. It turns raw feature and family mismatches into readable boot-time diagnostics before refusing to continue.

## Important APIs/Data Structures
- `cpu_name` formats a human-readable family string such as `i686` or `x86-64`.
- `show_cap_strs` decodes missing feature bits against the generated `x86_cap_strs` table.
- `validate_cpu` calls `check_cpu`/`check_knl_erratum`, prints failures, and returns success or failure to `main`.

## Control Flow
Setup code calls `validate_cpu` after console initialization. The function asks `cpucheck.c` for the detected level, required level, and any missing feature bitmap. If the family is too old it prints a family mismatch; if required features are absent it enumerates them; if only the KNL erratum blocks boot it reports that through `check_knl_erratum`; otherwise boot continues.

## Dependencies
Depends on `boot.h` for console output and on the generated `cpustr.h` capability-string table produced by `mkcpustr.c`. The underlying feature detection lives in `cpucheck.c` and `cpuflags.c`.

## Integration Points
Forms the user-visible half of CPU gating in the 16-bit setup path. `main.c` treats any non-zero return as fatal and stops boot before BIOS and memory work go further.

## Risks
If the capability string table and required-mask layout diverge, diagnostics can become misleading even when the raw validation is still correct. The code also assumes console output is already working well enough to surface the failure reason.

## Test/Build Signals
Build signal is successful inclusion of the generated `cpustr.h`. Runtime signal is precise boot diagnostics for unsupported CPUs instead of a later crash in protected or long mode.
