# Research: sources/llvm-project/clang/lib/Headers/float.h

Source group: `group-004933-ee0294a61c73`
Grouped report: `Docs/researches/groups/group-004933-ee0294a61c73_research.md`

## `sources/llvm-project/clang/lib/Headers/float.h`
- Purpose: dispatcher header for floating-point limit/infinity/NaN macros, with platform-specific fallbacks.
- Important symbols/configuration: gated by `__need_float_float` and `__need_infinity_nan`; C23 (`__STDC_VERSION__ >= 202311L`) or non-strict ANSI causes infinity/NaN support to be requested.
- Implementation pattern: on MVS, it includes `__float_header_macro.h` then defers to the next system `float.h`. Otherwise it may defer to the platform `float.h` on MinGW/MSVC/AIX hosted builds, then includes Clang internal pieces `__float_float.h` and optionally `__float_infinity_nan.h`.
- Dependencies/integration role: this is mostly an inclusion orchestrator for internal headers and system overrides, not a macro-definition body by itself.
- Risks: visible behavior depends heavily on target platform macros, hosted/freestanding mode, and `include_next` availability; repeated inclusion is intentionally stateful through the `__need_*` sentinels.
- Study notes: the design separates “basic float constants” from “infinity/NaN extras”, which matters when other headers request only one subset.
