# Research: sources/llvm-project/clang/lib/Basic/Targets/CSKY.h

Source group: `group-004853-d5e3e73f9668`
Grouped report: `Docs/researches/groups/group-004853-d5e3e73f9668_research.md`

## `sources/llvm-project/clang/lib/Basic/Targets/CSKY.h`
- Purpose: Declares CSKY target-info state and default ABI/layout rules.
- Important symbols/config: constructor sets 32-bit style layout, signed `wchar_t`, atomics up to 32 bits, default ABI `abiv2`, and no asm variants; stores ABI, parsed arch, CPU string, and booleans for hard-float/FPU/VDSP/DSP variants.
- Dependencies/integration: virtual hooks cover CPU/ABI selection, builtins (none), asm constraints, feature reporting, and alignment policy; uses `llvm::CSKY` parser enums from the target parser.
- Risks: no builtin tables or richer validation exist here, so front-end support is mostly macro- and constraint-level; ABI handling accepts only `abiv1`/`abiv2`, which is simple but rigid.
- Study notes: use this header to understand which CSKY features are front-end visible at all; if it is not a boolean here, the current target model likely ignores it.
