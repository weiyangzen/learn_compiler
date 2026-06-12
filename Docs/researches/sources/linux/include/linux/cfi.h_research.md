# Research: sources/linux/include/linux/cfi.h

## Purpose
Provides kernel Control Flow Integrity declarations and helper stubs for reporting CFI traps, reading CFI metadata, BPF hashes, module finalization, and trap detection.

## Important APIs/Data Structures
- `cfi_warn` controls warning behavior for CFI failures.
- `report_cfi_failure()` and `report_cfi_failure_noaddr()` report traps as `bug_trap_type` values.
- `cfi_get_offset()` and `cfi_get_func_hash()` expose architecture CFI metadata when enabled.
- `cfi_bpf_hash` and `cfi_bpf_subprog_hash` identify BPF call targets under CFI.
- `is_cfi_trap()` detects trap instruction addresses.
- `module_cfi_finalize()` finalizes module-side CFI metadata.
- `CFI_NOSEAL(x)` is a conditional annotation hook.

## Control Flow
On supported builds, trap handlers report CFI failures, module loading finalizes CFI state, and BPF/module code can query type hashes. Disabled configurations compile to harmless zero/false/no-op stubs.

## Dependencies
Includes bug handling, module types, and architecture-specific `asm/cfi.h`. Some APIs depend on ELF header types for module finalization.

## Integration Points
Works with compiler-generated CFI instrumentation, architecture trap handlers, module loader code, and BPF JIT/type enforcement paths.

## Risks
Architecture and compiler support must agree on hash layout and trap encoding. Disabled stubs can hide code paths from testing. Incorrect module finalization may cause valid indirect calls to trap or invalid ones to pass.

## Test/Build Signals
Build signals include missing architecture CFI hooks. Runtime tests should exercise intentional CFI violation reporting, module load/unload finalization, BPF hash availability, and disabled-config stubs.
