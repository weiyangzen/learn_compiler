# Research: sources/linux/scripts/context-analysis-suppression.txt

## Purpose
This text file configures suppressions for kernel context/thread-safety analysis. It suppresses common header paths by default while opting selected synchronization-related headers back into diagnostic emission.

## Important APIs/Data Structures
The file has a `[thread-safety]` section followed by `src:` path globs. Plain patterns suppress broad paths such as architecture headers, ACPI headers, generic asm headers, Linux headers, and networking headers. Entries with `=emit` opt specific header patterns back in.

## Control Flow
There is no executable control flow in this file. A context-analysis consumer reads the section, applies broad path suppressions, then honors more specific `=emit` overrides for files such as `mutex*.h`, `spinlock*.h`, `rcupdate.h`, and `ww_mutex.h`.

## Dependencies
It depends on the external analyzer or build integration that understands this suppression-file syntax. The comments mention `CONFIG_WARN_CONTEXT_ANALYSIS_ALL` and Makefile `CONTEXT_ANALYSIS := [yn]` as controlling mechanisms.

## Integration Points
The file integrates with kernel warning/context analysis and lets common include directories avoid noisy diagnostics while keeping critical locking APIs visible. Subsystems are expected to opt in or out through Makefile directives rather than adding narrow subsystem paths here.

## Risks
Overly broad suppressions can hide real warnings in headers. Conversely, opt-in globs can create noisy diagnostics if common synchronization headers are analyzed in many translation units. Path-glob semantics must match the analyzer's expectations.

## Test/Build Signals
Signals are analyzer output changes: suppressed diagnostics for broad include paths, emitted diagnostics for listed opt-in headers, and ignored suppressions when `CONFIG_WARN_CONTEXT_ANALYSIS_ALL` is selected.
