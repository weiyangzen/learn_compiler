# Research: sources/llvm-project/clang/lib/Headers/cpuid.h

Source group: `group-004932-d22039b9d641`
Grouped report: `Docs/researches/groups/group-004932-d22039b9d641_research.md`

## `sources/llvm-project/clang/lib/Headers/cpuid.h`
- Purpose: central x86 CPU-identification header containing vendor signatures, feature-bit masks, raw CPUID macros, and convenience query helpers.
- Important symbols/configuration: large block of `bit_*` macros encodes CPUID leaves/subleaves; `__cpuid`/`__cpuid_count` use inline asm, with x86-64 preserving `%rbx` via `xchg`; helpers include `__get_cpuid_max`, `__get_cpuid`, `__get_cpuid_count`, and a guarded `__cpuidex`.
- Dependencies/integration: x86-only header; relies on compiler inline assembly syntax and on target-mode conditionals for i386 vs x86-64; this is the user-facing bridge between runtime feature detection and the many target-specific intrinsic headers nearby.
- Risks/study notes: `__get_cpuid_max` contains i386-only CPUID-availability probing via EFLAGS toggling, which is subtle and ABI-sensitive; offloading and builtin-conflict guards around `__cpuidex` show this file must coexist with non-host compilation modes, so feature-detection code should not assume every environment exposes the wrapper.
