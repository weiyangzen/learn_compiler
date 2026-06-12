# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/x86/cpuid.rs

## Purpose
This file implements `cpuid` query support for x86/x86_64, including leaf/subleaf access, maximum-leaf probing, and runtime detection of whether the `cpuid` instruction itself is available.

## Important APIs/Data Structures
- `CpuidResult { eax, ebx, ecx, edx }` stores the four register outputs.
- `__cpuid_count(leaf, sub_leaf)` runs `cpuid` with both `EAX` and `ECX` inputs.
- `__cpuid(leaf)` is a convenience wrapper for `sub_leaf = 0`.
- `has_cpuid()` performs architecture- and environment-specific availability checks.
- `__get_cpuid_max(leaf)` returns `(eax, ebx)` from a `cpuid` query, interpreted as maximum supported leaf/subleaf values.

## Control Flow
- `__cpuid_count` uses inline assembly and has separate code paths for `x86` and `x86_64`; the 64-bit path preserves `rbx` because it is a base register.
- `__cpuid` delegates directly to `__cpuid_count`.
- `has_cpuid()` branches by target environment:
  - `sgx` returns `false`.
  - `x86_64` returns `true`.
  - `x86` returns `true` if `sse` is already enabled, otherwise runs an EFLAGS bit-flip probe on bit 21.
- `__get_cpuid_max` calls `__cpuid` and extracts `eax` and `ebx`.

## Dependencies
- `llvm_asm!` for both `cpuid` execution and the x86 EFLAGS availability probe.
- `stdarch_test::assert_instr` and unit tests.
- Shared `x86` module namespace for module organization.

## Integration Points
- Re-exported through `x86/mod.rs` and commonly used as a runtime feature-discovery primitive for the broader intrinsic set.
- Encodes platform-specific ABI details, especially the `rbx` preservation workaround on x86_64.
- The `has_cpuid` logic influences whether higher-level code can safely issue `cpuid` on 32-bit targets.

## Risks
- Inline assembly is architecture-sensitive and contains a documented race in the EFLAGS probe between writing and rereading flags.
- The x86_64 path carries a workaround for a historical LLVM/ASAN bug, so backend changes could affect it.
- Tests admit a coverage gap: there is a `FIXME` noting CI does not currently exercise targets without `cpuid`.

## Test/Build Signals
- `assert_instr(cpuid)` is attached to `__cpuid_count` and `__cpuid`.
- Unit tests check that `has_cpuid()` is true on current test targets and is idempotent.
- The file's comments document ABI and tooling workarounds, which are strong maintenance signals for future compiler upgrades.
