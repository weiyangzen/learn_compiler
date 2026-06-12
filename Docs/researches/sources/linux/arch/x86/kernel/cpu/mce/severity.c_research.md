# Research: sources/linux/arch/x86/kernel/cpu/mce/severity.c

## Purpose
This file grades machine-check records by severity. It encodes Intel’s table-driven severity policy, AMD/Hygon’s rule-based policy, context analysis for user vs kernel vs recoverable kernel accesses, and optional debugfs coverage tracking for the severity rules.

## Important APIs/data structures
- `mce_severity(struct mce *m, struct pt_regs *regs, char **msg, bool is_excp)`: exported grading function used by poll and exception paths.
- Intel rule table `severities[]`: mask/result/context/SER/CPU/bank-specific grading rules.
- Context helpers: `error_context()`, `is_copy_from_user()`, `mc_recoverable()`.
- Vendor implementations: `mce_severity_amd()` and `mce_severity_intel()`.
- Debugfs coverage hooks under `severities-coverage`.

## Control flow
The first step is context classification. `error_context()` decides whether the fault happened in user mode, unrecoverable kernel mode, or a recoverable kernel path, using CS privilege bits, MCG recoverability flags, extable fixup metadata, and a lightweight instruction decode to recognize `copy_from_user`-style access patterns.

AMD/Hygon grading then applies a compact rule set: PCC panics immediately, deferred errors map to deferred severity, corrected errors are kept for logging only, overflow without overflow recovery panics, lack of SUCCOR panics, and uncorrected kernel-context errors panic.

Intel/Zhaoxin grading iterates `severities[]` in order and returns the first matching rule after checking status bits, MCG bits, SER mode, context, exception-vs-poll path, CPU model/stepping/bank restrictions, and optional message extraction. This supports special cases such as patrol scrub, action-required data fetches, or panic-on-overflow. Debugfs can reset and inspect rule coverage to see which table entries have matched at runtime.

## Dependencies
- Shared MCE types/config from `internal.h`.
- Exception-table helpers, instruction decode/evaluation code, trap metadata, and CPU ID matching.
- `CONFIG_MEMORY_FAILURE` changes which action-required rules are compiled.
- `CONFIG_DEBUG_FS` enables rule-coverage instrumentation.

## Integration points
- Core poll and exception handlers call this to decide whether to log, recover, signal userspace, or panic.
- Recovery decisions such as page poisoning or `task_work` signaling depend on the returned severity and context flags set here.
- Debugfs coverage output is a developer aid for validation of real or injected MCE paths.

## Risks
- Severity policy is central to system survival; mistakes can suppress fatal errors or panic on recoverable ones.
- Context detection relies on instruction decoding and extable metadata in fragile environments such as kernel copy paths.
- The ordered Intel rule table is subtle: inserting or editing entries can change behavior for many statuses due to first-match semantics.

## Test/build signals
- Build signals: optional branches depend on `CONFIG_MEMORY_FAILURE` and `CONFIG_DEBUG_FS`.
- Runtime signals: panic messages chosen here, user-vs-kernel recovery behavior, and the `debugfs` coverage file showing which Intel severity rules were exercised.
